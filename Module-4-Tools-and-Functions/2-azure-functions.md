# Unit 2: Azure Functions Integration

## Introduction

Instead of handling function calls in your local code, you can offload compute to **serverless Azure Functions**. The agent service calls the Azure Function directly via Storage Queues — your polling code simply waits for the run to complete.

> **Based on:** [Sample2_PersistentAgents_Azure_Functions](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample2_PersistentAgents_Azure_Functions.md)

---

## Architecture

```
┌──────────┐          ┌──────────────┐          ┌──────────────────┐
│  Your    │ creates  │  Agent       │  enqueue  │  Azure Function  │
│  Client  │ ───────► │  Service     │ ────────► │  (Queue Trigger) │
│  Code    │          │              │           │                  │
│          │          │              │ ◄──────── │                  │
│          │ ◄─────── │  (resolves)  │  output   │                  │
│          │ response │              │  queue    │                  │
└──────────┘          └──────────────┘          └──────────────────┘
```

**Key difference from local functions:** The agent service handles the function invocation itself via Storage Queues. Your code does **not** need to handle `RequiresAction` — you simply poll until completion.

---

## Prerequisites

Before starting, you need:

1. **Azure Function App** deployed with a Queue-triggered function
2. **Azure Storage Account** with two queues:
   - Input queue (e.g., `azure-function-foo-input`)
   - Output queue (e.g., `azure-function-foo-output`)
3. The Function App's **resource ID**

### Example Azure Function (C#)

```csharp
// Azure Function that processes agent tool calls
[Function("foo")]
[QueueOutput("azure-function-foo-output")]
public string Run(
    [QueueTrigger("azure-function-foo-input")] string message,
    FunctionContext context)
{
    // Parse the message from the agent
    var data = JsonSerializer.Deserialize<ToolCallInput>(message);

    // Process and return result
    return JsonSerializer.Serialize(new
    {
        result = $"Processed: {data.Query}"
    });
}
```

---

## Step 1: Define the Azure Function Tool

Use `AzureFunctionToolDefinition` with queue bindings:

```csharp
// Configure the Azure Function tool
AzureFunctionToolDefinition azureFnTool = new(
    name: "foo",
    description: "Get answers from the foo Azure Function.",
    inputBinding: new AzureFunctionBinding(
        new AzureFunctionStorageQueue(
            queueName: "azure-function-foo-input",
            storageServiceEndpoint: "https://<storage>.queue.core.windows.net"
        )
    ),
    outputBinding: new AzureFunctionBinding(
        new AzureFunctionStorageQueue(
            queueName: "azure-function-foo-output",
            storageServiceEndpoint: "https://<storage>.queue.core.windows.net"
        )
    ),
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            query = new
            {
                type = "string",
                description = "The question to answer."
            },
            outputqueueuri = new
            {
                type = "string",
                description = "The full output queue URI."
            }
        },
        required = new[] { "query", "outputqueueuri" }
    })
);
```

### Key Types

| Type | Purpose |
|------|---------|
| `AzureFunctionToolDefinition` | Root definition for the tool |
| `AzureFunctionBinding` | Wraps a storage queue reference |
| `AzureFunctionStorageQueue` | Specifies queue name and endpoint |

---

## Step 2: Create the Agent

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "AzureFunctionAgent",
    instructions: "You are a helpful agent. Use the foo function to answer questions.",
    tools: new List<ToolDefinition> { azureFnTool }
);
```

---

## Step 3: Run and Poll (Simplified!)

Because the agent service handles the function invocation, your polling loop is simpler — no `RequiresAction` handling needed:

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What does the foo function say about Azure?");

ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

// Simple poll — no RequiresAction handling needed!
do
{
    await Task.Delay(TimeSpan.FromSeconds(1));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress);

Console.WriteLine($"Run completed with status: {run.Status}");
```

> **Note:** Azure Functions may take longer to execute than local functions. Use a longer polling interval (1–2 seconds).

---

## Step 4: Read and Clean Up

```csharp
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage message in messages)
{
    Console.Write($"[{message.Role}]: ");
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent textContent)
        {
            Console.WriteLine(textContent.Text);
        }
    }
}

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Local vs. Azure Functions Comparison

| Aspect | Local Functions | Azure Functions |
|--------|----------------|-----------------|
| Execution | In your process | Serverless cloud |
| `RequiresAction` handling | Yes — you must handle it | No — service handles it |
| Latency | Low (in-process) | Higher (queue + cold start) |
| Scaling | Limited by your app | Auto-scales |
| Cost | None | Azure consumption pricing |
| Complexity | Logic in client code | Separate deployment |
| Long-running tasks | Blocks your app | Ideal |
| Secrets/APIs | Available locally | Managed via App Settings |

### When to Use Azure Functions

- **Heavy compute** — image processing, data analysis
- **External API calls** that need secrets you don't want on the client
- **Long-running operations** (> 10 seconds)
- **Shared logic** used by multiple agents or applications
- **Auto-scaling** requirements

### When to Use Local Functions

- **Simple lookups** — database queries, config values
- **Low latency** requirements
- **Development/prototyping** — faster iteration
- **Sensitive data** that shouldn't leave your process

---

## Deployment Checklist

- [ ] Create Azure Storage Account with input/output queues
- [ ] Deploy Azure Function with Queue trigger
- [ ] Configure Function App connection string to Storage Account
- [ ] Set correct queue names in `AzureFunctionStorageQueue`
- [ ] Set correct endpoint URL in `storageServiceEndpoint`
- [ ] Ensure Managed Identity or connection string authentication
- [ ] Test the Function independently before connecting to agent

---

## Next Unit

[Auto Function Calling →](3-auto-function-calling.md)

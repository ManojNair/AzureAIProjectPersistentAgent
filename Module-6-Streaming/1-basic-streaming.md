# Unit 1: Basic Streaming

## Introduction

**Streaming** delivers the agent's response token by token as it's generated, instead of waiting for the entire response. This creates a much more responsive user experience — text appears immediately and flows naturally.

> **Based on:** [Sample9_PersistentAgents_Streaming](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample9_PersistentAgents_Streaming.md)

---

## Polling vs. Streaming

```
Polling:                              Streaming:
┌─────────┐                           ┌─────────┐
│ Request  │                           │ Request  │
└────┬─────┘                           └────┬─────┘
     │ wait...                              │
     │ wait...                              ▼ "The"
     │ wait...                              ▼ " weather"
     │ wait...                              ▼ " is"
     ▼                                      ▼ " 70°F"
┌─────────────────────┐                     ▼ " and"
│ "The weather is     │                     ▼ " sunny."
│  70°F and sunny."   │                     ▼ [done]
└─────────────────────┘
```

| Aspect | Polling | Streaming |
|--------|---------|-----------|
| First token | After full response | Immediately |
| UX | Loading spinner → wall of text | Typewriter effect |
| API | `CreateRunAsync` + loop | `CreateRunStreamingAsync` |
| Complexity | Simple | Slightly more complex |

---

## Step 1: Create Agent and Thread

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StreamingAgent",
    instructions: "You are a helpful assistant.");

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "Tell me a joke about programming.");
```

---

## Step 2: Stream the Response

Use `CreateRunStreamingAsync` instead of `CreateRunAsync`:

```csharp
await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id))
{
    if (update is MessageContentUpdate contentUpdate)
    {
        // Each update contains a small piece of text
        Console.Write(contentUpdate.Text);
    }
}
Console.WriteLine(); // Final newline
```

That's the core pattern — iterate over `StreamingUpdate` objects and handle text content as it arrives.

---

## Step 3: Handle All Update Types

The stream produces several update types:

```csharp
await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id))
{
    switch (update)
    {
        case RunUpdate runUpdate:
            // Run lifecycle events
            Console.WriteLine($"\n[Run {runUpdate.UpdateKind}]");
            break;
            
        case MessageContentUpdate contentUpdate:
            // Text or image content
            if (contentUpdate.Text != null)
                Console.Write(contentUpdate.Text);
            if (contentUpdate.ImageFileId != null)
                Console.Write($"<image:{contentUpdate.ImageFileId}>");
            break;
            
        case RequiredActionUpdate actionUpdate:
            // Function call needed (covered in Unit 2)
            break;
    }
}
```

### StreamingUpdate Types

| Type | `UpdateKind` Values | Description |
|------|-----------|-------------|
| `RunUpdate` | `RunCreated`, `RunQueued`, `RunInProgress`, `RunCompleted`, `RunFailed` | Run lifecycle events |
| `MessageContentUpdate` | — | Text tokens or image references |
| `RequiredActionUpdate` | — | Agent wants to call a function |

### Common `UpdateKind` Values

```
RunCreated → RunQueued → RunInProgress → [content tokens] → RunCompleted
```

---

## Complete Program

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Create agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StreamingAgent",
    instructions: "You are a helpful assistant.");

// Create thread and message
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    thread.Id, MessageRole.User,
    "Tell me a joke about programming.");

// Stream response
Console.Write("[assistant]: ");
await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id))
{
    if (update is MessageContentUpdate contentUpdate)
    {
        Console.Write(contentUpdate.Text);
    }
}
Console.WriteLine();

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Collecting the Full Response

If you need the complete text (not just console output):

```csharp
StringBuilder fullResponse = new();

await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id))
{
    if (update is MessageContentUpdate contentUpdate)
    {
        fullResponse.Append(contentUpdate.Text);
        Console.Write(contentUpdate.Text); // Also stream to console
    }
}

string completeAnswer = fullResponse.ToString();
// Use completeAnswer for further processing
```

---

## When to Use Streaming

| Use Streaming | Use Polling |
|---------------|-------------|
| Chat UIs with real-time display | Background processing |
| Long responses | Short, predictable responses |
| Interactive applications | Batch operations |
| User-facing applications | API-to-API pipelines |
| When time-to-first-token matters | When simplicity matters |

---

## Next Unit

[Streaming with Functions →](2-streaming-with-functions.md)

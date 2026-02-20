# Unit 1: Bing Grounding

## Introduction

**Bing Grounding** gives your agent access to real-time web search results. The agent can search the internet, synthesize information, and provide responses with **URI citations** linking to the original sources.

> **Based on:** [Sample4_PersistentAgents_Bing_Grounding](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample4_PersistentAgents_Bing_Grounding.md)

---

## Architecture

```
┌──────────┐  query   ┌──────────┐  search  ┌──────────────┐
│  User    │ ───────► │  Agent   │ ───────► │  Bing Search │
│  Message │          │          │          │  (Web)       │
└──────────┘          │          │ ◄─────── │              │
                      │          │ results  └──────────────┘
                      │          │
                      │  compose │
                      │  response│
                      │  + URI   │
                      │  citations│
                      └──────────┘
```

---

## Prerequisites

1. **Bing Connection** — Create a Bing Grounding connection in Azure AI Foundry
2. **Connection ID** — The resource path format:
   ```
   /subscriptions/{sub-id}/resourceGroups/{rg}/providers/Microsoft.CognitiveServices/accounts/{account}/connections/{connection-name}
   ```

---

## Step 1: Define the Bing Grounding Tool

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Get your Bing connection ID from Azure AI Foundry
string bingConnectionId = Environment.GetEnvironmentVariable("BING_CONNECTION_ID");

// Define the Bing Grounding tool
BingGroundingToolDefinition bingTool = new(
    new BingGroundingSearchToolParameters(
        new List<BingGroundingSearchConnection>
        {
            new(bingConnectionId)
        }));
```

---

## Step 2: Create Agent and Run

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "BingGroundedAgent",
    instructions: "You are a helpful assistant that searches the web to answer questions.",
    tools: new List<ToolDefinition> { bingTool });

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What is the latest news about .NET 9?");

ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

// Poll until complete (no RequiresAction — Bing is handled server-side)
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);
```

> **Note:** Like Azure Functions, Bing Grounding is handled **server-side**. You don't need `RequiresAction` handling.

---

## Step 3: Parse URI Citations

Bing responses include `MessageTextUriCitationAnnotation` with source URLs:

```csharp
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage message in messages)
{
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent textContent)
        {
            string displayText = textContent.Text;

            // Replace annotation placeholders with readable citations
            foreach (MessageTextAnnotation annotation in textContent.Annotations)
            {
                if (annotation is MessageTextUriCitationAnnotation uriCitation)
                {
                    string title = uriCitation.UriCitation.Title;
                    string url = uriCitation.UriCitation.Uri;

                    // Replace placeholder with [Title](URL) format
                    displayText = displayText.Replace(
                        uriCitation.Text,
                        $" [{title}]({url})");
                }
            }

            Console.WriteLine(displayText);
        }
    }
}
```

### URI Citation Properties

| Property | Description |
|----------|-------------|
| `uriCitation.Text` | The placeholder in the message text |
| `uriCitation.UriCitation.Title` | Title of the web page |
| `uriCitation.UriCitation.Uri` | URL of the source |

### Example Output

```
.NET 9 was released in November 2024 with significant improvements
to performance and cloud-native development [.NET Blog](https://devblogs.microsoft.com/dotnet/...).

Key features include improved AOT compilation [Microsoft Learn](https://learn.microsoft.com/dotnet/...) 
and new AI integration capabilities [GitHub Release](https://github.com/dotnet/runtime/...).
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
string bingConnectionId = Environment.GetEnvironmentVariable("BING_CONNECTION_ID");

PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Create agent with Bing
BingGroundingToolDefinition bingTool = new(
    new BingGroundingSearchToolParameters(
        new List<BingGroundingSearchConnection> { new(bingConnectionId) }));

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "BingAgent",
    instructions: "You are a helpful assistant that searches the web.",
    tools: new List<ToolDefinition> { bingTool });

// 2. Create thread and run
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What is the latest news about .NET 9?");
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(500);
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 3. Print with citations
foreach (var msg in client.Messages.GetMessages(thread.Id))
{
    if (msg.Role != MessageRole.Agent) continue;
    foreach (var c in msg.ContentItems)
    {
        if (c is MessageTextContent text)
        {
            string output = text.Text;
            foreach (var ann in text.Annotations)
            {
                if (ann is MessageTextUriCitationAnnotation uri)
                    output = output.Replace(uri.Text,
                        $" [{uri.UriCitation.Title}]({uri.UriCitation.Uri})");
            }
            Console.WriteLine(output);
        }
    }
    break;
}

// 4. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Next Unit

[OpenAPI Tools →](2-openapi-tools.md)

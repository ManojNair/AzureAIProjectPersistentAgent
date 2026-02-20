# Unit 3: Azure AI Search

## Introduction

**Azure AI Search** connects your agent to enterprise knowledge bases indexed in Azure AI Search. This gives agents access to structured, indexed data with full-text and vector search capabilities — ideal for enterprise RAG patterns.

> **Based on:** [Sample14_PersistentAgents_Azure_AI_Search](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample14_PersistentAgents_Azure_AI_Search.md)

---

## File Search vs. Azure AI Search

| Feature | File Search (Module 5) | Azure AI Search |
|---------|------------------------|-----------------|
| Data source | Uploaded files | Pre-indexed Azure Search |
| Indexing | Automatic by service | You manage the index |
| Scale | Small-medium docs | Enterprise-scale |
| Search type | Semantic (vector) | Full-text + vector + hybrid |
| Filters | Limited | Rich filter expressions |
| Data updates | Re-upload files | Index updates independently |
| Best for | Ad hoc documents | Persistent knowledge bases |

---

## Prerequisites

1. **Azure AI Search resource** provisioned
2. **Search index** created and populated with data
3. **Connection** configured in Azure AI Foundry

---

## Step 1: Define Azure AI Search Tool

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Azure AI Search connection ID from Azure AI Foundry
string searchConnectionId = Environment.GetEnvironmentVariable("AI_SEARCH_CONNECTION_ID");

// Define the search tool
AzureAISearchToolDefinition searchTool = new(
    new AzureAISearchResource(
        indexName: "my-knowledge-index",
        connectionId: searchConnectionId));
```

### Configuration Properties

| Property | Description |
|----------|-------------|
| `indexName` | Name of the Azure AI Search index |
| `connectionId` | Connection resource ID from Azure AI Foundry |

---

## Step 2: Create Agent with Search

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "EnterpriseSearchAgent",
    instructions: "You are a helpful assistant that answers questions "
                + "using the enterprise knowledge base. Always cite your sources.",
    tools: new List<ToolDefinition> { searchTool });
```

---

## Step 3: Query and Read Results

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What are our company policies on remote work?");

ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

// Poll — server-side execution, no RequiresAction
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// Read messages with citation handling
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage msg in messages)
{
    if (msg.Role != MessageRole.Agent) continue;
    
    foreach (MessageContent content in msg.ContentItems)
    {
        if (content is MessageTextContent text)
        {
            string output = text.Text;
            
            // Handle citations (may include file or URI citations)
            foreach (var ann in text.Annotations)
            {
                if (ann is MessageTextUriCitationAnnotation uri)
                    output = output.Replace(uri.Text,
                        $" [{uri.UriCitation.Title}]({uri.UriCitation.Uri})");
                else if (ann is MessageTextFileCitationAnnotation file)
                    output = output.Replace(file.Text, $" [doc:{file.FileId}]");
            }
            
            Console.WriteLine(output);
        }
    }
}

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Combining Multiple External Services

You can equip an agent with multiple tools simultaneously:

```csharp
// Agent with both Bing and Azure AI Search
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "HybridSearchAgent",
    instructions: "Use Azure AI Search for company knowledge and "
                + "Bing for current events.",
    tools: new List<ToolDefinition>
    {
        searchTool,     // Azure AI Search
        bingTool,       // Bing Grounding
    });
```

The agent decides which tool to use based on the question context.

---

## External Services Summary

| Service | Tool Definition | Auth | Server-Side | Use Case |
|---------|----------------|------|-------------|----------|
| Bing Grounding | `BingGroundingToolDefinition` | Connection ID | Yes | Real-time web data |
| OpenAPI | `OpenApiToolDefinition` | Anonymous/Connection | Yes | REST API integration |
| Azure AI Search | `AzureAISearchToolDefinition` | Connection ID | Yes | Enterprise knowledge |
| File Search | `FileSearchToolDefinition` | N/A (uploaded files) | Yes | Ad hoc documents |
| Local Functions | `FunctionToolDefinition` | N/A | No (client-side) | Custom logic |
| Azure Functions | `AzureFunctionToolDefinition` | Queue binding | Yes | Serverless compute |

---

## Next Unit

[Knowledge Check →](4-knowledge-check.md)

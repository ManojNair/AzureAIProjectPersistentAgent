# Unit 4: Exercise — Document Q&A Bot

## Challenge

Build a Persistent Agent that answers questions about a product catalog using File Search, properly resolves annotations, and shows source citations.

**Estimated time:** 20 minutes

---

## Requirements

1. Create a text file with product information (at least 5 products with names, codes, and prices)
2. Upload the file and create a Vector Store
3. Create an agent with `FileSearchToolDefinition`
4. Ask the agent two questions about the products
5. Display responses with **resolved file citations** (not raw placeholders)
6. Inspect RunSteps to show what the search engine found
7. Clean up all resources

---

## Starter Code

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// TODO: Create a product catalog file with at least 5 products

// TODO: Upload the file

// TODO: Create a vector store with the file

// TODO: Create agent with FileSearchToolDefinition and ToolResources

// TODO: Create thread and ask two questions:
//   1. "What is the price of [product]?"
//   2. "Which products cost less than $50?"

// TODO: Display responses with resolved annotations

// TODO: Inspect RunSteps for search results

// TODO: Clean up all resources
```

---

## Hints

<details>
<summary>Hint 1: Product catalog format</summary>

```csharp
File.WriteAllText("product_catalog.txt",
    "Product Catalog 2024\n" +
    "====================\n\n" +
    "Product: Wireless Mouse | Code: WM-1001 | Price: $29.99\n" +
    "Product: Mechanical Keyboard | Code: MK-2002 | Price: $89.99\n" +
    "Product: USB-C Hub | Code: UH-3003 | Price: $45.00\n" +
    "Product: Monitor Stand | Code: MS-4004 | Price: $34.50\n" +
    "Product: Webcam HD | Code: WC-5005 | Price: $59.99\n" +
    "Product: Desk Lamp | Code: DL-6006 | Price: $22.00\n");
```
</details>

<details>
<summary>Hint 2: Asking two questions in sequence</summary>

After reading the first response, send a second message to the same thread:

```csharp
// First question
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What is the price of the USB-C Hub?");
ThreadRun run1 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... poll until complete, read messages ...

// Second question (same thread!)
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Which products cost less than $50?");
ThreadRun run2 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... poll until complete, read messages ...
```
</details>

---

## Solution

<details>
<summary>Click to reveal the complete solution</summary>

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Create catalog file
File.WriteAllText("product_catalog.txt",
    "Product Catalog 2024\n" +
    "====================\n\n" +
    "Product: Wireless Mouse | Code: WM-1001 | Price: $29.99\n" +
    "Product: Mechanical Keyboard | Code: MK-2002 | Price: $89.99\n" +
    "Product: USB-C Hub | Code: UH-3003 | Price: $45.00\n" +
    "Product: Monitor Stand | Code: MS-4004 | Price: $34.50\n" +
    "Product: Webcam HD | Code: WC-5005 | Price: $59.99\n" +
    "Product: Desk Lamp | Code: DL-6006 | Price: $22.00\n");

// 2. Upload
var uploaded = await client.Files.UploadFileAsync(
    "product_catalog.txt", PersistentAgentFilePurpose.Agents);
Dictionary<string, string> fileMap = new() { { uploaded.Id, uploaded.Filename } };

// 3. Vector Store
var store = await client.VectorStores.CreateVectorStoreAsync(
    fileIds: new List<string> { uploaded.Id },
    name: "product_store");

// 4. Agent
FileSearchToolResource resource = new();
resource.VectorStoreIds.Add(store.Id);

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ProductBot",
    instructions: "You are a product catalog assistant. Answer questions using the catalog file.",
    tools: new List<ToolDefinition> { new FileSearchToolDefinition() },
    toolResources: new ToolResources { FileSearch = resource });

// 5. Thread + Questions
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// Question 1
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What is the price of the USB-C Hub?");
ThreadRun run1 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
do { await Task.Delay(500); run1 = await client.Runs.GetRunAsync(thread.Id, run1.Id); }
while (run1.Status == RunStatus.Queued || run1.Status == RunStatus.InProgress);

// Question 2
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Which products cost less than $50?");
ThreadRun run2 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
do { await Task.Delay(500); run2 = await client.Runs.GetRunAsync(thread.Id, run2.Id); }
while (run2.Status == RunStatus.Queued || run2.Status == RunStatus.InProgress);

// 6. Display with resolved annotations
var messages = await client.Messages.GetMessagesAsync(
    thread.Id, order: ListSortOrder.Ascending).ToListAsync();

foreach (var msg in messages)
{
    Console.Write($"[{msg.Role}]: ");
    foreach (var c in msg.ContentItems)
    {
        if (c is MessageTextContent text)
        {
            string output = text.Text;
            foreach (var ann in text.Annotations)
            {
                if (ann is MessageTextFileCitationAnnotation cite)
                {
                    string label = fileMap.TryGetValue(cite.FileId, out var n) ? n : cite.FileId;
                    output = output.Replace(cite.Text, $" [{label}]");
                }
            }
            Console.Write(output);
        }
        Console.WriteLine();
    }
}

// 7. Inspect RunSteps for last run
Console.WriteLine("\n--- Search Results (RunSteps) ---");
await foreach (var step in client.Runs.GetRunStepsAsync(
    run2.Id, thread.Id, include: new[] { RunAdditionalFieldList.FileSearchContents }))
{
    if (step.StepDetails is RunStepToolCallDetails details)
    {
        foreach (var call in details.ToolCalls)
        {
            if (call is RunStepFileSearchToolCall search)
            {
                foreach (var r in search.FileSearch.Results)
                {
                    Console.WriteLine($"  File: {r.FileName} (score: {r.Score:F2})");
                    foreach (var chunk in r.Content)
                        Console.WriteLine($"  Content: {chunk.Text}");
                }
            }
        }
    }
}

// 8. Cleanup
await client.VectorStores.DeleteVectorStoreAsync(store.Id);
await client.Files.DeleteFileAsync(uploaded.Id);
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

</details>

---

## Self-Assessment

- [ ] Product catalog has at least 5 products
- [ ] Vector Store created and linked to agent
- [ ] Two questions asked and answered on the same thread
- [ ] Annotations resolved (no raw `【...】` placeholders in output)
- [ ] RunSteps inspected and search content displayed
- [ ] All resources cleaned up (vector store, file, thread, agent)

---

## Module Summary

| Topic | Key Takeaway |
|-------|-------------|
| File Search | Upload → Vector Store → `FileSearchToolResource` → agent searches automatically |
| Code Interpreter | `CodeInterpreterToolDefinition` + `MessageAttachment` → data analysis |
| Annotations | `MessageTextFileCitationAnnotation` / `FilePathAnnotation` → resolve to file names |
| RunSteps | `RunStepFileSearchToolCall` with `FileSearchContents` → see raw search results |
| Cleanup order | Vector Store → Files → Thread → Agent |

---

## Next Module

[Module 6: Streaming →](../Module-6-Streaming/README.md)

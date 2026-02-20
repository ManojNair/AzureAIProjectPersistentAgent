# Unit 1: File Search with Vector Stores

## Introduction

**File Search** lets agents answer questions about your documents. You upload files to a **Vector Store**, which automatically chunks, embeds, and indexes the content. The agent then searches this store at runtime using semantic similarity.

> **Based on:** [Sample6_PersistentAgents_FileSearch](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample6_PersistentAgents_FileSearch.md)

---

## Architecture

```
┌──────────┐  upload   ┌──────────┐  index   ┌──────────────┐
│  Local   │ ────────► │  Files   │ ───────► │ Vector Store │
│  Files   │           │  Service │          │  (chunked +  │
└──────────┘           └──────────┘          │   embedded)  │
                                             └──────┬───────┘
                                                    │
                                             search │
                                                    ▼
┌──────────┐  query    ┌──────────┐  results ┌──────────────┐
│  User    │ ────────► │  Agent   │ ◄──────  │  Retrieval   │
│  Message │           │          │          │  Engine      │
└──────────┘           └──────────┘          └──────────────┘
```

---

## Step 1: Upload a File

Files are uploaded to the agent service with a purpose of `Agents`:

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Create a sample file
File.WriteAllText(
    path: "sample_file_for_upload.txt",
    contents: "The word 'apple' uses the code 442345, "
            + "while the word 'banana' uses the code 673457.");

// Upload the file
PersistentAgentFileInfo uploadedFile = await client.Files.UploadFileAsync(
    filePath: "sample_file_for_upload.txt",
    purpose: PersistentAgentFilePurpose.Agents);

Console.WriteLine($"Uploaded file ID: {uploadedFile.Id}");

// Track file IDs for citation resolution later
Dictionary<string, string> fileIds = new()
{
    { uploadedFile.Id, uploadedFile.Filename }
};
```

### Supported File Types

| Format | Extensions |
|--------|-----------|
| Text | `.txt`, `.md`, `.csv` |
| Documents | `.pdf`, `.docx`, `.pptx` |
| Code | `.cs`, `.py`, `.js`, `.json` |
| Web | `.html`, `.xml` |

---

## Step 2: Create a Vector Store

A Vector Store indexes your files for semantic search:

```csharp
// Create a vector store with the uploaded file
PersistentAgentsVectorStore vectorStore =
    await client.VectorStores.CreateVectorStoreAsync(
        fileIds: new List<string> { uploadedFile.Id },
        name: "my_vector_store");

Console.WriteLine($"Vector Store ID: {vectorStore.Id}");
Console.WriteLine($"Status: {vectorStore.Status}");
```

> **Default Expiration:** If you don't specify a vector store, the service creates one with a **7-day expiration** after last activity.

### Adding Multiple Files

```csharp
// Upload multiple files
var file1 = await client.Files.UploadFileAsync("doc1.pdf", PersistentAgentFilePurpose.Agents);
var file2 = await client.Files.UploadFileAsync("doc2.pdf", PersistentAgentFilePurpose.Agents);

// Create vector store with all files
PersistentAgentsVectorStore vectorStore =
    await client.VectorStores.CreateVectorStoreAsync(
        fileIds: new List<string> { file1.Id, file2.Id },
        name: "multi_doc_store");
```

---

## Step 3: Create an Agent with File Search

Connect the Vector Store to your agent using `FileSearchToolResource`:

```csharp
// Configure file search resource
FileSearchToolResource fileSearchResource = new();
fileSearchResource.VectorStoreIds.Add(vectorStore.Id);

// Create agent with file search capability
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "FileSearchAgent",
    instructions: "You are a helpful agent that can help fetch data "
                + "from files you know about.",
    tools: new List<ToolDefinition>
    {
        new FileSearchToolDefinition()
    },
    toolResources: new ToolResources
    {
        FileSearch = fileSearchResource
    });
```

### Key Types

| Type | Purpose |
|------|---------|
| `FileSearchToolDefinition` | Enables file search capability |
| `FileSearchToolResource` | Links vector store IDs to the agent |
| `ToolResources` | Container for all tool resources |

---

## Step 4: Ask Questions About File Contents

```csharp
// Create thread and ask about the file
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "Can you give me the documented codes for 'banana' and 'orange'?");

// Run and poll
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

Console.WriteLine($"Run status: {run.Status}");
```

---

## Step 5: Inspect Search Results via RunSteps

You can examine exactly what the file search found:

```csharp
await foreach (RunStep runStep in client.Runs.GetRunStepsAsync(
    runId: run.Id,
    threadId: thread.Id,
    include: [RunAdditionalFieldList.FileSearchContents]))
{
    if (runStep.StepDetails is RunStepToolCallDetails toolCallDetails)
    {
        foreach (RunStepToolCall toolCall in toolCallDetails.ToolCalls)
        {
            if (toolCall is RunStepFileSearchToolCall fileSearch)
            {
                Console.WriteLine($"Found in: {fileSearch.FileSearch.Results[0].FileName}");
                Console.WriteLine($"Content: {fileSearch.FileSearch.Results[0].Content[0].Text}");
            }
        }
    }
}
```

> **Important:** Pass `RunAdditionalFieldList.FileSearchContents` in the `include` parameter to get the actual search content in the results.

---

## Step 6: Read Response and Clean Up

```csharp
// Read messages
List<PersistentThreadMessage> messages = await client.Messages.GetMessagesAsync(
    threadId: thread.Id,
    order: ListSortOrder.Ascending).ToListAsync();

foreach (PersistentThreadMessage message in messages)
{
    Console.Write($"[{message.Role}]: ");
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent text)
            Console.WriteLine(text.Text);
    }
}

// Cleanup (order matters!)
await client.VectorStores.DeleteVectorStoreAsync(vectorStore.Id);
await client.Files.DeleteFileAsync(uploadedFile.Id);
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

### Cleanup Order

1. Vector Store (references the files)
2. Files (uploaded content)
3. Thread (conversation)
4. Agent (the agent itself)

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Upload file
File.WriteAllText("sample_file_for_upload.txt",
    "The word 'apple' uses the code 442345, "
  + "while the word 'banana' uses the code 673457.");

PersistentAgentFileInfo uploadedFile = await client.Files.UploadFileAsync(
    "sample_file_for_upload.txt", PersistentAgentFilePurpose.Agents);

// 2. Create vector store
PersistentAgentsVectorStore vectorStore =
    await client.VectorStores.CreateVectorStoreAsync(
        fileIds: new List<string> { uploadedFile.Id },
        name: "my_vector_store");

// 3. Create agent
FileSearchToolResource resource = new();
resource.VectorStoreIds.Add(vectorStore.Id);

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "FileSearchAgent",
    instructions: "You are a helpful agent that can fetch data from files.",
    tools: new List<ToolDefinition> { new FileSearchToolDefinition() },
    toolResources: new ToolResources { FileSearch = resource });

// 4. Create thread, message, and run
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Can you give me the documented codes for 'banana' and 'orange'?");
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(500);
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 5. Print messages
var messages = await client.Messages.GetMessagesAsync(thread.Id,
    order: ListSortOrder.Ascending).ToListAsync();
foreach (var msg in messages)
{
    Console.Write($"[{msg.Role}]: ");
    foreach (var c in msg.ContentItems)
        if (c is MessageTextContent t) Console.WriteLine(t.Text);
}

// 6. Cleanup
await client.VectorStores.DeleteVectorStoreAsync(vectorStore.Id);
await client.Files.DeleteFileAsync(uploadedFile.Id);
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Next Unit

[Code Interpreter & Attachments →](2-code-interpreter.md)

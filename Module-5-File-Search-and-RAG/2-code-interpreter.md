# Unit 2: Code Interpreter & File Attachments

## Introduction

The **Code Interpreter** tool lets agents write and execute Python code to analyze data, generate charts, and process files. By attaching files directly to messages (instead of vector stores), you can give an agent per-message context for data analysis.

> **Based on:** [Sample12_PersistentAgents_Code_Interpreter_File_Attachment](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample12_PersistentAgents_Code_Interpreter_File_Attachment.md)

---

## File Search vs. Code Interpreter

| Feature | File Search | Code Interpreter |
|---------|-------------|------------------|
| Purpose | Semantic document search | Data analysis and code execution |
| File handling | Chunks + embeds text | Reads file as code input |
| Output | Text citations | Text, code, images |
| Tool Definition | `FileSearchToolDefinition` | `CodeInterpreterToolDefinition` |
| File binding | Via Vector Store | Via `MessageAttachment` |
| Best for | Q&A over documents | CSV analysis, charts, calculations |

---

## Step 1: Create Agent with Code Interpreter

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

List<ToolDefinition> tools = new()
{
    new CodeInterpreterToolDefinition()
};

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "DataAnalyst",
    instructions: "You are a helpful agent that can help fetch data "
                + "from files you know about.",
    tools: tools);
```

---

## Step 2: Upload a File

```csharp
// Create a sample data file
File.WriteAllText(
    path: "sample_file_for_upload.txt",
    contents: "The word 'apple' uses the code 442345, "
            + "while the word 'banana' uses the code 673457.");

PersistentAgentFileInfo uploadedFile = await client.Files.UploadFileAsync(
    filePath: "sample_file_for_upload.txt",
    purpose: PersistentAgentFilePurpose.Agents);
```

---

## Step 3: Attach File to a Message

Instead of connecting via a Vector Store, attach the file directly to the message:

```csharp
// Create a message attachment
var attachment = new MessageAttachment(
    fileId: uploadedFile.Id,
    tools: tools   // Same tools list — tells the service which tool processes this file
);

// Create thread and message with attachment
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

PersistentThreadMessage message = await client.Messages.CreateMessageAsync(
    threadId: thread.Id,
    role: MessageRole.User,
    content: "Can you give me the documented codes for 'banana' and 'orange'?",
    attachments: new List<MessageAttachment> { attachment });
```

### Key Difference: Attachment vs. Vector Store

```
Vector Store approach (File Search):
  File → VectorStore → Agent.ToolResources → all threads see it

Message Attachment approach (Code Interpreter):
  File → MessageAttachment → specific message → only that context
```

| Approach | Scope | Use Case |
|----------|-------|----------|
| Vector Store | Agent-wide, all threads | Shared knowledge base |
| Message Attachment | Single message | Per-query data files |

---

## Step 4: Run and Read Results

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(thread, agent);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// Print messages
List<PersistentThreadMessage> messages = await client.Messages.GetMessagesAsync(
    threadId: thread.Id,
    order: ListSortOrder.Ascending).ToListAsync();

foreach (PersistentThreadMessage msg in messages)
{
    Console.Write($"{msg.CreatedAt:yyyy-MM-dd HH:mm:ss} - {msg.Role,10}: ");
    foreach (MessageContent content in msg.ContentItems)
    {
        if (content is MessageTextContent text)
        {
            Console.Write(text.Text);
        }
        else if (content is MessageImageFileContent imageFile)
        {
            Console.Write($"<image from ID: {imageFile.FileId}>");
        }
        Console.WriteLine();
    }
}
```

---

## Working with CSV Data

Code Interpreter is especially powerful with structured data:

```csharp
// Create a CSV file
File.WriteAllText("sales_data.csv",
    "Month,Revenue,Units\n" +
    "January,45000,1200\n" +
    "February,52000,1350\n" +
    "March,48000,1280\n" +
    "April,61000,1500\n" +
    "May,58000,1420\n");

PersistentAgentFileInfo csvFile = await client.Files.UploadFileAsync(
    "sales_data.csv", PersistentAgentFilePurpose.Agents);

var csvAttachment = new MessageAttachment(
    fileId: csvFile.Id,
    tools: new List<ToolDefinition> { new CodeInterpreterToolDefinition() });

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "Analyze this sales data. What's the trend? Which month performed best?",
    attachments: new List<MessageAttachment> { csvAttachment });
```

The agent will:
1. Read the CSV file
2. Write Python code (e.g., using pandas) to analyze it
3. Return insights like trends, averages, and comparisons
4. Optionally generate chart images

---

## Handling Image Outputs

Code Interpreter can produce charts and visualizations:

```csharp
foreach (MessageContent content in message.ContentItems)
{
    if (content is MessageImageFileContent imageContent)
    {
        // Download the generated image
        BinaryData imageData = await client.Files.GetFileContentAsync(imageContent.FileId);
        
        string outputPath = $"chart_{imageContent.FileId}.png";
        await File.WriteAllBytesAsync(outputPath, imageData.ToArray());
        Console.WriteLine($"Saved chart to: {outputPath}");
    }
}
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Create agent with Code Interpreter
var tools = new List<ToolDefinition> { new CodeInterpreterToolDefinition() };
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "DataAnalyst",
    instructions: "You are a helpful agent that analyzes files.",
    tools: tools);

// 2. Upload file
File.WriteAllText("sample_file_for_upload.txt",
    "The word 'apple' uses the code 442345, "
  + "while the word 'banana' uses the code 673457.");
var uploadedFile = await client.Files.UploadFileAsync(
    "sample_file_for_upload.txt", PersistentAgentFilePurpose.Agents);

// 3. Create thread with attachment
var attachment = new MessageAttachment(fileId: uploadedFile.Id, tools: tools);
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    thread.Id, MessageRole.User,
    "Can you give me the documented codes for 'banana' and 'orange'?",
    attachments: new[] { attachment });

// 4. Run
ThreadRun run = await client.Runs.CreateRunAsync(thread, agent);
do
{
    await Task.Delay(500);
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 5. Print results
var messages = await client.Messages.GetMessagesAsync(
    thread.Id, order: ListSortOrder.Ascending).ToListAsync();
foreach (var msg in messages)
{
    Console.Write($"[{msg.Role}]: ");
    foreach (var c in msg.ContentItems)
    {
        if (c is MessageTextContent t) Console.Write(t.Text);
        else if (c is MessageImageFileContent img) Console.Write($"<image:{img.FileId}>");
        Console.WriteLine();
    }
}

// 6. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Next Unit

[Handling Citations & Annotations →](3-citations-and-annotations.md)

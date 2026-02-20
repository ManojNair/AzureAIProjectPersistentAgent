# Unit 2: Messages Deep Dive

## Message Roles

Every message in a thread has a **role** that identifies who sent it:

| Role | Description | When to Use |
|------|-------------|-------------|
| `MessageRole.User` | Message from the end user | User questions and inputs |
| `MessageRole.Agent` | Message from the AI agent | Agent responses (auto-generated during runs) |

```csharp
// User message
await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What is the speed of light?"
);

// You can also inject Agent-role messages for context
// (usually via additionalMessages in CreateRunAsync)
```

---

## Content Types

Agent responses can contain multiple content types in a single message:

### Text Content

```csharp
if (contentItem is MessageTextContent textItem)
{
    Console.Write(textItem.Text);
    
    // Check for annotations (citations, file references)
    foreach (MessageTextAnnotation annotation in textItem.Annotations)
    {
        if (annotation is MessageTextFileCitationAnnotation citation)
        {
            Console.Write($" [Source: {citation.FileId}]");
        }
        else if (annotation is MessageTextFilePathAnnotation pathAnnotation)
        {
            Console.Write($" [File: {pathAnnotation.FileId}]");
        }
        else if (annotation is MessageTextUriCitationAnnotation uriAnnotation)
        {
            Console.Write($" [{uriAnnotation.UriCitation.Title}]({uriAnnotation.UriCitation.Uri})");
        }
    }
}
```

### Image Content

When agents generate charts or diagrams (via Code Interpreter):

```csharp
if (contentItem is MessageImageFileContent imageFileItem)
{
    Console.Write($"<image from ID: {imageFileItem.FileId}>");
    
    // Download the image
    var imageData = await client.Files.GetFileContentAsync(imageFileItem.FileId);
}
```

---

## Annotations — Citations and References

When agents use tools like File Search or Bing Grounding, their responses contain **annotations** that reference sources.

### File Citations (from File Search)

```csharp
// Helper to replace annotation placeholders with readable references
private static string ReplaceReferences(
    Dictionary<string, string> fileIds, 
    string fileID, 
    string placeholder, 
    string text)
{
    if (fileIds.TryGetValue(fileID, out string replacement))
        return text.Replace(placeholder, $" [{replacement}]");
    else
        return text.Replace(placeholder, $" [{fileID}]");
}
```

### URI Citations (from Bing Grounding)

```csharp
foreach (MessageTextAnnotation annotation in textItem.Annotations)
{
    if (annotation is MessageTextUriCitationAnnotation uriAnnotation)
    {
        response = response.Replace(
            uriAnnotation.Text, 
            $" [{uriAnnotation.UriCitation.Title}]({uriAnnotation.UriCitation.Uri})"
        );
    }
}
```

---

## Reading Messages

### Chronological Order (ascending)

```csharp
AsyncPageable<PersistentThreadMessage> messages = client.Messages.GetMessagesAsync(
    threadId: thread.Id,
    order: ListSortOrder.Ascending  // Oldest first
);

await foreach (PersistentThreadMessage msg in messages)
{
    Console.WriteLine($"{msg.CreatedAt:HH:mm:ss} [{msg.Role}]: ");
    foreach (var content in msg.ContentItems)
    {
        if (content is MessageTextContent text)
            Console.WriteLine($"  {text.Text}");
    }
}
```

### Latest First (descending — default)

```csharp
AsyncPageable<PersistentThreadMessage> messages = client.Messages.GetMessagesAsync(
    threadId: thread.Id,
    order: ListSortOrder.Descending  // Newest first
);
```

---

## Message Attachments

Attach files directly to messages for the agent to process:

```csharp
// Upload file
PersistentAgentFileInfo uploadedFile = await client.Files.UploadFileAsync(
    filePath: "data.csv",
    purpose: PersistentAgentFilePurpose.Agents
);

// Create message with attachment
var attachment = new MessageAttachment(
    fileId: uploadedFile.Id,
    tools: [new CodeInterpreterToolDefinition()]
);

PersistentThreadMessage message = await client.Messages.CreateMessageAsync(
    threadId: thread.Id,
    role: MessageRole.User,
    content: "Analyze this CSV file and create a summary chart.",
    attachments: [attachment]
);
```

---

## Comprehensive Message Printer

A reusable helper for printing messages with all content types:

```csharp
static void PrintMessages(IEnumerable<PersistentThreadMessage> messages)
{
    foreach (PersistentThreadMessage threadMessage in messages)
    {
        Console.Write($"{threadMessage.CreatedAt:yyyy-MM-dd HH:mm:ss} - {threadMessage.Role,10}: ");
        foreach (MessageContent contentItem in threadMessage.ContentItems)
        {
            if (contentItem is MessageTextContent textItem)
            {
                Console.Write(textItem.Text);
            }
            else if (contentItem is MessageImageFileContent imageFileItem)
            {
                Console.Write($"<image from ID: {imageFileItem.FileId}>");
            }
            Console.WriteLine();
        }
    }
}
```

---

**Next:** [Runs and Status Management →](3-runs-and-status.md)

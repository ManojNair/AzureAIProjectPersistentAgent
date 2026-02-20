# Unit 3: Handling Citations & Annotations

## Introduction

When an agent uses File Search, its responses contain **annotations** — references to the source files. Properly handling these annotations lets you show users where the information came from, similar to footnotes in a research paper.

---

## Annotation Types

The SDK provides several annotation types:

| Type | Description | Properties |
|------|-------------|------------|
| `MessageTextFileCitationAnnotation` | Reference to text in an uploaded file | `FileId`, `Text` (placeholder) |
| `MessageTextFilePathAnnotation` | Reference to a file path/output | `FileId`, `Text` (placeholder) |
| `MessageTextUriCitationAnnotation` | Reference to a web URL (e.g., from Bing) | `UriCitation.Uri`, `UriCitation.Title`, `Text` |

---

## How Annotations Appear

When the agent cites a file, the raw message text contains placeholders like:

```
The code for 'banana' is 673457【4:0†source】.
```

The `【4:0†source】` is a placeholder that corresponds to an annotation object.

---

## Step 1: Parse File Citations

```csharp
// Track uploaded file names for display
Dictionary<string, string> fileIds = new()
{
    { uploadedFile.Id, uploadedFile.Filename }
};

// Read messages and resolve annotations
Pageable<PersistentThreadMessage> messages = client.Messages.GetMessages(
    threadId: thread.Id,
    order: ListSortOrder.Ascending);

foreach (PersistentThreadMessage message in messages)
{
    Console.Write($"{message.CreatedAt:yyyy-MM-dd HH:mm:ss} - {message.Role,10}: ");
    
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent textContent)
        {
            if (message.Role == MessageRole.Agent
                && textContent.Annotations.Count > 0)
            {
                // Replace annotation placeholders with readable references
                string displayText = textContent.Text;
                
                foreach (MessageTextAnnotation annotation in textContent.Annotations)
                {
                    displayText = ResolveAnnotation(
                        displayText, annotation, fileIds);
                }
                
                Console.Write(displayText);
            }
            else
            {
                Console.Write(textContent.Text);
            }
        }
        else if (content is MessageImageFileContent imageContent)
        {
            Console.Write($"<image from ID: {imageContent.FileId}>");
        }
        Console.WriteLine();
    }
}
```

---

## Step 2: Resolve Different Annotation Types

```csharp
static string ResolveAnnotation(
    string text,
    MessageTextAnnotation annotation,
    Dictionary<string, string> fileIds)
{
    switch (annotation)
    {
        case MessageTextFileCitationAnnotation citation:
            // Replace placeholder with file name
            if (fileIds.TryGetValue(citation.FileId, out string fileName))
                return text.Replace(citation.Text, $" [{fileName}]");
            else
                return text.Replace(citation.Text, $" [{citation.FileId}]");

        case MessageTextFilePathAnnotation pathAnnotation:
            // Replace placeholder with file reference
            if (fileIds.TryGetValue(pathAnnotation.FileId, out string pathName))
                return text.Replace(pathAnnotation.Text, $" [{pathName}]");
            else
                return text.Replace(pathAnnotation.Text, $" [{pathAnnotation.FileId}]");

        default:
            return text;
    }
}
```

### Before and After

```
Before: The code for 'banana' is 673457【4:0†source】.
After:  The code for 'banana' is 673457 [sample_file_for_upload.txt].
```

---

## Step 3: Handle URI Citations (Bing Grounding)

When using Bing Grounding (covered in Module 7), annotations include web URLs:

```csharp
if (annotation is MessageTextUriCitationAnnotation uriCitation)
{
    string title = uriCitation.UriCitation.Title;
    string url = uriCitation.UriCitation.Uri;
    
    text = text.Replace(uriCitation.Text, $" [{title}]({url})");
}
```

---

## Complete WriteMessages Helper

A reusable helper that handles all annotation types:

```csharp
static void WriteMessages(
    IEnumerable<PersistentThreadMessage> messages,
    Dictionary<string, string> fileIds)
{
    foreach (PersistentThreadMessage msg in messages)
    {
        Console.Write($"[{msg.Role}]: ");
        
        foreach (MessageContent content in msg.ContentItems)
        {
            if (content is MessageTextContent text)
            {
                string output = text.Text;
                
                foreach (MessageTextAnnotation annotation in text.Annotations)
                {
                    output = annotation switch
                    {
                        MessageTextFileCitationAnnotation cite =>
                            ReplaceRef(fileIds, cite.FileId, cite.Text, output),
                        
                        MessageTextFilePathAnnotation path =>
                            ReplaceRef(fileIds, path.FileId, path.Text, output),
                        
                        MessageTextUriCitationAnnotation uri =>
                            output.Replace(uri.Text,
                                $" [{uri.UriCitation.Title}]({uri.UriCitation.Uri})"),
                        
                        _ => output
                    };
                }
                
                Console.Write(output);
            }
            else if (content is MessageImageFileContent image)
            {
                Console.Write($"<image: {image.FileId}>");
            }
            Console.WriteLine();
        }
    }
}

static string ReplaceRef(
    Dictionary<string, string> fileIds,
    string fileId,
    string placeholder,
    string text)
{
    string label = fileIds.TryGetValue(fileId, out string name)
        ? name
        : fileId;
    return text.Replace(placeholder, $" [{label}]");
}
```

---

## Inspecting Search Content in RunSteps

Beyond message annotations, you can see the raw search results:

```csharp
await foreach (RunStep step in client.Runs.GetRunStepsAsync(
    runId: run.Id,
    threadId: thread.Id,
    include: new[] { RunAdditionalFieldList.FileSearchContents }))
{
    if (step.StepDetails is RunStepToolCallDetails details)
    {
        foreach (RunStepToolCall call in details.ToolCalls)
        {
            if (call is RunStepFileSearchToolCall search)
            {
                foreach (var result in search.FileSearch.Results)
                {
                    Console.WriteLine($"  File: {result.FileName}");
                    Console.WriteLine($"  Score: {result.Score}");
                    
                    foreach (var chunk in result.Content)
                    {
                        Console.WriteLine($"  Content: {chunk.Text}");
                    }
                }
            }
        }
    }
}
```

### RunStep Search Result Properties

| Property | Description |
|----------|-------------|
| `FileName` | Name of the matched file |
| `Score` | Relevance score (0–1) |
| `Content` | Array of matched text chunks |
| `FileId` | ID of the source file |

---

## Best Practices

| Practice | Why |
|----------|-----|
| Always resolve annotations | Raw placeholders confuse users |
| Track file ID → name mapping | Annotations only contain IDs, not names |
| Use `ListSortOrder.Ascending` | Shows messages in conversation order |
| Include `FileSearchContents` in RunSteps | Gives full search context for debugging |
| Handle missing file IDs gracefully | Files may be deleted before messages are read |

---

## Next Unit

[Exercise: Document Q&A Bot →](4-exercise.md)

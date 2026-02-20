# Unit 3: Runs and Status Management

## What Is a Run?

A **Run** is the execution of an agent against a thread. When you create a run, Azure AI Foundry:

1. Reads the agent's instructions, tools, and model
2. Reads all messages in the thread
3. Generates a response (possibly calling tools)
4. Adds the agent's response as new messages in the thread

---

## Run Status Lifecycle

```
                    ┌──────────┐
                    │  Queued  │  ← Run is created, waiting for processing
                    └────┬─────┘
                         │
                    ┌────▼─────┐
              ┌─────│InProgress│─────┐
              │     └────┬─────┘     │
              │          │           │
        ┌─────▼──────┐   │    ┌──────▼─────┐
        │ Requires   │   │    │   Failed   │
        │  Action    │   │    └────────────┘
        └─────┬──────┘   │
              │          │
              │  (submit │
              │   tool   │
              │  outputs)│
              │          │
              └──────────┤
                         │
                    ┌────▼─────┐
                    │Completed │  ← Agent responded, messages added to thread
                    └──────────┘
```

### All Possible Statuses

| Status | Meaning |
|--------|---------|
| `RunStatus.Queued` | Waiting to be processed |
| `RunStatus.InProgress` | Agent is processing |
| `RunStatus.RequiresAction` | Agent needs tool outputs (function calls) |
| `RunStatus.Completed` | Successfully finished |
| `RunStatus.Failed` | Error occurred — check `run.LastError` |
| `RunStatus.Cancelling` | Cancellation requested |
| `RunStatus.Cancelled` | Run was cancelled |
| `RunStatus.Expired` | Run exceeded time limit |
| `RunStatus.Incomplete` | Run didn't fully complete |

---

## Polling Patterns

### Basic Polling

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

if (run.Status == RunStatus.Completed)
{
    Console.WriteLine("Success!");
}
else
{
    Console.WriteLine($"Run ended with status: {run.Status}");
    Console.WriteLine($"Error: {run.LastError?.Message}");
}
```

### Robust Polling with Tool Call Handling

When an agent needs to call local functions, the run enters `RequiresAction`:

```csharp
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);

    if (run.Status == RunStatus.RequiresAction
        && run.RequiredAction is SubmitToolOutputsAction submitToolOutputsAction)
    {
        List<ToolOutput> toolOutputs = [];
        foreach (RequiredToolCall toolCall in submitToolOutputsAction.ToolCalls)
        {
            toolOutputs.Add(GetResolvedToolOutput(toolCall));
        }
        run = await client.Runs.SubmitToolOutputsToRunAsync(run, toolOutputs);
    }
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress);
```

### Polling for Azure Functions and OpenAPI (no local handling needed)

When using Azure Functions or OpenAPI tools, the service handles execution. You just wait for all action statuses:

```csharp
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress
    || run.Status == RunStatus.RequiresAction);  // Azure handles the action
```

---

## Run Steps — Inspecting Agent Reasoning

After a run completes, you can inspect its **steps** to see exactly what the agent did:

```csharp
await foreach (RunStep runStep in client.Runs.GetRunStepsAsync(
    runId: run.Id,
    threadId: thread.Id))
{
    Console.WriteLine($"Step: {runStep.Type}, Status: {runStep.Status}");
    
    if (runStep.StepDetails is RunStepToolCallDetails toolCallDetails)
    {
        foreach (RunStepToolCall toolCall in toolCallDetails.ToolCalls)
        {
            Console.WriteLine($"  Tool: {toolCall.GetType().Name}");
            
            if (toolCall is RunStepFileSearchToolCall fileSearch)
            {
                Console.WriteLine($"  Found: {fileSearch.FileSearch.Results[0].FileName}");
                Console.WriteLine($"  Content: {fileSearch.FileSearch.Results[0].Content[0].Text}");
            }
        }
    }
}
```

### Including File Search Content

To get the actual file content found by search tools, use the `include` parameter:

```csharp
await foreach (RunStep runStep in client.Runs.GetRunStepsAsync(
    runId: run.Id,
    threadId: thread.Id,
    include: [RunAdditionalFieldList.FileSearchContents]))  // Include found content
{
    // Now file search results include the actual text content
}
```

---

## Additional Instructions at Run-Time

You can provide run-specific instructions without modifying the agent:

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(
    thread.Id,
    agent.Id,
    additionalInstructions: "Please address the user as Jane Doe. The user has a premium account."
);
```

This is useful for:
- User-specific context (name, account type)
- Session-specific instructions
- A/B testing different prompt variations

---

## Error Handling Pattern

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

int maxAttempts = 60;  // 30 seconds at 500ms intervals
int attempts = 0;

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
    attempts++;

    if (attempts >= maxAttempts)
    {
        Console.WriteLine("Run timed out — consider cancelling");
        await client.Runs.CancelRunAsync(thread.Id, run.Id);
        break;
    }
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

switch (run.Status)
{
    case RunStatus.Completed:
        Console.WriteLine("Run succeeded!");
        break;
    case RunStatus.Failed:
        Console.WriteLine($"Run failed: {run.LastError?.Code} — {run.LastError?.Message}");
        break;
    case RunStatus.Expired:
        Console.WriteLine("Run expired — try again with a simpler prompt");
        break;
    default:
        Console.WriteLine($"Unexpected status: {run.Status}");
        break;
}
```

---

## Key Takeaways

- Runs are asynchronous — always poll for completion
- `RequiresAction` means the agent needs tool outputs from you
- Use `RunStep` to inspect what the agent did during execution
- `additionalInstructions` let you customize runs without modifying the agent
- Always handle failure cases (`Failed`, `Expired`, timeout)

---

**Next:** [Knowledge Check →](4-knowledge-check.md)

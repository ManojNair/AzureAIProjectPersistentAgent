# Unit 3: Best Practices & Production Patterns

## Introduction

Moving persistent agents to production requires attention to reliability, cost management, security, and observability. This unit synthesizes patterns from across the SDK into actionable guidelines.

---

## 1. Resource Lifecycle Management

### Always Clean Up

Persistent resources consume quota and cost money. Implement deterministic cleanup:

```csharp
PersistentAgent agent = null;
PersistentAgentThread thread = null;

try
{
    agent = await client.Administration.CreateAgentAsync(
        model: "gpt-4o-mini",
        name: "ProductionAgent",
        instructions: "You are a helpful assistant.");

    thread = await client.Threads.CreateThreadAsync();

    // ... use the agent ...
}
finally
{
    // Always clean up, even on failure
    if (thread != null)
        await client.Threads.DeleteThreadAsync(thread.Id);
    if (agent != null)
        await client.Administration.DeleteAgentAsync(agent.Id);
}
```

### Reuse Agents Across Threads

Create agents once, reuse across many threads:

```csharp
// ✅ Good: One agent, many threads
PersistentAgent agent = await client.Administration.CreateAgentAsync(...);

// Per-user/session: just create new threads
PersistentAgentThread userThread = await client.Threads.CreateThreadAsync();
// ... use ...

// ❌ Bad: Creating a new agent per conversation
// This wastes resources and hits quota limits
```

### Implement Periodic Cleanup

```csharp
// List and clean up stale threads
var agents = client.Administration.GetAgents();
foreach (var agent in agents)
{
    // Check creation date, name patterns, etc.
    Console.WriteLine($"Agent: {agent.Name} | Created: {agent.CreatedAt}");
}
```

---

## 2. Error Handling & Resilience

### Handle Run Failures

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

switch (run.Status)
{
    case RunStatus.Completed:
        // Process messages
        break;

    case RunStatus.Failed:
        Console.Error.WriteLine($"Run failed: {run.LastError?.Message}");
        Console.Error.WriteLine($"Error code: {run.LastError?.Code}");
        // Retry logic or fallback
        break;

    case RunStatus.Expired:
        Console.Error.WriteLine("Run expired — took too long.");
        // Resubmit with adjusted parameters
        break;

    case RunStatus.Cancelled:
        Console.Error.WriteLine("Run was cancelled.");
        break;

    default:
        Console.Error.WriteLine($"Unexpected status: {run.Status}");
        break;
}
```

### Implement Retry with Exponential Backoff

```csharp
async Task<ThreadRun> CreateRunWithRetryAsync(
    PersistentAgentsClient client,
    string threadId,
    string agentId,
    int maxRetries = 3)
{
    for (int attempt = 0; attempt <= maxRetries; attempt++)
    {
        try
        {
            ThreadRun run = await client.Runs.CreateRunAsync(threadId, agentId);

            do
            {
                await Task.Delay(TimeSpan.FromMilliseconds(500));
                run = await client.Runs.GetRunAsync(threadId, run.Id);
            }
            while (run.Status == RunStatus.Queued
                || run.Status == RunStatus.InProgress);

            if (run.Status == RunStatus.Completed)
                return run;

            if (run.Status == RunStatus.Failed && attempt < maxRetries)
            {
                int delay = (int)Math.Pow(2, attempt) * 1000;
                Console.WriteLine($"Retry {attempt + 1} in {delay}ms...");
                await Task.Delay(delay);
                continue;
            }

            return run; // Return failed run for caller to handle
        }
        catch (RequestFailedException ex) when (ex.Status == 429)
        {
            // Rate limited — back off
            int delay = (int)Math.Pow(2, attempt) * 2000;
            Console.WriteLine($"Rate limited. Retry in {delay}ms...");
            await Task.Delay(delay);
        }
    }

    throw new InvalidOperationException("Max retries exceeded.");
}
```

### Handle Rate Limiting (429 Responses)

```csharp
try
{
    var response = await client.Messages.CreateMessageAsync(
        threadId, MessageRole.User, "Hello");
}
catch (RequestFailedException ex) when (ex.Status == 429)
{
    // Read Retry-After header if available
    if (ex.GetRawResponse().Headers.TryGetValue("Retry-After", out string retryAfter))
    {
        await Task.Delay(TimeSpan.FromSeconds(int.Parse(retryAfter)));
    }
    else
    {
        await Task.Delay(TimeSpan.FromSeconds(10));
    }
    // Retry the request
}
```

---

## 3. Polling Optimization

### Adaptive Polling

```csharp
async Task<ThreadRun> PollWithAdaptiveDelayAsync(
    PersistentAgentsClient client,
    string threadId,
    string runId,
    TimeSpan timeout)
{
    var stopwatch = System.Diagnostics.Stopwatch.StartNew();
    int delayMs = 200;  // Start fast
    int maxDelayMs = 5000;  // Cap at 5 seconds

    while (stopwatch.Elapsed < timeout)
    {
        ThreadRun run = await client.Runs.GetRunAsync(threadId, runId);

        if (run.Status != RunStatus.Queued && run.Status != RunStatus.InProgress)
            return run;

        await Task.Delay(delayMs);
        delayMs = Math.Min(delayMs * 2, maxDelayMs);  // Exponential backoff
    }

    throw new TimeoutException($"Run did not complete within {timeout}.");
}
```

### Use Streaming to Avoid Polling

For real-time scenarios, streaming eliminates polling entirely:

```csharp
// ✅ Streaming: no polling needed
await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(threadId, agentId))
{
    if (update is MessageContentUpdate content)
        Console.Write(content.Text);
}
```

---

## 4. Security Best Practices

### Credential Management

```csharp
// ✅ Use DefaultAzureCredential (supports managed identity, CLI, etc.)
var client = new PersistentAgentsClient(
    new Uri(endpoint), new DefaultAzureCredential());

// ✅ For production with specific identity
var client = new PersistentAgentsClient(
    new Uri(endpoint), new ManagedIdentityCredential());

// ❌ Never hardcode keys
// var client = new PersistentAgentsClient(endpoint, new AzureKeyCredential("key"));
```

### Secure Configuration

```csharp
// Use Azure Key Vault or app configuration
var config = new ConfigurationBuilder()
    .AddAzureKeyVault(
        new Uri("https://my-vault.vault.azure.net/"),
        new DefaultAzureCredential())
    .Build();

string endpoint = config["AzureAI:Endpoint"];
string bingConnectionId = config["AzureAI:BingConnectionId"];
```

### Input Validation

```csharp
// Validate user input before sending to agent
string SanitizeInput(string userMessage)
{
    if (string.IsNullOrWhiteSpace(userMessage))
        throw new ArgumentException("Message cannot be empty.");

    if (userMessage.Length > 10000)
        throw new ArgumentException("Message too long (max 10,000 chars).");

    return userMessage.Trim();
}
```

---

## 5. Cost Management

### Monitor Token Usage

```csharp
ThreadRun run = await client.Runs.GetRunAsync(threadId, runId);

Console.WriteLine($"Prompt tokens:     {run.Usage?.PromptTokens}");
Console.WriteLine($"Completion tokens: {run.Usage?.CompletionTokens}");
Console.WriteLine($"Total tokens:      {run.Usage?.TotalTokens}");
```

### Use Appropriate Models

| Scenario | Recommended Model | Why |
|----------|-------------------|-----|
| Simple Q&A | `gpt-4o-mini` | Cost-efficient |
| Complex reasoning | `gpt-4o` | Better quality |
| Deep research | `o3-deep-research` | Research-optimized |
| High throughput | `gpt-4o-mini` | Lower cost per token |

### Limit Thread Length

Long threads consume more tokens per run. Periodically summarize or start new threads:

```csharp
// Check message count before running
var messages = client.Messages.GetMessages(threadId);
int count = messages.Count();

if (count > 50)
{
    // Start a new thread with a summary
    PersistentAgentThread newThread = await client.Threads.CreateThreadAsync();
    await client.Messages.CreateMessageAsync(newThread.Id, MessageRole.User,
        "Here is a summary of our conversation so far: ...");
    // Continue with newThread
}
```

---

## 6. Observability

### Structured Logging

```csharp
using Microsoft.Extensions.Logging;

ILogger<AgentService> _logger;

_logger.LogInformation("Creating run for thread {ThreadId} with agent {AgentId}",
    threadId, agentId);

ThreadRun run = await client.Runs.CreateRunAsync(threadId, agentId);

_logger.LogInformation("Run {RunId} completed with status {Status}. " +
    "Tokens: {TotalTokens}",
    run.Id, run.Status, run.Usage?.TotalTokens);
```

### Track Run Steps for Debugging

```csharp
// Inspect what the agent did during a run
Pageable<RunStep> steps = client.Runs.GetRunSteps(threadId, run.Id);

foreach (RunStep step in steps)
{
    Console.WriteLine($"Step: {step.Type} | Status: {step.Status}");

    if (step.StepDetails is RunStepToolCallDetails toolDetails)
    {
        foreach (var call in toolDetails.ToolCalls)
        {
            Console.WriteLine($"  Tool: {call.GetType().Name}");
        }
    }
}
```

---

## 7. Concurrency Patterns

### Thread-Per-User

```csharp
// Use a ConcurrentDictionary to map users to threads
ConcurrentDictionary<string, string> userThreads = new();

async Task<string> GetOrCreateThreadAsync(
    PersistentAgentsClient client, string userId)
{
    if (userThreads.TryGetValue(userId, out string threadId))
        return threadId;

    var thread = await client.Threads.CreateThreadAsync();
    userThreads.TryAdd(userId, thread.Id);
    return thread.Id;
}
```

### Parallel Runs with Semaphore

```csharp
// Limit concurrent runs to avoid rate limits
SemaphoreSlim semaphore = new(maxConcurrency: 5);

async Task RunWithThrottleAsync(string threadId, string agentId)
{
    await semaphore.WaitAsync();
    try
    {
        var run = await client.Runs.CreateRunAsync(threadId, agentId);
        // ... poll until complete ...
    }
    finally
    {
        semaphore.Release();
    }
}
```

---

## Production Checklist

- [ ] **Authentication:** Using `DefaultAzureCredential` or `ManagedIdentityCredential`
- [ ] **Error handling:** All run statuses handled (Failed, Expired, Cancelled)
- [ ] **Retry logic:** Exponential backoff for transient failures and 429s
- [ ] **Resource cleanup:** `finally` blocks or `IAsyncDisposable` patterns
- [ ] **Cost monitoring:** Token usage tracked and alerted
- [ ] **Input validation:** User input sanitized before sending
- [ ] **Logging:** Structured logging for runs, steps, and errors
- [ ] **Thread management:** Long threads summarized or rotated
- [ ] **Concurrency:** Rate limiting respected with semaphores
- [ ] **Secrets:** Stored in Key Vault, not in code or config files

---

## Next Unit

[Knowledge Check →](4-knowledge-check.md)

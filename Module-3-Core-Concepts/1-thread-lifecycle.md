# Unit 1: Thread Lifecycle

## What Is a Thread?

A thread is a **persistent conversation container** stored in Azure AI Foundry. It holds an ordered sequence of messages between users and agents.

```
Thread
├── Message 1 (User): "Hello"
├── Message 2 (Agent): "Hi! How can I help?"
├── Message 3 (User): "Explain gravity"
├── Message 4 (Agent): "Gravity is..."
└── ... (no limit on messages)
```

---

## Creating Threads

### Basic Thread

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
Console.WriteLine($"Thread ID: {thread.Id}");
```

### Thread with Initial Messages

Using `PersistentAgentThreadCreationOptions`, you can create a thread with pre-populated messages:

```csharp
PersistentAgentThreadCreationOptions threadOp = new();
threadOp.Messages.Add(new ThreadMessageOptions(
    role: MessageRole.User,
    content: "Research the current state of quantum computing."
));

// Used with CreateThreadAndRun
ThreadAndRunOptions opts = new()
{
    ThreadOptions = threadOp,
};
ThreadRun run = await client.CreateThreadAndRunAsync(
    assistantId: agent.Id,
    options: opts
);
```

This pattern is useful when you want to create a thread and run in a single operation.

---

## Retrieving Threads

Once you have a thread ID, you can retrieve it from any service:

```csharp
// Store the thread ID (e.g., in a database, session, or URL parameter)
string threadId = thread.Id;

// Later — retrieve the same thread from any process
PersistentAgentThread existingThread = await client.Threads.GetThreadAsync(threadId);
```

### Cross-Service Pattern

```csharp
// Service A: Creates the conversation
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await SaveThreadIdToDatabase(userId, thread.Id);  // Your persistence logic

// Service B: Continues the conversation
string threadId = await GetThreadIdFromDatabase(userId);
await client.Messages.CreateMessageAsync(threadId, MessageRole.User, "Follow-up question");
ThreadRun run = await client.Runs.CreateRunAsync(threadId, agentId);
```

---

## Deleting Threads

```csharp
await client.Threads.DeleteThreadAsync(threadId: thread.Id);
```

> **Important:** Deleting a thread removes all its messages permanently. In production, consider archiving messages before deletion.

---

## Thread Metadata

Threads can carry custom metadata for your application:

```csharp
// Custom metadata helps you organize threads
var threadOptions = new PersistentAgentThreadCreationOptions
{
    Metadata = 
    {
        ["userId"] = "user-12345",
        ["sessionType"] = "support",
        ["department"] = "engineering"
    }
};
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| One thread per conversation session | Keeps context clean |
| Store thread IDs in your database | Enables cross-service sharing |
| Delete threads when conversations end | Frees Azure resources |
| Use metadata for organization | Helps with auditing and searching |
| Don't share threads across unrelated users | Prevents context leakage |

---

**Next:** [Messages Deep Dive →](2-messages-deep-dive.md)

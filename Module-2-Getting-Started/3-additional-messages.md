# Unit 3: Additional Messages & Multi-Turn Conversations

When you create a run, you can inject **additional messages** into the thread to provide extra context. This is useful for providing system-level context or simulating prior conversation turns.

> **GitHub Sample Reference:** [Sample1_PersistentAgents_Additional_messages.md](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample1_PersistentAgents_Additional_messages.md)

---

## Why Additional Messages?

Sometimes you need to:
- Provide context from a previous system before the run starts
- Inject an agent-role message to set expectations
- Add clarifying information without separate message creation calls

---

## Step-by-Step Demo

### Step 1: Create Agent and Thread

```csharp
var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");
var agentClient = new PersistentAgentsClient(projectEndpoint, new DefaultAzureCredential());

// Create agent with Code Interpreter for rich responses
PersistentAgent agent = await agentClient.Administration.CreateAgentAsync(
    model: modelDeploymentName,
    name: "Math Tutor",
    instructions: "You are a personal electronics tutor. Write and run code to answer questions.",
    tools: [new CodeInterpreterToolDefinition()]
);
```

### Step 2: Create a Run with Additional Messages

Here we send the initial user message, then add **additional messages** during run creation. Notice how we inject both an `Agent` role message and a `User` role message:

```csharp
PersistentAgentThread thread = await agentClient.Threads.CreateThreadAsync();

// First message on the thread
PersistentThreadMessage message = await agentClient.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What is the impedance formula?"
);

// Create run WITH additional messages injected at run time
ThreadRun agentRun = await agentClient.Runs.CreateRunAsync(
    threadId: thread.Id,
    agent.Id,
    additionalMessages: [
        new ThreadMessageOptions(
            role: MessageRole.Agent,
            content: "E=mc^2"           // Simulated prior agent response
        ),
        new ThreadMessageOptions(
            role: MessageRole.User,
            content: "What is the impedance formula?"  // Clarifying question
        ),
    ]
);
```

**What's happening:** The additional messages are inserted into the thread before the run begins. The agent sees the full context including the injected messages.

### Step 3: Wait and Display Results

```csharp
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    agentRun = await agentClient.Runs.GetRunAsync(thread.Id, agentRun.Id);
}
while (agentRun.Status == RunStatus.Queued || agentRun.Status == RunStatus.InProgress);

// Print all messages in chronological order
AsyncPageable<PersistentThreadMessage> messages = agentClient.Messages.GetMessagesAsync(
    thread.Id, order: ListSortOrder.Ascending);

await foreach (PersistentThreadMessage threadMessage in messages)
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
            Console.Write($"<image from ID: {imageFileItem.FileId}");
        }
        Console.WriteLine();
    }
}
```

### Step 4: Cleanup

```csharp
// NOTE: Comment out these two lines if you plan to reuse the agent later.
await agentClient.Threads.DeleteThreadAsync(thread.Id);
await agentClient.Administration.DeleteAgentAsync(agent.Id);
```

---

## Multi-Turn Conversation Pattern

For natural multi-turn conversations, simply keep adding messages to the same thread:

```csharp
// Turn 1
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User, "What is Ohm's Law?");
var run1 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... wait for completion ...

// Turn 2 — the agent remembers Turn 1!
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User, 
    "Can you give me an example with 5 ohms and 2 amps?");
var run2 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... wait for completion ...

// Turn 3 — the agent has full context of Turns 1 and 2
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Now what if I double the resistance?");
var run3 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
```

Each new run in the same thread has access to the **entire conversation history** — no re-sending required.

---

## Key Takeaways

- Use `additionalMessages` in `CreateRunAsync` to inject context at run time
- Messages can have `MessageRole.Agent` or `MessageRole.User` roles
- Multi-turn conversations work by adding messages to the same thread
- The persistent thread remembers everything — just keep adding

---

**Next:** [Exercise: Build a Custom Agent →](4-exercise.md)

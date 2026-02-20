# Unit 2: Create Your First Agent — Step-by-Step Demo

Build a complete Math Tutor agent from scratch. This follows the official [Sample3_PersistentAgents_Basics](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample3_PersistentAgents_Basics.md).

---

## The Complete Agent Lifecycle

```
CREATE AGENT → CREATE THREAD → ADD MESSAGE → CREATE RUN → POLL → READ RESPONSE → CLEANUP
```

---

## Step 1: Initialize the Client

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");

PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());
```

**What's happening:** You're creating the root client that provides access to all sub-clients (`Administration`, `Threads`, `Messages`, `Runs`, etc.).

---

## Step 2: Create the Agent

The agent is your AI assistant's persistent identity — its model, name, and instructions are stored in Azure.

```csharp
// NOTE: To reuse existing agent, fetch it with client.Administration.GetAgent(agentId)
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: modelDeploymentName,
    name: "Math Tutor",
    instructions: "You are a personal math tutor. Write and run code to answer math questions."
);

Console.WriteLine($"Agent created: {agent.Id}");
```

**What's happening:** Azure stores this agent configuration. The returned `agent.Id` can be used later to retrieve this exact agent — even from a completely different application.

> **Key Insight:** Save the `agent.Id` if you want to reuse this agent. You can retrieve it later with:
> ```csharp
> PersistentAgent existingAgent = await client.Administration.GetAgentAsync("<agent-id>");
> ```

---

## Step 3: Create a Thread

A thread is a conversation container. All messages in this thread are stored server-side.

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
Console.WriteLine($"Thread created: {thread.Id}");
```

**What's happening:** An empty conversation thread is created in Azure. You can add messages to it and run agents against it.

---

## Step 4: Add a User Message

Add the user's question to the thread.

```csharp
PersistentThreadMessage message = await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "I need to solve the equation `3x + 11 = 14`. Can you help me?"
);

Console.WriteLine($"Message added: {message.Id}");
```

**What's happening:** The message is stored in the thread on Azure. The agent hasn't responded yet — that requires a Run.

---

## Step 5: Create a Run

A Run assigns the agent to process the thread. You can optionally provide `additionalInstructions` for this specific run.

```csharp
ThreadRun run = await client.Runs.CreateRunAsync(
    thread.Id,
    agent.Id,
    additionalInstructions: "Please address the user as Jane Doe. The user has a premium account."
);

Console.WriteLine($"Run created: {run.Id}, Status: {run.Status}");
```

**What's happening:** Azure picks up the thread, assigns the agent, and begins processing. The run starts in `Queued` status.

---

## Step 6: Poll for Completion

Runs are asynchronous. You must poll until the run reaches a terminal state.

```csharp
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
    Console.WriteLine($"  Status: {run.Status}");
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

if (run.Status != RunStatus.Completed)
{
    Console.WriteLine($"Run failed: {run.LastError?.Message}");
    return;
}

Console.WriteLine("Run completed!");
```

**Run Status Flow:**
```
Queued → InProgress → Completed
                   → RequiresAction (tool calls needed)
                   → Failed
                   → Cancelled
```

---

## Step 7: Read the Response

Retrieve all messages from the thread, including the agent's response.

```csharp
AsyncPageable<PersistentThreadMessage> messages = client.Messages.GetMessagesAsync(
    threadId: thread.Id,
    order: ListSortOrder.Ascending
);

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

**Expected output:**
```
2026-02-20 10:00:00 -       User: I need to solve the equation `3x + 11 = 14`. Can you help me?
2026-02-20 10:00:02 -      Agent: Of course, Jane Doe! Let me solve `3x + 11 = 14` step by step...
                                   Step 1: Subtract 11 from both sides: 3x = 3
                                   Step 2: Divide both sides by 3: x = 1
```

---

## Step 8: Clean Up Resources

When you're done, delete the thread and agent to free resources.

```csharp
// NOTE: Comment out these two lines if you plan to reuse the agent later.
await client.Threads.DeleteThreadAsync(threadId: thread.Id);
await client.Administration.DeleteAgentAsync(agentId: agent.Id);

Console.WriteLine("Resources cleaned up.");
```

> **Tip:** In production, you typically keep agents alive and only create/delete threads per conversation session.

---

## Complete Program

Here's the full `Program.cs`:

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");

PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());

// 1. Create Agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: modelDeploymentName,
    name: "Math Tutor",
    instructions: "You are a personal math tutor. Write and run code to answer math questions."
);
Console.WriteLine($"Agent created: {agent.Id}");

// 2. Create Thread
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// 3. Add Message
await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "I need to solve the equation `3x + 11 = 14`. Can you help me?"
);

// 4. Create Run
ThreadRun run = await client.Runs.CreateRunAsync(
    thread.Id,
    agent.Id,
    additionalInstructions: "Please address the user as Jane Doe. The user has a premium account."
);

// 5. Poll for Completion
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 6. Print Messages
AsyncPageable<PersistentThreadMessage> messages = client.Messages.GetMessagesAsync(
    threadId: thread.Id, order: ListSortOrder.Ascending);

await foreach (PersistentThreadMessage threadMessage in messages)
{
    Console.Write($"{threadMessage.CreatedAt:yyyy-MM-dd HH:mm:ss} - {threadMessage.Role,10}: ");
    foreach (MessageContent contentItem in threadMessage.ContentItems)
    {
        if (contentItem is MessageTextContent textItem)
            Console.Write(textItem.Text);
        Console.WriteLine();
    }
}

// 7. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

**Next:** [Additional Messages & Multi-Turn →](3-additional-messages.md)

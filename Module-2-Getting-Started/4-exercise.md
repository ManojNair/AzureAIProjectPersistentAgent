# Unit 4: Exercise — Build a Custom Agent

## Challenge

Build a **Science Tutor** agent that can answer questions about physics, chemistry, and biology. Test it with a multi-turn conversation.

---

## Requirements

1. Create an agent named **"Science Tutor"** with instructions: *"You are a science tutor. Explain concepts clearly with real-world examples. Use analogies when helpful."*
2. Use the `CodeInterpreterToolDefinition` so the agent can write code for calculations
3. Create a thread and run a 3-turn conversation:
   - Turn 1: "What is Newton's second law of motion?"
   - Turn 2: "If I push a 10kg object with 50N of force, what's the acceleration?"
   - Turn 3: "What if the surface has a friction coefficient of 0.3?"
4. Print all messages in chronological order after each turn
5. **Bonus:** Save the agent ID to a file, then in a separate run, retrieve the agent by ID and continue the conversation

---

## Starter Code

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");

PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());

// TODO: Create the Science Tutor agent with CodeInterpreterToolDefinition

// TODO: Create a thread

// TODO: Turn 1 — Newton's second law

// TODO: Turn 2 — Calculate acceleration (F=ma, a=50/10=5 m/s²)

// TODO: Turn 3 — Add friction (net force = 50 - 0.3*10*9.8 = 20.6N, a = 2.06 m/s²)

// TODO: Print all messages

// TODO: Cleanup (or save agent ID for bonus challenge)
```

---

## Solution

<details>
<summary>Click to reveal solution</summary>

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");

PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());

// Create Agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: modelDeploymentName,
    name: "Science Tutor",
    instructions: "You are a science tutor. Explain concepts clearly with real-world examples. Use analogies when helpful.",
    tools: [new CodeInterpreterToolDefinition()]
);
Console.WriteLine($"Agent created: {agent.Id}");

// Save agent ID for bonus challenge
File.WriteAllText("agent-id.txt", agent.Id);

// Create Thread
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// Helper method to run a turn
async Task RunTurn(string userMessage)
{
    await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User, userMessage);
    ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
    
    do
    {
        await Task.Delay(TimeSpan.FromMilliseconds(500));
        run = await client.Runs.GetRunAsync(thread.Id, run.Id);
    }
    while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);
    
    Console.WriteLine($"\n--- Turn completed (Status: {run.Status}) ---\n");
}

// Three conversation turns
await RunTurn("What is Newton's second law of motion?");
await RunTurn("If I push a 10kg object with 50N of force, what's the acceleration?");
await RunTurn("What if the surface has a friction coefficient of 0.3?");

// Print all messages
await foreach (var msg in client.Messages.GetMessagesAsync(thread.Id, order: ListSortOrder.Ascending))
{
    Console.Write($"{msg.CreatedAt:HH:mm:ss} - {msg.Role,10}: ");
    foreach (var content in msg.ContentItems)
    {
        if (content is MessageTextContent text) Console.Write(text.Text);
    }
    Console.WriteLine();
}

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

</details>

---

**Module Complete!** → [Next Module: Core Concepts →](../Module-3-Core-Concepts/README.md)

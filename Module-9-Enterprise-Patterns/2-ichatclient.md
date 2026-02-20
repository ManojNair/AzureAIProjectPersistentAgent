# Unit 2: IChatClient Integration

## Introduction

The `IChatClient` interface from **Microsoft.Extensions.AI** provides a framework-agnostic abstraction for AI chat clients. Azure.AI.Agents.Persistent can expose persistent agents as `IChatClient` instances, enabling seamless integration with any library or framework that supports this standard interface.

> **Based on:** [Sample26_PersistentAgents_IChatClient](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample26_PersistentAgents_IChatClient.md)

---

## Why IChatClient?

| Benefit | Description |
|---------|-------------|
| **Abstraction** | Swap AI providers without changing consuming code |
| **Ecosystem** | Works with any library that accepts `IChatClient` |
| **Testing** | Easy to mock for unit tests |
| **Dependency Injection** | Register as a service in DI containers |
| **Middleware** | Add logging, caching, retry via `IChatClient` pipeline |

---

## Architecture

```
Your App ──► IChatClient interface ──► PersistentAgentsClient adapter
                                            │
                                            ▼
                                     Agent + Thread
                                     (server-side persistence)
```

The adapter handles thread management, message conversion, and run execution behind the standard `IChatClient` contract.

---

## Step 1: Install the Package

```bash
dotnet add package Microsoft.Extensions.AI
```

---

## Step 2: Create Agent and Thread

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using Microsoft.Extensions.AI;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Create the agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ChatAgent",
    instructions: "You are a helpful assistant that answers questions concisely.");

// Create a thread for the conversation
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
```

---

## Step 3: Get an IChatClient Instance

Use the `AsIChatClient` extension method:

```csharp
IChatClient chatClient = client.AsIChatClient(agent.Id, thread.Id);
```

### Parameters

| Parameter | Type | Purpose |
|-----------|------|---------|
| `agentId` | `string` | Which agent handles requests |
| `threadId` | `string` | Which thread stores conversation history |

> **Key Point:** Each `IChatClient` instance is bound to a specific agent and thread. Create multiple instances for different conversations.

---

## Step 4: Use the Standard IChatClient API

### Simple Request/Response

```csharp
ChatResponse response = await chatClient.GetResponseAsync(
    new List<ChatMessage>
    {
        new(ChatRole.User, "What is the capital of France?")
    });

Console.WriteLine(response.Messages.Last().Text);
// Output: "The capital of France is Paris."
```

### Multi-Turn Conversation

```csharp
// First turn
var response1 = await chatClient.GetResponseAsync(
    new List<ChatMessage>
    {
        new(ChatRole.User, "My name is Alex and I work in data science.")
    });
Console.WriteLine(response1.Messages.Last().Text);

// Second turn — agent remembers context via the persistent thread
var response2 = await chatClient.GetResponseAsync(
    new List<ChatMessage>
    {
        new(ChatRole.User, "What's my name and what do I do?")
    });
Console.WriteLine(response2.Messages.Last().Text);
// Output: "Your name is Alex and you work in data science."
```

---

## Step 5: Use with Dependency Injection

Register `IChatClient` in your ASP.NET Core or generic host app:

```csharp
// In Program.cs or Startup
builder.Services.AddSingleton<PersistentAgentsClient>(sp =>
    new PersistentAgentsClient(
        new Uri(configuration["AZURE_AI_FOUNDRY_ENDPOINT"]),
        new DefaultAzureCredential()));

builder.Services.AddScoped<IChatClient>(sp =>
{
    var client = sp.GetRequiredService<PersistentAgentsClient>();
    // In production, resolve agentId and threadId per user/session
    return client.AsIChatClient(agentId, threadId);
});
```

Then inject anywhere:

```csharp
public class ChatController : ControllerBase
{
    private readonly IChatClient _chatClient;

    public ChatController(IChatClient chatClient)
    {
        _chatClient = chatClient;
    }

    [HttpPost("chat")]
    public async Task<IActionResult> Chat([FromBody] string message)
    {
        var response = await _chatClient.GetResponseAsync(
            new List<ChatMessage>
            {
                new(ChatRole.User, message)
            });

        return Ok(response.Messages.Last().Text);
    }
}
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using Microsoft.Extensions.AI;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Create agent and thread
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ChatAgent",
    instructions: "You are a helpful assistant.");

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// 2. Get IChatClient
IChatClient chatClient = client.AsIChatClient(agent.Id, thread.Id);

// 3. Chat loop
Console.WriteLine("Chat with the agent (type 'quit' to exit):");
while (true)
{
    Console.Write("\nYou: ");
    string input = Console.ReadLine();
    if (string.IsNullOrEmpty(input) || input.Equals("quit", StringComparison.OrdinalIgnoreCase))
        break;

    ChatResponse response = await chatClient.GetResponseAsync(
        new List<ChatMessage> { new(ChatRole.User, input) });

    Console.WriteLine($"Agent: {response.Messages.Last().Text}");
}

// 4. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
Console.WriteLine("Goodbye.");
```

---

## IChatClient vs Direct API

| Aspect | IChatClient | Direct API |
|--------|------------|------------|
| Code simplicity | Very simple | More verbose |
| Control over runs | Abstracted away | Full control |
| Tool handling | Limited | Full (RequiresAction, streaming) |
| Middleware support | Built-in pipeline | Manual |
| Testing | Easy to mock | More complex |
| Best for | Simple chat apps | Advanced agent apps |

> **Recommendation:** Use `IChatClient` for simple conversational agents. Use the direct API when you need tool handling, streaming, or run-level control.

---

## Next Unit

[Best Practices & Production Patterns →](3-best-practices.md)

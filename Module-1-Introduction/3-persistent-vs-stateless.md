# Unit 3: Persistent vs. Stateless — A Side-by-Side Comparison

## The Stateless Approach (ChatCompletions API)

In a traditional stateless approach, **your application** is responsible for everything:

```csharp
using Azure.AI.OpenAI;

// Your app manages the full conversation history
var conversationHistory = new List<ChatMessage>
{
    new SystemChatMessage("You are a math tutor."),
};

// Turn 1
conversationHistory.Add(new UserChatMessage("What is 3x + 11 = 14?"));
ChatCompletion turn1 = await chatClient.CompleteChatAsync(conversationHistory);
conversationHistory.Add(new AssistantChatMessage(turn1));  // YOU store it

// Turn 2 — must re-send EVERYTHING
conversationHistory.Add(new UserChatMessage("Now solve for y if y = 2x + 1"));
ChatCompletion turn2 = await chatClient.CompleteChatAsync(conversationHistory);
conversationHistory.Add(new AssistantChatMessage(turn2));  // YOU store it again

// Turn 3 — history keeps growing, token costs increase
conversationHistory.Add(new UserChatMessage("What was the first equation?"));
ChatCompletion turn3 = await chatClient.CompleteChatAsync(conversationHistory);

// If your app crashes, the conversation is LOST unless you serialized it
```

### Challenges:

- You must manage message history in memory or a database
- Token costs grow linearly with conversation length
- No built-in tool execution framework
- Cross-service sharing requires custom serialization
- File handling requires your own solution

---

## The Persistent Approach (Azure.AI.Agents.Persistent)

With persistent agents, **Azure** manages the state:

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var endpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var model = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");
PersistentAgentsClient client = new(endpoint, new DefaultAzureCredential());

// Create agent ONCE — Azure stores it
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: model,
    name: "Math Tutor",
    instructions: "You are a personal math tutor."
);

// Create thread — Azure manages the conversation
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// Turn 1 — just add the message, Azure remembers everything
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What is 3x + 11 = 14?");
ThreadRun run1 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... wait for completion ...

// Turn 2 — Azure already has the full context!
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Now solve for y if y = 2x + 1");
ThreadRun run2 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
// ... wait for completion ...

// Turn 3 — Agent remembers everything, no re-sending needed
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What was the first equation?");
ThreadRun run3 = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

// If your app crashes, just reconnect with thread.Id — nothing is lost!
```

---

## Comparison Table

| Aspect | Stateless (ChatCompletions) | Persistent (Azure.AI.Agents.Persistent) |
|--------|----------------------------|----------------------------------------|
| **State owner** | Your application | Azure AI Foundry |
| **Conversation history** | You re-send every message | Azure stores and manages it |
| **Agent config** | Re-define every call | Create once, retrieve by ID |
| **Tool execution** | DIY implementation | Built-in framework with polling |
| **File handling** | Your responsibility | Upload to vector stores, auto-search |
| **Cross-service sharing** | Custom serialization | Share agent/thread IDs |
| **Crash recovery** | State lost (unless persisted) | Reconnect with IDs |
| **Token efficiency** | Tokens grow per turn | Azure optimizes context window |
| **Code complexity** | High (state + history + tools) | Low (orchestration only) |
| **Cost model** | Per-token only | Per-token + agent service fees |

---

## When to Use Each Approach

### Use **Stateless ChatCompletions** when:
- Single-turn interactions (one question, one answer)
- You need full control over the context window
- Cost sensitivity is paramount (no additional service fees)
- Simple applications without tool calling

### Use **Persistent Agents** when:
- Multi-turn conversations are needed
- Agents need tools (file search, code interpreter, functions)
- Multiple services share the same agent or conversation
- You want to minimize application-side state management
- Enterprise scenarios with audit trails and conversation persistence

---

## Key Takeaway

The Persistent SDK doesn't change **what** your agent can do — it changes **where the state lives**. By moving state to Azure, your code becomes simpler, more resilient, and easier to scale.

---

**Next:** [Knowledge Check →](4-knowledge-check.md)

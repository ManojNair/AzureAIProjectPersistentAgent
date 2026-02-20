# Unit 1: What Are Persistent Agents?

## The Problem: Stateless AI

When building standard AI applications using the `ChatCompletions` API, your application is responsible for managing **all** state. Every API call is independent — the model has no memory of previous interactions.

```csharp
// Traditional stateless approach — YOU manage the conversation history
var messages = new List<ChatMessage>
{
    new SystemChatMessage("You are a math tutor."),
    new UserChatMessage("What is 3x + 11 = 14?"),         // Turn 1
    new AssistantChatMessage("x = 1"),                      // Turn 1 response
    new UserChatMessage("Now solve 2x + 5 = 13"),           // Turn 2
    // You MUST include all previous messages every time!
};

ChatCompletion response = await chatClient.CompleteChatAsync(messages);
```

### Problems with stateless AI:

| Problem | Impact |
|---------|--------|
| **Growing token costs** | Every message re-sends the full history, consuming tokens |
| **Memory management** | Your app must persist, truncate, and manage conversation history |
| **No tool persistence** | Tool definitions must be re-sent with every call |
| **No cross-service sharing** | One microservice can't continue a conversation started by another |
| **Code complexity** | Significant boilerplate for state management |

---

## The Solution: Persistent Agents

Azure.AI.Agents.Persistent shifts state management from your application to Azure AI Foundry. The platform **persistently stores** four key components:

### 1. Persistent Agents

Create an agent once, and Azure stores its configuration (model, instructions, tools). Retrieve it by ID from any service:

```csharp
// CREATE once — Azure stores the configuration
PersistentAgent myAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o",
    name: "Math Tutor",
    instructions: "You are a personal math tutor."
);

string agentId = myAgent.Id;  // Save this ID

// RETRIEVE later — from any service, any time
PersistentAgent existingAgent = await client.Administration.GetAgentAsync(agentId);
```

### 2. Persistent Threads

Conversations are stored server-side. You never need to re-send message history:

```csharp
// Create a thread — Azure manages the conversation
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

// Add messages — they're stored permanently
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User, "Hello!");

// The thread remembers EVERYTHING — no need to re-send history
```

### 3. Persistent Runs

When your agent processes a request, the execution itself is tracked:

```csharp
// Start a run — Azure tracks the execution
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

// Check status — the run state is persistent
run = await client.Runs.GetRunAsync(thread.Id, run.Id);
```

### 4. Persistent Files & Vector Stores

Upload documents once, create vector stores that persist across sessions:

```csharp
// Upload once
PersistentAgentFileInfo file = await client.Files.UploadFileAsync("data.txt", PersistentAgentFilePurpose.Agents);

// Create a vector store — it persists and can be reused
PersistentAgentsVectorStore vectorStore = await client.VectorStores.CreateVectorStoreAsync(
    fileIds: new List<string> { file.Id },
    name: "knowledge_base"
);
```

---

## The "Persistent" Mental Model

Think of it this way:

```
┌─────────────────────────────────────────────────────────┐
│                   Azure AI Foundry                       │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │  Agents      │  │  Threads     │  │  Files &       │  │
│  │  (stored)    │  │  (messages   │  │  Vector Stores │  │
│  │              │  │   stored)    │  │  (stored)      │  │
│  └─────────────┘  └──────────────┘  └────────────────┘  │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Runs (execution tracked, tool calls managed)       │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                          ▲
                          │ REST API
                          │
┌─────────────────────────┴───────────────────────────────┐
│              Your .NET Application                       │
│                                                          │
│  PersistentAgentsClient client = new(endpoint, cred);    │
│  // Lightweight — no state to manage!                    │
└─────────────────────────────────────────────────────────┘
```

Your application becomes a **thin orchestration layer**. All the heavy lifting — conversation memory, tool management, file storage, and execution tracking — lives in Azure.

---

## Key Takeaways

- **Persistent** = server-side state management by Azure AI Foundry
- **Agents** are created once and retrieved by ID — no need to re-define them
- **Threads** store conversation history — no need to re-send messages
- **Runs** track execution — your app just polls for completion
- **Files & Vector Stores** persist — upload once, use across sessions

---

**Next:** [Architecture Overview →](2-architecture-overview.md)

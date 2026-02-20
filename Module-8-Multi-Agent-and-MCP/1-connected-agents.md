# Unit 1: Connected Agents

## Introduction

**Connected Agents** let you use one agent as a tool for another agent, creating orchestrator/worker patterns. A main agent can delegate specialized tasks to sub-agents, each with their own instructions, tools, and expertise.

> **Based on:** [Sample23_PersistentAgents_Connected_Agent](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample23_PersistentAgents_Connected_Agent.md)

---

## Architecture

```
                    ┌──────────────────┐
                    │  Orchestrator    │
                    │  Agent           │
                    │  (Main Agent)    │
                    └──────┬───────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
       ┌────────────┐ ┌────────────┐ ┌────────────┐
       │ Sub-Agent  │ │ Sub-Agent  │ │ Sub-Agent  │
       │ (Writer)   │ │ (Analyst)  │ │ (Reviewer) │
       └────────────┘ └────────────┘ └────────────┘
```

The orchestrator agent:
1. Receives the user's request
2. Decides which sub-agent(s) to delegate to
3. Passes context to the sub-agent via the connected agent tool
4. Receives the sub-agent's response
5. Synthesizes a final answer

---

## Step 1: Create the Sub-Agent

Create a specialized agent first — this will become a "tool" for the orchestrator:

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Create a specialist sub-agent
PersistentAgent stockPriceAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StockPriceBot",
    instructions: "You are a stock price analyst. When asked about stocks, "
                + "provide current price information and brief analysis.");
```

---

## Step 2: Define the Connected Agent Tool

Wrap the sub-agent as a `ConnectedAgentToolDefinition`:

```csharp
ConnectedAgentToolDefinition connectedAgentTool = new(
    new ConnectedAgentDetails(
        id: stockPriceAgent.Id,
        name: stockPriceAgent.Name,
        description: "An agent that provides stock price information and analysis."));
```

### ConnectedAgentDetails Properties

| Property | Purpose |
|----------|---------|
| `id` | The sub-agent's ID (required for routing) |
| `name` | Display name for the tool |
| `description` | Helps the orchestrator decide when to use this sub-agent |

> **Important:** The `description` is critical — it guides the orchestrator in choosing which sub-agent to invoke, just like `FunctionToolDefinition.description`.

---

## Step 3: Create the Orchestrator Agent

```csharp
PersistentAgent orchestratorAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "FinancialAdvisor",
    instructions: "You are a financial advisor. Use the stock price agent "
                + "to get current stock data, then provide investment advice.",
    tools: new List<ToolDefinition> { connectedAgentTool });
```

---

## Step 4: Run and Read Results

Connected agents are handled **server-side** — no `RequiresAction` needed:

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "Should I invest in Microsoft stock right now?");

ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, orchestratorAgent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// Read the orchestrator's synthesized response
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage msg in messages)
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (MessageContent content in msg.ContentItems)
        {
            if (content is MessageTextContent text)
                Console.WriteLine(text.Text);
        }
        break;
    }
}
```

---

## Step 5: Clean Up (Order Matters!)

Delete the orchestrator first, then the sub-agents:

```csharp
// Clean up in dependency order
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(orchestratorAgent.Id);  // First
await client.Administration.DeleteAgentAsync(stockPriceAgent.Id);     // Then sub-agents
```

---

## Multiple Connected Agents

You can connect multiple sub-agents to a single orchestrator:

```csharp
// Create specialist agents
PersistentAgent writerAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ContentWriter",
    instructions: "You write engaging marketing copy.");

PersistentAgent reviewerAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ContentReviewer",
    instructions: "You review text for grammar, tone, and clarity.");

// Define tools for each
ConnectedAgentToolDefinition writerTool = new(
    new ConnectedAgentDetails(writerAgent.Id, writerAgent.Name,
        "Writes marketing copy and content."));

ConnectedAgentToolDefinition reviewerTool = new(
    new ConnectedAgentDetails(reviewerAgent.Id, reviewerAgent.Name,
        "Reviews and improves written content."));

// Orchestrator with both
PersistentAgent manager = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "ContentManager",
    instructions: "You manage content creation. First ask the writer "
                + "to create content, then ask the reviewer to improve it.",
    tools: new List<ToolDefinition> { writerTool, reviewerTool });
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Create sub-agent
PersistentAgent subAgent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StockPriceBot",
    instructions: "You provide stock price information and brief analysis.");

// 2. Define connected agent tool
ConnectedAgentToolDefinition connectedTool = new(
    new ConnectedAgentDetails(subAgent.Id, subAgent.Name,
        "Stock price information and analysis."));

// 3. Create orchestrator
PersistentAgent orchestrator = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "FinancialAdvisor",
    instructions: "You are a financial advisor. Use the stock agent for data.",
    tools: new List<ToolDefinition> { connectedTool });

// 4. Run
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "Should I invest in Microsoft stock?");
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, orchestrator.Id);

do { await Task.Delay(500); run = await client.Runs.GetRunAsync(thread.Id, run.Id); }
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 5. Print
foreach (var msg in client.Messages.GetMessages(thread.Id))
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (var c in msg.ContentItems)
            if (c is MessageTextContent t) Console.WriteLine(t.Text);
        break;
    }
}

// 6. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(orchestrator.Id);
await client.Administration.DeleteAgentAsync(subAgent.Id);
```

---

## Design Patterns

| Pattern | Description |
|---------|-------------|
| **Orchestrator + Workers** | Main agent delegates to specialized sub-agents |
| **Pipeline** | Sub-agents execute in sequence (write → review → publish) |
| **Fan-Out** | Multiple sub-agents run in parallel for different aspects |
| **Expert Panel** | Multiple sub-agents provide opinions, orchestrator synthesizes |

---

## Next Unit

[Model Context Protocol (MCP) →](2-mcp-tools.md)

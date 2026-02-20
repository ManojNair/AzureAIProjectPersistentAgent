# Unit 1: Deep Research

## Introduction

**Deep Research** is an agent tool that performs autonomous, multi-step research using Bing grounding. The agent iteratively searches the web, synthesizes findings, and produces a comprehensive, citation-backed research report — all within a single run.

> **Based on:** [Sample31_PersistentAgents_Deep_Research](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample31_PersistentAgents_Deep_Research.md)

---

## How Deep Research Differs

| Feature | Bing Grounding | Deep Research |
|---------|---------------|---------------|
| Search depth | Single query | Multi-step iterative |
| Output | Brief answer | Comprehensive report |
| Citations | Inline URLs | Full bibliography |
| Autonomy | One-shot lookup | Agent-driven exploration |
| Model | Any supported model | Requires specific research model |
| Duration | Seconds | Minutes (may take several minutes) |

---

## Step 1: Create Bing Grounding Connection

Deep Research requires a Bing grounding connection in your Azure AI Foundry project:

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
string bingConnectionId = Environment.GetEnvironmentVariable("BING_CONNECTION_ID");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());
```

---

## Step 2: Define the Deep Research Tool

```csharp
DeepResearchToolDefinition deepResearchTool = new(
    new DeepResearchDetails(
        modelName: "o3-deep-research",
        bingGrounding: new BingGroundingConnection(bingConnectionId)));
```

### DeepResearchDetails Properties

| Property | Type | Purpose |
|----------|------|---------|
| `modelName` | `string` | The research-capable model to use (e.g., `"o3-deep-research"`) |
| `bingGrounding` | `BingGroundingConnection` | Connection for web search access |

---

## Step 3: Create the Research Agent

```csharp
PersistentAgent researchAgent = await client.Administration.CreateAgentAsync(
    model: "o3-deep-research",
    name: "DeepResearcher",
    instructions: "You are a deep research assistant. Conduct thorough "
                + "research on the given topic, cite all sources, and "
                + "produce a comprehensive report.",
    tools: new List<ToolDefinition> { deepResearchTool });
```

---

## Step 4: Run Research with Thread Options

Deep Research often uses `CreateThreadAndRunAsync` with initial messages:

```csharp
// Create thread and run in one call
PersistentAgentThreadCreationOptions threadOptions = new()
{
    Messages =
    {
        new ThreadInitializationMessage(
            MessageRole.User,
            "Research the current state of quantum computing in 2025. "
          + "Include recent breakthroughs, key players, commercial "
          + "applications, and future outlook.")
    }
};

ThreadRun run = await client.Runs.CreateThreadAndRunAsync(
    researchAgent.Id,
    threadOptions);
```

---

## Step 5: Wait for Completion (Extended Polling)

Deep Research runs can take **several minutes**. Use longer polling intervals:

```csharp
Console.WriteLine("Deep research in progress (this may take several minutes)...");

do
{
    await Task.Delay(TimeSpan.FromSeconds(5));  // Longer interval
    run = await client.Runs.GetRunAsync(run.ThreadId, run.Id);
    Console.Write(".");
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

Console.WriteLine($"\nResearch complete. Status: {run.Status}");
```

---

## Step 6: Extract and Save the Research Report

```csharp
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(run.ThreadId);

foreach (PersistentThreadMessage msg in messages)
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (MessageContent content in msg.ContentItems)
        {
            if (content is MessageTextContent textContent)
            {
                // Print to console
                Console.WriteLine(textContent.Text);

                // Save to file
                string outputPath = "research_report.md";
                File.WriteAllText(outputPath, textContent.Text);
                Console.WriteLine($"\nReport saved to {outputPath}");
            }
        }
        break;  // Most recent agent message contains the report
    }
}
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
string bingConnectionId = Environment.GetEnvironmentVariable("BING_CONNECTION_ID");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Define Deep Research tool
DeepResearchToolDefinition deepResearchTool = new(
    new DeepResearchDetails(
        modelName: "o3-deep-research",
        bingGrounding: new BingGroundingConnection(bingConnectionId)));

// 2. Create agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "o3-deep-research",
    name: "DeepResearcher",
    instructions: "Conduct thorough research. Cite all sources.",
    tools: new List<ToolDefinition> { deepResearchTool });

// 3. Create thread and run
PersistentAgentThreadCreationOptions threadOptions = new()
{
    Messages =
    {
        new ThreadInitializationMessage(MessageRole.User,
            "Research the current state of quantum computing in 2025.")
    }
};
ThreadRun run = await client.Runs.CreateThreadAndRunAsync(
    agent.Id, threadOptions);

// 4. Wait (deep research may take minutes)
Console.WriteLine("Researching...");
do
{
    await Task.Delay(TimeSpan.FromSeconds(5));
    run = await client.Runs.GetRunAsync(run.ThreadId, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);

// 5. Print and save
foreach (var msg in client.Messages.GetMessages(run.ThreadId))
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (var c in msg.ContentItems)
        {
            if (c is MessageTextContent text)
            {
                Console.WriteLine(text.Text);
                File.WriteAllText("research_report.md", text.Text);
            }
        }
        break;
    }
}

// 6. Cleanup
await client.Threads.DeleteThreadAsync(run.ThreadId);
await client.Administration.DeleteAgentAsync(agent.Id);

Console.WriteLine("Done.");
```

---

## Use Cases for Deep Research

| Scenario | Example Query |
|----------|---------------|
| Market Analysis | "Analyze the EV market in Europe for 2025" |
| Technical Survey | "Survey current approaches to LLM fine-tuning" |
| Competitive Intelligence | "Compare the top 5 cloud providers' AI offerings" |
| Regulatory Review | "Summarize recent AI regulation developments globally" |
| Literature Review | "Review the latest research on transformer architectures" |

---

## Next Unit

[IChatClient Integration →](2-ichatclient.md)

# Unit 4: Knowledge Check

Test your understanding of enterprise patterns for persistent agents.

---

## Question 1

**Which class is used to create a Deep Research tool definition?**

- A) `BingGroundingToolDefinition`
- B) `DeepResearchToolDefinition`
- C) `ResearchAgentToolDefinition`
- D) `AutonomousResearchTool`

<details>
<summary>Show Answer</summary>

**B) `DeepResearchToolDefinition`**

You create it with `DeepResearchDetails` containing the model name and a `BingGroundingConnection`:

```csharp
new DeepResearchToolDefinition(
    new DeepResearchDetails("o3-deep-research",
        new BingGroundingConnection(connectionId)));
```

</details>

---

## Question 2

**How do you convert a `PersistentAgentsClient` to an `IChatClient`?**

- A) `new IChatClient(client)`
- B) `client.AsIChatClient(agentId, threadId)`
- C) `IChatClient.FromAgent(client, agentId)`
- D) `client.GetChatClient()`

<details>
<summary>Show Answer</summary>

**B) `client.AsIChatClient(agentId, threadId)`**

The `AsIChatClient` extension method creates an `IChatClient` bound to a specific agent and thread. It requires the `Microsoft.Extensions.AI` package.

</details>

---

## Question 3

**A Deep Research run is taking several minutes. What is the BEST polling strategy?**

- A) Poll every 100ms for fastest response
- B) Poll every 5 seconds with adaptive backoff
- C) Use streaming — Deep Research doesn't support polling
- D) Call `GetRunAsync` once after 10 minutes

<details>
<summary>Show Answer</summary>

**B) Poll every 5 seconds with adaptive backoff**

Deep Research runs can take minutes. Polling every 100ms wastes API calls; polling once risks missing completion. Use 5-second intervals (or adaptive backoff starting at 1s, capping at 10s).

</details>

---

## Question 4

**Which `RunStatus` indicates the agent exceeded its time limit?**

- A) `RunStatus.Failed`
- B) `RunStatus.TimedOut`
- C) `RunStatus.Expired`
- D) `RunStatus.Cancelled`

<details>
<summary>Show Answer</summary>

**C) `RunStatus.Expired`**

`Expired` means the run exceeded the server-side time limit. `Failed` is for errors, `Cancelled` is for explicit cancellation. There is no `TimedOut` status.

</details>

---

## Question 5

**What is the recommended way to handle authentication in production?**

- A) Hardcode API keys in the application
- B) Store keys in environment variables
- C) Use `DefaultAzureCredential` or `ManagedIdentityCredential`
- D) Pass keys as command-line arguments

<details>
<summary>Show Answer</summary>

**C) Use `DefaultAzureCredential` or `ManagedIdentityCredential`**

`DefaultAzureCredential` automatically picks the best credential for the environment (managed identity in Azure, CLI locally). Never hardcode keys. Environment variables are acceptable for development but not production.

</details>

---

## Question 6

**You have over 100 messages in a thread and runs are becoming slow and expensive. What should you do?**

- A) Delete old messages individually
- B) Create a new thread with a summary of the conversation
- C) Increase the model's token limit
- D) Switch to a faster model

<details>
<summary>Show Answer</summary>

**B) Create a new thread with a summary of the conversation**

Long threads include all messages as context for each run, increasing token usage and cost. Starting a new thread with a summary message preserves context while reducing tokens.

</details>

---

## Question 7

**Which property of `ThreadRun` provides token usage statistics?**

- A) `run.TokenCount`
- B) `run.Usage`
- C) `run.Statistics`
- D) `run.Metrics`

<details>
<summary>Show Answer</summary>

**B) `run.Usage`**

`run.Usage` provides `PromptTokens`, `CompletionTokens`, and `TotalTokens` after the run completes.

</details>

---

## Question 8

**When using `IChatClient` with persistent agents, what is the main trade-off compared to the direct API?**

- A) IChatClient is slower
- B) IChatClient doesn't support multi-turn conversations
- C) IChatClient abstracts away run control and tool handling
- D) IChatClient requires a different authentication method

<details>
<summary>Show Answer</summary>

**C) IChatClient abstracts away run control and tool handling**

`IChatClient` simplifies the API but hides run lifecycle, `RequiresAction` handling, and streaming details. Use it for simple chat scenarios; use the direct API when you need fine-grained control.

</details>

---

## Score Guide

| Score | Assessment |
|-------|------------|
| 7-8/8 | Excellent — ready for production! |
| 5-6/8 | Good — review best practices unit |
| 3-4/8 | Fair — revisit IChatClient and error handling |
| 0-2/8 | Review all Module 9 units before building production apps |

---

## Congratulations!

You have completed the **Azure.AI.Agents.Persistent Learning Path**! 🎓

### What You've Learned

| Module | Key Skills |
|--------|------------|
| 1. Introduction | What persistence means, architecture |
| 2. Getting Started | Setup, first agent, environment config |
| 3. Core Concepts | Threads, messages, runs, status lifecycle |
| 4. Tools & Functions | Local functions, Azure Functions, auto-calling |
| 5. File Search & RAG | Vector stores, code interpreter, citations |
| 6. Streaming | Real-time output, streaming with functions |
| 7. External Services | Bing, OpenAPI, Azure AI Search |
| 8. Multi-Agent & MCP | Connected agents, MCP tools, approval flows |
| 9. Enterprise Patterns | Deep research, IChatClient, production best practices |

### Next Steps

- Explore the [full sample collection](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples)
- Build your own multi-agent application
- Integrate with ASP.NET Core using `IChatClient`
- Set up monitoring and cost alerts in Azure

---

[Back to Learning Path](../README.md)

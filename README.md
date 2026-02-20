# Learning Path: Azure.AI.Agents.Persistent for .NET

## Master Persistent AI Agents with Azure AI Foundry

Build intelligent, stateful AI agents using the Azure.AI.Agents.Persistent SDK for .NET. This learning path takes you from foundational concepts to enterprise-grade multi-agent architectures.

---

## What is "Persistent" in Azure.AI.Agents.Persistent?

In the context of the Azure.AI.Agents.Persistent .NET SDK for Microsoft AI Foundry, the word **"Persistent"** refers to **server-side state management**.

When building standard AI applications (like using the standard `ChatCompletions` API), the AI is completely **stateless**. Every time you send a message, your C# application has to pass the entire conversation history back to the model so it has context.

The Persistent SDK **shifts that burden away from your application and onto Azure**. It means the Azure AI Foundry service persistently stores and manages the lifecycle of your agents, their tools, and their conversation histories in the cloud.

### What is "persistent"?

| Component | What's Stored | Benefit |
|---|---|---|
| **Agents** | System prompt, tools, configuration | Create once, retrieve by ID across services |
| **Threads** | Full conversation history | No need to re-send messages each turn |
| **Runs** | Execution state, tool call results | Track agent reasoning and actions |
| **Files & Vector Stores** | Uploaded documents and embeddings | Reusable knowledge bases |

```csharp
// You create the agent once, and Azure stores it.
PersistentAgent myAgent = await client.Administration.CreateAgentAsync(...);

// Later, or in a completely different C# service, you just fetch the persistent instance:
PersistentAgent existingAgent = await client.Administration.GetAgentAsync("<agent-id>");
```

---

## Learning Path Modules

| # | Module | Duration | Description |
|---|--------|----------|-------------|
| 1 | [Introduction to Persistent Agents](Module-1-Introduction/README.md) | 30 min | Understand the architecture and why persistence matters |
| 2 | [Getting Started: Your First Agent](Module-2-Getting-Started/README.md) | 45 min | Set up your environment and create your first persistent agent |
| 3 | [Core Concepts: Threads, Messages & Runs](Module-3-Core-Concepts/README.md) | 45 min | Deep dive into the agent lifecycle and conversation management |
| 4 | [Tools: Local Functions & Azure Functions](Module-4-Tools-and-Functions/README.md) | 60 min | Extend agents with custom functions and Azure Functions |
| 5 | [Knowledge Retrieval: File Search & Vector Stores](Module-5-File-Search-and-RAG/README.md) | 60 min | Build RAG-powered agents with file search and code interpreter |
| 6 | [Real-Time Responses: Streaming](Module-6-Streaming/README.md) | 45 min | Implement streaming for responsive user experiences |
| 7 | [External Services: OpenAPI, Bing & Azure AI Search](Module-7-External-Services/README.md) | 60 min | Connect agents to the web and enterprise search |
| 8 | [Multi-Agent Architectures: Connected Agents & MCP](Module-8-Multi-Agent-and-MCP/README.md) | 60 min | Orchestrate multiple agents and MCP tools |
| 9 | [Enterprise Patterns: Deep Research, IChatClient & Best Practices](Module-9-Enterprise-Patterns/README.md) | 45 min | Production patterns, deep research, and M.E.AI integration |

---

## Prerequisites

- **.NET 8.0 SDK** or later
- **Azure Subscription** with Azure AI Foundry project
- **Visual Studio 2022** or **VS Code** with C# extension
- NuGet packages: `Azure.AI.Agents.Persistent`, `Azure.Identity`

## Quick Setup

```bash
dotnet new console -n PersistentAgentsDemo
cd PersistentAgentsDemo
dotnet add package Azure.AI.Agents.Persistent
dotnet add package Azure.Identity
```

## Environment Variables

Set these environment variables before running any sample:

```bash
set PROJECT_ENDPOINT=https://your-project.services.ai.azure.com
set MODEL_DEPLOYMENT_NAME=gpt-4o
```

---

## Official Resources

- [Azure.AI.Agents.Persistent NuGet Package](https://www.nuget.org/packages/Azure.AI.Agents.Persistent)
- [GitHub Samples](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples)
- [Azure AI Foundry Documentation](https://learn.microsoft.com/azure/ai-studio/)
- [Azure SDK for .NET](https://github.com/Azure/azure-sdk-for-net)

---

*This learning path is based on the official Azure.AI.Agents.Persistent SDK samples and documentation.*

# Unit 2: Model Context Protocol (MCP) Tools

## Introduction

The **Model Context Protocol (MCP)** enables agents to call external tools hosted on MCP-compliant servers. This extends agent capabilities beyond built-in tools — agents can interact with databases, APIs, SaaS platforms, and any system that exposes an MCP endpoint.

> **Based on:** [Sample32_PersistentAgents_MCP](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample32_PersistentAgents_MCP.md)

---

## How MCP Works

```
User ──► Agent ──► MCP Tool Definition ──► MCP Server ──► External System
                          │                     │
                     (server URL,           (REST API,
                      allowed tools)         database,
                                             SaaS app)
```

1. You define an MCP server URL and which tools the agent can use
2. The agent discovers available tools from the MCP server
3. When needed, the agent calls tools on the MCP server
4. The MCP server executes the tool and returns results
5. The agent may request **approval** before executing sensitive tools

---

## Step 1: Define the MCP Tool

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Define which MCP server to connect to and which tools to expose
MCPToolDefinition mcpTool = new(
    serverLabel: "my-mcp-server",
    serverUrl: "https://my-mcp-server.example.com/mcp",
    allowedTools: new List<string> { "get_weather", "get_forecast" });
```

### MCPToolDefinition Properties

| Property | Type | Purpose |
|----------|------|---------|
| `serverLabel` | `string` | Display name for the MCP server |
| `serverUrl` | `string` | URL of the MCP-compliant server endpoint |
| `allowedTools` | `IList<string>` | Restrict which tools the agent can call |

---

## Step 2: Configure MCP Resources (Authentication)

If the MCP server requires authentication, use `MCPToolResource`:

```csharp
ToolResources toolResources = new()
{
    McpToolResources = new List<MCPToolResource>
    {
        new MCPToolResource(
            serverLabel: "my-mcp-server",
            headers: new Dictionary<string, string>
            {
                ["Authorization"] = "Bearer my-api-key",
                ["X-Custom-Header"] = "custom-value"
            })
    }
};
```

---

## Step 3: Create the Agent

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "MCPWeatherAgent",
    instructions: "You are a weather assistant. Use the MCP tools to get "
                + "weather data and provide helpful forecasts.",
    tools: new List<ToolDefinition> { mcpTool },
    toolResources: toolResources);
```

---

## Step 4: Handle Tool Approval

MCP tools can require **user approval** before execution. This adds a safety layer:

```csharp
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id, MessageRole.User,
    "What's the weather forecast for Seattle this week?");

ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);

    // Check if any MCP tools need approval
    if (run.Status == RunStatus.RequiresAction
        && run.RequiredAction is SubmitToolApprovalAction approvalAction)
    {
        List<ToolApproval> approvals = new();

        foreach (var toolCall in approvalAction.ToolCalls)
        {
            Console.WriteLine($"Tool '{toolCall.Name}' wants to execute.");
            Console.WriteLine($"  Arguments: {toolCall.Arguments}");

            // Approve or deny
            approvals.Add(new ToolApproval(toolCall.Id, ApprovalResult.Approved));
        }

        // Submit approvals
        run = await client.Runs.SubmitToolApprovalAsync(
            thread.Id, run.Id, approvals);
    }
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress
    || run.Status == RunStatus.RequiresAction);
```

### Approval Flow

```
Agent wants to call MCP tool
        │
        ▼
RunStatus.RequiresAction
  + SubmitToolApprovalAction
        │
        ▼
Your code reviews the tool call
        │
        ├── ApprovalResult.Approved  ──► Tool executes
        │
        └── ApprovalResult.Denied    ──► Tool blocked
```

---

## Step 5: Configure Approval Behavior

You can set when approval is required during agent creation:

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "MCPAgent",
    instructions: "Use MCP tools for data access.",
    tools: new List<ToolDefinition> { mcpTool },
    toolResources: toolResources,
    requireApproval: RequireApproval.Always  // Options below
);
```

| RequireApproval Value | Behavior |
|----------------------|----------|
| `RequireApproval.Always` | Every MCP tool call requires approval |
| `RequireApproval.Never` | Tools execute automatically (no approval) |

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// 1. Define MCP tool
MCPToolDefinition mcpTool = new(
    serverLabel: "weather-server",
    serverUrl: "https://weather-mcp.example.com/mcp",
    allowedTools: new List<string> { "get_weather", "get_forecast" });

// 2. Configure auth headers
ToolResources toolResources = new()
{
    McpToolResources = new List<MCPToolResource>
    {
        new MCPToolResource("weather-server",
            new Dictionary<string, string>
            {
                ["Authorization"] = "Bearer " +
                    Environment.GetEnvironmentVariable("WEATHER_API_KEY")
            })
    }
};

// 3. Create agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "MCPWeatherAgent",
    instructions: "You are a weather assistant.",
    tools: new List<ToolDefinition> { mcpTool },
    toolResources: toolResources);

// 4. Create thread and message
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What's the weather in Seattle?");

// 5. Run with approval handling
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
do
{
    await Task.Delay(500);
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);

    if (run.Status == RunStatus.RequiresAction
        && run.RequiredAction is SubmitToolApprovalAction approval)
    {
        var approvals = approval.ToolCalls
            .Select(tc => new ToolApproval(tc.Id, ApprovalResult.Approved))
            .ToList();
        run = await client.Runs.SubmitToolApprovalAsync(
            thread.Id, run.Id, approvals);
    }
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress
    || run.Status == RunStatus.RequiresAction);

// 6. Read response
foreach (var msg in client.Messages.GetMessages(thread.Id))
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (var c in msg.ContentItems)
            if (c is MessageTextContent t) Console.WriteLine(t.Text);
        break;
    }
}

// 7. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## MCP vs Other Tool Types

| Feature | Function Tools | Connected Agents | MCP Tools |
|---------|---------------|-----------------|-----------|
| Execution Location | Your code | Server-side | MCP Server |
| Approval Flow | No (you control) | No (auto) | Yes (optional) |
| Tool Discovery | You define schema | Agent-based | Server-provided |
| Auth Config | N/A | N/A | Headers/tokens |
| Best For | Custom logic | Agent orchestration | External systems |

---

## Next Unit

[Knowledge Check →](3-knowledge-check.md)

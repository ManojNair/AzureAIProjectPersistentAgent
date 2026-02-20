# Unit 3: Knowledge Check

Test your understanding of multi-agent orchestration and MCP tools.

---

## Question 1

**Which class wraps a sub-agent so it can be used as a tool by an orchestrator agent?**

- A) `AgentToolDefinition`
- B) `ConnectedAgentToolDefinition`
- C) `SubAgentToolDefinition`
- D) `FunctionToolDefinition`

<details>
<summary>Show Answer</summary>

**B) `ConnectedAgentToolDefinition`**

You pass a `ConnectedAgentDetails` (containing the sub-agent's ID, name, and description) to create a `ConnectedAgentToolDefinition`, which the orchestrator agent uses as a tool.

</details>

---

## Question 2

**What property of `ConnectedAgentDetails` helps the orchestrator decide when to invoke a sub-agent?**

- A) `Id`
- B) `Name`
- C) `Description`
- D) `Instructions`

<details>
<summary>Show Answer</summary>

**C) `Description`**

The `Description` tells the orchestrator what the sub-agent does, similar to how `FunctionToolDefinition.Description` guides the model in selecting the right function to call.

</details>

---

## Question 3

**When using connected agents, does the orchestrator's run enter `RequiresAction` status to route calls to sub-agents?**

- A) Yes — you must manually forward calls to sub-agents
- B) No — connected agent calls are handled server-side automatically
- C) Only when streaming is enabled
- D) Only for the first call

<details>
<summary>Show Answer</summary>

**B) No — connected agent calls are handled server-side automatically**

Unlike `FunctionToolDefinition` calls, connected agent tool calls are routed and executed on the server. The orchestrator's run does not pause for client-side action.

</details>

---

## Question 4

**Which run action type indicates an MCP tool needs user approval?**

- A) `RequiredToolOutputsAction`
- B) `SubmitToolApprovalAction`
- C) `MCPApprovalAction`
- D) `ToolCallRequiresApproval`

<details>
<summary>Show Answer</summary>

**B) `SubmitToolApprovalAction`**

When an MCP tool requires approval, `run.RequiredAction` is a `SubmitToolApprovalAction` containing the list of pending tool calls. You submit a `List<ToolApproval>` with `Approved` or `Denied` results.

</details>

---

## Question 5

**Which property of `MCPToolDefinition` restricts which tools from the MCP server the agent can call?**

- A) `ToolFilter`
- B) `AllowedTools`
- C) `ToolWhitelist`
- D) `EnabledTools`

<details>
<summary>Show Answer</summary>

**B) `AllowedTools`**

`AllowedTools` is a `IList<string>` that limits which tools from the MCP server are available to the agent. Only tools in this list can be invoked.

</details>

---

## Question 6

**How do you authenticate with an MCP server that requires an API key?**

- A) Pass the key in `MCPToolDefinition` constructor
- B) Use `ToolResources.McpToolResources` with `MCPToolResource` headers
- C) Set an environment variable
- D) Use `DefaultAzureCredential`

<details>
<summary>Show Answer</summary>

**B) Use `ToolResources.McpToolResources` with `MCPToolResource` headers**

```csharp
ToolResources toolResources = new()
{
    McpToolResources = new List<MCPToolResource>
    {
        new MCPToolResource("server-label",
            new Dictionary<string, string>
            {
                ["Authorization"] = "Bearer my-key"
            })
    }
};
```

The `serverLabel` in `MCPToolResource` must match the `serverLabel` in `MCPToolDefinition`.

</details>

---

## Question 7

**An orchestrator agent has three connected sub-agents: Writer, Reviewer, and Publisher. Which design pattern has the orchestrator call them in sequence (Writer → Reviewer → Publisher)?**

- A) Fan-Out
- B) Pipeline
- C) Expert Panel
- D) Map-Reduce

<details>
<summary>Show Answer</summary>

**B) Pipeline**

A Pipeline pattern chains sub-agents in sequence, where each receives the output of the previous one. The orchestrator's instructions direct the flow: write first, then review, then publish.

</details>

---

## Score Guide

| Score | Assessment |
|-------|------------|
| 7/7 | Excellent — ready for enterprise patterns |
| 5-6/7 | Good — review MCP approval flows |
| 3-4/7 | Fair — revisit both connected agents and MCP units |
| 0-2/7 | Review Module 8 before proceeding |

---

## Next Module

[Module 9: Enterprise Patterns →](../Module-9-Enterprise-Patterns/README.md)

# Unit 2: Streaming with Functions

## Introduction

When an agent calls functions during a streaming run, the stream pauses and emits a `RequiredActionUpdate`. Your code must execute the function and resume the stream using `SubmitToolOutputsToStreamAsync`.

> **Based on:** [Sample8_PersistentAgents_FunctionsWithStreaming](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample8_PersistentAgents_FunctionsWithStreaming.md)

---

## Flow Diagram

```
Stream starts
    │
    ▼ RunCreated → RunQueued → RunInProgress
    │
    ▼ [agent decides to call function]
    │
    ▼ RequiredActionUpdate (stream pauses)
    │
    ├── Your code: Execute function(s)
    ├── Your code: Build ToolOutput list
    │
    ▼ SubmitToolOutputsToStreamAsync (stream resumes)
    │
    ▼ MessageContentUpdate tokens...
    │
    ▼ RunCompleted
```

---

## Step 1: Define Functions and Create Agent

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using System.Text.Json;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

FunctionToolDefinition getUserFavoriteCityTool = new(
    name: "getUserFavoriteCity",
    description: "Gets the user's favorite city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },
        required = Array.Empty<string>()
    }));

FunctionToolDefinition getWeatherTool = new(
    name: "getWeatherAtLocation",
    description: "Gets the weather at a location.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new { type = "string", description = "City and state" }
        },
        required = new[] { "location" }
    }));

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StreamingFunctionAgent",
    instructions: "You are a weather bot. Use the provided functions.",
    tools: new List<ToolDefinition> { getUserFavoriteCityTool, getWeatherTool });

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    thread.Id, MessageRole.User,
    "What's the weather like in my favorite city?");
```

---

## Step 2: Stream with Function Handling

The key change is using an **outer loop** that replaces the stream source when tool outputs are submitted:

```csharp
// Helper to resolve function calls
static string Resolve(RequiredToolCall call)
{
    if (call is RequiredFunctionToolCall fn)
    {
        using var args = JsonDocument.Parse(fn.Arguments);
        return fn.Name switch
        {
            "getUserFavoriteCity" => "Seattle, WA",
            "getWeatherAtLocation" =>
                args.RootElement.GetProperty("location").GetString() switch
                {
                    "Seattle, WA" => "70°F and sunny",
                    _ => "55°F"
                },
            _ => "Unknown"
        };
    }
    return "";
}

// Start streaming
AsyncCollectionResult<StreamingUpdate> stream =
    client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id);

// Process the stream
do
{
    // Track if we need to continue with tool outputs
    List<ToolOutput> toolOutputs = null;
    string currentRunId = null;

    await foreach (StreamingUpdate update in stream)
    {
        switch (update)
        {
            case MessageContentUpdate content:
                Console.Write(content.Text);
                break;

            case RequiredActionUpdate actionUpdate:
                // Stream paused — agent wants to call functions
                currentRunId = actionUpdate.Value.Id;
                toolOutputs = new List<ToolOutput>();

                if (actionUpdate.Value.RequiredAction
                    is SubmitToolOutputsAction submitAction)
                {
                    foreach (var call in submitAction.ToolCalls)
                    {
                        string result = Resolve(call);
                        toolOutputs.Add(new ToolOutput(call.Id, result));
                    }
                }
                break;
        }
    }

    // If tool outputs were collected, submit and get a new stream
    if (toolOutputs?.Count > 0)
    {
        stream = client.Runs.SubmitToolOutputsToStreamAsync(
            thread.Id,
            currentRunId,
            toolOutputs);
    }
    else
    {
        break; // No more tool calls — we're done
    }
}
while (true);

Console.WriteLine();
```

---

## Key Differences from Polling

| Polling (Module 4) | Streaming |
|---------------------|-----------|
| `CreateRunAsync` | `CreateRunStreamingAsync` |
| `GetRunAsync` in a loop | `await foreach` over stream |
| `SubmitToolOutputsToRunAsync` | `SubmitToolOutputsToStreamAsync` |
| Returns `ThreadRun` | Returns new stream to iterate |
| `RequiresAction` status check | `RequiredActionUpdate` in stream |

### Critical Pattern: Stream Replacement

```csharp
// Polling: submit and keep polling the same run
run = await client.Runs.SubmitToolOutputsToRunAsync(threadId, runId, outputs);

// Streaming: submit and get a NEW stream to iterate
stream = client.Runs.SubmitToolOutputsToStreamAsync(threadId, runId, outputs);
```

---

## Handling Multiple Sequential Function Calls

The agent may call functions multiple times (e.g., `getUserFavoriteCity` → `getWeather`). The outer `do/while` loop handles this:

```
Iteration 1:
  Stream → RequiredActionUpdate (getUserFavoriteCity)
  Submit "Seattle, WA" → new stream

Iteration 2:
  Stream → RequiredActionUpdate (getWeatherAtLocation)
  Submit "70°F and sunny" → new stream

Iteration 3:
  Stream → MessageContentUpdate tokens → RunCompleted
  No tool outputs → break
```

---

## Complete Program

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using System.Text.Json;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Define tools
FunctionToolDefinition getUserFavoriteCityTool = new(
    name: "getUserFavoriteCity",
    description: "Gets the user's favorite city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object", properties = new { }, required = Array.Empty<string>()
    }));

FunctionToolDefinition getWeatherTool = new(
    name: "getWeatherAtLocation",
    description: "Gets the weather at a location.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { location = new { type = "string", description = "City" } },
        required = new[] { "location" }
    }));

// Create agent
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "StreamingFunctionAgent",
    instructions: "You are a weather bot.",
    tools: new List<ToolDefinition> { getUserFavoriteCityTool, getWeatherTool });

// Create thread + message
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What's the weather like in my favorite city?");

// Stream with function handling
var stream = client.Runs.CreateRunStreamingAsync(thread.Id, agent.Id);
do
{
    List<ToolOutput> toolOutputs = null;
    string runId = null;

    await foreach (StreamingUpdate update in stream)
    {
        if (update is MessageContentUpdate c)
            Console.Write(c.Text);
        else if (update is RequiredActionUpdate action)
        {
            runId = action.Value.Id;
            toolOutputs = new();
            if (action.Value.RequiredAction is SubmitToolOutputsAction submit)
                foreach (var call in submit.ToolCalls)
                    toolOutputs.Add(new ToolOutput(call.Id, Resolve(call)));
        }
    }

    if (toolOutputs?.Count > 0)
        stream = client.Runs.SubmitToolOutputsToStreamAsync(thread.Id, runId, toolOutputs);
    else
        break;
}
while (true);

Console.WriteLine();

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);

static string Resolve(RequiredToolCall call)
{
    if (call is RequiredFunctionToolCall fn)
    {
        using var args = JsonDocument.Parse(fn.Arguments);
        return fn.Name switch
        {
            "getUserFavoriteCity" => "Seattle, WA",
            "getWeatherAtLocation" =>
                args.RootElement.GetProperty("location").GetString() == "Seattle, WA"
                    ? "70°F and sunny" : "55°F",
            _ => "Unknown"
        };
    }
    return "";
}
```

---

## Next Unit

[Knowledge Check →](3-knowledge-check.md)

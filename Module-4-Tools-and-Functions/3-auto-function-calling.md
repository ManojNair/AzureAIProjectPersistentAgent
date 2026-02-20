# Unit 3: Auto Function Calling

## Introduction

In Unit 1, you manually handled `RequiresAction` and submitted tool outputs. With **Auto Function Calling**, the SDK handles this loop automatically — you provide a dictionary of function delegates, and the streaming infrastructure calls them for you.

> **Based on:** [Sample30_PersistentAgents_AutoFunctionCalls](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample30_PersistentAgents_AutoFunctionCalls.md)

---

## How Auto Function Calling Works

```
┌───────────────────────────────────────────────────┐
│  SDK Streaming Loop (Automatic)                   │
│                                                   │
│  1. Stream begins                                 │
│  2. Model requests function call                  │
│  3. SDK looks up delegate in your dictionary      │
│  4. SDK calls the delegate with parsed arguments  │
│  5. SDK submits tool output back to stream        │
│  6. Stream continues (repeat if more calls)       │
│  7. Final response arrives                        │
└───────────────────────────────────────────────────┘
```

You never write a `RequiresAction` handler — the SDK does it all.

---

## Step 1: Define Functions and Delegate Map

```csharp
// Define tool schemas (same as local function calling)
FunctionToolDefinition getUserFavoriteCityTool = new(
    name: "getUserFavoriteCity",
    description: "Gets the user's favorite city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },
        required = Array.Empty<string>()
    })
);

FunctionToolDefinition getCityNicknameTool = new(
    name: "getCityNickname",
    description: "Gets the nickname of a city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new { type = "string", description = "City and state" }
        },
        required = new[] { "location" }
    })
);

FunctionToolDefinition getWeatherAtLocationTool = new(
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
    })
);

// Create the delegate dictionary
Dictionary<string, Delegate> toolDelegates = new()
{
    ["getUserFavoriteCity"] = () => "Seattle, WA",

    ["getCityNickname"] = (string location) =>
        location switch
        {
            "Seattle, WA" => "The Emerald City",
            "New York City, NY" => "The Big Apple",
            _ => $"Unknown nickname for {location}"
        },

    ["getWeatherAtLocation"] = (string location) =>
        location switch
        {
            "Seattle, WA" => "70°F and sunny",
            "New York City, NY" => "65°F and cloudy",
            _ => $"55°F in {location}"
        },
};
```

### Delegate Signature Rules

| Pattern | Example |
|---------|---------|
| No parameters | `() => "Seattle, WA"` |
| Single parameter | `(string location) => ...` |
| Multiple parameters | `(string city, string unit) => ...` |
| Async | `async (string location) => await LookupAsync(location)` |

Parameter names in the delegate **must match** the JSON Schema property names.

---

## Step 2: Create Agent and Thread

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "AutoFunctionAgent",
    instructions: "You are a weather bot. Use the provided functions.",
    tools: new List<ToolDefinition>
    {
        getUserFavoriteCityTool,
        getCityNicknameTool,
        getWeatherAtLocationTool
    }
);

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What's the weather like in my favorite city?");
```

---

## Step 3: Stream with Auto Function Calls

Pass `AutoFunctionCallOptions` in the streaming options:

```csharp
// Configure auto function calling
AutoFunctionCallOptions autoFunctionOptions = new(toolDelegates);

// Stream with auto function calling
await foreach (StreamingUpdate update in
    client.Runs.CreateRunStreamingAsync(
        thread.Id,
        agent.Id,
        new CreateRunStreamingOptions
        {
            AutoFunctionCallOptions = autoFunctionOptions
        }))
{
    // Only handle text output — function calls are automatic!
    if (update is MessageContentUpdate contentUpdate)
    {
        Console.Write(contentUpdate.Text);
    }
}

Console.WriteLine(); // Final newline
```

That's it! No `RequiresAction` handling, no `SubmitToolOutputs` — the SDK manages the entire function call cycle.

---

## Comparison: Manual vs. Auto Function Calling

### Manual (Unit 1 approach)

```csharp
// ~30 lines of RequiresAction handling
do
{
    await Task.Delay(500);
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);

    if (run.Status == RunStatus.RequiresAction
        && run.RequiredAction is SubmitToolOutputsAction submitAction)
    {
        List<ToolOutput> toolOutputs = new();
        foreach (RequiredToolCall toolCall in submitAction.ToolCalls)
        {
            toolOutputs.Add(new ToolOutput(
                toolCall.Id, GetResolvedToolOutput(toolCall)));
        }
        run = await client.Runs.SubmitToolOutputsToRunAsync(
            thread.Id, run.Id, toolOutputs);
    }
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress
    || run.Status == RunStatus.RequiresAction);
```

### Auto (This approach)

```csharp
// ~10 lines total
AutoFunctionCallOptions autoOpts = new(toolDelegates);
await foreach (var update in client.Runs.CreateRunStreamingAsync(
    thread.Id, agent.Id,
    new CreateRunStreamingOptions { AutoFunctionCallOptions = autoOpts }))
{
    if (update is MessageContentUpdate c) Console.Write(c.Text);
}
```

---

## When to Use Each Approach

| Scenario | Recommended |
|----------|-------------|
| Simple function calling | **Auto** — less boilerplate |
| Need custom error handling per function | **Manual** — full control |
| Streaming required | **Auto** — built into streaming |
| Non-streaming (polling) | **Manual** — auto requires streaming |
| Complex multi-step validation | **Manual** — inspect each call |
| Rapid prototyping | **Auto** — fastest to implement |

> **Important:** Auto Function Calling only works with **streaming** (`CreateRunStreamingAsync`). For non-streaming runs, use manual function handling.

---

## Complete Program

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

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

FunctionToolDefinition getCityNicknameTool = new(
    name: "getCityNickname",
    description: "Gets the nickname of a city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { location = new { type = "string", description = "City" } },
        required = new[] { "location" }
    }));

FunctionToolDefinition getWeatherAtLocationTool = new(
    name: "getWeatherAtLocation",
    description: "Gets the weather at a location.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { location = new { type = "string", description = "City" } },
        required = new[] { "location" }
    }));

// Delegate map
Dictionary<string, Delegate> toolDelegates = new()
{
    ["getUserFavoriteCity"] = () => "Seattle, WA",
    ["getCityNickname"] = (string location) => location == "Seattle, WA" ? "The Emerald City" : "Unknown",
    ["getWeatherAtLocation"] = (string location) => location == "Seattle, WA" ? "70°F and sunny" : "55°F",
};

// Create agent and thread
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini", name: "AutoFunctionAgent",
    instructions: "You are a weather bot.",
    tools: new List<ToolDefinition> { getUserFavoriteCityTool, getCityNicknameTool, getWeatherAtLocationTool });

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(thread.Id, MessageRole.User,
    "What's the weather like in my favorite city?");

// Stream with auto function calling
await foreach (StreamingUpdate update in client.Runs.CreateRunStreamingAsync(
    thread.Id, agent.Id,
    new CreateRunStreamingOptions { AutoFunctionCallOptions = new(toolDelegates) }))
{
    if (update is MessageContentUpdate contentUpdate)
        Console.Write(contentUpdate.Text);
}
Console.WriteLine();

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Next Unit

[Exercise: Weather Bot →](4-exercise.md)

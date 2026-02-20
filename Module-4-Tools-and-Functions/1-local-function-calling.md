# Unit 1: Local Function Calling

## Introduction

The core power of Persistent Agents comes from **function calling** — allowing the model to invoke real C# code in your application. The agent decides *when* to call a function and supplies the arguments; your code executes the function and returns the result.

> **Based on:** [Sample7_PersistentAgents_Functions](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample7_PersistentAgents_Functions.md)

---

## How Function Calling Works

```
┌──────────┐   message   ┌───────────┐   RequiresAction   ┌──────────┐
│  Your    │ ──────────► │  Agent    │ ────────────────►  │  Your    │
│  Code    │             │  (Server) │                     │  Code    │
│          │ ◄────────── │           │ ◄──────────────────│          │
│          │   response  │           │   SubmitToolOutputs │          │
└──────────┘             └───────────┘                     └──────────┘
```

1. You **define** the function schema (name, description, parameters)
2. You **register** the tools when creating the agent
3. The agent decides it needs to call a function → run status becomes `RequiresAction`
4. Your code **executes** the function with the provided arguments
5. You **submit** the output back, and the run continues

---

## Step 1: Define Function Schemas

Each function is described with a `FunctionToolDefinition`:

```csharp
// Define function schemas that the agent can call
FunctionToolDefinition getUserFavoriteCityTool = new(
    name: "getUserFavoriteCity",
    description: "Gets the user's favorite city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },   // no parameters needed
        required = Array.Empty<string>()
    })
);

FunctionToolDefinition getCityNicknameTool = new(
    name: "getCityNickname",
    description: "Gets the nickname of a city, e.g. 'NYC' for 'New York City'.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new
            {
                type = "string",
                description = "The city and state, e.g. San Francisco, CA"
            }
        },
        required = new[] { "location" }
    })
);

FunctionToolDefinition getWeatherAtLocationTool = new(
    name: "getWeatherAtLocation",
    description = "Gets the weather at a location.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new
            {
                type = "string",
                description = "The city and state, e.g. San Francisco, CA"
            }
        },
        required = new[] { "location" }
    })
);
```

### Key Points

| Property | Purpose |
|----------|---------|
| `name` | Unique identifier the model uses to call the function |
| `description` | Helps the model decide *when* to use this function |
| `parameters` | JSON Schema describing input parameters |
| `required` | Array of parameter names that must be provided |

> **Tip:** Write clear, descriptive `description` values. The model uses them to decide when to invoke each function.

---

## Step 2: Create the Agent with Tools

Pass the tool definitions as a list when creating the agent:

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "FunctionCallingAgent",
    instructions: "You are a weather bot. Use the provided functions to help "
                + "the user with their request. Customize your responses to "
                + "the user's preferences as much as possible.",
    tools: new List<ToolDefinition>
    {
        getUserFavoriteCityTool,
        getCityNicknameTool,
        getWeatherAtLocationTool
    }
);
```

---

## Step 3: Implement the Helper to Resolve Outputs

Create a helper method that maps function names to actual logic:

```csharp
private static string GetResolvedToolOutput(
    RequiredToolCall toolCall)
{
    if (toolCall is RequiredFunctionToolCall functionToolCall)
    {
        // Parse arguments from JSON
        using JsonDocument argumentsJson =
            JsonDocument.Parse(functionToolCall.Arguments);

        switch (functionToolCall.Name)
        {
            case "getUserFavoriteCity":
                return "Seattle, WA";

            case "getCityNickname":
            {
                string location = argumentsJson.RootElement
                    .GetProperty("location").GetString();
                return location switch
                {
                    "Seattle, WA" => "The Emerald City",
                    "New York City, NY" => "The Big Apple",
                    _ => $"Unknown nickname for {location}"
                };
            }

            case "getWeatherAtLocation":
            {
                string location = argumentsJson.RootElement
                    .GetProperty("location").GetString();
                return location switch
                {
                    "Seattle, WA" => "70°F and sunny",
                    "New York City, NY" => "65°F and cloudy",
                    _ => $"55°F in {location}"
                };
            }

            default:
                return $"Unknown function: {functionToolCall.Name}";
        }
    }
    return string.Empty;
}
```

---

## Step 4: Handle RequiresAction in the Polling Loop

The critical part — detect `RequiresAction`, execute each function, and submit results:

```csharp
// Create thread, add message, start run
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What's the weather like in my favorite city?");

ThreadRun run = await client.Runs.CreateRunAsync(
    thread.Id,
    agent.Id);

// Poll until terminal state
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);

    // Handle function calls
    if (run.Status == RunStatus.RequiresAction
        && run.RequiredAction is SubmitToolOutputsAction submitAction)
    {
        List<ToolOutput> toolOutputs = new();

        foreach (RequiredToolCall toolCall in submitAction.ToolCalls)
        {
            string output = GetResolvedToolOutput(toolCall);
            toolOutputs.Add(new ToolOutput(toolCall.Id, output));
        }

        // Submit all tool outputs at once
        run = await client.Runs.SubmitToolOutputsToRunAsync(
            thread.Id,
            run.Id,
            toolOutputs);
    }
}
while (run.Status == RunStatus.Queued
    || run.Status == RunStatus.InProgress
    || run.Status == RunStatus.RequiresAction);
```

### Understanding the Flow

1. **`RequiresAction`** — the run pauses because the model wants to call functions
2. **`SubmitToolOutputsAction`** — contains the list of `ToolCalls` the model wants
3. Each `RequiredToolCall` includes:
   - `Id` — correlation ID for the tool output
   - `Name` — function name
   - `Arguments` — JSON string of parameters
4. **`SubmitToolOutputsToRunAsync`** — sends results back and resumes the run
5. The loop may hit `RequiresAction` **multiple times** (chained function calls)

---

## Step 5: Read the Final Response

```csharp
// Read response messages
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage message in messages)
{
    Console.Write($"[{message.Role}]: ");
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent textContent)
        {
            Console.WriteLine(textContent.Text);
        }
    }
}

// Expected output:
// [assistant]: The weather in Seattle, WA (also known as "The Emerald City")
//              is currently 70°F and sunny. Enjoy the beautiful weather! ☀️
// [user]: What's the weather like in my favorite city?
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

// 1. Define tools
FunctionToolDefinition getUserFavoriteCityTool = new(
    name: "getUserFavoriteCity",
    description: "Gets the user's favorite city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },
        required = Array.Empty<string>()
    }));

FunctionToolDefinition getCityNicknameTool = new(
    name: "getCityNickname",
    description: "Gets the nickname of a city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new { type = "string", description = "The city and state" }
        },
        required = new[] { "location" }
    }));

FunctionToolDefinition getWeatherAtLocationTool = new(
    name: "getWeatherAtLocation",
    description: "Gets the weather at a location.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            location = new { type = "string", description = "The city and state" }
        },
        required = new[] { "location" }
    }));

// 2. Create agent with tools
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "WeatherBot",
    instructions: "You are a weather bot. Use the provided functions.",
    tools: new List<ToolDefinition>
    {
        getUserFavoriteCityTool, getCityNicknameTool, getWeatherAtLocationTool
    });

// 3. Create thread and send message
PersistentAgentThread thread = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    thread.Id, MessageRole.User, "What's the weather like in my favorite city?");

// 4. Run with function handling loop
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);
do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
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

// 5. Print results
Pageable<PersistentThreadMessage> messages = client.Messages.GetMessages(thread.Id);
foreach (PersistentThreadMessage message in messages)
{
    Console.Write($"[{message.Role}]: ");
    foreach (MessageContent content in message.ContentItems)
    {
        if (content is MessageTextContent text) Console.WriteLine(text.Text);
    }
}

// 6. Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);

// Helper
static string GetResolvedToolOutput(RequiredToolCall toolCall)
{
    if (toolCall is RequiredFunctionToolCall fn)
    {
        using var args = JsonDocument.Parse(fn.Arguments);
        return fn.Name switch
        {
            "getUserFavoriteCity" => "Seattle, WA",
            "getCityNickname" => args.RootElement.GetProperty("location").GetString() switch
            {
                "Seattle, WA" => "The Emerald City",
                _ => "Unknown"
            },
            "getWeatherAtLocation" => args.RootElement.GetProperty("location").GetString() switch
            {
                "Seattle, WA" => "70°F and sunny",
                _ => "55°F"
            },
            _ => "Unknown function"
        };
    }
    return string.Empty;
}
```

---

## Key Takeaways

| Concept | Detail |
|---------|--------|
| `FunctionToolDefinition` | Describes the function schema (name, description, JSON Schema parameters) |
| `RequiresAction` | Run status when the model wants to call your functions |
| `SubmitToolOutputsAction` | Contains `ToolCalls` with function names and JSON arguments |
| `SubmitToolOutputsToRunAsync` | Returns results and resumes the run |
| Multiple calls | The model may chain several function calls in one turn |
| Arguments | Always JSON — parse with `JsonDocument` |

---

## Next Unit

[Azure Functions Integration →](2-azure-functions.md)

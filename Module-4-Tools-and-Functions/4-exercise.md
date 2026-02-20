# Unit 4: Exercise — Build a Weather Bot

## Challenge

Build a Persistent Agent that serves as a weather information bot. The agent should chain multiple function calls to answer a user's question about weather in their favorite city.

**Estimated time:** 20 minutes

---

## Requirements

1. Define **three** function tools:
   - `getUserLocation` — returns the user's current city (no parameters)
   - `getTemperature` — takes a `city` parameter, returns a temperature string
   - `getClothingAdvice` — takes `city` and `temperature` parameters, returns clothing advice

2. Create an agent with these tools and the instruction: *"You are a helpful assistant that provides weather info and clothing advice."*

3. Send the message: *"What should I wear today based on the weather?"*

4. The agent should chain the calls: `getUserLocation` → `getTemperature` → `getClothingAdvice`

5. Implement using **both** approaches:
   - **Part A:** Manual `RequiresAction` handling (polling)
   - **Part B:** Auto Function Calling (streaming)

6. Clean up all resources after completion

---

## Starter Code

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using System.Text.Json;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// TODO: Define three FunctionToolDefinitions
// - getUserLocation (no params)
// - getTemperature (city: string)
// - getClothingAdvice (city: string, temperature: string)

// TODO: Create agent with the tools

// TODO: Part A — Manual function calling with polling

// TODO: Part B — Auto function calling with streaming

// TODO: Cleanup
```

---

## Hints

<details>
<summary>Hint 1: Function definitions</summary>

```csharp
FunctionToolDefinition getUserLocationTool = new(
    name: "getUserLocation",
    description: "Gets the user's current city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },
        required = Array.Empty<string>()
    })
);
```

For `getClothingAdvice`, you need **two** properties in the schema:
```csharp
properties = new
{
    city = new { type = "string", description = "The city name" },
    temperature = new { type = "string", description = "Current temperature" }
},
required = new[] { "city", "temperature" }
```
</details>

<details>
<summary>Hint 2: Multiple RequiresAction rounds</summary>

The agent will call functions in sequence, so your `RequiresAction` handler may be invoked **multiple times**:
1. First: `getUserLocation` → "Portland, OR"
2. Second: `getTemperature("Portland, OR")` → "58°F and rainy"
3. Third: `getClothingAdvice("Portland, OR", "58°F and rainy")` → "Wear a waterproof jacket and layers"

Make sure your `while` loop includes `RunStatus.RequiresAction`.
</details>

<details>
<summary>Hint 3: Auto function delegates</summary>

For auto calling, each delegate's parameter names must match the JSON Schema property names:

```csharp
Dictionary<string, Delegate> delegates = new()
{
    ["getUserLocation"] = () => "Portland, OR",
    ["getTemperature"] = (string city) => city switch { ... },
    ["getClothingAdvice"] = (string city, string temperature) => ...
};
```
</details>

---

## Solution

<details>
<summary>Click to reveal the complete solution</summary>

```csharp
using Azure;
using Azure.AI.Agents.Persistent;
using Azure.Identity;
using System.Text.Json;

string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// ──────────────────────────────────────────
// Define Tools
// ──────────────────────────────────────────
FunctionToolDefinition getUserLocationTool = new(
    name: "getUserLocation",
    description: "Gets the user's current city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new { },
        required = Array.Empty<string>()
    }));

FunctionToolDefinition getTemperatureTool = new(
    name: "getTemperature",
    description: "Gets the current temperature in a city.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            city = new { type = "string", description = "The city name" }
        },
        required = new[] { "city" }
    }));

FunctionToolDefinition getClothingAdviceTool = new(
    name: "getClothingAdvice",
    description: "Gets clothing advice based on city and temperature.",
    parameters: BinaryData.FromObjectAsJson(new
    {
        type = "object",
        properties = new
        {
            city = new { type = "string", description = "The city name" },
            temperature = new { type = "string", description = "Current temperature" }
        },
        required = new[] { "city", "temperature" }
    }));

var tools = new List<ToolDefinition>
{
    getUserLocationTool, getTemperatureTool, getClothingAdviceTool
};

// ──────────────────────────────────────────
// Helper: Resolve function calls
// ──────────────────────────────────────────
static string Resolve(RequiredToolCall toolCall)
{
    if (toolCall is RequiredFunctionToolCall fn)
    {
        using var args = JsonDocument.Parse(fn.Arguments);
        return fn.Name switch
        {
            "getUserLocation" => "Portland, OR",
            "getTemperature" =>
            {
                string city = args.RootElement.GetProperty("city").GetString();
                return city switch
                {
                    "Portland, OR" => "58°F and rainy",
                    "Phoenix, AZ" => "105°F and sunny",
                    _ => "72°F"
                };
            },
            "getClothingAdvice" =>
            {
                string city = args.RootElement.GetProperty("city").GetString();
                string temp = args.RootElement.GetProperty("temperature").GetString();
                if (temp.Contains("rainy"))
                    return $"In {city} with {temp}: wear a waterproof jacket and layers.";
                if (temp.Contains("105"))
                    return $"In {city} with {temp}: wear light, breathable clothing and sunscreen.";
                return $"In {city} with {temp}: dress comfortably.";
            },
            _ => "Unknown function"
        };
    }
    return string.Empty;
}

// ──────────────────────────────────────────
// PART A: Manual Function Calling
// ──────────────────────────────────────────
Console.WriteLine("=== Part A: Manual Function Calling ===\n");

PersistentAgent agentA = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "WeatherBotManual",
    instructions: "You are a helpful assistant that provides weather info and clothing advice.",
    tools: tools);

PersistentAgentThread threadA = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    threadA.Id, MessageRole.User,
    "What should I wear today based on the weather?");

ThreadRun runA = await client.Runs.CreateRunAsync(threadA.Id, agentA.Id);

do
{
    await Task.Delay(500);
    runA = await client.Runs.GetRunAsync(threadA.Id, runA.Id);

    if (runA.Status == RunStatus.RequiresAction
        && runA.RequiredAction is SubmitToolOutputsAction submitAction)
    {
        List<ToolOutput> outputs = new();
        foreach (var call in submitAction.ToolCalls)
        {
            outputs.Add(new ToolOutput(call.Id, Resolve(call)));
        }
        runA = await client.Runs.SubmitToolOutputsToRunAsync(
            threadA.Id, runA.Id, outputs);
    }
}
while (runA.Status == RunStatus.Queued
    || runA.Status == RunStatus.InProgress
    || runA.Status == RunStatus.RequiresAction);

// Print result
foreach (PersistentThreadMessage msg in client.Messages.GetMessages(threadA.Id))
{
    if (msg.Role == MessageRole.Agent)
    {
        foreach (MessageContent c in msg.ContentItems)
        {
            if (c is MessageTextContent t) Console.WriteLine(t.Text);
        }
        break; // Only latest assistant message
    }
}

// Cleanup A
await client.Threads.DeleteThreadAsync(threadA.Id);
await client.Administration.DeleteAgentAsync(agentA.Id);

// ──────────────────────────────────────────
// PART B: Auto Function Calling
// ──────────────────────────────────────────
Console.WriteLine("\n=== Part B: Auto Function Calling ===\n");

Dictionary<string, Delegate> delegates = new()
{
    ["getUserLocation"] = () => "Portland, OR",
    ["getTemperature"] = (string city) => city switch
    {
        "Portland, OR" => "58°F and rainy",
        "Phoenix, AZ" => "105°F and sunny",
        _ => "72°F"
    },
    ["getClothingAdvice"] = (string city, string temperature) =>
    {
        if (temperature.Contains("rainy"))
            return $"In {city}: waterproof jacket and layers.";
        if (temperature.Contains("105"))
            return $"In {city}: light clothing and sunscreen.";
        return $"In {city}: dress comfortably.";
    }
};

PersistentAgent agentB = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "WeatherBotAuto",
    instructions: "You are a helpful assistant that provides weather info and clothing advice.",
    tools: tools);

PersistentAgentThread threadB = await client.Threads.CreateThreadAsync();
await client.Messages.CreateMessageAsync(
    threadB.Id, MessageRole.User,
    "What should I wear today based on the weather?");

await foreach (StreamingUpdate update in client.Runs.CreateRunStreamingAsync(
    threadB.Id, agentB.Id,
    new CreateRunStreamingOptions
    {
        AutoFunctionCallOptions = new(delegates)
    }))
{
    if (update is MessageContentUpdate contentUpdate)
    {
        Console.Write(contentUpdate.Text);
    }
}
Console.WriteLine();

// Cleanup B
await client.Threads.DeleteThreadAsync(threadB.Id);
await client.Administration.DeleteAgentAsync(agentB.Id);
```

</details>

---

## Self-Assessment

After completing this exercise, verify:

- [ ] All three functions are defined with correct JSON Schema
- [ ] Part A correctly handles multiple `RequiresAction` rounds
- [ ] Part B uses `AutoFunctionCallOptions` with a delegate dictionary
- [ ] Both approaches produce similar output
- [ ] All agents and threads are cleaned up

---

## Module Summary

In this module, you learned:

| Topic | Key Takeaway |
|-------|-------------|
| Local Functions | Define `FunctionToolDefinition`, handle `RequiresAction`, submit `ToolOutput` |
| Azure Functions | Use `AzureFunctionToolDefinition` with queue bindings — service handles invocation |
| Auto Calling | Provide a delegate dictionary + streaming — SDK handles everything |
| Choosing | Auto for simplicity, Manual for control, Azure for heavy/serverless workloads |

---

## Next Module

[Module 5: File Search & RAG →](../Module-5-File-Search-and-RAG/README.md)

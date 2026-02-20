# Unit 2: OpenAPI Tools

## Introduction

**OpenAPI tools** let agents call any REST API described by an OpenAPI (Swagger) specification. The agent reads the spec, decides which endpoint to call, and the service invokes the API — no local function handling required.

> **Based on:** [Sample13_PersistentAgents_OpenAPI](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample13_PersistentAgents_OpenAPI.md)

---

## How It Works

```
┌──────────┐          ┌──────────┐          ┌──────────────┐
│  Agent   │  reads   │  OpenAPI │  calls   │  REST API    │
│          │ ───────► │  Spec    │ ───────► │  (external)  │
│          │          │  (JSON)  │          │              │
│          │ ◄─────── │          │ ◄─────── │              │
│          │ response │          │ result   │              │
└──────────┘          └──────────┘          └──────────────┘
```

The agent service:
1. Reads the OpenAPI spec to understand available endpoints
2. Chooses which endpoint to call based on the user's question
3. Constructs the HTTP request with parameters
4. Makes the API call and processes the response
5. Incorporates the result into its answer

---

## Step 1: Prepare the OpenAPI Specification

Create or reference an OpenAPI spec JSON file:

```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "Weather API",
    "version": "1.0.0"
  },
  "servers": [
    { "url": "https://api.weather.example.com" }
  ],
  "paths": {
    "/weather": {
      "get": {
        "operationId": "getWeather",
        "summary": "Get current weather for a city",
        "parameters": [
          {
            "name": "city",
            "in": "query",
            "required": true,
            "schema": { "type": "string" },
            "description": "City name"
          }
        ],
        "responses": {
          "200": {
            "description": "Weather data",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "temperature": { "type": "number" },
                    "condition": { "type": "string" }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

---

## Step 2: Define the OpenAPI Tool

```csharp
string endpoint = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_ENDPOINT");
PersistentAgentsClient client = new(new Uri(endpoint), new DefaultAzureCredential());

// Load OpenAPI spec from file
BinaryData openApiSpec = BinaryData.FromBytes(
    await File.ReadAllBytesAsync("weather_api_spec.json"));

// Define the OpenAPI tool with anonymous authentication
OpenApiToolDefinition openApiTool = new(
    name: "weather_api",
    description: "Get weather information for any city.",
    spec: openApiSpec,
    auth: new OpenApiAnonymousAuthDetails(),
    defaultParams: null);
```

### Authentication Options

| Auth Type | Class | Use Case |
|-----------|-------|----------|
| Anonymous | `OpenApiAnonymousAuthDetails` | Public APIs, no auth needed |
| Connection-based | Use connection resource | APIs requiring keys or OAuth |

---

## Step 3: Create Agent and Run

```csharp
PersistentAgent agent = await client.Administration.CreateAgentAsync(
    model: "gpt-4o-mini",
    name: "OpenAPIAgent",
    instructions: "You are a helpful assistant. Use the weather API to answer weather questions.",
    tools: new List<ToolDefinition> { openApiTool });

PersistentAgentThread thread = await client.Threads.CreateThreadAsync();

await client.Messages.CreateMessageAsync(
    thread.Id,
    MessageRole.User,
    "What's the weather like in London?");

// Run — no RequiresAction handling needed (server-side)
ThreadRun run = await client.Runs.CreateRunAsync(thread.Id, agent.Id);

do
{
    await Task.Delay(TimeSpan.FromMilliseconds(500));
    run = await client.Runs.GetRunAsync(thread.Id, run.Id);
}
while (run.Status == RunStatus.Queued || run.Status == RunStatus.InProgress);
```

---

## Step 4: Read Response

```csharp
Pageable<PersistentThreadMessage> messages =
    client.Messages.GetMessages(thread.Id);

foreach (PersistentThreadMessage message in messages)
{
    if (message.Role == MessageRole.Agent)
    {
        foreach (MessageContent content in message.ContentItems)
        {
            if (content is MessageTextContent text)
                Console.WriteLine(text.Text);
        }
    }
}

// Cleanup
await client.Threads.DeleteThreadAsync(thread.Id);
await client.Administration.DeleteAgentAsync(agent.Id);
```

---

## Using Default Parameters

You can provide default parameter values that are always sent:

```csharp
// Default params as JSON
BinaryData defaultParams = BinaryData.FromObjectAsJson(new
{
    units = "metric",
    language = "en"
});

OpenApiToolDefinition openApiTool = new(
    name: "weather_api",
    description: "Get weather info.",
    spec: openApiSpec,
    auth: new OpenApiAnonymousAuthDetails(),
    defaultParams: defaultParams);
```

---

## OpenAPI vs. Local Functions Comparison

| Aspect | OpenAPI Tools | Local Functions |
|--------|---------------|-----------------|
| Execution | Server-side HTTP call | In your process |
| Auth handling | Built-in (anonymous, connection) | Manual |
| API changes | Update spec file | Update code |
| Error handling | Service manages | You manage |
| `RequiresAction` | No | Yes |
| Debugging | Limited visibility | Full control |
| Best for | Existing REST APIs with specs | Custom logic |

---

## Best Practices

| Practice | Why |
|----------|-----|
| Use descriptive `operationId` values | Helps the agent choose the right endpoint |
| Include parameter descriptions | Improves parameter selection accuracy |
| Keep specs focused | Don't include your entire API — only relevant endpoints |
| Test APIs independently first | Ensures the agent gets valid responses |
| Use `defaultParams` for constants | Reduces the agent's decision space |

---

## Next Unit

[Azure AI Search →](3-azure-ai-search.md)

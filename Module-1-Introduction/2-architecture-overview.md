# Unit 2: Architecture Overview

## SDK Structure

The Azure.AI.Agents.Persistent SDK is organized around a central client with specialized sub-clients for each resource type.

### The Client Hierarchy

```
PersistentAgentsClient (root client)
│
├── .Administration    → Agent CRUD operations
│     CreateAgent / GetAgent / DeleteAgent
│
├── .Threads           → Thread management
│     CreateThread / GetThread / DeleteThread
│
├── .Messages          → Message operations
│     CreateMessage / GetMessages
│
├── .Runs              → Run execution
│     CreateRun / GetRun / CreateRunStreaming
│     SubmitToolOutputsToRun
│
├── .Files             → File upload/download
│     UploadFile / GetFile / DeleteFile
│
└── .VectorStores      → Vector store management
      CreateVectorStore / DeleteVectorStore
```

### Creating the Root Client

Every interaction starts with creating a `PersistentAgentsClient`:

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());
```

The `DefaultAzureCredential` provides seamless authentication across local development (Visual Studio, Azure CLI) and production (Managed Identity).

---

## Core Data Flow

The typical flow for any persistent agent interaction follows this pattern:

```
1. CREATE AGENT          2. CREATE THREAD         3. ADD MESSAGE
   ┌────────────┐          ┌────────────┐          ┌────────────┐
   │ Model      │          │ Thread ID  │          │ Role: User │
   │ Name       │ ───►     │            │ ───►     │ Content    │
   │ Instructions│          │            │          │ Attachments│
   │ Tools      │          │            │          │            │
   └────────────┘          └────────────┘          └────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
   Agent stored            Thread stored           Message stored
   in Azure                in Azure                in Azure

4. CREATE RUN             5. POLL STATUS           6. GET MESSAGES
   ┌────────────┐          ┌────────────┐          ┌────────────┐
   │ Thread ID  │          │ Queued     │          │ Agent      │
   │ Agent ID   │ ───►     │ InProgress │ ───►     │ response   │
   │ Add'l      │          │ Completed  │          │ messages   │
   │ Instructions│          │            │          │            │
   └────────────┘          └────────────┘          └────────────┘
```

---

## Key Namespaces and Types

### Core Types

| Type | Purpose |
|------|---------|
| `PersistentAgentsClient` | Root client for all operations |
| `PersistentAgent` | Represents a stored agent with model, instructions, and tools |
| `PersistentAgentThread` | A conversation thread that stores messages |
| `PersistentThreadMessage` | A single message within a thread |
| `ThreadRun` | An execution of an agent against a thread |
| `RunStatus` | Status enum: `Queued`, `InProgress`, `Completed`, `Failed`, `RequiresAction` |

### Tool Types

| Type | Purpose |
|------|---------|
| `ToolDefinition` | Base class for all tool definitions |
| `CodeInterpreterToolDefinition` | Enables code execution (Python sandbox) |
| `FileSearchToolDefinition` | Enables file/vector store search |
| `FunctionToolDefinition` | Defines a local function the agent can call |
| `OpenApiToolDefinition` | Connects to an OpenAPI-spec service |
| `AzureFunctionToolDefinition` | Connects to Azure Functions |
| `BingGroundingToolDefinition` | Enables Bing web search |
| `ConnectedAgentToolDefinition` | Uses another agent as a sub-tool |
| `MCPToolDefinition` | Model Context Protocol tool integration |
| `DeepResearchToolDefinition` | Deep research with web browsing |

### Resource Types

| Type | Purpose |
|------|---------|
| `PersistentAgentFileInfo` | Metadata for an uploaded file |
| `PersistentAgentsVectorStore` | A vector store for file search |
| `ToolResources` | Container for tool-specific resources |
| `MessageAttachment` | File attachment on a message |

---

## Authentication Model

The SDK uses Azure Identity for authentication. In production, prefer **Managed Identity**:

```csharp
// Development: uses Visual Studio, Azure CLI, or environment credentials
PersistentAgentsClient client = new(endpoint, new DefaultAzureCredential());

// Production: explicit Managed Identity
PersistentAgentsClient client = new(endpoint, new ManagedIdentityCredential());

// Service Principal (CI/CD)
PersistentAgentsClient client = new(endpoint, 
    new ClientSecretCredential(tenantId, clientId, clientSecret));
```

---

## NuGet Package Dependencies

```xml
<PackageReference Include="Azure.AI.Agents.Persistent" Version="1.1.0" />
<PackageReference Include="Azure.Identity" Version="1.13.2" />

<!-- Optional: for IChatClient integration -->
<PackageReference Include="Microsoft.Extensions.AI" Version="9.4.0-preview" />
```

---

## Key Takeaways

- `PersistentAgentsClient` is the entry point — it provides sub-clients for every resource type
- The data flow is: **Agent → Thread → Message → Run → Response**
- Authentication uses the standard Azure Identity library
- Tools are defined at agent creation time and persist with the agent
- Every resource has an ID for later retrieval

---

**Next:** [Persistent vs. Stateless: A Comparison →](3-persistent-vs-stateless.md)

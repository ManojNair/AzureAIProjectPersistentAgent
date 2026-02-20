# Unit 4: Knowledge Check

## Test Your External Services Knowledge

---

### Question 1

Which annotation type do you parse from Bing Grounding responses?

- A) `MessageTextFileCitationAnnotation`
- B) `MessageTextFilePathAnnotation`
- C) `MessageTextUriCitationAnnotation`
- D) `MessageTextBingAnnotation`

<details>
<summary>Answer</summary>

**C) `MessageTextUriCitationAnnotation`**

Bing Grounding returns web URLs as `MessageTextUriCitationAnnotation`, which contains `UriCitation.Title` and `UriCitation.Uri`. File-based annotations (`FileCitation`, `FilePath`) come from File Search.
</details>

---

### Question 2

When using OpenAPI tools, does your client code need to handle `RequiresAction`?

- A) Yes, always
- B) Only for POST endpoints
- C) No, the service handles API calls server-side
- D) Only when using connection-based auth

<details>
<summary>Answer</summary>

**C) No, the service handles API calls server-side**

OpenAPI tools are executed server-side. The agent service reads the spec, constructs the HTTP request, and makes the API call. Your client code simply polls until the run completes.
</details>

---

### Question 3

What is the main advantage of Azure AI Search over File Search?

- A) It's free
- B) It supports enterprise-scale indexed data with rich query capabilities
- C) It doesn't require Azure resources
- D) It's faster for small files

<details>
<summary>Answer</summary>

**B) It supports enterprise-scale indexed data with rich query capabilities**

Azure AI Search handles enterprise-scale data with full-text search, vector search, hybrid search, and rich filter expressions. File Search is better for ad hoc document uploads.
</details>

---

### Question 4

Which tools are handled server-side (no `RequiresAction` in your code)?

- A) Only Bing Grounding
- B) Bing Grounding, OpenAPI, Azure AI Search, Azure Functions, and File Search
- C) All tools except Code Interpreter
- D) Only OpenAPI and Azure AI Search

<details>
<summary>Answer</summary>

**B) Bing Grounding, OpenAPI, Azure AI Search, Azure Functions, and File Search**

All of these are server-side tools. Only local `FunctionToolDefinition` requires client-side `RequiresAction` handling (and MCP tools which require approval).
</details>

---

### Question 5

How do you provide an OpenAPI spec to the agent?

- A) As a URL reference
- B) As a `BinaryData` object containing the JSON spec
- C) As a `Stream`
- D) As a file uploaded via `Files.UploadFileAsync`

<details>
<summary>Answer</summary>

**B) As a `BinaryData` object containing the JSON spec**

The `OpenApiToolDefinition` constructor takes a `BinaryData spec` parameter. You can load the spec from a file using `BinaryData.FromBytes(File.ReadAllBytes("spec.json"))`.
</details>

---

## Module Summary

| Service | Server-Side | Citations | Best For |
|---------|-------------|-----------|----------|
| Bing Grounding | Yes | `UriCitationAnnotation` | Real-time web search |
| OpenAPI | Yes | None (API results inline) | REST API integration |
| Azure AI Search | Yes | `UriCitationAnnotation` | Enterprise knowledge bases |
| File Search | Yes | `FileCitationAnnotation` | Ad hoc documents |

---

## Next Module

[Module 8: Multi-Agent & MCP →](../Module-8-Multi-Agent-and-MCP/README.md)

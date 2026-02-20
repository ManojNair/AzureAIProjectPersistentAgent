# Module 5: File Search & RAG

## Overview

Learn how to give agents access to your documents using **File Search** with Vector Stores, handle file citations in responses, and use **Code Interpreter** for data analysis with file attachments.

**Duration:** 60 minutes

> **GitHub Sample References:**
> - [Sample6_PersistentAgents_FileSearch](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample6_PersistentAgents_FileSearch.md)
> - [Sample12_PersistentAgents_Code_Interpreter_File_Attachment](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample12_PersistentAgents_Code_Interpreter_File_Attachment.md)
> - [Sample10_PersistentAgents_Vector_Store_Batch_File_Search](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample10_PersistentAgents_Vector_Store_Batch_File_Search.md)

---

## Units

| # | Unit | Description |
|---|------|-------------|
| 1 | [File Search with Vector Stores](1-file-search.md) | Upload files, create vector stores, and search documents |
| 2 | [Code Interpreter & Attachments](2-code-interpreter.md) | Attach files to messages and analyze data |
| 3 | [Handling Citations & Annotations](3-citations-and-annotations.md) | Parse file citations and references in agent responses |
| 4 | [Exercise: Document Q&A Bot](4-exercise.md) | Build a file-search-powered agent |

## Learning Objectives

After completing this module, you will be able to:

- Upload files and create Vector Stores for document search
- Create agents with `FileSearchToolDefinition` and `ToolResources`
- Attach files to messages using `MessageAttachment`
- Use `CodeInterpreterToolDefinition` for data analysis
- Parse `MessageTextFileCitationAnnotation` in agent responses
- Inspect `RunStepFileSearchToolCall` results for search context

## Prerequisites

- Completed Modules 1–4
- Files to upload (text, CSV, or PDF)

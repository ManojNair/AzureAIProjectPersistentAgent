# Module 6: Streaming

## Overview

Learn to receive agent responses in real time using streaming, handle function calls during streams, and combine streaming with file search.

**Duration:** 45 minutes

> **GitHub Sample References:**
> - [Sample9_PersistentAgents_Streaming](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample9_PersistentAgents_Streaming.md)
> - [Sample8_PersistentAgents_FunctionsWithStreaming](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample8_PersistentAgents_FunctionsWithStreaming.md)

---

## Units

| # | Unit | Description |
|---|------|-------------|
| 1 | [Basic Streaming](1-basic-streaming.md) | Stream text responses token by token |
| 2 | [Streaming with Functions](2-streaming-with-functions.md) | Handle function calls mid-stream |
| 3 | [Knowledge Check](3-knowledge-check.md) | Test your streaming knowledge |

## Learning Objectives

After completing this module, you will be able to:

- Use `CreateRunStreamingAsync` for real-time responses
- Process `StreamingUpdate` types (`MessageContentUpdate`, `RunUpdate`)
- Handle `RequiredActionUpdate` for function calls during streaming
- Use `SubmitToolOutputsToStreamAsync` to continue streams after tool calls
- Decide between streaming and polling for different scenarios

## Prerequisites

- Completed Module 4 (Tools & Functions)

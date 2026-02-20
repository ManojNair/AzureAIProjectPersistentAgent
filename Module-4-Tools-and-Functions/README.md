# Module 4: Tools — Local Functions & Azure Functions

## Overview

Learn to extend agents beyond text generation by giving them the ability to call functions — both local C# functions in your application and serverless Azure Functions in the cloud.

**Duration:** 60 minutes

> **GitHub Sample References:**
> - [Sample7_PersistentAgents_Functions.md](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample7_PersistentAgents_Functions.md)
> - [Sample2_PersistentAgents_Azure_Functions.md](https://github.com/Azure/azure-sdk-for-net/tree/Azure.AI.Projects_1.1.0/sdk/ai/Azure.AI.Agents.Persistent/samples/Sample2_PersistentAgents_Azure_Functions.md)

---

## Units

| # | Unit | Description |
|---|------|-------------|
| 1 | [Local Function Calling](1-local-function-calling.md) | Define and handle local C# functions the agent can call |
| 2 | [Azure Functions Integration](2-azure-functions.md) | Connect agents to serverless Azure Functions |
| 3 | [Auto Function Calling](3-auto-function-calling.md) | Automatically handle function calls in streaming |
| 4 | [Exercise: Weather Bot](4-exercise.md) | Build it yourself |

## Learning Objectives

After completing this module, you will be able to:

- Define `FunctionToolDefinition` with parameters and descriptions
- Handle `RequiresAction` status and submit tool outputs
- Deploy Azure Functions and connect them to agents
- Use `AutoFunctionCallOptions` for automatic function execution
- Choose between local and Azure Functions for different scenarios

## Prerequisites

- Completed Module 3
- For Azure Functions: Azure subscription with Function App resources

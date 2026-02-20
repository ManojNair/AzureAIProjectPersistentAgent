# Unit 4: Knowledge Check

Test your understanding of Threads, Messages, and Runs.

---

## Question 1

**What happens if you create a new run on a thread that already has 10 messages?**

- A) Only the last message is sent to the agent
- B) The agent receives all 10 messages as context
- C) You must specify which messages to include
- D) The first 5 messages are truncated

<details>
<summary>Show Answer</summary>

**B) The agent receives all 10 messages as context**

Threads are persistent — the agent sees the complete message history when processing a run.

</details>

---

## Question 2

**When does a run enter `RequiresAction` status?**

- A) When the agent encounters an error
- B) When the agent needs to call a local function and requires your code to execute it
- C) When the message is too long
- D) When the agent is waiting in a queue

<details>
<summary>Show Answer</summary>

**B) When the agent needs to call a local function and requires your code to execute it**

The `RequiresAction` status (with `SubmitToolOutputsAction`) means the agent has decided to call a function defined with `FunctionToolDefinition`. Your code must execute the function and submit the result via `SubmitToolOutputsToRunAsync`.

</details>

---

## Question 3

**What is the purpose of `ListSortOrder.Ascending` when reading messages?**

<details>
<summary>Show Answer</summary>

It returns messages in **chronological order** (oldest first), which is natural for displaying a conversation. `Descending` would return the newest messages first.

</details>

---

## Question 4

**True or False: A single thread can be used with multiple different agents.**

<details>
<summary>Show Answer</summary>

**True.** You can create runs with different agents on the same thread. Each agent will see the full message history and add its own responses. This enables multi-agent collaboration on a single conversation.

</details>

---

## Question 5

**What should you check when a run has `RunStatus.Failed`?**

<details>
<summary>Show Answer</summary>

Check `run.LastError?.Message` and `run.LastError?.Code` to understand what went wrong. Common failures include model overload, token limits exceeded, or invalid tool configurations.

```csharp
if (run.Status == RunStatus.Failed)
{
    Console.WriteLine($"Error Code: {run.LastError?.Code}");
    Console.WriteLine($"Error Message: {run.LastError?.Message}");
}
```

</details>

---

**Module Complete!** → [Next Module: Tools and Functions →](../Module-4-Tools-and-Functions/README.md)

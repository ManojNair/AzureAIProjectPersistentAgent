# Unit 3: Knowledge Check

## Test Your Streaming Knowledge

---

### Question 1

Which method starts a streaming run?

- A) `client.Runs.CreateRunAsync()`
- B) `client.Runs.CreateRunStreamingAsync()`
- C) `client.Runs.StreamRunAsync()`
- D) `client.Runs.GetRunStreamAsync()`

<details>
<summary>Answer</summary>

**B) `client.Runs.CreateRunStreamingAsync()`**

`CreateRunAsync` is the polling-based method. The streaming counterpart is `CreateRunStreamingAsync`, which returns an `AsyncCollectionResult<StreamingUpdate>`.
</details>

---

### Question 2

What type should you check for to receive text tokens during streaming?

- A) `StreamingUpdate`
- B) `RunUpdate`
- C) `MessageContentUpdate`
- D) `TextUpdate`

<details>
<summary>Answer</summary>

**C) `MessageContentUpdate`**

`MessageContentUpdate` contains the `Text` property with each text token. `RunUpdate` contains lifecycle events (created, completed, etc.). `StreamingUpdate` is the base type for all updates.
</details>

---

### Question 3

When a function call is required during streaming, what happens?

- A) The stream throws an exception
- B) The stream emits a `RequiredActionUpdate` and pauses
- C) The stream automatically calls the function
- D) The run is cancelled

<details>
<summary>Answer</summary>

**B) The stream emits a `RequiredActionUpdate` and pauses**

The stream pauses and produces a `RequiredActionUpdate`. Your code must execute the function and call `SubmitToolOutputsToStreamAsync` to resume the stream.
</details>

---

### Question 4

After submitting tool outputs during streaming, how do you continue receiving the response?

- A) Call `GetRunAsync` and poll
- B) Resume the original stream
- C) Call `SubmitToolOutputsToStreamAsync` which returns a new stream
- D) Create a new run

<details>
<summary>Answer</summary>

**C) Call `SubmitToolOutputsToStreamAsync` which returns a new stream**

Unlike polling (which returns a `ThreadRun`), streaming requires replacing the stream with the result of `SubmitToolOutputsToStreamAsync`. You then iterate over this new stream.
</details>

---

### Question 5

Which of the following is NOT true about `AutoFunctionCallOptions`?

- A) It requires a `Dictionary<string, Delegate>` of function implementations
- B) It works with both streaming and polling
- C) It automatically handles `RequiredActionUpdate` events
- D) Delegate parameter names must match the JSON Schema property names

<details>
<summary>Answer</summary>

**B) It works with both streaming and polling**

`AutoFunctionCallOptions` only works with **streaming** (`CreateRunStreamingAsync`). For polling-based runs, you must handle function calls manually with `RequiresAction` status checks.
</details>

---

## Module Summary

| Topic | Key Takeaway |
|-------|-------------|
| Basic Streaming | `CreateRunStreamingAsync` → `await foreach` → `MessageContentUpdate` |
| Functions in Stream | `RequiredActionUpdate` → execute → `SubmitToolOutputsToStreamAsync` |
| Stream Replacement | Each `SubmitToolOutputsToStreamAsync` returns a **new** stream to iterate |
| Auto Functions | `AutoFunctionCallOptions` eliminates manual handling (streaming only) |
| When to Stream | Interactive UIs, long responses, time-to-first-token matters |

---

## Next Module

[Module 7: External Services →](../Module-7-External-Services/README.md)

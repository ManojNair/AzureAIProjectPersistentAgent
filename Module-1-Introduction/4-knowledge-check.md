# Unit 4: Knowledge Check

Test your understanding of the concepts covered in Module 1.

---

## Question 1

**What does "Persistent" mean in Azure.AI.Agents.Persistent?**

- A) The agent runs continuously without stopping
- B) The agent's state is managed server-side by Azure AI Foundry
- C) The agent persists data to a local database
- D) The agent maintains an always-on WebSocket connection

<details>
<summary>Show Answer</summary>

**B) The agent's state is managed server-side by Azure AI Foundry**

"Persistent" refers to server-side state management. Azure stores agents, threads, messages, and files — so your application doesn't need to manage conversation history or agent configuration.

</details>

---

## Question 2

**Which sub-client is used to create and manage agent definitions?**

- A) `client.Threads`
- B) `client.Messages`
- C) `client.Administration`
- D) `client.Runs`

<details>
<summary>Show Answer</summary>

**C) `client.Administration`**

The `Administration` sub-client handles agent CRUD operations: `CreateAgent`, `GetAgent`, `DeleteAgent`.

</details>

---

## Question 3

**In the persistent model, what happens to conversation history if your application crashes mid-conversation?**

- A) All messages are lost
- B) Only the last message is preserved
- C) The conversation is fully preserved — reconnect using the thread ID
- D) Azure automatically emails you the conversation log

<details>
<summary>Show Answer</summary>

**C) The conversation is fully preserved — reconnect using the thread ID**

Since threads and messages are stored server-side by Azure, your application can reconnect using the thread ID and the conversation continues seamlessly.

</details>

---

## Question 4

**What are the four key persistent components in the SDK?**

<details>
<summary>Show Answer</summary>

1. **Agents** — Configuration (model, instructions, tools) stored by Azure
2. **Threads** — Conversation containers with full message history
3. **Runs** — Execution tracking for agent processing
4. **Files & Vector Stores** — Uploaded documents and their embeddings

</details>

---

## Question 5

**True or False: With the Persistent SDK, you must re-send the full conversation history with every new message.**

<details>
<summary>Show Answer</summary>

**False.** That's the stateless `ChatCompletions` approach. With persistent agents, messages are stored in threads on the server — you only send new messages.

</details>

---

**Module Complete!** → [Next Module: Getting Started →](../Module-2-Getting-Started/README.md)

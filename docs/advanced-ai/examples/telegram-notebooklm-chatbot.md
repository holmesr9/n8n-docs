---
description: Build a Telegram bot that lets you have a bidirectional conversation with your Google Drive documents, similar to Google NotebookLM.
contentType: howto
---

# Build a Telegram chatbot for your documents (NotebookLM-style)

This tutorial shows you how to create a Telegram bot that lets you ask questions about your own documents — similar to how [Google NotebookLM](https://notebooklm.google.com/) works. The bot uses Google Gemini (the same model that powers NotebookLM) to answer questions grounded in documents you store in Google Drive, and remembers the conversation context so you can ask follow-up questions naturally.

[[ workflowDemo("file:///advanced-ai/examples/telegram_notebooklm_chatbot.json") ]]

### What you will need

- **n8n**: This tutorial works with [n8n cloud](/manage-cloud/overview.md) or a [self-hosted instance](/hosting/installation/docker.md).
- **A Telegram bot**: You will create one using Telegram's BotFather. Refer to [Telegram credentials](/integrations/builtin/credentials/telegram.md) for a step-by-step guide.
- **A Google AI API key**: Used to access Google Gemini. Refer to [Google AI credentials](/integrations/builtin/credentials/googleai.md) for setup instructions.
- **A Google Drive account**: Where you will store the documents you want to chat with. Refer to [Google Drive credentials](/integrations/builtin/credentials/google/index.md) for setup.

### What you will learn

- How to trigger an n8n workflow from a Telegram message
- How to connect an AI Agent to Google Drive as a document source
- How to maintain per-user conversation memory across messages
- How to reply to users via Telegram from a workflow

## 1. Create a new workflow

--8<-- "_snippets/try-it-out/new-workflow.md"

## 2. Add the Telegram Trigger node

The workflow starts when a user sends your bot a message.

1. Select **Add first step** or press ++tab++ to open the node menu.
1. Search for **Telegram Trigger** and select it.
1. In the node editor, under **Events**, select **Message** to trigger only on text messages.
1. Under **Credential to connect with**, select your Telegram bot credential. If you haven't created one yet, select **Create new credential** and follow the steps in the [Telegram credentials guide](/integrations/builtin/credentials/telegram.md).
1. Select **Back to canvas**.

??? explanation "How does the Telegram Trigger work?"
    The Telegram Trigger registers a webhook with the Telegram API. When a user messages your bot, Telegram sends the message data to n8n, which starts the workflow. The trigger outputs a JSON object containing the message text (`message.text`) and the sender's chat ID (`message.chat.id`), which you will use later to send the reply back to the right conversation.

## 3. Add the AI Agent node

The AI Agent is the core of the workflow. It decides when to look up documents and how to formulate answers.

1. Select the **Add node** connector on the Telegram Trigger to open the node search.
1. Search for **AI Agent** and select it.
1. In the node editor, set **Prompt** to **Define below**.
1. In the **Text** field, enter:
   ```
   {{ $json.message.text }}
   ```
   This passes the user's Telegram message as input to the agent.
1. Select **Add Option** and choose **System Message**. Paste in the following prompt:
   ```
   You are a helpful document assistant, similar to Google NotebookLM.
   You have access to the user's documents stored in Google Drive via
   the 'fetch_notebook_documents' tool.

   When a user asks a question:
   1. Call the 'fetch_notebook_documents' tool to retrieve document content
   2. Answer based strictly on the content found in those documents
   3. Cite which document your answer comes from
   4. If the documents don't contain relevant information, say so clearly

   Be concise and conversational — responses will be sent via Telegram.
   ```
1. Select **Back to canvas**.

## 4. Connect a Google Gemini chat model

NotebookLM is powered by Google Gemini. Using the same model here gives you comparable reasoning quality over your documents.

1. On the **AI Agent** node, select the **+** button under **Chat Model**.
1. Search for **Google Gemini Chat Model** and select it.
1. In the model editor, choose **gemini-1.5-pro** from the **Model** dropdown (or **gemini-1.5-flash** for a faster, lower-cost option).
1. Under **Credential to connect with**, select your Google AI credential. Refer to [Google AI credentials](/integrations/builtin/credentials/googleai.md) if you need to create one.
1. Select **Back to canvas**.

## 5. Add per-user conversation memory

Unlike the default Chat Trigger, Telegram messages from different users all flow through the same workflow. To keep each user's conversation separate, configure the memory node to use the Telegram chat ID as the session key.

1. On the **AI Agent** node, select the **+** button under **Memory**.
1. Search for **Window Buffer Memory** and select it.
1. In the memory node editor, set **Session ID** to **Custom Key**.
1. In the **Session Key** field, enter:
   ```
   {{ $('Telegram Trigger').item.json.message.chat.id }}
   ```
   This creates a separate memory buffer for each Telegram user.
1. Set **Context Window Length** to `10` to retain the last 10 message pairs.
1. Select **Back to canvas**.

??? explanation "Why use a custom session key?"
    The default Window Buffer Memory stores a single conversation context per workflow execution. Because each Telegram message is a separate workflow run, you need to tie the memory to a user identifier — the chat ID — so the agent can remember previous exchanges with that user. Note that in-memory sessions are cleared when n8n restarts. For persistent memory across restarts, consider using [Postgres Chat Memory](/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.memorypostgreschat.md) with the same session key expression.

## 6. Create the Google Drive document tool

The AI Agent calls this tool whenever it needs to look up information from your documents. It works as a sub-workflow embedded in the same workflow file.

### 6a. Add the tool node

1. On the **AI Agent** node, select the **+** button under **Tools**.
1. Search for **Call n8n Workflow Tool** and select it.
1. Set **Name** to `fetch_notebook_documents`.
1. Set **Description** to:
   ```
   Fetches the contents of documents from the user's Google Drive notebook
   folder. Call this when you need to look up information to answer a question.
   Returns document names and their text content.
   ```
1. Set **Workflow** to **This workflow** (it will call the sub-workflow you add below).
1. Under **Workflow Input Fields**, add a field:
   - **Name**: `query`
   - **Value**: select **Expression** and use the `$fromAI` helper to let the agent pass the search topic automatically.
1. Select **Back to canvas**.

### 6b. Add the sub-workflow trigger

1. Open the node menu in an empty area of the canvas.
1. Search for **Execute Workflow Trigger** and add it.
1. Select **Back to canvas**. This node is the entry point of the sub-workflow.

### 6c. List files in your Drive folder

1. Add a **Google Drive** node after the Execute Workflow Trigger.
1. Set **Resource** to **File/Folder** and **Operation** to **Get Many**.
1. Enable **Return All**.
1. Under **Filter**, set **Parent Folder** to your notebook folder's ID. You can find this in the folder's URL on Google Drive (`https://drive.google.com/drive/folders/<FOLDER_ID>`).
1. Set **Type** filter to **Google Docs** to limit results to text documents.
1. Under **Credential to connect with**, select your Google Drive credential.
1. Select **Back to canvas**.

### 6d. Download document content

1. Add a second **Google Drive** node after the list node.
1. Set **Resource** to **File** and **Operation** to **Download**.
1. In the **File** field, use:
   ```
   {{ $json.id }}
   ```
1. Under **Options**, enable **Google File Conversion** and set **Docs to Format** to `text/plain`. This converts Google Docs to plain text that the AI can read.
1. Connect this node's output to the list node's output.
1. Select **Back to canvas**.

### 6e. Format the output for the agent

1. Add a **Code** node after the download node.
1. Paste in the following JavaScript:
   ```js
   const docs = $input.all().map(item => ({
     name: item.json.name || 'Unnamed document',
     content: item.json.data || ''
   }));
   return [{ json: { response: JSON.stringify(docs) } }];
   ```
   The `response` field is what the tool returns to the AI Agent.
1. Select **Back to canvas**.

## 7. Add the Telegram reply node

Once the agent has an answer, send it back to the user.

1. Add a **Telegram** node after the AI Agent.
1. Set **Resource** to **Message** and **Operation** to **Send Message**.
1. Set **Chat ID** to:
   ```
   {{ $('Telegram Trigger').item.json.message.chat.id }}
   ```
1. Set **Text** to:
   ```
   {{ $json.output }}
   ```
1. Under **Additional Fields**, set **Parse Mode** to **Markdown** so the agent can use formatting in its replies.
1. Under **Credential to connect with**, select the same Telegram credential as the trigger.
1. Select **Back to canvas**.

## 8. Activate and test

1. Select **Save** in the top right to save the workflow.
1. Toggle the workflow to **Active** using the switch in the top right. This registers the Telegram webhook.
1. Open Telegram and send your bot a message asking about something in one of your Drive documents — for example: `"What are the key findings in the Q3 report?"`.
1. The bot should respond within a few seconds with an answer grounded in your document content.

??? explanation "Troubleshooting tips"
    - **Bot doesn't respond**: Check that the workflow is active and the Telegram webhook was registered. You can verify this by opening the Telegram Trigger node and selecting **Listen for test event**.
    - **Google Drive errors**: Confirm your Drive credentials have the `https://www.googleapis.com/auth/drive.readonly` scope and that the folder ID is correct.
    - **Agent loops or times out**: Reduce the number of documents in your Drive folder, or add a File Size filter in the List node to skip large files.
    - **Replies are cut off**: Telegram has a 4096-character message limit. If the agent produces long responses, add an instruction in the system prompt to keep replies under 3000 characters.

## Congratulations!

You've built a Telegram chatbot that answers questions from your own documents — the same core idea behind Google NotebookLM, now running in your own n8n instance. The workflow uses Google Gemini to reason over your Google Drive documents and maintains per-user conversation history so follow-up questions work naturally.

## Next steps

- **Add more document types**: Extend the sub-workflow to also fetch Google Sheets or PDFs from Drive by adding additional branches after the list node.
- **Add a loading indicator**: Use the Telegram [Send Chat Action](/integrations/builtin/app-nodes/n8n-nodes-base.telegram/message-operations.md#send-chat-action) node (action: `typing`) before the AI Agent to show the user that the bot is processing.
- **Scale memory**: Replace **Window Buffer Memory** with [Postgres Chat Memory](/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.memorypostgreschat.md) for persistent, multi-user conversations that survive n8n restarts.
- **Explore more AI examples**: See [Examples and concepts](/advanced-ai/examples/introduction.md) for other patterns you can build on.
- **Browse templates**: Find ready-to-use [AI workflow templates](https://n8n.io/workflows/?categories=25) on n8n's website.

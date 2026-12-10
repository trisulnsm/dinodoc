---
title: Set up Trisul AI
sidebar_label: Set up Trisul AI
description: Install the Trisul AI CLI with pip on the Trisul Hub host, choose the LLM for the terminal chat, start the API server and connect the WebTrisul chat.
---

# Set up Trisul AI

This page installs Trisul AI with pip on the Trisul Hub host. To run it as a container instead, see [Run Trisul AI in Docker](./docker).

Setup has three stages:

1. [Install the Trisul AI CLI](#stage-1-install-the-trisul-ai-cli).
2. [Choose the LLM and the data source](#stage-2-choose-the-llm-and-the-data-source).
3. [Connect the CLI to WebTrisul](#stage-3-connect-the-cli-to-webtrisul).

After stage 2 you can chat with Trisul AI in a terminal. Stage 3 adds the **Trisul AI** chat page in WebTrisul.

:::note The terminal chat and the WebTrisul chat have separate LLM settings
The CLI keeps its model and API key in a `.env` file. The WebTrisul **Trisul AI** page keeps its own model and API key in **WebTrisul Options**, and sends them with each question. Neither one reads the other's settings. Configure each one you use.
:::

**Who does this:** a Trisul administrator.

## Before you begin

You need:

- Trisul 8.0 or later (Hub and WebTrisul), installed and running.
- Python 3.10 or later on the Trisul Hub host. Trisul AI runs on the same machine as the Hub, so it can open the Hub's IPC socket.
- An LLM. Use one of these:
  - an API key for Google Gemini, OpenAI or Anthropic, or
  - a self-hosted, OpenAI-compatible endpoint, such as Ollama, LM Studio, vLLM or LocalAI.
- An API key for an embedding provider (Google Gemini, OpenAI or VoyageAI). Trisul AI uses embeddings to search the Trisul documentation when you ask product questions.

## Stage 1: Install the Trisul AI CLI

The Trisul AI CLI is a Python package. Install it in a virtual environment.

1. On Debian or Ubuntu, install pip and the Python virtual environment package:

   ~~~bash
   sudo apt update && sudo apt install python3-pip python3.12-venv -y
   ~~~

2. Create a virtual environment and activate it:

   ~~~bash
   python3 -m venv .venv
   source .venv/bin/activate
   ~~~

3. Install the Trisul AI CLI:

   ~~~bash
   pip install trisul_ai_cli
   ~~~

Run every later `trisul_ai_cli` command inside this virtual environment. In each new shell, activate it again with `source .venv/bin/activate`.

## Stage 2: Choose the LLM and the data source

These settings are for the terminal chat. The WebTrisul page gets its own LLM settings in stage 3.

1. Start the CLI from the virtual environment:

   ~~~bash
   trisul_ai_cli
   ~~~

2. The first time you start it, the CLI asks you to pick a model from a list:
   - Pick a Gemini, OpenAI or Anthropic model, then enter the API key for that provider.
   - Or pick the last choice in the list, a custom OpenAI-compatible endpoint. Enter its base URL and the model name. You can leave the API key blank for a local server such as Ollama.

   The CLI saves your choice in a `.env` file in the installed package directory. Later launches reuse it. To change it, see [CLI reference: commands](./cli-reference#commands).

3. To set or change the embedding model for documentation search, type `change_embedding_model` at the chat prompt. Pick Gemini, OpenAI or VoyageAI, and enter its API key if the CLI asks for one.

4. Check that it works. At the prompt, type:

   ~~~text
   Show top 10 hosts by traffic in the last hour
   ~~~

   You should get a table of hosts. To leave the CLI, type `exit`.

### Where Trisul AI gets its data

- If you don't name a context in your question, Trisul AI reads the `default` context (`context0`) over the local IPC socket. You don't need any extra setup for this.

- To read another context on this machine, name that context in your question.

- To read a Trisul on another server, first change that server's TRP endpoint from IPC to TCP. See [Switching to a distributed domain](/docs/guide/learntrisul/concepts/change_domain#switching-to-a-distributed-domain). Then ask Trisul AI to connect to it, with the server's IP address and TRP port. For example: `Connect to the remote server with IP address 10.16.8.44 and port 5008`.

:::caution
The TRP port of a remote Trisul server is not the API port that WebTrisul uses to reach Trisul AI (`8200`, in stage 3).
:::

To use Trisul AI only in a terminal, you can stop here. For commands and examples, see the [CLI reference](./cli-reference).

## Stage 3: Connect the CLI to WebTrisul

The WebTrisul **Trisul AI** page doesn't start the AI engine, and it doesn't use the CLI's `.env` settings. When you ask a question, WebTrisul adds the LLM settings saved in **WebTrisul Options** and forwards the question to the CLI running in API mode, a REST server. The API uses those settings for that question only, and doesn't write them to `.env`.

### Start the API server

1. On the Hub host, activate the virtual environment:

   ~~~bash
   source .venv/bin/activate
   ~~~

2. Start the API server:

   ~~~bash
   trisul_ai_cli api --host 0.0.0.0 --port 8200
   ~~~

   The server listens on port `8200` on all interfaces. Keep the process running.

   To run it in the background instead, add `-d`. The background process writes `trisul_ai_cli.log` and `trisul_ai_api.pid` in the current directory:

   ~~~bash
   trisul_ai_cli api --host 0.0.0.0 --port 8200 -d
   ~~~

3. To use HTTPS, add your certificate and key. Then turn on **AI SSL Mode** in WebTrisul (next section).

   ~~~bash
   trisul_ai_cli api --host 0.0.0.0 --port 8200 \
     --ssl-certfile /path/to/cert.pem \
     --ssl-keyfile /path/to/key.pem
   ~~~

4. Check that the server is up:

   ~~~bash
   curl http://127.0.0.1:8200/api/health
   ~~~

   A healthy server returns `"status": "ok"` and `"mcp_connected": true`. The `"llm_configured"` field only reports whether the CLI `.env` file has a model and API key. The WebTrisul chat works even when it's `false`.

The WebTrisul **server** must be able to reach this address. Users' browsers don't call it directly.

### Point WebTrisul at the API server

1. In WebTrisul, open the **Trisul AI** page.
2. Click the **configure** (gear) button in the chat header. It opens **WebTrisul Options** on the **Trisul AI** tab.
3. Fill in the API address and the LLM that the chat page uses:

   | Field | What to enter |
   | --- | --- |
   | **AI SSL Mode** | Leave it off for HTTP. Turn it on only if you started the API server with `--ssl-certfile` and `--ssl-keyfile`. |
   | **AI Endpoint IP** | The address the **WebTrisul server** uses to reach the API server. Use `127.0.0.1` when both run on the same machine, even if you browse from another machine. |
   | **AI Endpoint Port** | The `--port` value, usually `8200`. |
   | **LLM Provider** | Google Gemini, OpenAI, Anthropic Claude or Local AI. |
   | **LLM Model** | The model name, for example `gemini-3.6-flash`, `gpt-4o-mini`, `claude-sonnet-4-6` or `llama3.2`. |
   | **API Key** | The key for the cloud provider. Optional for Local AI if that server doesn't need a key. |
   | **Custom Endpoint** | Required for Local AI: an OpenAI-compatible base URL, for example Ollama `http://127.0.0.1:11434` or LM Studio `http://127.0.0.1:1234/v1`. Leave it blank for cloud models. |

4. Click **Save**.

The gear button stays red until the endpoint and the LLM fields are saved. A cloud provider needs a model and an API key. **Local AI** needs a model and a custom endpoint.

<!-- TODO(verify): retake the screenshot of WebTrisul Options → Trisul AI showing all seven fields and add it here. The old img/admin-trisulai-endpoint.png shows only the three endpoint fields. -->

### Check the chat

1. Select the context you want to query in WebTrisul.
2. Open the **Trisul AI** page from the sidebar menu.
3. Check the chat header. It shows the context that each question uses.
4. Type `show top 5 hosts` and press Enter.

If you get a table of hosts, setup is done.

## If it doesn't work

| Symptom | What to check |
| --- | --- |
| The chat shows **Connection Failed** | The message shows the API address WebTrisul tried.<br></br>1. `trisul_ai_cli api` is still running, inside the virtual environment.<br></br>2. On the WebTrisul host, `curl http://127.0.0.1:8200/api/health` returns `"mcp_connected": true`. If the API runs on another machine, use the IP from **AI Endpoint IP**.<br></br>3. **AI SSL Mode**, **AI Endpoint IP** and **AI Endpoint Port** match how you started the server.<br></br>To reopen the settings, click the gear button in the error. |
| The chat says the LLM is not configured | Open **WebTrisul Options → Trisul AI**. For Gemini, OpenAI or Anthropic, set **LLM Provider**, **LLM Model** and **API Key**. For **Local AI**, set **LLM Model** and **Custom Endpoint**. Save. Filling in the CLI `.env` file doesn't configure this page. |
| `[get_response] ZMQ timeout after 10000ms - no response from ipc://...` | The Trisul Hub isn't running, or the context doesn't exist. |
| Invalid API key | Terminal chat: run `change_llm_api_key`. WebTrisul chat: replace **API Key** in **WebTrisul Options → Trisul AI** and save. If documentation questions fail, run `change_embedding_api_key` in the CLI. |
| Empty answers | Name the time range and the item (host, application or interface) in your question. Then check `trisul_ai_cli.log` in the directory where you started the API. |

## Next step

[Ask your first questions](./first-questions).

---
title: Run Trisul AI in Docker
sidebar_label: Run in Docker
description: Run the Trisul AI API server as a Docker container on the Trisul Hub host, and optionally configure the terminal chat inside it.
---

# Run Trisul AI in Docker

Instead of installing the Trisul AI CLI with pip, you can run it as a Docker container on the Trisul Hub host. The image already contains the pip package. Starting the container starts the API server that the WebTrisul **Trisul AI** page talks to. You don't run `trisul_ai_cli api` yourself.

This replaces stage 1 and [Start the API server](./setup#start-the-api-server) in the [pip setup](./setup).

**Who does this:** a Trisul administrator.

## How it differs from a pip install

| | pip install | Docker |
| --- | --- | --- |
| Starts the API server | You run `trisul_ai_cli api` | Starts automatically on port 8200 |
| Reads Trisul data | Local IPC socket | The same IPC socket, through the mounted Hub directories |
| CLI settings file | `.env` in the installed package directory | `/var/lib/trisul-ai/.env` inside the container, kept in the `trisul-ai-config` volume |
| Log file | `trisul_ai_cli.log` in the directory you start the API from | `/var/log/trisul-ai/trisul_ai_cli.log` inside the container, and `docker logs` |

## Before you begin

You need:

- Trisul 8.0 or later (Hub and WebTrisul), installed and running.
- Docker on the Trisul Hub host. The container must run on the Hub host, because it opens the Hub's IPC sockets.
- An LLM for the WebTrisul chat: an API key for Google Gemini, OpenAI or Anthropic, or a self-hosted OpenAI-compatible endpoint. You enter it in WebTrisul (step 4).

## Step 1: Pull the image

~~~bash
docker pull trisulnsm/trisul-ai-cli:latest
~~~

## Step 2: Start the container

~~~bash
docker run -d \
  --name trisul-ai-cli \
  -p 8200:8200 \
  -v trisul-ai-config:/var/lib/trisul-ai \
  -v /usr/local/var/lib/trisul-config:/usr/local/var/lib/trisul-config \
  -v /usr/local/var/lib/trisul-hub:/usr/local/var/lib/trisul-hub \
  trisulnsm/trisul-ai-cli:latest
~~~

| Mount | What it's for |
| --- | --- |
| `trisul-ai-config` → `/var/lib/trisul-ai` | The CLI `.env` file and embedding settings. Survives `docker rm` and a later `docker run`. |
| `/usr/local/var/lib/trisul-config` | Trisul config databases, such as capture profiles, counter groups and custom key monitors. |
| `/usr/local/var/lib/trisul-hub` | The Hub IPC sockets that Trisul AI reads data through. |

`-p 8200:8200` publishes the API port on the host.

:::caution Keep both Hub directory mounts
Without them the container can't open the Hub's IPC socket, and answers can't see any traffic.
:::

If a container named `trisul-ai-cli` already exists, remove it first. The `trisul-ai-config` volume keeps the saved CLI settings.

~~~bash
docker rm -f trisul-ai-cli
~~~

The API server always starts, even with no model in `.env`. `/api/health` answers, and WebTrisul questions use the LLM settings from **WebTrisul Options → Trisul AI**.

### Serve HTTPS

Mount your certificate and key, pass their paths, and turn on **AI SSL Mode** in WebTrisul:

~~~bash
docker run -d \
  --name trisul-ai-cli \
  -p 8200:8200 \
  -v trisul-ai-config:/var/lib/trisul-ai \
  -v /usr/local/var/lib/trisul-config:/usr/local/var/lib/trisul-config \
  -v /usr/local/var/lib/trisul-hub:/usr/local/var/lib/trisul-hub \
  -v /path/to/certs:/certs:ro \
  -e TRISUL_AI_SSL_CERTFILE=/certs/cert.pem \
  -e TRISUL_AI_SSL_KEYFILE=/certs/key.pem \
  trisulnsm/trisul-ai-cli:latest
~~~

## Step 3 (optional): Configure the LLM for the terminal chat

Do this only if you want to chat in a terminal inside the container (`docker exec`). WebTrisul doesn't read these settings. Choose one option.

### Option A: Pass the settings when you start the container

~~~bash
docker run -d \
  --name trisul-ai-cli \
  -p 8200:8200 \
  -v trisul-ai-config:/var/lib/trisul-ai \
  -v /usr/local/var/lib/trisul-config:/usr/local/var/lib/trisul-config \
  -v /usr/local/var/lib/trisul-hub:/usr/local/var/lib/trisul-hub \
  -e TRISUL_AI_PROVIDER=gemini \
  -e TRISUL_AI_MODEL=gemini-3.6-flash \
  -e TRISUL_GEMINI_API_KEY=your-api-key \
  trisulnsm/trisul-ai-cli:latest
~~~

| Variable | Value |
| --- | --- |
| `TRISUL_AI_PROVIDER` | `gemini`, `openai`, `anthropic` or `custom` |
| `TRISUL_AI_MODEL` | The model name, for example `gemini-3.6-flash` |
| `TRISUL_GEMINI_API_KEY`, `TRISUL_OPENAI_API_KEY`, `TRISUL_ANTHROPIC_API_KEY` | The API key for your provider |
| `TRISUL_CUSTOM_API_BASE_URL` | Base URL of a self-hosted LLM (`custom` only) |
| `TRISUL_CUSTOM_API_KEY` | API key of a self-hosted LLM. Optional for a local server such as Ollama. |
| `TRISUL_EMBEDDING_PROVIDER` | `gemini`, `openai` or `voyageai` |
| `TRISUL_EMBEDDING_MODEL` | For example `models/gemini-embedding-001` |
| `TRISUL_VOYAGEAI_API_KEY` | VoyageAI key, when the embedding provider is `voyageai` |
| `TRISUL_AI_MAX_TOKENS` | Optional cap on completion tokens, for example `16384` |

On startup these values are written into `/var/lib/trisul-ai/.env`. The next time, start the container without them; use the command in [step 2](#step-2-start-the-container). To replace the saved settings, run again with new values and the same volume.

### Option B: Configure from inside the container

1. Start the container as in [step 2](#step-2-start-the-container).
2. Open a shell in the container and start the CLI:

   ~~~bash
   docker exec -it trisul-ai-cli bash
   trisul_ai_cli
   ~~~

3. Answer the prompts the same way as [stage 2 of the pip setup](./setup#stage-2-choose-the-llm-and-the-data-source).
4. Type `exit` to leave the chat, then `exit` again to leave the container.

The next CLI launch reads the saved file. You don't need to restart the container.

Without the `trisul-ai-config` volume, a new container has an empty CLI configuration, and `docker exec` chat asks for a model and key again.

## Step 4: Point WebTrisul at the container

Follow [Point WebTrisul at the API server](./setup#point-webtrisul-at-the-api-server). For **AI Endpoint IP**, enter the address the WebTrisul server uses to reach the container host (`127.0.0.1` if WebTrisul runs on the same host). For **AI Endpoint Port**, enter `8200`, unless you published a different host port.

## Step 5: Ask questions

Open the **Trisul AI** page from the context you want to query, and ask your question, for example `show top 5 hosts`.

To chat in a terminal instead:

~~~bash
docker exec -it trisul-ai-cli trisul_ai_cli
~~~

The terminal chat uses `context0` (the `default` context) unless you name another context.

## If it doesn't work

| Symptom | What to check |
| --- | --- |
| Answers can't see any traffic, or `ZMQ timeout ... no response from ipc://...` | 1. The `docker run` command has both Hub directory mounts.<br></br>2. The Trisul Hub is running and the context exists.<br></br>3. If the container started without the mounts, remove it and run it again as in [step 2](#step-2-start-the-container). The `trisul-ai-config` volume keeps the CLI settings. |
| The chat shows **Connection Failed** | `docker ps` shows `trisul-ai-cli`, port 8200 is published (`-p 8200:8200`), and **AI SSL Mode**, **AI Endpoint IP** and **AI Endpoint Port** in WebTrisul match. |
| The chat says the LLM is not configured | Set the LLM in **WebTrisul Options → Trisul AI**. The container's `.env` file doesn't configure the WebTrisul chat. |
| `docker exec` chat asks for a model again | The `trisul-ai-config` volume isn't mounted at `/var/lib/trisul-ai`. |

To see the logs:

~~~bash
docker logs trisul-ai-cli
~~~

The same output is in `/var/log/trisul-ai/trisul_ai_cli.log` inside the container.

## Related

- [Set up Trisul AI](./setup): the pip install.
- [CLI reference](./cli-reference)

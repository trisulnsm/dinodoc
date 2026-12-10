---
title: Trisul AI CLI reference
sidebar_label: CLI reference
description: Run modes, API server options and endpoints, chat commands, settings, log files and tools for the Trisul AI CLI.
---

# Trisul AI CLI reference

Reference for the `trisul_ai_cli` package. To install it, see [Set up Trisul AI](./setup) or [Run Trisul AI in Docker](./docker).

## Run modes

| Mode | Command | Use it for |
| --- | --- | --- |
| CLI mode | `trisul_ai_cli` | Interactive chat in a terminal. Uses the LLM settings in `.env`. |
| API mode | `trisul_ai_cli api` | The REST server that the WebTrisul **Trisul AI** page talks to. Uses the LLM settings that WebTrisul sends with each question. |

On a pip install, run both from the virtual environment where you installed the package. In Docker, the container starts API mode by itself.

## API server options

| Flag | Meaning |
| --- | --- |
| `--host` | Bind address. Default `0.0.0.0`. |
| `--port` | Listen port. Default `8200`. Use the same value in **AI Endpoint Port** in WebTrisul. |
| `-d`, `--daemon` | Detach and keep running after the terminal closes. Writes `trisul_ai_cli.log` and `trisul_ai_api.pid` in the current directory. |
| `--log-level` | `debug`, `info`, `warning`, `error` or `critical`. |
| `--ssl-certfile`, `--ssl-keyfile` | Serve HTTPS. Turn on **AI SSL Mode** in WebTrisul when you use them. |

## API endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/query` | Asks a question and waits for the whole answer in one request. |
| `POST /api/query/start` | Starts a question and returns a `query_id` at once. The WebTrisul chat uses this. |
| `GET /api/query/result/{query_id}` | Returns the answer when it's ready. The WebTrisul chat polls it once a second. |
| `POST /api/query/cancel` | Cancels a running question. The **Stop** button in the WebTrisul chat calls it. |
| `GET /api/health` | Health check. |

Each question carries its own LLM settings (see [WebTrisul settings](#webtrisul-settings)). A request without them returns an error. The API doesn't fall back to `.env` and doesn't save the values it receives.

`/api/health` returns:

| Field | Meaning |
| --- | --- |
| `status` | `ok` on a healthy server. |
| `mcp_connected` | `true` on a healthy server. |
| `version` | The package version. |
| `llm_configured` | `true` when the CLI `.env` file has a model and its API key (for a custom provider: a model and `TRISUL_CUSTOM_API_BASE_URL`). WebTrisul questions work when it's `false`. |
| `llm_credentials` | `per_request`: each question carries its own LLM settings. |

## Commands

Type these at the CLI chat prompt.

| Command | What it does |
| --- | --- |
| `exit` or `quit` | Leaves the chat. |
| `change_llm_model` | Picks a different model. The last choice in the list is a custom OpenAI-compatible endpoint. |
| `change_custom_llm` or `configure_custom_llm` | Sets the custom OpenAI-compatible endpoint directly. |
| `change_llm_api_key` | Replaces the API key for the current provider. |
| `change_embedding_model` | Picks the embedding model used for documentation search. |
| `change_embedding_api_key` | Replaces the embedding provider's API key. |

## Data source

By default, Trisul AI reads `context0`, the `default` context, through the Hub's local IPC socket. In Docker, it uses the same socket through the mounted Hub directories.

| Data source | Value |
| --- | --- |
| Default context | `context0` (the `default` context) |
| Another context on the Hub host | Its name |
| A remote Trisul server | `tcp://<ip>:<port>`. The remote server's TRP endpoint must use TCP instead of IPC. |

In CLI mode, you can switch to a remote server in the chat:

~~~text
Connect to the remote server with IP address 10.16.8.44 and port 5008.
Show top apps by traffic
~~~

In the WebTrisul chat, the context comes from WebTrisul. The chat header shows it, and each question carries it.

## Settings

The CLI and the WebTrisul chat don't share LLM settings.

### CLI settings file

On a pip install, the file is `.env` in the installed package directory. In Docker, it's `/var/lib/trisul-ai/.env`, in the `trisul-ai-config` volume. `trisul_ai_cli` and the [commands](#commands) read and write it. Use the commands rather than editing the file.

| Variable | Meaning |
| --- | --- |
| `TRISUL_AI_PROVIDER` | `gemini`, `openai`, `anthropic` or `custom` |
| `TRISUL_AI_MODEL` | Model name, for example `gemini-3.6-flash` |
| `TRISUL_GEMINI_API_KEY`, `TRISUL_OPENAI_API_KEY`, `TRISUL_ANTHROPIC_API_KEY` | API key for the provider |
| `TRISUL_CUSTOM_API_BASE_URL` | Base URL of a self-hosted LLM (`custom` only), for example `http://localhost:11434` |
| `TRISUL_CUSTOM_API_KEY` | API key for a self-hosted LLM (optional) |
| `TRISUL_EMBEDDING_PROVIDER` | `gemini`, `openai` or `voyageai` |
| `TRISUL_EMBEDDING_MODEL` | Embedding model name, for example `models/gemini-embedding-001` |
| `TRISUL_VOYAGEAI_API_KEY` | VoyageAI key, when the embedding provider is `voyageai` |
| `TRISUL_AI_MAX_TOKENS` | Optional cap on completion tokens, for example `16384` |

The embedding key uses the same variable as that provider's LLM key. The default embedding models are `models/gemini-embedding-001`, `text-embedding-3-large` and `voyage-2`.

When `TRISUL_AI_MAX_TOKENS` is set, the cap applies to CLI and API requests. When it isn't set, Anthropic uses `16384`, and Gemini, OpenAI and custom endpoints use the provider default.

Documentation search (`rag_query`) reads the embedding settings from this file, for WebTrisul questions too.

### WebTrisul settings

**WebTrisul Options → Trisul AI** stores these, and WebTrisul sends them with every question:

| Request field | WebTrisul field | Notes |
| --- | --- | --- |
| `llm_provider` | **LLM Provider** | `gemini`, `openai`, `anthropic` or `local_ai`. `local_ai`, `ollama` and `openai_compatible` all mean a custom OpenAI-compatible endpoint. |
| `llm_model` | **LLM Model** | Required. |
| `api_key` | **API Key** | Required for Gemini, OpenAI and Anthropic. Optional for Local AI. |
| `llm_endpoint` | **Custom Endpoint** | Required for Local AI. A base URL without `/v1` gets `/v1` added. |

## Log files

| Install | Log |
| --- | --- |
| pip | `trisul_ai_cli.log` in the directory where you started the CLI or the API |
| Docker | `/var/log/trisul-ai/trisul_ai_cli.log` inside the container, and `docker logs trisul-ai-cli` |

The log holds:

- the questions asked (query history)
- the tools called and their responses
- errors and debug information

## Tools Trisul AI can call

The LLM calls these Trisul tools to answer you. You don't call them yourself, but the names help when you read the log.

| Tool | Purpose |
| --- | --- |
| `list_all_contexts` | Lists contexts: name, running state, time window and, optionally, disk size. |
| `list_all_probes` | Lists probes, optionally with hubs and CPU or memory stats. |
| `list_all_profiles` | Lists capture profiles and the probes that use them. |
| `get_trisul_mode` | Shows the mode of a context and probe (`TAP` or `NETFLOW_TAP`). |
| `list_capture_interfaces` | Lists capture adapters for a profile. |
| `list_all_available_counter_groups` | Lists all counter groups. |
| `get_cginfo_from_countergroup_name` | Gets a counter group by name. |
| `get_counter_group_topper` | Gets the top N items by a meter. |
| `get_key_traffic_data` | Gets traffic over time for specific keys. |
| `search_keys` | Finds keys in a counter group by pattern or exact label. |
| `get_alerts_data` | Gets alerts for an alert group, with time range and field filters. |
| `get_flows_or_sessions_data` | Gets flows or sessions, filtered by IP, port, protocol or NetFlow fields. |
| `create_crosskey_counter_group` | Proposes, then (after you confirm) creates a crosskey counter group. |
| `create_filter_counter_group` | Proposes, then (after you confirm) creates a filtered counter group. |
| `create_keyset_counter_group` | Proposes, then (after you confirm) creates a keyset counter group. |
| `list_derived_counter_group_types` | Describes crosskey, filter and keyset groups. |
| `list_custom_key_monitors` | Lists the custom key monitors stored in WebTrisul. |
| `create_custom_key_monitor` | Proposes, then (after you confirm) saves a custom key monitor. |
| `list_dashboard_module_types` | Lists dashboard module templates. |
| `generate_dashboard_json` | Checks the dashboard against live counter groups and keys, writes the package and returns a layout preview. |
| `show_table` | Shows a table in the chat. |
| `show_line_chart` | Draws a line chart. |
| `show_pie_chart` | Draws a pie chart. |
| `generate_dynamic_report` | Builds a PDF or Excel report from a counter group. PDF unless you ask for Excel. |
| `generate_dynamic_excel_report` | Builds an Excel report from a counter group. |
| `generate_key_monitor_excel_report` | Builds an Excel report for specific keys and meters, in the custom key monitor layout. |
| `generate_excel_report` | Builds an Excel file from columns and rows already collected. |
| `generate_trisul_report` | Builds a multi-page PDF with a table or chart on each page. |
| `rag_query` | Searches the Trisul documentation. |

Creating a counter group or a custom key monitor takes two steps. Trisul AI first shows a proposal and writes nothing. It creates the item only after you confirm.

A generated dashboard isn't installed until you click **Install dashboard**.

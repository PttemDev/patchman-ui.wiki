# AI agents (MCP)

*[Türkçe](AI-Ajanlari-MCP)*

PatchMan is a [Model Context Protocol](https://modelcontextprotocol.io) server with **more than 150 tools**. Agents such as Claude Code, Claude Desktop or Cursor can send HTTP requests; query databases, Redis, Elasticsearch, Kafka, RabbitMQ, S3, Kubernetes and Google Cloud; read merge requests, pull requests and CI; edit collections, test cases and mock servers; draw on whiteboards; and keep a shared long-term memory. Installed plugins can add their own tools.

## Two ways to connect

| | Remote (server) | Local (desktop app) |
|---|---|---|
| Where tools run | On the server: they reach what the server reaches | In the desktop app: they reach what your computer reaches (localhost, VPN) |
| Transport | Streamable HTTP at `https://<your-server>/api/mcp` | stdio bridge `~/.patchman/bin/patchman-mcp` |
| Auth | A personal token (`pmcp_…`) from **Settings → MCP** | None: the bridge finds the running app |
| Name in your client | `patchman` | `patchman-local` |

Both can be added at the same time. **Settings → MCP** shows the ready-to-paste config for each.

**Lean tool mode** (1.83.0+): a client can load 8 core tools and find the rest with `find_tools`, then run them with `call_tool`. The first load drops from about 30K to about 4K tokens. Turn it on per client with the switch in **Settings → MCP**, with `?tools=lean` on the MCP URL, the `X-PatchMan-Tools: lean` header, or `--lean` on `patchman-local`. Scopes and confirmations work the same as for a direct call.

**Compact data replies** (1.83.0+): database rows, Elasticsearch hits, Kafka and Pub/Sub messages, Cloud Logging entries and NRQL rows come back compact: long values are cut, repeated log messages are grouped, and the reply says what was left out and the exact call that returns the rest. Pass `detail=full` for everything or `detail=summary` for counts only. `run_db_query` returns 50 rows by default.

**Claude Code, remote:**

```bash
claude mcp add --transport http patchman https://<your-server>/api/mcp \
  --header "Authorization: Bearer pmcp_..."
```

**Claude Desktop / Cursor, remote** (`mcpServers`):

```json
{
  "mcpServers": {
    "patchman": {
      "type": "http",
      "url": "https://<your-server>/api/mcp",
      "headers": { "Authorization": "Bearer pmcp_..." }
    }
  }
}
```

A token's value is shown **once**, right after you create it; the server keeps only its hash.

## Permissions

- Each token can be limited to tool groups: `collections`, `requests`, `environments`, `testcases`, `mocks`, `connections`, `http`, `db`, `es`, `redis`, `kafka`, `s3`, `k8s`, `git`, `devtools`, `whiteboards`, `notes`, `grafana`, `rabbitmq`, `observability`, `graylog`, `gcp`, plus `plugin:<id>` per installed plugin.
- Tools work only with the connections you can access, by your role. Writes need the right grant, and some need a read-write connection.
- Secrets are masked in tool replies.

## Running saved requests

`run_saved_request` sends a saved request the way the **Send** button does, with an environment's `{{variables}}`, path params, auth and body (1.82.0 and later).

- Secret values are used only when the collection or the environment has **Show secret values to AI agents** turned on; otherwise the run is refused and says which setting to turn on. Viewers of an environment never get its secret variables, and secret values come back as `***`.
- Pre-request and test scripts, the cookie jar, and digest, AWS, Hawk and NTLM auth are not supported there; such a request is refused rather than sent without auth.

`send_http_request` can send forms, including files, as multipart. A form's file field can also point at a file on your computer (`filePath`):

- Only the desktop app reads such a path, when the request is sent. A hosted server refuses it; attach the file instead.
- Hidden files and folders (`~/.ssh`, `.env` …), `~/Library` / `AppData`, and key or certificate files (`id_rsa`, `.pem`, `.key`, `.p12` …) are never read. Files are limited to 25 MB.
- The request editor marks such a field with a **local path** tag.

## Agent Memory and Brain

- `remember` saves one fact per card (a decision, a root cause, a convention); `recall` finds cards again, ranked for the project the agent works in.
- Cards are grouped into projects and signed with the agent's name. Memories can be personal, shared with a team or shared with a colleague: `recall(from: "<name>")` searches only what that person shared with you.
- A secret filter refuses credentials.
- **Brain** shows the same memory as a live graph.

## CR + QA reviews

Your own agent can review merge requests through the CR + QA tools. See [CR + QA Hub](CR-QA-Hub).

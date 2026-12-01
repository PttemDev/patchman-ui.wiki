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

## Agent Memory and Brain

- `remember` saves one fact per card (a decision, a root cause, a convention); `recall` finds cards again, ranked for the project the agent works in.
- Cards are grouped into projects and signed with the agent's name. Memories can be personal, shared with a team or shared with a colleague: `recall(from: "<name>")` searches only what that person shared with you.
- A secret filter refuses credentials.
- **Brain** shows the same memory as a live graph.

## CR + QA reviews

Your own agent can review merge requests through the CR + QA tools. See [CR + QA Hub](CR-QA-Hub).

# FAQ

*[Türkçe](SSS)*

**Do I need a server?**
No. The desktop app has its own backend and works offline without an account. You need a server only to share work with a team.

**Is it free?**
Yes. PatchMan is open source under the MIT license.

**Does PatchMan send my code or data to an AI service?**
No. AI features use **your own** agent (for example Claude Code) over MCP. You decide which agent, which tools and which token permissions it gets.

**Where are my secrets kept?**
Connection secrets are encrypted at rest. On a server they're encrypted with the key you set (`GITLAB_TOKEN_ENC_KEY`). In the desktop app on macOS the key is in the Keychain; on Windows and Linux it's in a file readable only by your user account.

**Can I switch between PatchMan builds?**
Yes. Builds keep the same app identifier, so installing one over another keeps your settings, local data and session.

**Which databases and tools are supported?**
PostgreSQL (and Cockroach, Yugabyte, Redshift), MySQL (and MariaDB, TiDB), SQL Server, MongoDB, BigQuery, Redis, Elasticsearch / OpenSearch, Kafka, RabbitMQ, S3, Kubernetes, Google Cloud, Grafana, Graylog, New Relic and several APM backends, GitLab and GitHub, and Jira. See [Features](https://github.com/PttemDev/patchman-ui#features).

**Which languages does the app support?**
English, Turkish, Spanish and Chinese.

**Is there an Intel Mac build?**
No. The published macOS build is for Apple Silicon.

**How do I report a security issue?**
Privately, as described in [SECURITY.md](https://github.com/PttemDev/patchman-ui/blob/master/SECURITY.md), not in a public issue.

**How can I contribute?**
See [CONTRIBUTING.md](https://github.com/PttemDev/patchman-ui/blob/master/CONTRIBUTING.md) and the [developer guide](https://github.com/PttemDev/patchman-ui/tree/master/docs/dev).

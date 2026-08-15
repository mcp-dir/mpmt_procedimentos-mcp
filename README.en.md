# MP Mato Grosso (Procedimentos)

### MP Mato Grosso (Procedimentos) for Claude, ChatGPT and AI agents

Looks up out-of-court investigative proceedings of the Mato Grosso Public Prosecutor's Office for a person or company from the CPF or CNPJ. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `MP Mato Grosso (Procedimentos)`, URL `https://api.mcp.ai/p_mpmt_procedimentos`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mpmt_procedimentos&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tcG10X3Byb2NlZGltZW50b3MifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=mpmt_procedimentos&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_mpmt_procedimentos%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_mpmt_procedimentos
```

---

## 1 tool

| Tool | Description |
|---|---|
| `mpmt_procedimentos_consultar` | Consulta procedimentos investigatórios extrajudiciais do Ministério Público de Mato Grosso para uma pessoa ou empresa a partir do CPF ou CNPJ. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_mpmt_procedimentos` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.

---
name: mpmt_procedimentos-mcp
description: Skill da REST API do MP Mato Grosso (Procedimentos) na MCP.AI: 1 endpoint em /api/mpmt_procedimentos. Consulta procedimentos investigatórios extrajudiciais do Ministério Público de Mato Grosso para uma pessoa ou empresa a partir do CPF ou CNPJ. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# MP Mato Grosso (Procedimentos) — REST API skill

Você tem acesso à **MP Mato Grosso (Procedimentos)** REST API na MCP.AI.

> Consulta procedimentos investigatórios extrajudiciais do Ministério Público de Mato Grosso para uma pessoa ou empresa a partir do CPF ou CNPJ. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/mpmt_procedimentos
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/mpmt_procedimentos/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cnpj":"...","Cpf":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/mpmt_procedimentos/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `mpmt_procedimentos_consultar`

Consulta procedimentos investigatórios extrajudiciais do Ministério Público de Mato Grosso para uma pessoa ou empresa a partir do CPF ou CNPJ. _(POST /api/mpmt_procedimentos/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cnpj` | string | Sim | Parâmetro de consulta "Cnpj". |
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_mpmt_procedimentos` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

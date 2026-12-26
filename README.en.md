# MCP for Next Fit (official API, read only, beta)

### Your Next Fit gym, through the official API, inside Claude, ChatGPT and AI agents

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by Next Fit. Next Fit is a trademark of its respective owners, named only to identify the system.

Connect your gym's Next Fit account to Claude, ChatGPT, Cursor or your own agent through Next Fit's official API, with your own API key (a separate add-on you subscribe to inside Next Fit). Your agent tells you who is overdue and by how much, which contracts expire or were cancelled, how sales and cash flow went, which leads are open and who missed a class. Read only. Several locations per workspace. Personal documents (CPF, RG, address) stay out of answers unless you ask. Hosted: one URL, nothing to install. Beta.

- 💸 **Overdue accounts**: overdue total, aging buckets and largest debtors (says when a result is partial)
- 📄 **Contracts**: expiring, cancelled, ended and suspended, grouped by plan
- 🧾 **Receivables, sales and cash flow** by period and status
- 🎯 **Pipeline**: opportunities and leads
- 📅 **Schedule**: bookings, attendance and no-shows, including Gympass and TotalPass
- 🔒 **Read only**, CPF/RG/address hidden by default
- 👥 **Multiple locations** with nicknames
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for Next Fit` and **URL** `https://api.mcp.ai/p_nextfit`.

### Cursor

[➕ Install MCP for Next Fit in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=nextfit&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9uZXh0Zml0In0=)

### VS Code (Copilot Chat)

[➕ Install MCP for Next Fit in VS Code](vscode:mcp/install?name=nextfit&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_nextfit%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_nextfit
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Who is overdue at my gym? Show the overdue total and the 10 largest debtors
Which Next Fit contracts expire in the next 15 days, grouped by plan?
How did completed sales go this month? Add them up by week
Who missed yesterday's classes?
```

---

## 13 tools available

| Tool | Description |
|---|---|
| `nextfit_list_accounts` | Lista as contas Next Fit conectadas (uma por chave de API), com id e apelido. |
| `nextfit_clientes` | Lista os clientes (alunos) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. |
| `nextfit_leads` | Lista os leads (interessados que ainda não são clientes) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. |
| `nextfit_usuarios` | Lista os usuários do sistema (equipe: professores, consultores, recepção) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. |
| `nextfit_contratos` | Lista os contratos dos clientes (matrículas em planos) com status, datas de início, validade, renovação, bloqueio, suspensão e encerramento, valores, se é recorrente e as modalidades. |
| `nextfit_planos` | Lista os planos (contratos base) cadastrados na Next Fit, com id e descrição. |
| `nextfit_contas_receber` | Lista as contas a receber (mensalidades, parcelas) com cliente, vencimento, valor, status e o recebimento (data, valor recebido, desconto, multa, saldo). |
| `nextfit_movimentos_financeiros` | Lista os movimentos financeiros (entradas e saídas do caixa e das contas) com data, valor, multa, desconto, taxa, método de pagamento, status e cliente ou fornecedor. |
| `nextfit_vendas` | Lista as vendas com cliente, data, valores, desconto, status, se é Gympass ou TotalPass, itens, contratos e parcelas. |
| `nextfit_oportunidades` | Lista as oportunidades do funil de vendas (CRM) com pessoa, etapa, status (EmAberta, Ganhou, Perdeu), responsável, datas de ganho ou perda, motivo de perda e como conheceu. |
| `nextfit_agenda` | Lista as agendas (aulas, horários, serviços e locações) com início, fim, descrição e participantes: nome, status (Reservado, Presente, Falta, FaltaJustificada, Cancelado etc.) e origem (matrícula, app, Gympass, TotalP… |
| `nextfit_inadimplencia` | Resumo da inadimplência: contas a receber em aberto com vencimento antes de hoje, com total vencido, número de clientes, valor por faixa de atraso e os maiores devedores (com nome). |
| `nextfit_contratos_resumo` | Resumo de contratos de clientes num período, com quantidade, soma do valor, agrupamento por plano e a lista (até 100, com nome). |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a Next Fit product?**
No. It's an independent MCP.AI connector that uses Next Fit's official API with your own account's API key. No affiliation, sponsorship or endorsement by Next Fit.

**Do I need anything from Next Fit?**
Yes. The API is a separate add-on you subscribe to inside Next Fit (Loja, API Next Fit). Check its price with Next Fit.

**Can it change data?**
No. It is read only: it does not add members, mark payments, cancel contracts or edit the schedule. Workouts, physical assessments and turnstile check-ins are not in the API.

**How much does it cost?**
Free trial of 10 calls or 24 hours. Then US$ 5.90 a month per connected Next Fit account (R$ 29,90 in Brazil). The Next Fit API add-on is billed by Next Fit.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [nextfit@mcp.ai](mailto:nextfit@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-nextfit/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_nextfit` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.

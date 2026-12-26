# MCP for Next Fit

### A sua academia na Next Fit, pela API oficial, dentro do Claude, ChatGPT e agentes de IA

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso da Next Fit. Next Fit é marca de seus respectivos donos, citada só para identificar o sistema.

Conecte a sua academia na Next Fit ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial da Next Fit, com a sua chave de API (recurso contratado à parte dentro da Next Fit). O agente diz quem está inadimplente e quanto, que contratos vencem ou foram cancelados, como foram as vendas e o movimento financeiro, que leads estão em aberto e quem faltou nas aulas. Só leitura. Várias unidades por workspace. CPF, RG e endereço ficam fora das respostas, salvo pedido. Hospedado: uma URL, nada para instalar. Beta.

- 💸 **Inadimplência**: total vencido, faixas de atraso e maiores devedores (avisa quando o resultado é parcial)
- 📄 **Contratos**: a vencer, cancelados, encerrados e suspensos, por plano
- 🧾 **Contas a receber, vendas e movimento financeiro** por período e status
- 🎯 **Funil**: oportunidades e leads
- 📅 **Agenda**: reservas, presenças e faltas, inclusive Gympass e TotalPass
- 🔒 **Só leitura**, CPF/RG/endereço ocultos por padrão
- 👥 **Várias unidades** com apelido
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for Next Fit` e **URL** `https://api.mcp.ai/p_nextfit`.

### Cursor

[➕ Instalar MCP for Next Fit no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=nextfit&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9uZXh0Zml0In0=)

### VS Code (Copilot Chat)

[➕ Instalar MCP for Next Fit no VS Code](vscode:mcp/install?name=nextfit&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_nextfit%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_nextfit
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quem está inadimplente na minha academia? Mostre o total vencido e os 10 maiores devedores
Que contratos vencem nos próximos 15 dias na Next Fit, separados por plano?
Como foram as vendas concluídas este mês? Some por semana
Quem faltou nas aulas de ontem?
```

---

## 13 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto da Next Fit?**
Não. É um conector independente da MCP.AI que usa a API oficial da Next Fit com a chave de API da sua conta. Sem afiliação, patrocínio nem endosso da Next Fit.

**Preciso contratar algo na Next Fit?**
Sim. A API é um recurso contratado à parte na Next Fit (Loja, API Next Fit). Consulte o preço com a Next Fit.

**Ele altera dados?**
Não. É só leitura: não cadastra aluno, não dá baixa, não cancela contrato nem mexe na agenda. Treinos, avaliação física e catraca não estão na API.

**Quanto custa?**
Teste grátis de 10 chamadas ou 24 horas. Depois, R$ 29,90 por mês por conta da Next Fit conectada (US$ 5,90 fora do Brasil). A API da Next Fit é cobrada pela Next Fit.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [nextfit@mcp.ai](mailto:nextfit@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-nextfit/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_nextfit` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.

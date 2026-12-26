---
name: nextfit-mcp
description: The user's own Next Fit gym through Next Fit's official API (API key, a separate add-on; several locations per workspace), read only: overdue accounts (nextfit_inadimplencia), expiring/cancelled contracts (nextfit_contratos_resumo, nextfit_contratos), receivables (nextfit_contas_receber), sales (nextfit_vendas), cash flow (nextfit_movimentos_financeiros), pipeline (nextfit_oportunidades, nextfit_leads), clients (nextfit_clientes) and schedule attendance (nextfit_agenda). Never present a partial sum (completo=false) as a total. CPF/RG/address only with incluir_dados_sensiveis. Remote server at https://api.mcp.ai/p_nextfit.
---

# MCP for Next Fit — REST API skill

Você tem acesso à **MCP for Next Fit** REST API na MCP.AI.

> Conecte a sua academia na Next Fit ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial da Next Fit, com a sua chave de API (recurso contratado à parte dentro da Next Fit). O agente diz quem está inadimplente e quanto, que contratos vencem ou foram cancelados, como foram as vendas e o movimento financeiro, que leads estão em aberto e quem faltou nas aulas. Só leitura. Várias unidades por workspace. CPF, RG e endereço ficam fora das respostas, salvo pedido. Hospedado: uma URL, nada para instalar. Beta.

## Base URL

```
https://api.mcp.ai/api/nextfit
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
curl -X POST https://api.mcp.ai/api/nextfit/agenda \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/nextfit/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (13)

#### `nextfit_agenda`

Lista as agendas (aulas, horários, serviços e locações) com início, fim, descrição e participantes: nome, status (Reservado, Presente, Falta, FaltaJustificada, Cancelado etc.) e origem (matrícula, app _(POST /api/nextfit/agenda)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `data_desde` | string | Não | Agendas a partir desta data (AAAA-MM-DD). |
| `data_ate` | string | Não | Agendas até esta data (AAAA-MM-DD). |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_clientes`

Lista os clientes (alunos) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. _(POST /api/nextfit/clientes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | Não | Filtra pelo nome (ou parte dele). |
| `email` | string | Não | Filtra pelo e-mail. |
| `cpf` | string | Não | Filtra pelo CPF (com ou sem pontuação). O CPF não volta na resposta sem incluir_dados_sensiveis. |
| `inativo` | boolean | Não | true = só inativos; false = só ativos; omita para todos. |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `incluir_dados_sensiveis` | boolean | Não | Inclui CPF, RG, endereço e observação. Default false (LGPD; há alunos menores de idade). Use só se o usuário pedir esses dados. |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_contas_receber`

Lista as contas a receber (mensalidades, parcelas) com cliente, vencimento, valor, status e o recebimento (data, valor recebido, desconto, multa, saldo). _(POST /api/nextfit/contas/receber)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `codigo_cliente` | integer | Não | Código do cliente (aluno) na Next Fit, o id que nextfit_clientes devolve. |
| `status` | string | Não | Status da conta a receber. (Aberto, Recebido, Cancelado, Renegociado, EmAndamento) |
| `vencimento_desde` | string | Não | Vencimento a partir de (AAAA-MM-DD). |
| `vencimento_ate` | string | Não | Vencimento até (AAAA-MM-DD). |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_contratos`

Lista os contratos dos clientes (matrículas em planos) com status, datas de início, validade, renovação, bloqueio, suspensão e encerramento, valores, se é recorrente e as modalidades. _(POST /api/nextfit/contratos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `codigo_cliente` | integer | Não | Código do cliente (aluno) na Next Fit, o id que nextfit_clientes devolve. |
| `status` | string | Não | Status do contrato. (Ativo, Cancelado, Encerrado, Suspenso, Bloqueado, Agendado, Erro) |
| `inicio_desde` | string | Não | Início do contrato a partir de (AAAA-MM-DD). |
| `inicio_ate` | string | Não | Início do contrato até (AAAA-MM-DD). |
| `validade_desde` | string | Não | Validade (vencimento do contrato) a partir de (AAAA-MM-DD). |
| `validade_ate` | string | Não | Validade (vencimento do contrato) até (AAAA-MM-DD). |
| `encerramento_desde` | string | Não | Encerramento a partir de (AAAA-MM-DD). |
| `encerramento_ate` | string | Não | Encerramento até (AAAA-MM-DD). |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_contratos_resumo`

Resumo de contratos de clientes num período, com quantidade, soma do valor, agrupamento por plano e a lista (até 100, com nome). _(POST /api/nextfit/contratos/resumo)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo` | string | Não | Default a_vencer. (a_vencer, cancelados, encerrados, suspensos) |
| `dias` | integer | Não | a_vencer: janela em dias a partir de hoje (default 30). |
| `data_desde` | string | Não | Início do período (substitui o default do tipo) (AAAA-MM-DD). |
| `data_ate` | string | Não | Fim do período (substitui o default do tipo) (AAAA-MM-DD). |
| `data_por` | string | Não | Qual data do contrato o período usa (default: validade em a_vencer, encerramento nos demais). (validade, encerramento, alteracao) |
| `max_paginas` | integer | Não | Teto de páginas de 100 lidas (default 20, máximo 50). Se não couber, a resposta vem com completo=false e aviso. |
| `resolver_nomes` | boolean | Não | Busca o nome de cada cliente na lista de clientes (default true). false deixa só o codigo_cliente e gasta menos chamadas. |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_inadimplencia`

Resumo da inadimplência: contas a receber em aberto com vencimento antes de hoje, com total vencido, número de clientes, valor por faixa de atraso e os maiores devedores (com nome). _(POST /api/nextfit/inadimplencia)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `vencimento_desde` | string | Não | Considera só vencimentos a partir desta data (default: sem limite) (AAAA-MM-DD). |
| `vencimento_ate` | string | Não | Considera só vencimentos até esta data (default e máximo: ontem) (AAAA-MM-DD). |
| `codigo_cliente` | integer | Não | Código do cliente (aluno) na Next Fit, o id que nextfit_clientes devolve. |
| `maiores_devedores` | integer | Não | Quantos maiores devedores listar (default 10). |
| `max_paginas` | integer | Não | Teto de páginas de 100 lidas (default 20, máximo 50). Se não couber, a resposta vem com completo=false e aviso. |
| `resolver_nomes` | boolean | Não | Busca o nome de cada cliente na lista de clientes (default true). false deixa só o codigo_cliente e gasta menos chamadas. |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_leads`

Lista os leads (interessados que ainda não são clientes) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. _(POST /api/nextfit/leads)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | Não | Filtra pelo nome (ou parte dele). |
| `email` | string | Não | Filtra pelo e-mail. |
| `cpf` | string | Não | Filtra pelo CPF (com ou sem pontuação). O CPF não volta na resposta sem incluir_dados_sensiveis. |
| `inativo` | boolean | Não | true = só inativos; false = só ativos; omita para todos. |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `incluir_dados_sensiveis` | boolean | Não | Inclui CPF, RG, endereço e observação. Default false (LGPD; há alunos menores de idade). Use só se o usuário pedir esses dados. |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_list_accounts`

Lista as contas Next Fit conectadas (uma por chave de API), com id e apelido. _(POST /api/nextfit/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_movimentos_financeiros`

Lista os movimentos financeiros (entradas e saídas do caixa e das contas) com data, valor, multa, desconto, taxa, método de pagamento, status e cliente ou fornecedor. _(POST /api/nextfit/movimentos/financeiros)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `codigo_conta_financeira` | integer | Não | Código da conta financeira. |
| `status` | string | Não | Status do movimento. (AguardandoEfetivacao, Efetivado) |
| `movimento_desde` | string | Não | Data da movimentação a partir de (AAAA-MM-DD). |
| `movimento_ate` | string | Não | Data da movimentação até (AAAA-MM-DD). |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_oportunidades`

Lista as oportunidades do funil de vendas (CRM) com pessoa, etapa, status (EmAberta, Ganhou, Perdeu), responsável, datas de ganho ou perda, motivo de perda e como conheceu. _(POST /api/nextfit/oportunidades)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `codigo_pessoa` | integer | Não | Código da pessoa (lead ou cliente). |
| `inativo` | boolean | Não | true = só inativas; false = só ativas; omita para todas. |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_planos`

Lista os planos (contratos base) cadastrados na Next Fit, com id e descrição. _(POST /api/nextfit/planos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `inativo` | boolean | Não | true = só inativos; false = só ativos; omita para todos. |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_usuarios`

Lista os usuários do sistema (equipe: professores, consultores, recepção) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo. _(POST /api/nextfit/usuarios)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | Não | Filtra pelo nome (ou parte dele). |
| `email` | string | Não | Filtra pelo e-mail. |
| `cpf` | string | Não | Filtra pelo CPF (com ou sem pontuação). O CPF não volta na resposta sem incluir_dados_sensiveis. |
| `inativo` | boolean | Não | true = só inativos; false = só ativos; omita para todos. |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `incluir_dados_sensiveis` | boolean | Não | Inclui CPF, RG, endereço e observação. Default false (LGPD; há alunos menores de idade). Use só se o usuário pedir esses dados. |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

#### `nextfit_vendas`

Lista as vendas com cliente, data, valores, desconto, status, se é Gympass ou TotalPass, itens, contratos e parcelas. _(POST /api/nextfit/vendas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `codigo_cliente` | integer | Não | Código do cliente (aluno) na Next Fit, o id que nextfit_clientes devolve. |
| `status` | string | Não | Status da venda. (Concluida, Cancelada, Pendente, Agendada, Erro, Processando) |
| `data_desde` | string | Não | Data da venda a partir de (AAAA-MM-DD). |
| `data_ate` | string | Não | Data da venda até (AAAA-MM-DD). |
| `alterado_desde` | string | Não | Só registros alterados a partir desta data (AAAA-MM-DD). |
| `alterado_ate` | string | Não | Só registros alterados até esta data (AAAA-MM-DD). |
| `skip` | integer | Não | Quantos itens pular (default 0). Use o proximo_skip da resposta para a próxima página. |
| `take` | integer | Não | Itens por página (default 50, máximo 100). |
| `account` | string | Não | Quando há mais de uma conta Next Fit conectada: id ou apelido da conexão. Veja nextfit_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_nextfit` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

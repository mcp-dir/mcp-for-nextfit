# Ferramentas

MCP for Next Fit expõe 13 ferramentas (todas somente leitura).

### 1. `nextfit_list_accounts`
**Input**: `account` (opcional)

Lista as contas Next Fit conectadas (uma por chave de API), com id e apelido.

### 2. `nextfit_clientes`
**Input**: `nome` (opcional), `email` (opcional), `cpf` (opcional), `inativo` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `incluir_dados_sensiveis` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os clientes (alunos) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo.

### 3. `nextfit_leads`
**Input**: `nome` (opcional), `email` (opcional), `cpf` (opcional), `inativo` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `incluir_dados_sensiveis` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os leads (interessados que ainda não são clientes) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo.

### 4. `nextfit_usuarios`
**Input**: `nome` (opcional), `email` (opcional), `cpf` (opcional), `inativo` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `incluir_dados_sensiveis` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os usuários do sistema (equipe: professores, consultores, recepção) da Next Fit com nome, telefone, e-mail, sexo, nascimento, data de cadastro e se está inativo.

### 5. `nextfit_contratos`
**Input**: `codigo_cliente` (opcional), `status` (opcional), `inicio_desde` (opcional), `inicio_ate` (opcional), `validade_desde` (opcional), `validade_ate` (opcional), `encerramento_desde` (opcional), `encerramento_ate` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os contratos dos clientes (matrículas em planos) com status, datas de início, validade, renovação, bloqueio, suspensão e encerramento, valores, se é recorrente e as modalidades.

### 6. `nextfit_planos`
**Input**: `inativo` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os planos (contratos base) cadastrados na Next Fit, com id e descrição.

### 7. `nextfit_contas_receber`
**Input**: `codigo_cliente` (opcional), `status` (opcional), `vencimento_desde` (opcional), `vencimento_ate` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista as contas a receber (mensalidades, parcelas) com cliente, vencimento, valor, status e o recebimento (data, valor recebido, desconto, multa, saldo).

### 8. `nextfit_movimentos_financeiros`
**Input**: `codigo_conta_financeira` (opcional), `status` (opcional), `movimento_desde` (opcional), `movimento_ate` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista os movimentos financeiros (entradas e saídas do caixa e das contas) com data, valor, multa, desconto, taxa, método de pagamento, status e cliente ou fornecedor.

### 9. `nextfit_vendas`
**Input**: `codigo_cliente` (opcional), `status` (opcional), `data_desde` (opcional), `data_ate` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista as vendas com cliente, data, valores, desconto, status, se é Gympass ou TotalPass, itens, contratos e parcelas.

### 10. `nextfit_oportunidades`
**Input**: `codigo_pessoa` (opcional), `inativo` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista as oportunidades do funil de vendas (CRM) com pessoa, etapa, status (EmAberta, Ganhou, Perdeu), responsável, datas de ganho ou perda, motivo de perda e como conheceu.

### 11. `nextfit_agenda`
**Input**: `data_desde` (opcional), `data_ate` (opcional), `alterado_desde` (opcional), `alterado_ate` (opcional), `skip` (opcional), `take` (opcional), `account` (opcional)

Lista as agendas (aulas, horários, serviços e locações) com início, fim, descrição e participantes: nome, status (Reservado, Presente, Falta, FaltaJustificada, Cancelado etc.) e origem (matrícula, app, Gympass, TotalP…

### 12. `nextfit_inadimplencia`
**Input**: `vencimento_desde` (opcional), `vencimento_ate` (opcional), `codigo_cliente` (opcional), `maiores_devedores` (opcional), `max_paginas` (opcional), `resolver_nomes` (opcional), `account` (opcional)

Resumo da inadimplência: contas a receber em aberto com vencimento antes de hoje, com total vencido, número de clientes, valor por faixa de atraso e os maiores devedores (com nome).

### 13. `nextfit_contratos_resumo`
**Input**: `tipo` (opcional), `dias` (opcional), `data_desde` (opcional), `data_ate` (opcional), `data_por` (opcional), `max_paginas` (opcional), `resolver_nomes` (opcional), `account` (opcional)

Resumo de contratos de clientes num período, com quantidade, soma do valor, agrupamento por plano e a lista (até 100, com nome).

## Prompts de exemplo

```
Quem está inadimplente na minha academia? Mostre o total vencido e os 10 maiores devedores
Que contratos vencem nos próximos 15 dias na Next Fit, separados por plano?
Como foram as vendas concluídas este mês? Some por semana
Quem faltou nas aulas de ontem?
```

> 📋 **Quadro Kanban Oficial da Sprint 2:** [Acessar GitHub Projects](https://github.com/users/pablotrajano/projects/1/views/1)

**Matrícula:** 231011687  
**Papel no Grupo:** Desenvolvedor Full-Stack  
**Responsabilidades na Sprint 2:**
- **Issue #6 (MVP):** Validação de Entrada na Catraca
- **Issue #10 (Extra):** Cardápio da Refeição Atual

---

## 1. Resumo das Contribuições

| Issue | Tipo | Funcionalidade | Branch | Pull Request | Status |
| :---: | :---: | :--- | :--- | :---: | :--- |
| **#6** | **MVP** | Validação de Entrada na Catraca | `feat/issue-06-validacao-catraca-luiz` | [PR #9](https://github.com/Eduardoruas04/UnB_RU/pull/9) | Integrada à `sprint-2` |
| **#10** | **Extra** | Cardápio da Refeição Atual | `feat/issue-10-cardapio-atual-luiz` | [PR #10](https://github.com/Eduardoruas04/UnB_RU/pull/10) | Integrada à `sprint-2` |

## 2. Issue #6 (MVP) — Validação de Entrada na Catraca

Implementação do fluxo de leitura da matrícula na aplicação de controle. A tela consulta a catraca ativa e o turno em atendimento, localiza o estudante e verifica se há saldo suficiente antes de enviar a liberação.

### Regras de Negócio e Domínio

- Estudante não cadastrado, ausência de turno em atendimento e saldo insuficiente são tratados sem liberar a entrada.
- Ao autorizar a entrada, o sistema registra um acesso pendente e mantém o saldo sem alteração até a catraca confirmar a passagem.
- Na confirmação, o preço do turno é debitado da carteira e registrado no acesso em uma transação.
- Se a passagem não for confirmada, o acesso é encerrado sem débito. A confirmação e o encerramento só são aceitos enquanto o acesso aguarda passagem.
- O turno em atendimento é determinado pelo horário de Brasília, considerando o início do turno e excluindo o horário final.

### Validação Automatizada

- **Cucumber (BDD):** 7 casos de aceitação cobrindo saldo maior ou igual ao preço, débito após a passagem, saldo insuficiente, matrícula desconhecida e tentativa sem passagem.
- **RSpec:** 16 exemplos em `spec/models/acesso_passagem_spec.rb`, `spec/models/turno_em_atendimento_spec.rb` e `spec/requests/catraca_operacao_spec.rb`.

## 3. Issue #10 (Extra) — Cardápio da Refeição Atual

Implementação da consulta ao cardápio do dia e da refeição que está em atendimento. A busca considera o turno atual, a data local e apenas restaurantes ativos.

### Regras de Negócio e Domínio

- Exibe as opções padrão, ovolactovegetariana e vegetariana estrita da refeição atual.
- Identifica cada item como opção do cardápio e apresenta seu tipo como complemento ou prato principal.
- Não mistura o cardápio de outra refeição com o cardápio atual.
- Informa quando não há refeição em atendimento ou quando o cardápio não está disponível; cardápios de restaurantes inativos não são exibidos.

### Validação Automatizada

- **Cucumber (BDD):** 7 casos de aceitação cobrindo café da manhã, almoço e jantar, seleção da refeição atual, indisponibilidade do cardápio e ausência de refeição em atendimento.
- **RSpec:** 7 exemplos em `spec/models/item_cardapio_opcao_spec.rb` e `spec/requests/cardapios_spec.rb`.

## 4. Arquivos Principais

| Funcionalidade | Arquivos |
| :--- | :--- |
| **Issue #6** | `app/controllers/catraca_operacao_controller.rb`, `app/models/acesso.rb`, `app/models/turno.rb`, `app/views/catraca_operacao/show.html.erb` |
| **Issue #10** | `app/controllers/cardapios_controller.rb`, `app/models/item_cardapio.rb`, `app/views/cardapios/atual.html.erb` |
| **Testes BDD** | `features/step_definitions/validacao_de_entrada_steps.rb`, `features/step_definitions/cardapio_da_refeicao_atual_steps.rb` |

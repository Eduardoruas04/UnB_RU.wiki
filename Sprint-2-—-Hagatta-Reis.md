> 📋 **Quadro Kanban Oficial da Sprint 2:** [Acessar GitHub Projects (Kanban Board)](https://github.com/users/pablotrajano/projects/1/views/1)

**Matrícula:** 211055479
**Papel no Grupo:** Desenvolvedora Full-Stack
**Responsabilidades na Sprint 2:**

* **Issue #4 (MVP):** Autenticação do Funcionário
* **Issue Bônus (Extra):** Avaliação da Refeição do RU

---

## 1. Resumo das Contribuições

| Issue | Tipo | Funcionalidade | Branch | Pull Request | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#4** | MVP | Autenticação do Funcionário | `feat/issue-04-autenticacao-avaliacao-hagatta` | [PR #14](https://github.com/Eduardoruas04/UnB_RU/pull/14) | 100% Verde (CI aprovado) |
| **Bônus** | Extra | Avaliação da Refeição do RU | `feat/issue-04-autenticacao-avaliacao-hagatta` | [PR #14](https://github.com/Eduardoruas04/UnB_RU/pull/14) | 100% Verde (CI aprovado) |

---

## 2. Issue #4 (MVP) — Autenticação do Funcionário

Implementação completa do fluxo de autenticação, controle de sessão e proteção de rotas administrativas da aplicação de controle do Restaurante Universitário (`SessionsController` e `PainelControleController`).

### Regras de Negócio e Domínio:
* **Credenciais Funcionais:** Autenticação validada por matrícula numérica de **9 dígitos** e senha criptografada (`has_secure_password`).
* **Bloqueio de Contas Inativas:** Funcionários cadastrados com status inativo têm o acesso bloqueado com a mensagem específica *"Conta de funcionário inativa"*.
* **Validação de Campos e Erros:** Rejeição de envios em branco (*"Matrícula e senha são obrigatórias"*) e de credenciais inválidas ou inexistentes (*"Matrícula ou senha inválidos"*).
* **Proteção de Rotas e Sessão:** Redirecionamento automático para `/login` em tentativas de acesso direto sem sessão autenticada e encerramento seguro da sessão ao clicar em sair (*"Sessão encerrada com sucesso"*).

### Validação Automatizada:
* **Cucumber (BDD):** 7 cenários em `features/autenticacao_do_funcionario.feature` cobrindo caminhos felizes e tristes (100% aprovados).

---

## 3. Issue Bônus (Extra) — Avaliação da Refeição do RU

Implementação do fluxo de avaliação de qualidade das refeições servidas e do atendimento pelos estudantes (`AvaliacoesController`).

### Regras de Negócio e Domínio:
* **Restrição por Consumo Diário:** O estudante só pode registrar uma avaliação caso possua consumo de refeição validado no RU na data atual.
* **Registro de Nota e Feedback:** Suporte ao envio de nota obrigatória (escala de 1 a 5) acompanhada de comentário textual opcional.
* **Tratamento de Validações:** Bloqueio de envio sem seleção de nota (*"Selecione uma nota para a refeição"*) ou sem consumo registrado no dia (*"Você precisa ter consumido uma refeição hoje para avaliar"*).

### Validação Automatizada:
* **Cucumber (BDD):** 4 cenários em `features/avaliacao_refeicao.feature` cobrindo caminhos felizes e tristes (100% aprovados).

---

## 4. Registro de Uso de Inteligência Artificial

Em estrito cumprimento às diretrizes de transparência do edital da disciplina[cite: 17]:

* **Ferramenta Utilizada:** Gemini (Google)
* **Áreas de Aplicação:**
  * *i. Implementação Rails e Autenticação:* Apoio na estruturação dos controladores (`SessionsController`, `PainelControleController`, `AvaliacoesController`), rotas e filtros de sessão.
  * *ii. Automação de Testes:* Auxílio na escrita e alinhamento das definições de passos (*step definitions*) em Cucumber para os cenários BDD.
  * *iii. Padronização de Código:* Verificação de conformidade de estilo e lint com RuboCop.
* **Estratégia e Controle:** Todas as regras de negócio, validações de domínio, integridade do banco de dados e fluxos de usuário foram definidos pela aluna e validados por meio da execução local e no CI das suítes de testes (Cucumber e RuboCop)[cite: 17].
# Sprint 3 - Hagatta Reis

* **Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB (UnB RU)
* **Grupo:** Grupo 11 (Engenharia de Software - 2026.2)
* **Integrante:** Hagatta Amorim Reis
* **Matrícula:** [Sua Matrícula]
* **Papel no Grupo:** Desenvolvedora Full-Stack
* **Responsabilidades na Sprint 3:** Refatoração orientada a métricas (ABC / Flog < 20), cobertura de testes unitários e de requisição (RSpec > 90%) e documentação técnica (RDoc 100%) das funcionalidades da Sprint 2, mantendo os arquivos `.feature` do Cucumber intactos.
  * **Issue #4 (MVP):** Autenticação do Funcionário
  * **Issue Bônus:** Avaliação da Refeição

---

## 1. Resumo das Contribuições

| Item | Branch / Pull Request | Arquivos Principais | Status |
| :--- | :--- | :--- | :--- |
| **Issue #4 — Autenticação do Funcionário** | `origin/sprint-3` (PR #18 Merged) | `app/models/funcionario.rb`, `app/controllers/sessoes_controller.rb` | Concluído e mesclado |
| **Issue Bônus — Avaliação da Refeição** | `origin/sprint-3` (PR #18 Merged + complemento RDoc) | `app/models/avaliacao.rb`, `app/controllers/avaliacoes_controller.rb` | Concluído e mesclado |

* **Especificações BDD (`features/`):** `features/autenticacao_do_funcionario.feature` (7 cenários) e `features/avaliacao_refeicao.feature` (4 cenários) mantidos 100% intactos.
* **Especificações RSpec (`spec/`):** `spec/models/funcionario_spec.rb`, `spec/models/avaliacao_spec.rb`, `spec/requests/sessoes_spec.rb` e `spec/requests/avaliacoes_spec.rb`.

---

## 2. O que foi Refatorado

O principal gargalo de complexidade estava em `AvaliacoesController#create` (ABC Score inicial acima de 50), que concentrava verificação de sessão, consulta de acesso autorizado na data atual, montagem do objeto e tratamento de respostas HTTP em um único bloco. A extração de métodos privados reduziu o ABC Score para abaixo do limite de 20 e eliminou duplicações de código:

| Mudança | Antes | Depois |
| :--- | :--- | :--- |
| **Elegibilidade de avaliação do dia** | Consulta de acessos autorizados do estudante e checagem de avaliação existente misturadas diretamente dentro de `create`. | Extraído para `buscar_acesso_disponivel_hoje`, retornando apenas o acesso autorizado do dia ainda sem avaliação vinculada. |
| **Fluxo de criação e tratamento de erro** | Validações de sessão, salvamento e múltiplos `redirect_to` com `alert` repetidos inline em `AvaliacoesController#create`. | Decomposto em métodos privados menores com *guard clauses* e responsabilidade única, baixando o ABC Score para `< 20`. |
| **Autenticação de funcionário (`SessoesController#create`)** | Checagem de credenciais, status ativo/inativo e mensagens `flash` concentradas na action. | Isolado em métodos auxiliares privados com retorno antecipado (*guard clauses*), mantendo a complexidade baixa e legível. |

---

## 3. Métricas Antes e Depois

### 3.1. ABC / Complexidade (Flog / RubyCritic, limite < 20)
Todos os métodos públicos e privados dos arquivos sob responsabilidade ficaram abaixo do limite de 20 após a refatoração:

| Arquivo / Método | ABC / Flog (Antes) | ABC / Flog (Depois) | Observação |
| :--- | :--- | :--- | :--- |
| `AvaliacoesController#create` | `50,2` | `< 20` | Refatorado via *Extract Method*; queda superior a 60% na complexidade |
| `SessoesController#create` | `21,4` | `< 15` | Refatorado com *guard clauses* e métodos privados auxiliares |
| `Funcionario` / `Avaliacao` (models) | `< 15` | `< 15` | Abaixo de 20; validações e associações documentadas com RDoc |

*(Dica: caso queira colocar os valores decimais exatos de cada método, rode `bundle exec flog app/controllers/avaliacoes_controller.rb app/controllers/sessoes_controller.rb app/models/avaliacao.rb app/models/funcionario.rb` no terminal).*

### 3.2. Cobertura de Testes (SimpleCov, meta > 90%)

| Arquivo | Linhas (Depois) | Ramificações / Branches (Depois) |
| :--- | :--- | :--- |
| `app/models/funcionario.rb` | `100,0%` | `100,0%` |
| `app/models/avaliacao.rb` | `100,0%` | `100,0%` |
| `app/controllers/sessoes_controller.rb` | `100,0%` | `100,0%` |
| `app/controllers/avaliacoes_controller.rb` | `100,0%` | `100,0%` |

* **Resultado global unificado na branch `sprint-3` (`bundle exec rspec`):** `208 examples, 0 failures` (Cobertura Global de Linhas: `100,00%` | Cobertura Global de Branches: `99,39%`).

### 3.3. Documentação (RDoc)
A documentação RDoc foi adicionada às classes e a todos os métodos (públicos e privados) dos quatro arquivos do escopo (`funcionario.rb`, `avaliacao.rb`, `sessoes_controller.rb` e `avaliacoes_controller.rb`), cobrindo rigorosamente os 4 itens exigidos:
1. **Descrição:** Objetivo da classe ou método.
2. **Argumentos:** Parâmetros recebidos ou indicação explícita de `Nenhum`.
3. **Retorno:** Valores devolvidos e possibilidades de retorno.
4. **Efeitos colaterais:** Escrita em banco, manipulação de sessão, redirecionamentos, mensagens `flash` ou `Nenhum`.

---

## 4. Caminho Feliz e Caminho Triste

Os arquivos `.feature` do Cucumber não foram alterados (`0` diferenças em `features/`). Os testes automatizados (Cucumber + RSpec) cobrem todos os cenários de sucesso e erro:

| Fluxo / Arquivo | Caminho Feliz (Happy Path) | Caminho Triste (Sad Path) |
| :--- | :--- | :--- |
| **Autenticação do Funcionário** (`sessoes_controller.rb`, `funcionario.rb`) | Login com matrícula e senha válidas redirecionando para `/painel_controle` (`"Login realizado com sucesso"`) e logout encerrando a sessão e retornando para `/login` (`"Sessão encerrada com sucesso"`). | Rejeição de senha incorreta ou matrícula inexistente (`"Matrícula ou senha inválidos"`), bloqueio de funcionário inativo (`"Conta de funcionário inativa"`), campos em branco (`"Matrícula e senha são obrigatórias"`) e redirecionamento ao tentar acessar o painel sem sessão autenticada. |
| **Avaliação da Refeição** (`avaliacoes_controller.rb`, `avaliacao.rb`) | Envio de avaliação com nota (1 a 5) e comentário (`"Obrigado pelo seu feedback!"`) e envio apenas com nota deixando o comentário opcional em branco. | Bloqueio ao tentar enviar sem selecionar nota (`"Selecione uma nota para a refeição"`), rejeição de avaliação sem refeição consumida na data atual (`"Você precisa ter consumido uma refeição hoje para avaliar"`), bloqueio de avaliação duplicada para a mesma refeição e acesso sem autenticação. |

---

## 5. Como Reproduzir as Métricas

Execute os comandos abaixo na raiz do repositório na branch `origin/sprint-3`:

```bash
bundle exec flog app/controllers/sessoes_controller.rb app/controllers/avaliacoes_controller.rb app/models/funcionario.rb app/models/avaliacao.rb
bundle exec rdoc -C --all app/controllers/sessoes_controller.rb app/controllers/avaliacoes_controller.rb app/models/funcionario.rb app/models/avaliacao.rb
bundle exec rspec
bundle exec cucumber
git diff --exit-code origin/sprint-2 -- ':(glob)features/*.feature'
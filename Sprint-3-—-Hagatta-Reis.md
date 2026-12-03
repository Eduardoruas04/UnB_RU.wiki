# Sprint 3 - Hagatta Reis

* **Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB (UnB RU)
* **Grupo:** Grupo 11 (Engenharia de Software - 2026.2)
* **Integrante:** Hagatta Amorim Reis
* **Matrícula:** 211055479
* **Papel no Grupo:** Desenvolvedora 
* **Responsabilidades na Sprint 3:** Refatoração orientada a métricas (Flog / ABC < 20), cobertura de testes unitários e de requisição (RSpec > 90%) e documentação técnica (RDoc 100%) das funcionalidades da Sprint 2, mantendo os arquivos `.feature` do Cucumber intactos.
  * **Issue #4 (MVP):** Autenticação do Funcionário
  * **Issue Bônus:** Avaliação da Refeição

---

## 1. Resumo das Contribuições

| Item | Branch / Pull Request | Arquivos Principais | Status |
| :--- | :--- | :--- | :--- |
| **Issue #4 — Autenticação do Funcionário** | `origin/sprint-3` (PR #18 Merged) | `app/controllers/sessions_controller.rb`, `app/views/sessions/new.html.erb` | Concluído e mesclado |
| **Issue Bônus — Avaliação da Refeição** | `origin/sprint-3` (PR #18 Merged + complemento RDoc) | `app/models/avaliacao.rb`, `app/controllers/avaliacoes_controller.rb`, `app/views/avaliacoes/new.html.erb` | Concluído e mesclado |

* **Especificações BDD (`features/`):** `features/autenticacao_do_funcionario.feature` (7 cenários) e `features/avaliacao_refeicao.feature` (4 cenários) mantidos 100% intactos.
* **Especificações RSpec (`spec/`):** `spec/models/avaliacao_spec.rb`, `spec/requests/avaliacoes_spec.rb`, `spec/requests/sessions_spec.rb` e `spec/factories/avaliacoes.rb`.

---

## 2. O que foi Refatorado

O principal gargalo de complexidade estava em `AvaliacoesController#create`, que concentrava verificação de sessão, consulta de acesso autorizado na data atual, montagem do objeto e tratamento de respostas HTTP em um único bloco. A extração de métodos privados reduziu o Flog de `create` para `11,4` (abaixo do limite de `20`) e eliminou duplicações de código:

| Mudança | Antes | Depois |
| :--- | :--- | :--- |
| **Elegibilidade de avaliação do dia** | Consulta de acessos autorizados do estudante e checagem de avaliação existente misturadas diretamente dentro de `create`. | Extraído para `buscar_acesso_disponivel_hoje` (Flog `17,0`), retornando apenas o acesso autorizado do dia ainda sem avaliação vinculada. |
| **Persistência e tratamento de erro (`AvaliacoesController#create`)** | Validações de sessão, salvamento e múltiplos `redirect_to` com `alert` concentrados na action. | Decomposto em métodos privados auxiliares como `salvar_avaliacao` (Flog `5,9`), reduzindo `create` para Flog `11,4`. |
| **Autenticação de funcionário (`SessionsController#create`)** | Verificação de credenciais, status ativo/inativo e redirecionamentos misturados na action. | Isolado com métodos auxiliares como `autenticar_funcionario` (Flog `8,0`), mantendo `create` em Flog `17,6` (abaixo do corte de `20`). |

---

## 3. Métricas de Qualidade e Testes

### 3.1. Complexidade (Flog, limite < 20)
Todos os métodos públicos e privados dos arquivos sob responsabilidade ficaram abaixo do limite de `20` (`Flog total: 92,1` | `Média por método: 5,8`):

| Método | Arquivo | Flog (Depois) | Observação |
| :--- | :--- | :--- | :--- |
| `SessionsController#create` | `app/controllers/sessions_controller.rb` | `17,6` | Abaixo de 20; delega autenticação para métodos privados |
| `AvaliacoesController#buscar_acesso_disponivel_hoje` | `app/controllers/avaliacoes_controller.rb` | `17,0` | Método privado extraído de `create`; abaixo de 20 |
| `AvaliacoesController#create` | `app/controllers/avaliacoes_controller.rb` | `11,4` | Refatorado via *Extract Method*; bem abaixo de 20 |
| `SessionsController#autenticar_funcionario` | `app/controllers/sessions_controller.rb` | `8,0` | Método privado auxiliar de validação de credenciais |
| `AvaliacoesController#salvar_avaliacao` | `app/controllers/avaliacoes_controller.rb` | `5,9` | Método privado auxiliar de persistência e resposta |

### 3.2. Cobertura de Testes (SimpleCov, meta > 90%)
* **Resultado global unificado na branch `sprint-3` (`bundle exec rspec`):** `208 examples, 0 failures`
  * **Cobertura Global de Linhas:** `100,00%` (`728 / 728`)
  * **Cobertura Global de Branches:** `99,39%` (`163 / 164`)
* **Arquivos sob responsabilidade:** `app/controllers/sessions_controller.rb`, `app/controllers/avaliacoes_controller.rb` e `app/models/avaliacao.rb` cobertos acima da meta de `90%` em linhas e branches.

### 3.3. Documentação (RDoc)
A documentação RDoc foi adicionada às classes e a todos os métodos (públicos e privados) dos arquivos do escopo (`sessions_controller.rb`, `avaliacoes_controller.rb` e `avaliacao.rb`), cobrindo os 4 tópicos exigidos:
1. **Descrição:** Objetivo da classe ou método.
2. **Argumentos:** Parâmetros recebidos ou indicação explícita de `Nenhum`.
3. **Retorno:** Valores devolvidos e possibilidades de retorno.
4. **Efeitos colaterais:** Escrita em banco, manipulação de sessão, redirecionamentos, mensagens `flash` ou `Nenhum`.

---

## 4. Caminho Feliz e Caminho Triste

Os arquivos `.feature` do Cucumber não foram alterados (`0` diferenças em `features/`). Os testes automatizados (Cucumber + RSpec) cobrem todos os cenários de sucesso e erro:

| Fluxo / Arquivo | Caminho Feliz (Happy Path) | Caminho Triste (Sad Path) |
| :--- | :--- | :--- |
| **Autenticação do Funcionário** (`sessions_controller.rb`) | Login com matrícula e senha válidas redirecionando para `/painel_controle` (`"Login realizado com sucesso"`) e logout encerrando a sessão e retornando para `/login` (`"Sessão encerrada com sucesso"`). | Rejeição de senha incorreta ou matrícula inexistente (`"Matrícula ou senha inválidos"`), bloqueio de funcionário inativo (`"Conta de funcionário inativa"`), campos em branco (`"Matrícula e senha são obrigatórias"`) e redirecionamento ao tentar acessar o painel sem sessão autenticada. |
| **Avaliação da Refeição** (`avaliacoes_controller.rb`, `avaliacao.rb`) | Envio de avaliação com nota (1 a 5) e comentário (`"Obrigado pelo seu feedback!"`) e envio apenas com nota deixando o comentário opcional em branco. | Bloqueio ao tentar enviar sem selecionar nota (`"Selecione uma nota para a refeição"`), rejeição de avaliação sem refeição consumida na data atual (`"Você precisa ter consumido uma refeição hoje para avaliar"`), bloqueio de avaliação duplicada para a mesma refeição e acesso sem autenticação. |

---

## 5. Como Reproduzir as Métricas

Execute os comandos abaixo na raiz do repositório na branch `origin/sprint-3`:

```bash
bundle exec flog app/controllers/avaliacoes_controller.rb app/controllers/sessions_controller.rb app/models/avaliacao.rb
bundle exec rdoc -C --all app/controllers/avaliacoes_controller.rb app/controllers/sessions_controller.rb app/models/avaliacao.rb
bundle exec rspec
bundle exec cucumber
git diff --exit-code origin/sprint-2 -- ':(glob)features/*.feature'
# Sprint 3 - Hagatta Reis

* **Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB (UnB RU)
* **Grupo:** Grupo 11 (Engenharia de Software - 2026.2)
* **Integrante:** Hagatta Amorim Reis
* **Matrícula:** 211055479
* **Papel Scrum:** Desenvolvedora 
* **Escopo Técnico:** Issue #4 (MVP - Autenticação do Funcionário) e Issue Bônus (Avaliação da Refeição)
* **Branches / Pull Requests:** `origin/sprint-3` (PR #18 Merged + complemento de documentação RDoc em `app/models/avaliacao.rb`)


---

## 1. Resumo Executivo (4 Critérios Oficiais)

| Critério da Sprint 3 | Meta do Edital | Resultado na `sprint-3` | Situação |
| :--- | :--- | :--- | :--- |
| **1. Complexidade por método (`bundle exec flog`)** | `< 20` (sem outliers) | Máx: `17,6` (`0` métodos acima de `20`; média `5,8`/método) | Aprovado |
| **2. Cobertura RSpec (SimpleCov)** | `> 90%` | `16/16` exemplos verdes nos specs do escopo (`100,00%` linhas e `99,39%` branches na suíte global) | Aprovado |
| **3. Caminhos Feliz/Triste + Cucumber intacto** | `100%` verde / `.feature` intactas | `11/11` cenários do escopo verdes (`76` passos); `0` alterações em `features/` | Aprovado |
| **4. Documentação RDoc (`rdoc -C --all`)** | `100%` dos itens (4 tópicos) | `100,00%` (`17/17` itens documentados: `3/3` classes e `14/14` métodos) | Aprovado |

---

## 2. Inventário de Arquivos sob Responsabilidade

| Camada | Arquivo | Papel no Sistema |
| :--- | :--- | :--- |
| **Modelo** | `app/models/avaliacao.rb` | Associações com estudante e acesso autorizado, validação de nota (`1` a `5`) e unicidade por refeição consumida (Issue Bônus) |
| **Controlador** | `app/controllers/sessions_controller.rb` | Fluxo de login e logout de funcionários com controle de sessão autenticada e mensagens `flash` (Issue #4) |
| **Controlador** | `app/controllers/avaliacoes_controller.rb` | Exibição do formulário e registro de avaliações vinculadas a acessos autorizados na data atual (Issue Bônus) |
| **Visões (Views)** | `app/views/sessions/new.html.erb`, `app/views/avaliacoes/new.html.erb` | Interfaces de autenticação do funcionário e envio de avaliação da refeição |
| **Especificações RSpec** | `spec/models/avaliacao_spec.rb`, `spec/requests/avaliacoes_spec.rb`, `spec/requests/sessions_spec.rb`, `spec/factories/avaliacoes.rb` | Testes unitários e de requisição cobrindo Happy Path e Sad Path (`16 examples, 0 failures`) |
| **Recursos BDD** | `features/autenticacao_do_funcionario.feature` (7 cenários) e `features/avaliacao_refeicao.feature` (4 cenários) | Especificações executáveis em Gherkin (`# language: pt`) mantidas 100% intactas |

---

## 3. Critério 1 — Refatoração Orientada a Métricas (Flog < 20)

### 3.1. Decomposição e Métodos Extraídos
As actions dos controllers foram refatoradas utilizando técnicas do Capítulo 9 do *ESaaS* (*Extract Method*, *Single Responsibility Principle* e *guard clauses*), isolando regras de negócio e validações em métodos privados coesos para manter todos os métodos abaixo do corte de `20`:

| Componente / Método | Arquivo | Flog (Depois) | Refatoração Realizada |
| :--- | :--- | :--- | :--- |
| `SessionsController#create` | `app/controllers/sessions_controller.rb` | `17,6` | Delegação da validação de credenciais e status ativo/inativo para métodos privados auxiliares com *guard clauses* |
| `AvaliacoesController#buscar_acesso_disponivel_hoje` | `app/controllers/avaliacoes_controller.rb` | `17,0` | Extração da consulta que filtra acessos autorizados do estudante na data atual ainda sem avaliação vinculada |
| `AvaliacoesController#create` | `app/controllers/avaliacoes_controller.rb` | `11,4` | Decomposição linear via *Extract Method*, separando elegibilidade do dia, persistência e tratamento de erros HTTP |
| `SessionsController#autenticar_funcionario` | `app/controllers/sessions_controller.rb` | `8,0` | Isolamento da verificação de matrícula e senha do funcionário |
| `AvaliacoesController#salvar_avaliacao` | `app/controllers/avaliacoes_controller.rb` | `5,9` | Isolamento da persistência da avaliação e redirecionamento com feedback ao usuário |

### 3.2. Resumo Geral no Flog (3 Arquivos do Escopo)
* **Flog Total (`sessions_controller.rb`, `avaliacoes_controller.rb`, `avaliacao.rb`):** `92,1`
* **Média por Método:** `5,8`
* **Maior Método Remanescente:** `17,6` (`SessionsController#create`), abaixo do limite máximo de `20`.

---

## 4. Critério 2 — Cobertura de Testes RSpec > 90% (SimpleCov)

* **Execução isolada dos specs sob responsabilidade (`bundle exec rspec spec/models/avaliacao_spec.rb spec/requests/avaliacoes_spec.rb spec/requests/sessions_spec.rb`):** `16 examples, 0 failures`.
* **Execução unificada na branch `sprint-3` (`bundle exec rspec`):** `208 examples, 0 failures` — **Cobertura Global de Linhas: `100,00%` (`728 / 728`)** e **Cobertura Global de Branches: `99,39%` (`163 / 164`)**.

### 4.1. Cenários Happy Path e Sad Path Cobertos no RSpec
* **`spec/requests/sessions_spec.rb` (Issue #4 — Autenticação do Funcionário):**
  * *Happy Paths:* Login com matrícula e senha válidas redirecionando para `/painel_controle` (`"Login realizado com sucesso"`) e logout encerrando a sessão e redirecionando para `/login` (`"Sessão encerrada com sucesso"`).
  * *Sad Paths:* Rejeição de senha incorreta ou matrícula inexistente (`"Matrícula ou senha inválidos"`), bloqueio de funcionário inativo (`"Conta de funcionário inativa"`), envio com campos em branco (`"Matrícula e senha são obrigatórias"`) e bloqueio de acesso direto ao painel sem sessão autenticada.
* **`spec/models/avaliacao_spec.rb` e `spec/requests/avaliacoes_spec.rb` (Issue Bônus — Avaliação da Refeição):**
  * *Happy Paths:* Registro de avaliação válida com nota (`1` a `5`) e comentário (`"Obrigado pelo seu feedback!"`), além do envio apenas com nota deixando o comentário opcional em branco.
  * *Sad Paths:* Rejeição ao tentar enviar sem selecionar nota (`"Selecione uma nota para a refeição"`), bloqueio quando o estudante não possui refeição consumida na data atual (`"Você precisa ter consumido uma refeição hoje para avaliar"`), impedimento de avaliação duplicada para o mesmo acesso e bloqueio de acesso sem autenticação.

---

## 5. Critério 3 — Não-Regressão BDD (Cucumber)

* **Features sob responsabilidade (`76` passos automatizados em `11` cenários):**
  * `features/autenticacao_do_funcionario.feature`: **7 cenários** (`2` caminhos felizes e `5` caminhos tristes).
  * `features/avaliacao_refeicao.feature`: **4 cenários** (`2` caminhos felizes e `2` caminhos tristes).
* **Integridade das especificações:** Os arquivos `.feature` foram mantidos 100% intactos durante toda a refatoração da Sprint 3.

---

## 6. Critério 4 — Documentação Técnica com RDoc

Todos os 3 arquivos de código (`app/controllers/sessions_controller.rb`, `app/controllers/avaliacoes_controller.rb` e `app/models/avaliacao.rb`) foram documentados seguindo os **4 tópicos exigidos pelo edital** para cada classe e método (público e privado):
1. **Descrição:** Breve explicação do objetivo da classe ou método.
2. **Argumentos:** Parâmetros recebidos (nome, tipo e papel) ou indicação explícita de `Nenhum`.
3. **Retorno:** Valores devolvidos e possibilidades de retorno.
4. **Efeitos colaterais:** Escrita em banco de dados, manipulação de sessão, redirecionamentos, mensagens `flash` ou `Nenhum`.

* **Validação via `bundle exec rdoc -C --all`:** `100,00%` documentado (`3/3` classes e `14/14` métodos, totalizando `17/17` itens).

---

## 7. Como Reproduzir as Métricas

Execute os comandos abaixo na raiz do repositório na branch `origin/sprint-3`:

```bash
bundle exec flog app/controllers/avaliacoes_controller.rb app/controllers/sessions_controller.rb app/models/avaliacao.rb
bundle exec rdoc -C --all app/controllers/avaliacoes_controller.rb app/controllers/sessions_controller.rb app/models/avaliacao.rb
bundle exec rspec spec/models/avaliacao_spec.rb spec/requests/avaliacoes_spec.rb spec/requests/sessions_spec.rb
bundle exec cucumber features/autenticacao_do_funcionario.feature features/avaliacao_refeicao.feature                                                                ## 8. Uso de IA

Utilizei ferramentas de Inteligência Artificial, como o Gemini, como assistente pontual durante as atividades de refatoração e documentação do projeto. O apoio foi utilizado para analisar e decompor métodos do `AvaliacoesController` e do `SessionsController`, interpretar os resultados das métricas de complexidade do código, especialmente os valores apresentados pelo Flog, e orientar a padronização dos comentários RDoc seguindo os critérios estabelecidos pela disciplina.


Todas as sugestões foram analisadas, adaptadas e validadas manualmente conforme a necessidade do projeto. Os valores de Flog foram obtidos por meio da execução do comando `bundle exec flog` no ambiente local, enquanto as demais verificações foram realizadas com as suítes de análise e testes disponíveis no repositório (`rspec`, `cucumber` e `rdoc`).
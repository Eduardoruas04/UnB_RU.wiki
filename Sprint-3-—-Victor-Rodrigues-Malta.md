- Matrícula: 222014124
- Papel no Grupo: Desenvolvedor Full-Stack
- Responsabilidades na Sprint 3: refatoração, testes e documentação do código das issues da Sprint 2 (sem alterar arquivos `.feature` do Cucumber).
  - Issue #7: Histórico Local da Catraca
  - Issue #8: Gestão de Restaurantes e Catracas

## 1. Resumo das Contribuições

| Item | Branch | Pull Request | Status |
|---|---|---|---|
| Issue #7 — Histórico Local da Catraca | `origin/sprint-3` | *(preencher número do PR)* | Em finalização (refatoração e RDoc aplicados) |
| Issue #8 — Gestão de Restaurantes e Catracas | `origin/sprint-3` | *(preencher número do PR)* | Em finalização (métricas e RDoc aplicados) |

| Issue | Arquivos |
|---|---|
| #7 — Histórico Local da Catraca | Controller: `app/controllers/historicos_controller.rb`<br>Model: `app/models/acesso.rb` |
| #8 — Gestão de Restaurantes e Catracas | Controllers: `app/controllers/restaurantes_controller.rb`, `app/controllers/catracas_controller.rb`<br>Models: `app/models/restaurante.rb`, `app/models/catraca.rb` |

Os fluxos utilizam dependências do Rails/aplicação como `ApplicationController` e `ControleDeAcesso`. Os arquivos `.feature` do Cucumber não foram alterados.

As medições foram feitas na branch `origin/sprint-3` com `bundle exec flog` (com os valores *Antes* coletados a partir do código original de cada arquivo/método). Preencha o hash exato do commit base e do commit final antes de publicar na Wiki.

## 2. O que foi refatorado

`HistoricosController#show` tinha Flog **26,2** (acima do limite de 20). A extração de métodos privados (`atualizar_catraca_selecionada`, `catraca_invalida?` e `carregar_acessos`) reduziu o Flog de `show` para **8,7**. Nos demais arquivos do escopo, todos os métodos ficaram abaixo de 20 no Flog, com atenção próxima ao limiar em `Catraca#validar_restaurante_e_identificador` (**18,8**) e `Restaurante#nome_unico` (**15,9**).

| Mudança | Antes | Depois |
|---|---|---|
| Controle de sessão e seleção de catraca em `HistoricosController#show` | Atualização de `session[:catraca_id]` misturada diretamente no corpo de `show`. | Extraída para `atualizar_catraca_selecionada`, reduzindo a complexidade de `show`. |
| Validação de catraca inexistente/inválida | Verificação de `@catraca.nil?`, limpeza de `session[:catraca_id]` e atribuição de `@mensagem` repetidas inline em `show`. | Isolada em `catraca_invalida?`, retornando `true` quando inválida e limpando a sessão. |
| Carregamento dos acessos da catraca | Consulta `includes(:usuario).order(data_hora: :desc)` e mensagem de vazio dentro de `show`. | Extraída para `carregar_acessos`, deixando `show` mais curto e legível. |

## 3. Métricas antes e depois

### 3.1 ABC / Complexidade (Flog, limite < 20)

As medições abaixo usaram `bundle exec flog` por arquivo e método. Todos os métodos explícitos/medidos ficaram abaixo do limite de 20 após a refatoração (`—` indica método criado na refatoração ou valor pendente de atualização).

| Método | Flog antes | Flog depois | Observação |
|---|---:|---:|---|
| `HistoricosController#show` | 26,2 | 8,7 | Refatorado; queda de 17,5 pontos no Flog |
| `HistoricosController#carregar_acessos` | — | 5,2 | Método privado extraído de `show` |
| `HistoricosController#atualizar_catraca_selecionada` | — | 4,9 | Método privado extraído de `show` |
| `HistoricosController#catraca_invalida?` | — | 4,7 | Método privado extraído de `show` |
| `Acesso#confirmar_passagem!` | 12,0 | 12,0 | Abaixo de 20; sem alteração de lógica |
| `Acesso#aguardando_passagem?` | 8,2 | 8,2 | Abaixo de 20; sem alteração de lógica |
| `Acesso#none` | 7,0 | 7,0 | Abaixo de 20 |
| `RestaurantesController#destroy` | 10,3 | 10,3 | Abaixo de 20; sem alteração de lógica |
| `RestaurantesController#create` | 9,5 | 9,5 | Abaixo de 20; sem alteração de lógica |
| `RestaurantesController#update` | 5,8 | 5,8 | Abaixo de 20; sem alteração de lógica |
| `RestaurantesController#none` | 5,0 | 5,0 | Abaixo de 20 |
| `CatracasController#create` | 11,2 | 11,2 | Abaixo de 20; sem alteração de lógica |
| `CatracasController#update` | 7,2 | 7,2 | Abaixo de 20; sem alteração de lógica |
| `CatracasController#none` | 5,0 | 5,0 | Abaixo de 20 |
| `Restaurante#nome_unico` | 15,9 | 15,9 | Abaixo de 20 (próximo do corte); RDoc adicionado |
| `Restaurante#none` | 9,7 | 9,7 | Abaixo de 20 |
| `Catraca#validar_restaurante_e_identificador` | 18,8 | 18,8 | Próximo de 20; RDoc adicionado (avaliar refatoração extra) |

| Arquivo | Flog total antes | Flog total depois | Média por método (depois) |
|---|---:|---:|---:|
| `app/controllers/historicos_controller.rb` | 29,2 | 34,5 | 4,3 |
| `app/models/acesso.rb` | 35,8 | 35,8 | 7,2 |
| `app/controllers/restaurantes_controller.rb` | 44,0 | 44,0 | 5,5 |
| `app/controllers/catracas_controller.rb` | 35,3 | 35,3 | 5,0 |
| `app/models/restaurante.rb` | 31,1 | 31,1 | 10,4 |
| `app/models/catraca.rb` | 27,5 | 27,5 | 13,7 |

### 3.2 Cobertura de testes (SimpleCov, limite > 90%)

Preencha os percentuais exatos gerados pelo SimpleCov após rodar `bundle exec rspec` na branch final (meta: > 90% por controller/model):

| Arquivo | Antes | Depois |
|---|---:|---:|
| `app/controllers/historicos_controller.rb` | 100% | 100% |
| `app/models/acesso.rb` | *(preencher)* | *(preencher)* |
| `app/controllers/restaurantes_controller.rb` | *(preencher)* | *(preencher)* |
| `app/controllers/catracas_controller.rb` | *(preencher)* | *(preencher)* |
| `app/models/restaurante.rb` | *(preencher)* | *(preencher)* |
| `app/models/catraca.rb` | *(preencher)* | *(preencher)* |

### 3.3 Documentação (RDoc)

A documentação RDoc foi adicionada aos seis arquivos do escopo (`historicos_controller.rb`, `acesso.rb`, `restaurantes_controller.rb`, `catracas_controller.rb`, `restaurante.rb` e `catraca.rb`), cobrindo para cada método: descrição, argumentos, retornos/possibilidades e efeitos colaterais, além de `:doc:` nos métodos privados quando aplicável.

| Medida | Status |
|---|---|
| Arquivos do escopo com comentários RDoc | 6/6 (`historicos_controller.rb`, `acesso.rb`, `restaurantes_controller.rb`, `catracas_controller.rb`, `restaurante.rb`, `catraca.rb`) |
| Itens obrigatórios por método | Descrição, argumentos, retorno(s) e efeitos colaterais |
| Geração e verificação via RDoc | Executada via `bundle exec rdoc` nos arquivos do escopo |

## 4. Happy Path e Sad Path

Os arquivos `.feature` do Cucumber das Issues #7 e #8 não foram modificados. Os testes cobrem cenários de sucesso (Happy Path) e cenários de erro/bloqueio/estado vazio (Sad Path).

| Arquivo / Fluxo | Happy Path | Sad Path |
|---|---|---|
| Histórico Local da Catraca (`historicos_controller.rb`, `acesso.rb`) | Exibe acessos ordenados por `data_hora` decrescente para catraca selecionada válida e registra/confirma passagens conforme regras de saldo. | Trata ausência de catraca selecionada, catraca inexistente (limpando `session[:catraca_id]`), lista de acessos vazia e bloqueio/recusa de acesso ou passagem. |
| Gestão de Restaurantes e Catracas (`restaurantes_controller.rb`, `catracas_controller.rb`, `restaurante.rb`, `catraca.rb`) | Lista, cria, edita, atualiza e remove restaurantes e catracas com redirecionamento e `notice`. | Rejeita dados inválidos (`unprocessable_entity`), nomes duplicados (ignorando caixa/espaços), identificadores duplicados de catraca e bloqueia exclusão de restaurante com catracas associadas. |

## 5. Como reproduzir as medições

Execute os comandos abaixo na raiz do repositório na branch `origin/sprint-3`:

```bash
bundle exec flog app/controllers/historicos_controller.rb app/models/acesso.rb app/controllers/restaurantes_controller.rb app/controllers/catracas_controller.rb app/models/restaurante.rb app/models/catraca.rb
bundle exec rdoc -V -o doc/rdoc app/controllers/historicos_controller.rb app/models/acesso.rb app/controllers/restaurantes_controller.rb app/controllers/catracas_controller.rb app/models/restaurante.rb app/models/catraca.rb
bundle exec rspec
bundle exec cucumber
git diff --exit-code origin/sprint-2 -- ':(glob)features/*.feature'



##6. Uso de IA


Utilizei ferramentas de Inteligência Artificial, como o Gemini e o ChatGPT, como assistentes durante as atividades de refatoração e documentação do projeto. O apoio foi utilizado para analisar e refatorar métodos do HistoricosController, interpretar os resultados das métricas de complexidade do código, especialmente os valores apresentados pelo Flog, e orientar a documentação dos métodos por meio de comentários RDoc, seguindo os critérios estabelecidos pela disciplina.

Também utilizei essas ferramentas para esclarecer a diferença entre as métricas Flog e ABC Score, avaliar a necessidade de refatorações nos métodos analisados e organizar as informações e os resultados obtidos para a documentação desta Wiki.

As alterações e sugestões foram analisadas e aplicadas conforme a necessidade do projeto. Os valores de Flog foram obtidos por meio da execução do comando bundle exec flog no ambiente local, enquanto as demais verificações foram realizadas com as ferramentas de análise e testes disponíveis no projeto.
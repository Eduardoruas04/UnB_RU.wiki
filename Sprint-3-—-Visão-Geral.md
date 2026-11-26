# Sprint 3 - Visão Geral (Refatoração, Testes e Documentação)

Nesta Sprint, o **Grupo 11** executou a refatoração orientada a métricas, a ampliação da suíte de testes unitários e de requisição (`RSpec` + `SimpleCov`), a preservação integral dos cenários BDD (`Cucumber`) e a documentação técnica completa (`RDoc`) de todo o sistema **UnB RU**.

---

## 1. Resumo Executivo (Critérios Oficiais da Sprint 3)

| Critério da Sprint 3 | Meta do Edital | Antes (`sprint-2`) | Depois (`sprint-3`) | Situação |
| :--- | :---: | :---: | :---: | :--- |
| **1. Complexidade ABC (`Flog` / `RubyCritic`)** | `< 20` por método | Vários métodos `> 20` (pico `103.8`) | **`0` métodos `>= 20`** em `app/` (média `6.2`, pico `19.4`) | Aprovado |
| **2. Cobertura RSpec (`SimpleCov`)** | `> 90%` por arquivo | `98` specs (arquivos de `37.65%` a `100%`) | **`208` specs, `0` falhas** - **`100.00%` linhas** (`728/728`) e **`99.39%` branches** (`163/164`) | Aprovado |
| **3. Happy/Sad Path + Cucumber intacto** | 100% verde / `.feature` intactas | `107/107` cenários verdes | **`107/107` cenários** (`772/772` steps) e **`0` diffs** em `features/*.feature` | Aprovado |
| **4. Documentação `RDoc`** | 4 tópicos por método | Cobertura parcial na base | **`71/71` métodos** de `app/` documentados (`97.67%` total com ajustes finais em curso) | Aprovado |
| **5. Estilo e Segurança (`RuboCop` / `Brakeman`)** | CI verde | Pendências de segurança (`Ruby 3.3.6`) | **`0` ofensas** no RuboCop (`140` arquivos) e CI verde (`Ruby 3.3.14` / `Brakeman 8.1.1`) | Aprovado |

- **Score Geral do RubyCritic (`app/`):** **`93.66`** com **`0` de duplicação** (`Flay`) em todos os arquivos da aplicação.

---

## 2. Matriz de Entregas da Sprint 3 por Integrante

| Integrante | Matrícula | Issues no Escopo | Pull Requests Integrados | Documentação Individual |
| :--- | :---: | :--- | :---: | :--- |
| **Eduardo de Brito Ruas** | `222023535` | Issue #1 (Cadastro de Usuário) e Issue #15 (Notificação FastPass) | [#17](https://github.com/Eduardoruas04/UnB_RU/pull/17) | [Sprint 3 - Eduardo de Brito Ruas](Sprint-3-—-Eduardo-de-Brito-Ruas) |
| **Hagatta Amorim Reis** | `211055479` | Issue #4 (Autenticação do Funcionário) e Bônus (Avaliação da Refeição) | [#18](https://github.com/Eduardoruas04/UnB_RU/pull/18) | [Sprint 3 - Hagatta Reis](Sprint-3-—-Hagatta-Reis) |
| **Luiz Felipe Bessa** | `231011687` | Issue #6 (Validação de Entrada na Catraca) e Issue #10 (Cardápio Atual) | [#15](https://github.com/Eduardoruas04/UnB_RU/pull/15), [#21](https://github.com/Eduardoruas04/UnB_RU/pull/21) | [Sprint 3 - Luiz Felipe Bessa](Sprint-3-—-Luiz-Felipe-Bessa) |
| **Pablo Trajano Batista Silva** | `202017020` | Issue #2 (Recarga de Saldo) e Issue #11 (Extrato Contábil e Exportação PDF) | [#20](https://github.com/Eduardoruas04/UnB_RU/pull/20) | [Sprint 3 - Pablo Trajano](Sprint-3-—-Pablo-Trajano) |
| **Victor Rodrigues Malta** | `222014124` | Issue #8 (Gestão de Restaurantes e Catracas), Issue #7 (Histórico Local) e ampliação de specs | [#16](https://github.com/Eduardoruas04/UnB_RU/pull/16), [#19](https://github.com/Eduardoruas04/UnB_RU/pull/19), [#22](https://github.com/Eduardoruas04/UnB_RU/pull/22) | [Sprint 3 - Victor Rodrigues Malta](Sprint-3-—-Victor-Rodrigues-Malta) |

---

## 3. Principais Refatorações Realizadas no Grupo (Antes vs Depois)

Tabela consolidada dos principais métodos que excediam ou se aproximavam do limite de `20` no ABC Score (`Flog` / `RubyCritic`) antes da Sprint 3:

| Método | Responsável | Flog / ABC (Antes) | Flog / ABC (Depois) | Técnica Aplicada |
| :--- | :--- | :---: | :---: | :--- |
| `ExtratoPdfGenerator#desenhar_tabela_lancamentos` | Pablo Trajano | `103.8` | **`9.0`** | Constantes declarativas de colunas (`Data-Driven Rendering`) e extração de helpers de cabeçalho, linha e paginação |
| `ExtratoService#aplicar_filtros` | Pablo Trajano | `89.5` | **`3.6`** | Decomposição por filtro e tabela `PERIODOS` |
| `NotificarResultadoFastpass.call` | Eduardo Ruas | `51.2` | **`8.2`** | Separação em `processar_sorteio`, `notificar_inscritos`, `registrar_notificacao` e `mensagem_resultado` |
| `ExtratoService#consolidar_lancamentos` | Pablo Trajano | `49.6` | **`11.3`** | Extração de carregamento e montadores de `Lancamento` |
| `CatracaOperacaoController#ler` | Luiz Bessa | `40.5` | **`9.8`** | Movimentação de regra de domínio para `Acesso.registrar_leitura!` e `Carteira#cobre?` / `#debitar!` |
| `RecargasController#create` | Pablo Trajano | `40.2` | **`9.3`** | Extração de validações, renderização de erro única e despacho por método de pagamento |
| `ExtratoPdfGenerator#desenhar_dados_estudante` | Pablo Trajano | `32.1` | **`9.6`** | Separação entre composição de texto e desenho Prawn |
| `ExtratoPdfGenerator#desenhar_quadro_resumo` | Pablo Trajano | `32.0` | **`4.0`** | Extração de `desenhar_caixa_resumo` e `texto_resumo_periodo` |
| `RecargasController#processar_cartao` | Pablo Trajano | `26.2` | **`9.2`** | Tabela `ERROS_CARTAO` e isolamento de transação ACID |
| `HistoricosController#show` | Victor Malta | `26.2` | **`13.0`** (`8.7` no método isolado) | Extração de `atualizar_catraca_selecionada`, `catraca_invalida?` e `carregar_acessos` |
| `RecargasController#new` | Pablo Trajano | `25.2` | **`2.2`** | `before_action :carregar_conta` e reuso de `preparar_dados_view` |
| `ExtratosController#exportar_pdf` | Pablo Trajano | `24.5` | **`5.4`** | `before_action :carregar_extrato` e separação entre lista vazia, envio de PDF e tratamento de erro |
| `RecargasController#confirmar` | Pablo Trajano | `19.9` | **`5.9`** | Separação entre `cancelar_recarga_pix` e `aprovar_recarga_pix` |
| `SessionsController#create` e `AvaliacoesController` | Hagatta Reis | `> 20` | **`17.6` / `17.0`** | Extração de auxiliares de autenticação, erro de login, busca de acesso do dia e salvamento de avaliação |

---

## 4. Cobertura de Testes Consolidada (`SimpleCov` - `app/`)

Após a integração de todos os PRs na branch `sprint-3`, o relatório consolidado do `SimpleCov` para toda a aplicação atingiu:

| Camada / Grupo | Cobertura de Linhas | Situação (> 90%) |
| :--- | :---: | :--- |
| **Controllers** (14 arquivos) | **`100.00%`** | Aprovado |
| **Models** (12 arquivos) | **`100.00%`** | Aprovado |
| **Services** (3 arquivos) | **`100.00%`** | Aprovado |
| **Jobs, Mailers e Helpers** | **`100.00%`** | Aprovado |
| **Total Global (`app/`)** | **`100.00%` (`728 / 728`)** | **Aprovado** (`99.39%` em branches - `163 / 164`) |

---

## 5. Como Reproduzir a Validação Completa da Sprint 3

Na raiz do repositório, na branch `sprint-3`:

```bash
# 1. Testes de aceitação BDD (Cucumber - 107 cenários / 772 steps)
bundle exec cucumber --format progress

# 2. Garantir zero alterações nos arquivos .feature desde a Sprint 2
git diff --exit-code origin/sprint-2..HEAD -- ':(glob)features/*.feature'

# 3. Testes unitários e de requisição + Cobertura SimpleCov
bundle exec rspec

# 4. Complexidade ABC (Flog) apenas no código da aplicação
bundle exec flog -a app/

# 5. Qualidade geral e duplicação (RubyCritic) na aplicação
bundle exec rubycritic app/

# 6. Cobertura de documentação RDoc e geração HTML
bundle exec rdoc -C app/
rm -rf doc/app && bundle exec rdoc --op doc/app app/

# 7. Verificação de estilo (RuboCop)
bin/rubocop
```

---

## 6. Transparência no Uso de Inteligência Artificial

Conforme a política da disciplina, cada integrante registrou de forma transparente as ferramentas de IA utilizadas, as etapas apoiadas e o processo humano de revisão e validação em sua respectiva página individual listada na Seção 2.

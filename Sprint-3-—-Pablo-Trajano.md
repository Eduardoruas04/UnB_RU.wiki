# Sprint 3 - Pablo Trajano Batista Silva

**Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB (UnB RU)  
**Grupo:** Grupo 11 (Engenharia de Software - 2026.2)  
**Integrante:** Pablo Trajano Batista Silva  
**Matrícula:** `202017020`  
**Papel Scrum:** Scrum Master  
**Escopo Técnico:** Issue #2 (MVP - Recarga de Saldo de Refeições) e Issue #11 (Bônus - Extrato Contábil e Exportação em PDF)  
**Branches / Pull Requests:** `feat/sprint-3-refatoracao-pablo` -> `sprint-3` ([PR #20](https://github.com/Eduardoruas04/UnB_RU/pull/20) - Merged) e `docs/sprint-3-rdoc-base-e-warnings` -> `sprint-3` ([PR #24](https://github.com/Eduardoruas04/UnB_RU/pull/24) - Merged)  
**Base Teórica:** Capítulo 9 do livro *Engineering Software as a Service (ESaaS)*, Edição 1.2.1  

---

## 1. Resumo Executivo (4 Critérios Oficiais)

| Critério da Sprint 3 | Meta do Edital | Antes | Depois | Situação |
| :--- | :---: | :---: | :---: | :--- |
| **1. ABC Score por método (`RubyCritic` / `Flog`)** | `< 20` (sem valores próximos) | Máx: `103.8` (`10` métodos >= `19.9`) | Máx: **`13.9`** (`0` métodos >= `14`) | Aprovado |
| **2. Cobertura RSpec (`SimpleCov`)** | `> 90%` por arquivo | `37.65%` a `100.0%` | **`100.0%` linhas e `100.0%` branches** (5/5 arquivos) | Aprovado |
| **3. Happy/Sad Path + Cucumber intacto** | 100% verde / `.feature` intactas | `107/107` verdes | **`107/107` verdes** (`0` diffs em `features/`) | Aprovado |
| **4. Documentação `RDoc` (`rdoc -C --all`)** | 100% dos métodos (4 tópicos) | `32.29%` (`65` itens sem doc) | **`100.00%`** (`96/96` itens) | Aprovado |

---

## 2. Inventário de Arquivos sob Responsabilidade

| Camada | Arquivo | Papel no Sistema |
| :--- | :--- | :--- |
| **Model** | `app/models/recarga.rb` | Associações e validações de integridade de recargas (Issue #2) |
| **Controller** | `app/controllers/recargas_controller.rb` | Fluxo de recarga via PIX e Cartão de Crédito com transação ACID (Issue #2) |
| **Controller** | `app/controllers/extratos_controller.rb` | Exibição filtrada do extrato e download binário do PDF (Issue #11) |
| **Service** | `app/services/extrato_service.rb` | Consolidação contábil em 3FN, filtros e indicadores financeiros (Issue #11) |
| **Service** | `app/services/extrato_pdf_generator.rb` | Renderização do PDF timbrado institucional em Prawn com SHA-256 (Issue #11) |
| **Specs RSpec** | `spec/models/recarga_spec.rb`, `spec/requests/recargas_spec.rb`, `spec/requests/extratos_spec.rb`, `spec/services/extrato_service_spec.rb`, `spec/services/extrato_pdf_generator_spec.rb` | Testes unitários e de requisição (Happy Path e Sad Path) |
| **Features BDD** | `features/recarga_de_saldo.feature` (22 cenários) e `features/exportacao_pdf_historico.feature` (11 cenários) | Especificações de aceitação mantidas **100% intactas** |

---

## 3. Critério 1 - Refatoração Orientada a Métricas (ABC Score < 20)

### 3.1. Tabela Comparativa por Método (Antes -> Depois)

Todos os métodos com pontuação ABC/Flog `>= 20` ou próxima de `20` foram refatorados utilizando técnicas do Capítulo 9 do ESaaS (*Extract Method*, *Single Responsibility*, eliminação de duplicação, *Table-Driven Dispatch* e *Data-Driven Rendering*):

| Componente / Método | ABC Score (Antes) | ABC Score (Depois) | Redução | Refatoração Realizada |
| :--- | :---: | :---: | :---: | :--- |
| `ExtratoPdfGenerator#desenhar_tabela_lancamentos` | 103.8 | **9.0** | -91.3% | Constantes `COLUNAS_TABELA` e `CAMPOS_LANCAMENTO`; extração de `desenhar_cabecalho_tabela`, `desenhar_item_tabela`, `verificar_quebra_pagina`, `desenhar_faixa`, `desenhar_colunas_lancamento`, `desenhar_valor_lancamento` e `cor_valor_lancamento` |
| `ExtratoService#aplicar_filtros` | 89.5 | **3.6** | -96.0% | Decomposição linear em `filtrar_por_periodo`, `calcular_data_limite` (com tabela `PERIODOS`), `filtrar_por_tipo`, `corresponde_ao_tipo?`, `filtrar_por_forma_acesso` e `filtro_ativo?` |
| `ExtratoService#consolidar_lancamentos` | 49.6 | **11.3** | -77.2% | Separação em `carregar_recargas`, `montar_lancamento_recarga`, `carregar_acessos`, `montar_lancamento_acesso` e `restaurante_do_acesso` |
| `RecargasController#create` | 40.2 | **9.3** | -76.9% | Extração de `erro_validacao_recarga`, `erro_limites_quantidade`, `renderizar_erro_recarga` (eliminando 5 blocos repetidos) e `despachar_pagamento` |
| `ExtratoPdfGenerator#desenhar_dados_estudante` | 32.1 | **9.6** | -70.1% | Separação de textos (`texto_identificacao_estudante`, `texto_emissao_e_saldo`), `desenhar_titulo_secao` e `desenhar_divisor` |
| `ExtratoPdfGenerator#desenhar_quadro_resumo` | 32.0 | **4.0** | -87.5% | Separação em `desenhar_caixa_resumo`, `texto_resumo_periodo` e reuso de `desenhar_titulo_secao` / `desenhar_divisor` |
| `RecargasController#processar_cartao` | 26.2 | **9.2** | -64.9% | Mapa constante `ERROS_CARTAO`, reuso de `renderizar_erro_recarga` e isolamento da transação ACID em `efetivar_recarga_cartao` |
| `RecargasController#new` | 25.2 | **2.2** | -91.3% | `before_action :carregar_conta`, remoção da variável não utilizada `@tarifa_unitária` e reuso de `preparar_dados_view(quantidade_inicial)` |
| `ExtratosController#exportar_pdf` | 24.5 | **5.4** | -78.0% | `before_action :carregar_extrato`, `redirecionar_sem_registros`, `gerar_e_enviar_pdf`, `servico_pdf_indisponivel?` e `tratar_erro_pdf` |
| `RecargasController#confirmar` | 19.9 | **5.9** | -70.4% | Separação explícita de caminhos em `cancelar_recarga_pix` (triste) e `aprovar_recarga_pix` (feliz) |
| `ExtratoPdfGenerator#desenhar_rodape` | 15.6 | **7.0** | -55.1% | Reuso de `desenhar_divisor` e extração de `texto_autenticidade` |
| `ExtratoPdfGenerator#desenhar_cabecalho` | 15.4 | **11.8** | -23.4% | Reuso de `desenhar_divisor` |
| `ExtratosController#show` | 12.7 | **7.1** | -44.1% | Delegação do carregamento inicial para `before_action :carregar_extrato` |

### 3.2. Evolução Geral no RubyCritic (5 Arquivos)

| Arquivo | Rating (Antes -> Depois) | Complexity Total (Antes -> Depois) | Duplication (Antes -> Depois) | Maior ABC de Método (Antes -> Depois) |
| :--- | :---: | :---: | :---: | :---: |
| `app/models/recarga.rb` | A -> **A** | 0.0 -> **0.0** | 0 -> **0** | 0.0 -> **0.0** |
| `app/controllers/extratos_controller.rb` | A -> **A** | 39.41 -> **38.0** | 0 -> **0** | 24.5 -> **7.1** |
| `app/controllers/recargas_controller.rb` | C -> **C** | 139.53 -> **106.49** | 32 -> **0** | 40.2 -> **9.5** |
| `app/services/extrato_service.rb` | D -> **C** | 200.17 -> **167.34** | 40 -> **0** | 89.5 -> **13.9** |
| `app/services/extrato_pdf_generator.rb` | D -> **C** | 213.87 -> **150.77** | 0 -> **0** | 103.8 -> **13.5** |

- **Score Geral do RubyCritic (5 arquivos):** `67.85` -> **`76.85`**
- **Flog Total / Média por Método:** `609.0` (`14.2` por método) -> **`506.5` (`6.1` por método)**
- **Duplication Total:** `72` -> **`0`** (-100%)
- **Maior método remanescente nos 5 arquivos:** **`13.9`** (`ExtratoService#montar_lancamento_acesso`), bem abaixo do limite de `20`.

---

## 4. Critério 2 - Cobertura de Testes RSpec > 90% (`SimpleCov`)

### 4.1. Tabela Comparativa de Cobertura (Antes -> Depois)

| Arquivo | Linhas (Antes) | Linhas (Depois) | Branches (Antes) | Branches (Depois) |
| :--- | :---: | :---: | :---: | :---: |
| `app/models/recarga.rb` | 100.0% (5/5) | **100.0% (5/5)** | 100.0% (0/0) | **100.0% (0/0)** |
| `app/controllers/recargas_controller.rb` | 37.65% (32/85) | **100.0% (82/82)** | 14.29% (4/28) | **100.0% (20/20)** |
| `app/controllers/extratos_controller.rb` | 90.0% (27/30) | **100.0% (34/34)** | 75.0% (3/4) | **100.0% (4/4)** |
| `app/services/extrato_service.rb` | 79.73% (59/74) | **100.0% (88/88)** | 41.67% (10/24) | **100.0% (24/24)** |
| `app/services/extrato_pdf_generator.rb` | 97.98% (97/99) | **100.0% (108/108)** | 75.0% (6/8) | **100.0% (6/6)** |

- **Resultado global unificado na branch `sprint-3` (`bundle exec rspec`):** `208 examples, 0 failures` (`0 pending`, `0 warnings`)
  - **Cobertura Global de Linhas:** **`100.00%`** (`728 / 728`)
  - **Cobertura Global de Branches:** **`99.39%`** (`163 / 164`)

### 4.2. Cenários Happy Path e Sad Path Adicionados no RSpec
- **`spec/models/recarga_spec.rb` (`8` exemplos):** recarga válida (Happy Path) e rejeições por `valor_centavos` zero/negativo e ausência de `quantidade_refeicoes`, `status`, `metodo_pagamento`, `usuario` ou `carteira` (Sad Paths).
- **`spec/requests/recargas_spec.rb` (`19` exemplos):** acesso deslogado (`GET /recargas/new` e `POST /recargas`), criação automática de carteira com saldo zero, parâmetros de quantidade e fallback, criação via PIX e Cartão válido (Happy Paths), todas as validações de formulário (método ausente, quantidade vazia/não numérica/zero/negativa/acima de 100), cartão vencido, cartão recusado e PIX expirado (Sad Paths).
- **`spec/requests/extratos_spec.rb` (`8` exemplos):** listagem com filtros ativos, exportação PDF com registros, bloqueio de lista vazia, controle de acesso deslogado, simulação de indisponibilidade (`$pdf_service_indisponivel`) e exceção capturada no gerador (Sad Paths).
- **`spec/services/extrato_service_spec.rb` (`15` exemplos):** consolidação e ordenação decrescente, exclusão de recargas pendentes e acessos recusados, todos os filtros (`7 dias`, `30 dias`, `Mês Atual`, período desconhecido, `Recarga`, `Almoço`, `QR Code App`, `"Todas"` e filtro sem resultado), totalizadores, estudante sem carteira e fallbacks de associações nulas.
- **`spec/services/extrato_pdf_generator_spec.rb` (`2` exemplos):** geração de binário `%PDF-` com decodificação de texto Prawn/normalização de acentos e paginação automática com 45 lançamentos.

---

## 5. Critério 3 - Não-Regressão BDD (`Cucumber`) e Estilo (`RuboCop`)

- **Cucumber (`bundle exec cucumber`):** `107 scenarios (107 passed)`, `772 steps (772 passed)` em `0m3.368s` (incluindo os `22` cenários de `features/recarga_de_saldo.feature` e os `11` cenários de `features/exportacao_pdf_historico.feature`).
- **Integridade das features:** `git diff origin/sprint-2..origin/sprint-3 -- features/` completamente vazio (zero modificações nos arquivos `.feature`).
- **RuboCop (`bin/rubocop`):** `140 files inspected, no offenses detected`.

---

## 6. Critério 4 - Documentação Técnica com `RDoc`

Todos os 5 arquivos foram documentados seguindo rigorosamente os 4 tópicos exigidos pelo edital para cada método (público e privado):
1. Breve descrição do que faz o método.
2. Argumentos recebidos (nome, tipo e papel, ou indicação explícita de `"Nenhum"`).
3. Retorno e todas as possibilidades de retorno.
4. Efeitos colaterais (escrita em banco, redirecionamentos, renderizações, `flash`, logs ou `"Nenhum"`).

**Validação via `bundle exec rdoc -C --all`:**

| Item | Antes | Depois |
| :--- | :---: | :---: |
| Classes | 4 / 5 | **5 / 5** |
| Constantes | 2 / 12 | **12 / 12** |
| Atributos (`attr_reader`) | 0 / 5 | **5 / 5** |
| Métodos (públicos e privados) | 25 / 74 | **74 / 74** |
| **Total Documentado** | **32.29%** (`31 / 96`) | **100.00%** (`96 / 96`) |

- **Complemento dos arquivos base (PR #24):** também foi adicionada documentação RDoc completa (nos 4 tópicos obrigatórios) em `ApplicationController`, `HomeController`, `ApplicationRecord`, `ApplicationJob`, `ApplicationMailer` e nos 4 helpers (`ApplicationHelper`, `HomeHelper`, `RecargasHelper`, `ExtratosHelper`), deixando 100% dos métodos de `app/` documentados (`73/73`).

**Geração HTML validada sem erros:**
```bash
bundle exec rdoc --all --output doc/app \
  app/models/recarga.rb \
  app/controllers/recargas_controller.rb \
  app/controllers/extratos_controller.rb \
  app/services/extrato_service.rb \
  app/services/extrato_pdf_generator.rb
```

---

## 7. Registro Transparente de Uso de Inteligência Artificial

Conforme a política da disciplina:
- **Ferramenta utilizada:** Google Antigravity (modelos Gemini) integrado ao ambiente de desenvolvimento.
- **Onde foi utilizada:**
  1. Planejamento do cronograma e coleta automatizada de métricas baseline (`RubyCritic`, `Flog`, `SimpleCov` e `rdoc -C`).
  2. Sugestão e execução passo a passo das refatorações (*Extract Method*, redução de duplicação e decomposição de filtros/renderização PDF), com explicação comparativa "Antes vs Depois" revisada para cada arquivo alterado.
  3. Elaboração dos casos de teste RSpec adicionais (Happy Path e Sad Path) para atingir 100% de linhas e branches.
  4. Padronização dos comentários RDoc nos 4 tópicos obrigatórios (incluindo o complemento dos arquivos base no PR #24) e apoio na revisão/integração dos Pull Requests da equipe (`#15` a `#26`).
- **Estratégia de controle e validação humana:** todas as etapas foram executadas de forma incremental, com revisão e aprovação manual de cada proposta antes da edição, validação funcional manual da aplicação em execução no navegador (`localhost:3000` - recarga PIX/Cartão, filtros de extrato e download de PDF) e verificação completa das suítes RSpec, Cucumber, RubyCritic, RDoc e RuboCop.

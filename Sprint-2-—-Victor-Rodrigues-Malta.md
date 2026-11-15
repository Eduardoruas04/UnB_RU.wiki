> 📋 **Quadro Kanban Oficial da Sprint 2:** [Acessar GitHub Projects (Kanban Board)](________)

**Matrícula:** ________
**Papel no Grupo:** ________ / Desenvolvedor Full-Stack
**Responsabilidades na Sprint 2:**
- **Issue #8 (MVP):** Gestão de Restaurantes e Catracas
- **Issue #7 (Extra):** Histórico Local da Catraca

## 1. Resumo das Contribuições

| Issue | Tipo | Funcionalidade | Branch | Pull Request | Status |
| :---: | :---: | :--- | :--- | :---: | :---: |
| **#8** | **MVP** | Gestão de Restaurantes e Catracas | `feat/issue-07-08-restaurantes-catracas-victor` | [PR #__](________) | Cucumber e RSpec verdes |
| **#7** | **Extra** | Histórico Local da Catraca | `feat/issue-07-08-restaurantes-catracas-victor` | [PR #__](________) | Cucumber e RSpec verdes |

As duas issues foram entregues na mesma branch e no mesmo Pull Request para a `sprint-2`.

## 2. Issue #8 (MVP) — Gestão de Restaurantes e Catracas

> *Como administrador, eu quero cadastrar, editar e remover diferentes restaurantes e suas respectivas catracas físicas no sistema, para que os funcionários possam selecioná-las na Aplicação de Controle.*

Tela de gestão em `/admin/restaurantes` (link "Painel Admin RU (#8)" da Central de Testes). A mesma página traz a lista de restaurantes com as catracas de cada um e os formulários **Salvar restaurante** e **Salvar catraca**. A edição tem página própria, e a remoção é feita por botão.

### Regras de Negócio e Domínio:

- **Acesso restrito ao administrador (`ControleDeAcesso`):** apenas o perfil `administrador` acessa a gestão. Um funcionário que tenta abrir a página volta para a Home com a mensagem "Acesso restrito a administradores". Sem login, a requisição é redirecionada para `/login`.
- **Restaurante (`Restaurante`):**
  - Nome obrigatório (*"Nome não pode ficar em branco"*).
  - Nome único, **sem diferenciar maiúsculas de minúsculas** (*"Já existe um restaurante com este nome"*), inclusive na edição.
  - Campus opcional, e restaurante ativo por padrão.
  - **Remoção bloqueada enquanto houver catracas vinculadas** (*"Remova as catracas deste restaurante antes de excluí-lo"*). A remoção só é permitida depois de excluir as catracas.
- **Catraca (`Catraca`):**
  - Identificador obrigatório (*"Identificador não pode ficar em branco"*) e único (*"Já existe uma catraca com este identificador"*), no cadastro e na edição.
  - Toda catraca pertence a um restaurante (*"Selecione um restaurante"*).
  - Status `ativa` por padrão, editável para `manutencao` ou `inativa`.
- **Integração com a Aplicação de Controle:** uma catraca cadastrada passa a aparecer para seleção do funcionário, e uma catraca removida deixa de aparecer.
- **Feedback de Interface:** mensagens de sucesso para cada operação (*"Restaurante cadastrado com sucesso"*, *"Restaurante atualizado com sucesso"*, *"Restaurante removido com sucesso"*, *"Catraca cadastrada com sucesso"*, *"Catraca atualizada com sucesso"*, *"Catraca removida com sucesso"*) e lista de erros de validação com status HTTP `422` quando os dados são inválidos. As mensagens de erro (`alert`) passaram a ser exibidas também na Central de Testes.

### Validação Automatizada:

- **Testes de Aceitação BDD (Cucumber / Capybara):** os **19 cenários** de `features/gestao_de_restaurantes_e_catracas.feature` passam, cobrindo os caminhos felizes (cadastrar, editar e remover restaurantes e catracas, e exibição para o funcionário) e os tristes (nome em branco, nome duplicado inclusive variando maiúsculas, remoção de restaurante com catracas, catraca sem identificador, sem restaurante e com identificador duplicado, e acesso de funcionário sem perfil de administrador).
- **Testes Unitários (RSpec):** `spec/models/restaurante_spec.rb` (8 exemplos) e `spec/models/catraca_spec.rb` (7 exemplos), cobrindo as validações, a comparação de nomes sem diferenciar maiúsculas, o status padrão e o bloqueio de remoção.

## 3. Issue #7 (Extra) — Histórico Local da Catraca

> *Como funcionário, eu quero visualizar na aplicação de controle o histórico de todos os acessos registrados apenas na catraca que estou gerenciando no momento, para realizar auditorias ou conferências locais de fluxo.*

Tela em `/catraca/historico` (link "Histórico Local Catraca (#7)" da Central de Testes).

### Regras de Negócio e Domínio:

- **Seleção da catraca:** o funcionário escolhe a catraca em uma lista (`CAT-01 - Nome do restaurante`), e a escolha fica guardada na sessão (`session[:catraca_id]`). Trocar de catraca atualiza a lista exibida.
- **Isolamento por catraca:** a consulta parte da própria catraca (`catraca.acessos`), então **nunca mistura acessos de outras catracas**.
- **Ordenação:** do acesso mais recente para o mais antigo, pelo campo `data_hora`.
- **Dados exibidos:** data e hora do registro (`dd/mm/aaaa hh:mm`), matrícula do aluno e resultado (*Autorizado* ou *Recusado*, com o motivo da recusa quando houver).
- **Estados vazios e de erro:**
  - Nenhuma catraca selecionada: *"Selecione uma catraca para ver o histórico"*.
  - Catraca sem acessos: *"Nenhum acesso registrado nesta catraca"*.
  - Catraca removida ou inexistente: *"Catraca não encontrada"*.
- **Controle de acesso:** liberado para os perfis `funcionario` e `administrador`. Sem login, redireciona para `/login`.

### Validação Automatizada:

- **Testes de Aceitação BDD (Cucumber / Capybara):** os **9 cenários** de `features/historico_local_da_catraca.feature` passam, incluindo visualizar o histórico, mostrar apenas a catraca selecionada, ordenação, troca de catraca, novo acesso no topo da lista, catraca sem acessos, abertura sem catraca selecionada, catraca removida e acesso sem autenticação.
- **Testes Unitários (RSpec):** `spec/models/acesso_spec.rb` (6 exemplos), cobrindo as validações de `Acesso`, o vínculo com a catraca, a lista só com os acessos da própria catraca e a ordenação do mais recente para o mais antigo.

## 4. Arquivos Principais

| Camada | Arquivos |
| :--- | :--- |
| **Models** | `app/models/restaurante.rb`, `app/models/catraca.rb` |
| **Controllers** | `restaurantes_controller.rb`, `catracas_controller.rb`, `historicos_controller.rb`, `concerns/controle_de_acesso.rb` |
| **Views** | `app/views/restaurantes/`, `app/views/catracas/`, `app/views/historicos/` |
| **Rotas** | Bloco "Victor Malta" em `config/routes.rb` |
| **Testes** | `features/step_definitions/gestao_restaurantes_catracas_steps.rb`, `historico_local_steps.rb`, `features/support/auxiliares.rb`, `auxiliares_historico.rb`, `spec/models/` |

## 5. Decisões e Pendências

- **Catraca e histórico de acessos:** `Catraca` mantém `has_many :acessos, dependent: :destroy`, como veio da Fase 0. Remover uma catraca **apaga também o histórico de acessos dela**, o que pode ser inconveniente para auditorias. Fica como ponto a discutir (por exemplo, inativar em vez de apagar).
- **Seleção de catraca (Issue #6):** a seleção usada no histórico é uma versão mínima, mantida em `session[:catraca_id]`. Se a Issue #6 adotar outra chave de sessão, o ajuste é em um único ponto do `HistoricosController`.
- **Login oficial (Issue #4):** os testes autenticam pelo login rápido da Central de Testes. Quando o login oficial entrar, basta ajustar o helper `entrar_como` em `features/support/auxiliares.rb`. O redirecionamento para `/login` já está implementado.
- **Visual:** as telas seguem HTML simples, e a aplicação do protótipo do Figma fica como melhoria.

## 6. Pipeline de Integração Contínua

Verificações do GitHub Actions no Pull Request: `lint` (RuboCop), `scan_ruby` (Brakeman) e `scan_js`. ([Execução do CI](________))

## 7. Registro de Uso de Inteligência Artificial

Em cumprimento às diretrizes de transparência do edital da disciplina:

- **Ferramenta Utilizada:** Claude (Anthropic), em conversas de chat.
- **Áreas de Aplicação:**
  - Orientação de configuração do ambiente local (WSL, Ruby e Rails).
  - Geração inicial de controllers, views, rotas, *step definitions* do Cucumber e specs do RSpec para as duas issues.
  - Apoio no diagnóstico de erros (rotas, partials, steps ambíguos, conflitos de merge com a `sprint-2`, `Gemfile.lock` e apontamentos do RuboCop no CI).
- **Estratégia e Controle:** o código foi construído em ciclos: compartilhei os arquivos `.feature`, o `schema.rb`, os models e as saídas de erro, apliquei as sugestões, executei as suítes (Cucumber, RSpec e RuboCop) e voltei com os resultados até todas ficarem verdes. As telas também foram conferidas manualmente no navegador. As decisões de regra de negócio seguiram os cenários BDD da Sprint 1.
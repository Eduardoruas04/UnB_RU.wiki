> 📋 **Quadro Kanban Oficial da Sprint 2:** [Acessar GitHub Projects (Kanban Board)](https://github.com/users/pablotrajano/projects/1/views/1)

**Matrícula:** 222023535  
**Papel no Grupo:** Product Owner / Desenvolvedor Full-Stack  
**Responsabilidades na Sprint 2:**  
- **Issue #1 (MVP):** [Cadastro de Usuário](https://github.com/Eduardoruas04/UnB_RU/pull/7)
- **Issue #15 (Bônus/Extra):** [Notificação de Sorteio FastPass](https://github.com/Eduardoruas04/UnB_RU/pull/8)

## 1. Resumo das Contribuições

| Issue | Tipo | Funcionalidade | Branch | Pull Request | Status |
| :---: | :---: | :--- | :--- | :---: | :---: |
| **#1** | **MVP** | Cadastro de Usuário | `feat/issue-01-cadastro-usuario-eduardo` | [PR #7](https://github.com/Eduardoruas04/UnB_RU/pull/7) | 100% Verde (CI aprovado) |
| **#15** | **Extra** | Notificação de Sorteio FastPass | `feat/issue-15-notificacao-fastpass-eduardo` | [PR #8](https://github.com/Eduardoruas04/UnB_RU/pull/8) | 100% Verde (CI aprovado) |

## 2. Issue #1 (MVP) — Cadastro de Usuário

Implementação completa do fluxo de cadastro de usuários no sistema do Restaurante Universitário ([UnB_RU](https://github.com/Eduardoruas04/UnB_RU)), entregue no [PR #7 (`feat: implement user registration with wallet`)](https://github.com/Eduardoruas04/UnB_RU/pull/7) e baseada estritamente no protótipo oficial do **Figma**.

### Regras de Negócio e Domínio:

- **Validação Cadastral e Vínculo Institucional (`User`):** Exigência de preenchimento dos atributos obrigatórios (nome completo, matrícula, e-mail institucional e senha com confirmação via `has_secure_password`), validando o formato de e-mail e o perfil de vínculo com a UnB.
- **Unicidade e Integridade de Dados:** Restrição de unicidade tanto no nível de modelo ActiveRecord quanto em índices do banco de dados para `matricula` e `email`, impedindo cadastros duplicados.
- **Inicialização Automática de Carteira Digital (`Wallet`):** Associação `has_one :wallet, dependent: :destroy` que provisiona automaticamente uma carteira vinculada ao novo usuário no momento do registro, inicializada com saldo `R$ 0,00` (`balance: 0.0`) e validação numérica que impede saldo negativo (`balance >= 0`).
- **Feedback de Interface e Tratamento de Erros:** Redirecionamento autenticado com mensagem de confirmação (*flash notice*) após o registro bem-sucedido e renderização de mensagens de erro por campo com status HTTP `422 Unprocessable Entity` quando os dados submetidos são inválidos.

### Validação Automatizada:

- **Testes de Aceitação BDD (Cucumber / Capybara):** Implementação dos cenários e *step definitions* iniciados no [PR #2](https://github.com/Eduardoruas04/UnB_RU/pull/2) e consolidados no [PR #7](https://github.com/Eduardoruas04/UnB_RU/pull/7), cobrindo o fluxo feliz de cadastro com criação automática da carteira digital com saldo inicial `R$ 0,00` e os cenários tristes (matrícula ou e-mail já cadastrados, campos obrigatórios em branco e confirmação de senha divergente).
- **Testes Unitários e de Requisição TDD (RSpec):** Cobertura dos modelos `User` e `Wallet` (`spec/models/`) para validações de presença, unicidade, formato e integridade da carteira, além de testes de *request* (`spec/requests/`) validando o endpoint `POST` de criação de conta com parâmetros válidos e inválidos.
- **Pipeline de Integração Contínua (GitHub Actions):** Aprovação integral nas verificações automatizadas de testes, linting de código via RuboCop (`lint`) e análises estáticas de segurança em Ruby (`scan_ruby` / Brakeman) e JavaScript (`scan_js`) ([Execução do CI](https://github.com/Eduardoruas04/UnB_RU/actions/runs/43061259345)).

## 3. Issue #15 (Extra) — Notificação de Sorteio FastPass

Implementação completa do fluxo de notificações agendadas de resultado do sorteio FastPass para usuários do RU, entregue no [PR #8 (`feat: implement scheduled FastPass result notifications`)](https://github.com/Eduardoruas04/UnB_RU/pull/8) e baseada estritamente no protótipo oficial do **Figma**.

### Regras de Negócio e Domínio:

- **Disparo Programado de Resultados do Sorteio:** Processamento agendado das notificações após a apuração do sorteio FastPass por turno de refeição (almoço e jantar), comunicando os usuários inscritos sobre o status da sua solicitação (contemplado, lista de espera ou não contemplado) dentro da janela de confirmação.
- **Modelagem e Rastreabilidade (`FastPassNotification`):** Registro persistente vinculado ao usuário (`belongs_to :user`) e ao sorteio/inscrição correspondente, contendo título, mensagem detalhada com turno e horário-limite para utilização do FastPass, status de leitura (`read: false` por padrão) e carimbo de data/hora do disparo.
- **Controle de Duplicidade e Idempotência:** Garantia de que o processamento agendado não gere alertas duplicados para o mesmo usuário e sorteio, assegurando envio único por resultado apurado.
- **Isolamento de Acesso e Gestão de Leitura:** Escopos dedicados para listagem de avisos recentes e não lidos (`unread`, `recent`), permitindo que o usuário visualize apenas suas próprias notificações e altere o estado para lido ao abrir o aviso.

### Validação Automatizada:

- **Testes de Aceitação BDD (Cucumber / Capybara):** Cenários especificados desde o [PR #2](https://github.com/Eduardoruas04/UnB_RU/pull/2) e implementados ponta a ponta no [PR #8](https://github.com/Eduardoruas04/UnB_RU/pull/8), validando a geração da notificação após o processamento agendado do sorteio, a exibição do alerta de contemplação no painel do usuário e a marcação da notificação como lida.
- **Testes Unitários, de Jobs e de Requisição TDD (RSpec):** Specs cobrindo a entidade de notificação, a rotina agendada de disparo de resultados do FastPass, a prevenção de envios duplicados e o bloqueio de acesso a notificações de terceiros.
- **Pipeline de Integração Contínua (GitHub Actions):** Execução 100% verde das suítes RSpec e Cucumber, sem ofensas no RuboCop (`lint`) e aprovada nos checks de segurança (`scan_ruby` e `scan_js`) na integração à branch `sprint-2` ([Commit de Merge no PR #8](https://github.com/Eduardoruas04/UnB_RU/commit/1380da8f99b01884cffd10e9d4a58973320c5b0b)).

## 4. Registro de Uso de Inteligência Artificial

Em estrito cumprimento às diretrizes de transparência do edital da disciplina:

- **Ferramenta Utilizada:** Codex (OpenAI)
- **Áreas de Aplicação:**
  - Estruturação inicial (*boilerplate*) de *step definitions* do Cucumber e casos de teste RSpec para os fluxos de cadastro com carteira ([PR #7](https://github.com/Eduardoruas04/UnB_RU/pull/7)) e notificações agendadas do FastPass ([PR #8](https://github.com/Eduardoruas04/UnB_RU/pull/8)).
  - Apoio na refatoração sintática e padronização de estilo para conformidade com o RuboCop (`lint`) e resolução de apontamentos do pipeline de CI ([GitHub Actions CI](https://github.com/Eduardoruas04/UnB_RU/actions/runs/43061259345)).
  - Auxílio no diagnóstico de configuração de ambiente local Rails 8.1 e isolamento de gems via Bundler (`vendor/bundle`).
- **Estratégia e Controle:** Todas as decisões arquiteturais, regras de validação, limites de negócio e integridade do banco de dados foram modeladas pelo aluno e validadas através da execução de suítes de testes (RSpec, Cucumber e RuboCop).

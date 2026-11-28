# Sistema de Gerenciamento do Restaurante Universitário (UnB RU)

Bem-vindo à Wiki oficial do projeto **UnB RU**, desenvolvido pelo **Grupo 11** para a disciplina de **Engenharia de Software (2026.2)** da Universidade de Brasília (UnB).

---

## Integrantes da Equipe

| Nome | Matrícula | Papel Scrum | Responsabilidades Principais |
| :--- | :---: | :---: | :--- |
| **Pablo Trajano Batista Silva** | `202017020` | Scrum Master / Arquiteto | Issue #2 (Recarga) e Issue #11 (Extrato e PDF) |
| **Eduardo de Brito Ruas** | `222023535` | Product Owner / Dev | Issue #1 (Cadastro) e Issue #15 (Notificação FastPass) |
| **Luiz Felipe Bessa** | `231011687` | Desenvolvedor Full-Stack | Issue #6 (Validação Catraca) e Issue #10 (Cardápio Atual) |
| **Victor Rodrigues Malta** | `222014124` | Desenvolvedor Full-Stack | Issue #8 (Gestão RU/Catracas) e Issue #7 (Histórico Catraca) |
| **Hagatta Amorim Reis** | `211055479` | Desenvolvedora Full-Stack | Issue #4 (Autenticação) e Bônus (Avaliação Refeição) |

---

## Navegação Rápida pelas Sprints

### [Sprint 1 - Planejamento BDD](Sprint-1-‐-Planejamento-BDD)
* Especificação dos cenários BDD com Cucumber, regras de negócio iniciais e modelagem do Diagrama Entidade-Relacionamento (ER).

### [Sprint 2 - Visão Geral da Implementação](Sprint-2-—-Visão-geral-da-Implementação)
* **Quadro Kanban Oficial:** [GitHub Projects - Sprint 2](https://github.com/users/pablotrajano/projects/1/views/1)
* **Status:** 100% Implementado (107 cenários Cucumber verdes, 98 specs RSpec verdes).
* **Documentações Individuais:**
  * [Sprint 2 - Eduardo de Brito Ruas](Sprint-2-—-Eduardo-de-Brito-Ruas)
  * [Sprint 2 - Hagatta Reis](Sprint-2-—-Hagatta-Reis)
  * [Sprint 2 - Luiz Felipe Bessa](Sprint-2-—-Luiz-Felipe-Bessa)
  * [Sprint 2 - Pablo Trajano](Sprint-2-—-Pablo-Trajano)
  * [Sprint 2 - Victor Rodrigues Malta](Sprint-2-—-Victor-Rodrigues-Malta)

### [Sprint 3 - Refatoração, Testes e Documentação](Sprint-3-—-Refatoração,-Testes-e-Documentação)
* **Foco:** ABC Score < 20 (`RubyCritic` / `Flog`), Cobertura RSpec > 90% (`SimpleCov`), Happy/Sad Path com `.feature` intactas (`Cucumber`) e Documentação Técnica (`RDoc`).
* **Status:** 107/107 cenários Cucumber verdes (`0` alterações em `.feature`), 208 specs RSpec verdes (`100.00%` de linhas e `99.39%` de branches), `0` métodos `>= 20` no Flog (`app/`), RubyCritic `93.66` e `0` ofensas no RuboCop.
* **Documentações Individuais:**
  * [Sprint 3 - Eduardo de Brito Ruas](Sprint-3-—-Eduardo-de-Brito-Ruas)
  * [Sprint 3 - Hagatta Reis](Sprint-3-—-Hagatta-Reis)
  * [Sprint 3 - Luiz Felipe Bessa](Sprint-3-—-Luiz-Felipe-Bessa)
  * [Sprint 3 - Pablo Trajano](Sprint-3-—-Pablo-Trajano)
  * [Sprint 3 - Victor Rodrigues Malta](Sprint-3-—-Victor-Rodrigues-Malta)

---

## Stack Tecnológica
* **Framework Web:** Ruby on Rails 8.1
* **Linguagem:** Ruby 3.3
* **Banco de Dados:** SQLite3 (3FN com 13 tabelas relacionais)
* **Testes Automatizados:** Cucumber (BDD) e RSpec (TDD/Integration)
* **Qualidade e Documentação:** RubyCritic, SimpleCov, RDoc e RuboCop
* **Geração de Relatórios:** Prawn PDF
* **Interface:** Responsiva em Tailwind/CSS inspirada nos protótipos Figma US03 e US04

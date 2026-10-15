# Documentação de Engenharia — Sprint 1 | Sistema UnB RU

| Metadado | Descrição |
| :--- | :--- |
| **Projeto** | Sistema de Gerenciamento do Restaurante Universitário da UnB |
| **Iteração** | Sprint 1 |
| **Data Limite de Entrega** | 16/10/2026 |
| **Repositório Oficial** | [https://github.com/neatzzy/UnB_RU](https://github.com/neatzzy/UnB_RU) |

---

## 1. Composição da Equipe e Papéis Scrum

| Integrante | Matrícula | Papel Scrum | Atribuição Técnica |
| :--- | :---: | :---: | :--- |
| Eduardo de Brito Ruas | 222023535 | A definir | Desenvolvimento e Testes |
| Integrante 2 | A preencher | A definir | Desenvolvimento e Testes |
| Integrante 3 | A preencher | A definir | Desenvolvimento e Testes |

* **Scrum Master:** A definir
* **Product Owner:** A definir

---

## 2. Escopo e Objetivos da Sprint 1

Esta iteração tem como objetivo realizar o levantamento e a análise das histórias de usuário do sistema **UnB RU**, alocar responsabilidades técnicas entre os membros da equipe, especificar os critérios de aceitação orientados a comportamento (BDD) com Cucumber/Gherkin e instituir a governança de versionamento e revisão de código no GitHub.

---

## 3. Especificação de Requisitos e Histórias de Usuário

### 3.1. Módulo do Estudante

| ID | Funcionalidade | História de Usuário / Especificação | Regras de Negócio e Restrições |
| :---: | :--- | :--- | :--- |
| **#1** | Cadastro de Usuário | Como estudante, quero me cadastrar no sistema utilizando minha matrícula, para criar minha conta de acesso ao RU. | O registro deve ser validado e vinculado exclusivamente ao número de matrícula institucional do estudante. |
| **#2** | Recarga de Saldo | Como estudante, quero adicionar créditos à minha conta via PIX ou cartão de crédito, para ter saldo suficiente para acessar os restaurantes. | As transações financeiras de recarga estão restritas às modalidades PIX e cartão de crédito. |
| **#3** | Extrato e Histórico | Como estudante, quero visualizar meu extrato de recargas e histórico de refeições, para controlar meus gastos e utilizações. | O demonstrativo deve consolidar os registros de entrada (recargas) e saída (acessos registrados nas catracas). |
| **#10** | Cardápio da Refeição Atual | Como estudante, quero visualizar o cardápio da refeição que está sendo servida, incluindo as opções padrão, ovolactovegetariana e vegetariana estrita. | A consulta deve apresentar obrigatoriamente as três modalidades alimentares correspondentes ao turno em vigor. |
| **#11** | Exportação em PDF do Histórico | Como estudante, quero exportar meu extrato e histórico de refeições em PDF, para controlar minhas finanças. | O documento gerado deve refletir fielmente os dados consolidados na funcionalidade de Extrato e Histórico (Issue #3). |

### 3.2. Módulo de Controle de Acesso

| ID | Funcionalidade | Especificação Técnica |
| :---: | :--- | :--- |
| **#4** | Autenticação do Funcionário | Prover mecanismo de autenticação para operadores e funcionários no módulo de controle de acesso, garantindo sessões autenticadas. |
| **#5** | Configuração de Ponto de Acesso | Permitir que o operador autenticado selecione a unidade do restaurante e a catraca de operação, vinculando as regras e os logs de acesso ao terminal selecionado. |
| **#6** | Validação de Entrada | Processar a identificação do estudante, validar a existência de saldo suficiente, emitir o comando de liberação da catraca e executar o débito automático do valor da refeição. |
| **#7** | Histórico Local da Catraca | Disponibilizar interface de consulta local para que o operador audite os registros de passagem efetuados especificamente na catraca sob sua gerência. |

### 3.3. Módulo Administrativo

| ID | Funcionalidade | Especificação Técnica |
| :---: | :--- | :--- |
| **#8** | Gestão de Restaurantes e Catracas | Prover operações de cadastro, atualização e remoção (CRUD) de unidades do Restaurante Universitário e seus respectivos dispositivos físicos de bloqueio (catracas). |
| **#9** | Relatório Global de Acessos | Disponibilizar ao perfil administrador a consulta centralizada de todos os registros de acesso, com suporte a filtragem e agrupamento por unidade e por catraca. |
| **#12** | Exportação em PDF do Relatório de Operação | Permitir ao administrador geral a exportação estruturada do relatório global de acessos em formato PDF para fins de conformidade e auditoria interna. |

### 3.4. Módulo Adicional — FastPass (Bônus)

> **Nota de Escopo:** A **Issue #13 (Épico FastPass)** agrupa os requisitos referentes ao subsistema de agendamento e acesso prioritário em janelas de horário pré-determinadas.

| ID | Funcionalidade | Especificação Técnica e Regras de Negócio |
| :---: | :--- | :--- |
| **#14** | Inscrição Única no FastPass | Permitir que o estudante se inscreva gratuitamente no sorteio de vagas prioritárias, restringindo a seleção a um único intervalo de horário (*time-frame*) por turno de refeição. |
| **#15** | Notificação de Sorteio | Emitir notificação automatizada ao estudante informando o resultado do sorteio com antecedência exata de 1 (uma) hora em relação ao início do turno. |
| **#16** | Validação Rigorosa FastPass | Verificar no momento do acesso se o estudante contemplado compareceu estritamente dentro da janela de horário sorteada, autorizando ou bloqueando a liberação da catraca. |
| **#17** | Gestão de Turnos e Time-frames | Permitir que o administrador configure os parâmetros de turnos operacionais e intervalos de horário para alocação e distribuição de cotas do FastPass. |

---

## 4. Alocação de Responsabilidades e Planejamento do Backlog

A tabela a seguir formaliza o dimensionamento de esforço e a distinção entre os itens comprometidos para entrega na iteração atual (*Sprint Backlog*) e os itens remanescentes no *Product Backlog*.

| Issue | Funcionalidade | Responsável | Estimativa (Story Points) | Alocação |
| :---: | :--- | :---: | :---: | :---: |
| **#1** | Cadastro de Usuário | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#2** | Recarga de Saldo | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#3** | Extrato e Histórico | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#4** | Autenticação do Funcionário | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#5** | Configuração de Ponto de Acesso | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#6** | Validação de Entrada | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#7** | Histórico Local da Catraca | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#8** | Gestão de Restaurantes e Catracas | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#9** | Relatório Global de Acessos | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#10** | Cardápio da Refeição Atual | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#11** | Exportação em PDF do Histórico | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#12** | Exportação em PDF do Relatório de Operação | A definir | A estimar | A definir (Sprint 1 / Backlog) |
| **#14–#17** | Subsistema FastPass (Bônus) | A definir | A estimar | Product Backlog |

---

## 5. Especificação de Testes de Aceitação (BDD)

A validação funcional será conduzida por meio de Desenvolvimento Orientado a Comportamento (BDD), utilizando o framework **Cucumber** e a linguagem de especificação **Gherkin**. Cada integrante é responsável pela elaboração e implementação dos cenários de teste referentes às funcionalidades sob sua titularidade.

### Critérios Mínimos de Cobertura
Cada especificação de funcionalidade (`.feature`) deverá contemplar, obrigatoriamente:
1. **Cenário de Sucesso (Fluxo Principal):** Validação do comportamento esperado quando todas as pré-condições e regras de negócio são integralmente satisfeitas.
2. **Cenário de Exceção ou Falha (Fluxo Alternativo):** Validação do tratamento de erros, rejeição de entradas inválidas ou bloqueio de operações que violem as regras de negócio estabelecidas.

### Estrutura Padronizada Gherkin
```gherkin
# language: pt
Funcionalidade: [Título da Funcionalidade]
  Como [ator/perfil de usuário]
  Quero [ação ou objetivo no sistema]
  Para [valor de negócio ou benefício esperado]

  Cenário: [Descrição do fluxo de sucesso]
    Dado que [contexto ou pré-condição válida]
    Quando [evento ou ação disparada pelo ator]
    Então [resultado esperado e estado final do sistema]

  Cenário: [Descrição do fluxo de exceção ou condição inválida]
    Dado que [contexto inicial]
    Quando [ação executada com parâmetros inválidos ou violação de regra]
    Então [comportamento de bloqueio ou mensagem de erro esperada]
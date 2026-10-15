# 🍽️ UnB RU — Wiki da Sprint 1

> **Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB  
> **Sprint:** 1  
> **Prazo de Entrega:** 16/10/2026  
> **Repositório:** [neatzzy/UnB_RU](https://github.com/neatzzy/UnB_RU)

---

## 👥 1. Integrantes e Organização Scrum

| Nome | Matrícula | Papel Scrum | Função no Time |
| :--- | :---: | :---: | :--- |
| **Eduardo de Brito Ruas** | `222023535` | *A definir* | Desenvolvedor |
| **Integrante 2** | *A preencher* | *A definir* | Desenvolvedor |
| **Integrante 3** | *A preencher* | *A definir* | Desenvolvedor |

* **Scrum Master (SM):** *A definir*
* **Product Owner (PO):** *A definir*

---

## 🎯 2. Objetivo da Sprint 1

Analisar as histórias de usuário do sistema **UnB RU**, distribuir as responsabilidades entre os membros da equipe, especificar os cenários de testes de aceitação utilizando **BDD (Cucumber/Gherkin)** e estabelecer o fluxo colaborativo de desenvolvimento e controle de versão no GitHub.

---

## 📋 3. Funcionalidades e Histórias de Usuário

### 🎓 Módulo do Estudante

| Issue | Funcionalidade | História de Usuário / Descrição | Regras de Negócio Identificadas |
| :---: | :--- | :--- | :--- |
| **#1** | **Cadastro de Usuário** | Como estudante, quero me cadastrar no sistema utilizando minha matrícula, para criar minha conta de acesso ao RU. | O cadastro deve ser vinculado exclusivamente à matrícula válida do estudante. |
| **#2** | **Recarga de Saldo** | Como estudante, quero adicionar créditos à minha conta via PIX ou cartão de crédito, para ter saldo suficiente para acessar os restaurantes. | As únicas modalidades de pagamento aceitas são PIX e cartão de crédito. |
| **#3** | **Extrato e Histórico** | Como estudante, quero visualizar meu extrato de recargas e histórico de refeições, para controlar meus gastos e utilizações. | Deve listar entradas (recargas) e saídas (refeições consumidas). |
| **#10** | **Cardápio da Refeição Atual** | Como estudante, quero visualizar o cardápio da refeição que está sendo servida, incluindo as opções padrão, ovolactovegetariana e vegetariana estrita. | Exibir claramente as 3 modalidades alimentares do turno vigente. |
| **#11** | **Exportação em PDF do Histórico** | Como estudante, quero exportar meu extrato e histórico de refeições em PDF, para controlar minhas finanças. | Geração de documento formatado a partir dos dados da Issue #3. |

### 🚧 Módulo de Controle de Acesso

| Issue | Funcionalidade | Descrição / Objetivo |
| :---: | :--- | :--- |
| **#4** | **Autenticação do Funcionário** | Permitir que funcionários realizem login na aplicação de controle, autenticando sua sessão de forma segura. |
| **#5** | **Configuração de Ponto de Acesso** | Permitir que o funcionário selecione o restaurante e a catraca após o login, direcionando as regras e os registros de acesso. |
| **#6** | **Validação de Entrada** | Identificar o aluno, verificar saldo disponível, comandar a liberação da catraca e debitar o valor da refeição no momento da passagem. |
| **#7** | **Histórico Local da Catraca** | Permitir que funcionários consultem em tempo real os acessos registrados na catraca que estão gerenciando. |

### ⚙️ Módulo Administrativo

| Issue | Funcionalidade | Descrição / Objetivo |
| :---: | :--- | :--- |
| **#8** | **Gestão de Restaurantes e Catracas** | Permitir cadastrar, editar e remover restaurantes universitários e suas respectivas catracas físicas. |
| **#9** | **Relatório Global de Acessos** | Permitir ao administrador consultar todos os acessos do sistema, com filtros e agrupamentos por restaurante e catraca. |
| **#12** | **Exportação em PDF da Operação** | Permitir ao administrador geral exportar o relatório global em formato PDF para fins de auditoria interna. |

### ⚡ Módulo Bônus — FastPass

> **Issue #13 — Épico FastPass:** Agrupa funcionalidades voltadas para o acesso prioritário de estudantes em horários pré-determinados.

| Issue | Funcionalidade | Descrição / Regra de Negócio |
| :---: | :--- | :--- |
| **#14** | **Inscrição Única no FastPass** | Permitir que o estudante participe gratuitamente do sorteio, escolhendo **apenas um intervalo de horário** por turno de refeição. |
| **#15** | **Notificação de Sorteio** | Notificar o estudante sobre o resultado do sorteio com exatamente **1 hora de antecedência** em relação ao turno. |
| **#16** | **Validação Rigorosa FastPass** | Verificar na catraca se o estudante sorteado chegou dentro da janela de horário vigente, autorizando ou bloqueando a entrada. |
| **#17** | **Gestão de Turnos e Time-frames** | Permitir que o administrador configure turnos e intervalos de horário (*time-frames*) para a distribuição de vagas do FastPass. |

---

## 📊 4. Distribuição de Responsabilidades e Backlog

> **Nota:** A tabela abaixo indica o compromisso de desenvolvimento da equipe para a Sprint atual (*Sprint Backlog*) e os itens que permanecem no *Product Backlog*.

| Issue | Funcionalidade | Responsável | Story Points | Status na Sprint 1 |
| :---: | :--- | :---: | :---: | :---: |
| **#1** | Cadastro de Usuário | *A definir* | *A estimar* | 🔄 *A definir* |
| **#2** | Recarga de Saldo | *A definir* | *A estimar* | 🔄 *A definir* |
| **#3** | Extrato e Histórico | *A definir* | *A estimar* | 🔄 *A definir* |
| **#4** | Autenticação do Funcionário | *A definir* | *A estimar* | 🔄 *A definir* |
| **#5** | Configuração de Ponto de Acesso | *A definir* | *A estimar* | 🔄 *A definir* |
| **#6** | Validação de Entrada | *A definir* | *A estimar* | 🔄 *A definir* |
| **#7** | Histórico Local da Catraca | *A definir* | *A estimar* | 🔄 *A definir* |
| **#8** | Gestão de Restaurantes e Catracas | *A definir* | *A estimar* | 🔄 *A definir* |
| **#9** | Relatório Global de Acessos | *A definir* | *A estimar* | 🔄 *A definir* |
| **#10** | Cardápio da Refeição Atual | *A definir* | *A estimar* | 🔄 *A definir* |
| **#11** | Exportação em PDF do Histórico | *A definir* | *A estimar* | 🔄 *A definir* |
| **#12** | Exportação em PDF da Operação | *A definir* | *A estimar* | 🔄 *A definir* |
| **#14–#17** | Módulo Bônus — FastPass | *A definir* | *A estimar* | 📦 *Backlog* |

---

## 🧪 5. Testes de Aceitação (BDD)

Cada integrante é responsável por especificar os testes de aceitação de suas respectivas funcionalidades utilizando **Cucumber** e a sintaxe **Gherkin**.

### Diretrizes de Especificação
Cada arquivo `.feature` deverá conter, no mínimo:
1. ✅ **Cenário de Sucesso (*Happy Path*):** Fluxo principal onde todas as pré-condições e regras de negócio são atendidas.
2. ❌ **Cenário de Falha (*Sad Path*):** Fluxo alternativo com entradas inválidas, saldo insuficiente, dados duplicados ou violação de regra de negócio.

### Template Padrão (Gherkin)
```gherkin
# language: pt
Funcionalidade: [Nome da Funcionalidade - Ex: Recarga de Saldo]
  Como [papel do usuário]
  Quero [ação desejada]
  Para [benefício esperado]

  Cenário: [Descrição do Caminho Feliz]
    Dado que [pré-condição válida]
    Quando [ação executada pelo usuário]
    Então [resultado esperado de sucesso]

  Cenário: [Descrição do Caminho Triste / Condição Inválida]
    Dado que [pré-condição ou estado inicial]
    Quando [ação com dados inválidos ou restrição violada]
    Então [mensagem de erro ou bloqueio esperado]
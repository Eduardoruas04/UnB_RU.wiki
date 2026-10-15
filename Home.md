<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>UnB RU — Wiki da Sprint 1</span></h1><p><strong><span>Projeto:</span></strong><span> Sistema de Gerenciamento do Restaurante Universitário da UnB</span><br><strong><span>Sprint:</span></strong><span> 1</span><br><strong><span>Prazo da primeira etapa:</span></strong><span> 16/10/2026</span><br><strong><span>Repositório:</span></strong><span> </span><a href="https://github.com/neatzzy/UnB_RU"><span>https://github.com/neatzzy/UnB_RU</span></a></p><h2><span>1. Integrantes e organização Scrum</span></h2>
Nome | Matrícula | Papel
-- | -- | --
Eduardo de Brito Ruas | 222023535 | A definir
Integrante 2 | A preencher | A definir
Integrante 3 | A preencher | A definir

<p><span>A equipe deverá indicar quais funcionalidades fazem parte do compromisso de desenvolvimento e quais permanecem no backlog.</span></p><h2><span>5. Testes de aceitação BDD</span></h2><p><span>Cada integrante deverá escolher uma funcionalidade para especificar testes de aceitação utilizando Cucumber e Gherkin.</span></p><p><span>Cada feature deverá apresentar pelo menos:</span></p><ul><li><p><span>Um cenário de sucesso (caminho feliz).</span></p></li><li><p><span>Um cenário de falha ou condição inválida (caminho triste).</span></p></li></ul><p><span>Os cenários deverão ser derivados das regras de negócio, incluindo condições válidas e inválidas relevantes.</span></p><h2><span>6. Padrão de commits</span></h2><p><strong><span>Proposta de padronização:</span></strong><span> Conventional Commits.</span></p><ul><li><p><code><span>feat:</span></code><span> implementação de funcionalidades.</span></p></li><li><p><code><span>fix:</span></code><span> correção de defeitos.</span></p></li><li><p><code><span>test:</span></code><span> adição ou alteração de testes.</span></p></li><li><p><code><span>docs:</span></code><span> alterações de documentação.</span></p></li><li><p><code><span>refactor:</span></code><span> reorganização de código sem mudança funcional.</span></p></li></ul><h2><span>7. Política de branching e revisão</span></h2><p><strong><span>Proposta de fluxo de trabalho:</span></strong></p><ol start="1"><li><p><span>Manter uma branch de integração chamada </span><code><span>sprint-1</span></code><span>.</span></p></li><li><p><span>Criar branches individuais </span><code><span>feature/nome-da-funcionalidade</span></code><span>.</span></p></li><li><p><span>Desenvolver e registrar as alterações por meio de commits padronizados.</span></p></li><li><p><span>Abrir Pull Requests das branches individuais para </span><code><span>sprint-1</span></code><span>.</span></p></li><li><p><span>Exigir revisão por outro integrante antes da integração.</span></p></li><li><p><span>Ao final da Sprint, gerar a tag de Release e abrir o Pull Request para o repositório principal.</span></p></li></ol><h2><span>8. Story Points e Velocity</span></h2><p><span>Os Story Points serão definidos pela equipe considerando complexidade, esforço e incertezas técnicas.</span></p><p><span>A Velocity corresponderá à soma dos Story Points das histórias concluídas durante a Sprint, de acordo com a definição de pronto adotada pelo grupo.</span></p><h2><span>9. Registro do uso de inteligência artificial</span></h2><p><strong><span>Ferramenta:</span></strong><span> ChatGPT.</span></p><p><strong><span>Utilização:</span></strong><span> Apoio à leitura e organização das histórias de usuário e à elaboração inicial da documentação Markdown da Sprint 1.</span></p><p><strong><span>Estratégia:</span></strong><span> Análise das Issues do repositório GitHub, organização das funcionalidades por módulo e estruturação da Wiki conforme os requisitos da entrega.</span></p><p><strong><span>Validação:</span></strong><span> O conteúdo deverá ser revisado pela equipe. Os critérios de aceitação, testes e decisões técnicas serão de responsabilidade dos integrantes.</span></p><h2><span>10. Referências</span></h2><ul><li><p><a href="https://github.com/neatzzy/UnB_RU/issues"><span>Issues do projeto UnB RU</span></a></p></li><li><p><span>Enunciado da Primeira Sprint, disponibilizado na disciplina.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html># UnB RU — Wiki da Sprint 1

**Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB
**Sprint:** 1
**Prazo da primeira etapa:** 16/10/2026
**Repositório:** [https://github.com/neatzzy/UnB_RU](https://github.com/neatzzy/UnB_RU)

## 1. Integrantes e organização Scrum

| Nome                  | Matrícula   | Papel     |
| --------------------- | ----------- | --------- |
| Eduardo de Brito Ruas | 222023535   | A definir |
| Integrante 2          | A preencher | A definir |
| Integrante 3          | A preencher | A definir |

**Scrum Master:** A definir
**Product Owner:** A definir

## 2. Objetivo da Sprint 1

Analisar as histórias de usuário do sistema UnB RU, distribuir as responsabilidades, especificar cenários de testes de aceitação utilizando BDD/Cucumber e estabelecer o fluxo colaborativo de desenvolvimento no GitHub.

## 3. Funcionalidades e histórias de usuário

### Módulo do Estudante

**Issue #1 — Cadastro de Usuário**

Como estudante, quero me cadastrar no sistema utilizando minha matrícula, para criar minha conta de acesso ao RU.

Regra identificada: o cadastro utiliza a matrícula do estudante.

**Issue #2 — Recarga de Saldo**

Como estudante, quero adicionar créditos à minha conta via PIX ou cartão de crédito, para ter saldo suficiente para acessar os restaurantes.

Regra identificada: as modalidades de recarga são PIX e cartão de crédito.

**Issue #3 — Extrato e Histórico**

Como estudante, quero visualizar meu extrato de recargas e histórico de refeições, para controlar meus gastos e utilizações.

**Issue #10 — Cardápio da Refeição Atual**

Como estudante, quero visualizar o cardápio da refeição que está sendo servida, incluindo as opções padrão, ovolactovegetariana e vegetariana estrita.

**Issue #11 — Exportação em PDF do Histórico**

Como estudante, quero exportar meu extrato e histórico de refeições em PDF, para controlar minhas finanças.

### Módulo de Controle de Acesso

**Issue #4 — Autenticação do Funcionário**

Permitir que funcionários realizem login na aplicação de controle, autenticando sua sessão.

**Issue #5 — Configuração de Ponto de Acesso**

Permitir que o funcionário selecione o restaurante após o login, direcionando as regras e os registros de acesso.

**Issue #6 — Validação de Entrada**

Identificar o aluno, verificar saldo, comandar a liberação da catraca e debitar o valor da refeição no momento da passagem.

**Issue #7 — Histórico Local da Catraca**

Permitir que funcionários consultem os acessos registrados na catraca que estão gerenciando.

### Módulo Administrativo

**Issue #8 — Gestão de Restaurantes e Catracas**

Permitir cadastrar, editar e remover restaurantes e respectivas catracas físicas.

**Issue #9 — Relatório Global de Acessos**

Permitir ao administrador consultar todos os acessos, com filtros e agrupamentos por restaurante e catraca.

**Issue #12 — Exportação em PDF do Relatório de Operação**

Permitir ao administrador geral exportar o relatório global para auditoria interna.

### Módulo Bônus — FastPass

**Issue #13 — Épico FastPass**

Agrupa funcionalidades para acesso prioritário em horários determinados.

**Issue #14 — Inscrição Única no FastPass**

Permitir que o estudante participe gratuitamente do sorteio, escolhendo apenas um intervalo de horário por turno de refeição.

**Issue #15 — Notificação de Sorteio**

Notificar o estudante sobre o resultado do sorteio uma hora antes do turno.

**Issue #16 — Validação Rigorosa FastPass**

Verificar se o estudante sorteado chegou no horário vigente, autorizando ou bloqueando a entrada conforme a validação.

**Issue #17 — Gestão de Turnos e Time-frames**

Permitir que o administrador configure turnos e intervalos de horário para a distribuição do FastPass.

## 4. Distribuição das responsabilidades

| Issue           | Responsável | Story Points |
| --------------- | ----------- | ------------ |
| #1              | A definir   | A estimar    |
| #2              | A definir   | A estimar    |
| #3              | A definir   | A estimar    |
| #4              | A definir   | A estimar    |
| #5              | A definir   | A estimar    |
| #6              | A definir   | A estimar    |
| #7              | A definir   | A estimar    |
| #8              | A definir   | A estimar    |
| #9              | A definir   | A estimar    |
| #10             | A definir   | A estimar    |
| #11             | A definir   | A estimar    |
| #12             | A definir   | A estimar    |
| #14–#17 (bônus) | A definir   | A estimar    |

A equipe deverá indicar quais funcionalidades fazem parte do compromisso de desenvolvimento e quais permanecem no backlog.

## 5. Testes de aceitação BDD

Cada integrante deverá escolher uma funcionalidade para especificar testes de aceitação utilizando Cucumber e Gherkin.

Cada feature deverá apresentar pelo menos:

- Um cenário de sucesso (caminho feliz).
- Um cenário de falha ou condição inválida (caminho triste).

Os cenários deverão ser derivados das regras de negócio, incluindo condições válidas e inválidas relevantes.

## 6. Padrão de commits

**Proposta de padronização:** Conventional Commits.

- `feat:` implementação de funcionalidades.
- `fix:` correção de defeitos.
- `test:` adição ou alteração de testes.
- `docs:` alterações de documentação.
- `refactor:` reorganização de código sem mudança funcional.

## 7. Política de branching e revisão

**Proposta de fluxo de trabalho:**

1. Manter uma branch de integração chamada `sprint-1`.
2. Criar branches individuais `feature/nome-da-funcionalidade`.
3. Desenvolver e registrar as alterações por meio de commits padronizados.
4. Abrir Pull Requests das branches individuais para `sprint-1`.
5. Exigir revisão por outro integrante antes da integração.
6. Ao final da Sprint, gerar a tag de Release e abrir o Pull Request para o repositório principal.

## 8. Story Points e Velocity

Os Story Points serão definidos pela equipe considerando complexidade, esforço e incertezas técnicas.

A Velocity corresponderá à soma dos Story Points das histórias concluídas durante a Sprint, de acordo com a definição de pronto adotada pelo grupo.

## 9. Registro do uso de inteligência artificial

**Ferramenta:** ChatGPT.

**Utilização:** Apoio à leitura e organização das histórias de usuário e à elaboração inicial da documentação Markdown da Sprint 1.

**Estratégia:** Análise das Issues do repositório GitHub, organização das funcionalidades por módulo e estruturação da Wiki conforme os requisitos da entrega.

**Validação:** O conteúdo deverá ser revisado pela equipe. Os critérios de aceitação, testes e decisões técnicas serão de responsabilidade dos integrantes.

## 10. Referências

- [[Issues do projeto UnB RU](https://github.com/neatzzy/UnB_RU/issues)](https://github.com/neatzzy/UnB_RU/issues)
- Enunciado da Primeira Sprint, disponibilizado na disciplina.
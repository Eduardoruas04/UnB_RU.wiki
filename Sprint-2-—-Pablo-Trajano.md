> 📋 **Quadro Kanban Oficial da Sprint 2:** [Acessar GitHub Projects (Kanban Board)](https://github.com/users/pablotrajano/projects/1/views/1)

**Matrícula:** 202017020  
**Papel no Grupo:** Scrum Master / Desenvolvedor Full-Stack  
**Responsabilidades na Sprint 2:** 
- **Issue #2 (MVP):** Recarga de Saldo de Refeições com PIX e Cartão de Crédito
- **Issue #11 (Bônus/Extra):** Extrato de Refeições e Histórico com Exportação em PDF

---

## 1. Resumo das Contribuições

| Issue | Tipo | Funcionalidade | Branch | Pull Request | Status |
| :---: | :---: | :--- | :--- | :---: | :---: |
| **#2** | **MVP** | Recarga de Saldo (PIX e Cartão) | `feat/issue-02-recarga-saldo-pablo` | [PR #11](https://github.com/Eduardoruas04/UnB_RU/pull/11) | 100% Verde (CI aprovado) |
| **#11** | **Extra** | Extrato e Exportação PDF | `feat/issue-11-extrato-pdf-pablo` | [PR #12](https://github.com/Eduardoruas04/UnB_RU/pull/12) | 100% Verde (CI aprovado) |

---

## 2. Issue #2 (MVP) — Recarga de Saldo de Refeições

Implementação completa do fluxo de compra e recarga de créditos para acesso ao RU, baseada estritamente no protótipo oficial do **Figma US03**.

### Regras de Negócio e Domínio:
- **Tarifa do RU:** R$ 4,50 por refeição (armazenada de forma precisa em centavos: `450` centavos).
- **Pacotes Rápidos (Cards Figma US03):**
  - 2 Refeições (R$ 9,00)
  - 5 Refeições (R$ 22,50 - Pacote Semanal)
  - 10 Refeições (R$ 45,00 - Pacote Quinzenal)
  - 20 Refeições (R$ 90,00 - Pacote Mensal)
- **Quantidade Customizada ("Outra quantidade"):** Controle numérico com botões `[ − ]` e `[ + ]` calculando dinamicamente `Qtd × R$ 4,50`, com limites de 1 a 100 refeições.
- **Formas de Pagamento:**
  - **PIX Instantâneo:** Gera cobrança pendente, chave Copia-e-Cola e simulação de QR Code. Ao confirmar, o saldo é creditado na hora.
  - **Cartão de Crédito:** Simulação com validação de dados, aprovação imediata ou tratamento de erros (cartão recusado / validade vencida).
- **Transação Atômica (ACID):** O saldo da carteira só é incrementado dentro de uma transação `ActiveRecord::Base.transaction`.

### Validação Automatizada:
- **Cucumber (BDD):** 22 cenários em `features/recarga_de_saldo.feature` cobrindo caminhos felizes e tristes (100% aprovados).
- **RSpec:** Testes em `spec/requests/recargas_spec.rb` e `spec/models/recarga_spec.rb` (100% aprovados).

---

## 3. Issue #11 (Extra) — Extrato de Refeições e Exportação em PDF

Implementação do extrato contábil unificado do estudante e exportação de relatório oficial timbrado, seguindo o protótipo do **Figma US04**.

### Regras de Negócio e Domínio:
- **Consolidação Contábil Dinâmica:** Consolida débitos (entradas autorizadas na catraca via `acessos`) e créditos (compras aprovadas via `recargas`) em ordem cronológica decrescente.
- **Painel de Métricas:** Cards superiores com *Total Gasto no Mês*, *Refeições Realizadas* e *Total Recarregado*.
- **Filtros Combinados:** Filtragem instantânea por período (7 dias, 30 dias, este mês, todos), tipo de evento e forma de acesso.
- **Exportação Oficial em PDF (Prawn):**
  - Layout institucional timbrado com identificação do aluno.
  - Quadro resumo financeiro e tabela contábil formatada.
  - Rodapé de autenticidade com hash SHA-256 e timestamp de emissão.
- **Segurança:** Isolamento total (`autenticar_usuario!`), permitindo que cada estudante acesse e exporte estritamente seu próprio histórico.

### Validação Automatizada:
- **Cucumber (BDD):** 11 cenários em `features/exportacao_pdf_historico.feature` (100% aprovados).
- **RSpec:** Testes de requisição HTTP e geração binária do PDF em `spec/requests/extratos_spec.rb` (100% aprovados).

---

## 4. Registro de Uso de Inteligência Artificial

Em estrito cumprimento às diretrizes de transparência do edital da disciplina:

- **Ferramenta Utilizada:** Antigravity (Google DeepMind)
- **Áreas de Aplicação:**
  1. *Fidelidade ao Figma:* Conversão dos layouts visuais US03 e US04 para HTML/CSS responsivo inline no Rails.
  2. *Relatório PDF:* Estruturação das coordenadas visuais e tabelas da biblioteca Prawn.
  3. *Automação de Testes:* Redução de boilerplates em step definitions do Cucumber.
- **Estratégia e Controle:** Todas as decisões arquiteturais, regras de validação, limites de negócio e integridade do banco de dados foram modeladas pelo aluno e validadas através da execução de suites de testes (RSpec, Cucumber e RuboCop).
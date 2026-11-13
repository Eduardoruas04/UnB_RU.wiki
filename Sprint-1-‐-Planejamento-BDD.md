# UnB RU — Wiki da Sprint 1

**Projeto:** Sistema de Gerenciamento do Restaurante Universitário da UnB  
**Sprint:** 1  
**Prazo da primeira etapa:** 16/10/2026  
**Repositório:** [UnB_RU](https://github.com/neatzzy/UnB_RU)  
**Issues:** [Histórias de usuário](https://github.com/neatzzy/UnB_RU/issues)

---

## 1. Integrantes e organização Scrum

### 1.1. Integrantes da equipe

| Nome | Matrícula | Responsabilidade |
| :--- | :---: | :--- |
| Eduardo de Brito Ruas | 222023535 |  #1 Cadastro de Usuário e #15 Notificação de Sorteio FastPass (Bônus) |
| Pablo Trajano Batista Silva | 202017020 | #2 Recarga de Saldo e #11 Exportação em PDF do histórico do estudante  |
| Victor Rodrigues Malta | 222014124 | #7 Histórico local de catracas e #8 Gestão de Restaurantes e Catracas |
| Hagatta Amorim Reis |211055479 |issue #4 Autenticação de Funcionário e Issue Bônus-Avaliação da Refeição |
| Luiz Felipe Bessa | 231011687 | #6 Validação de Entrada e #10 Cardápio da refeição atual |

### 1.2. Papéis Scrum

**Scrum Master:** Pablo Trajano Batista Silva

**Product Owner:** Eduardo de Brito Ruas 

### 1.3. Organização da equipe

A equipe será responsável por:

- Analisar as histórias de usuário.
- Definir as funcionalidades da Sprint 1.
- Distribuir as responsabilidades entre os integrantes.
- Estimar os Story Points.
- Elaborar cenários de testes de aceitação BDD.
- Revisar os Pull Requests.
- Documentar o desenvolvimento da Sprint.

As histórias não selecionadas para esta Sprint
permanecerão no Product Backlog.

---

## 2. Objetivo da Sprint 1

O objetivo da Sprint 1 é realizar o planejamento inicial
do sistema UnB RU, compreender suas histórias de usuário
e especificar os cenários de testes de aceitação.

Nesta primeira etapa, serão realizadas as seguintes atividades:

1. Análise das Issues do repositório.
2. Organização do Fork e das branches.
3. Distribuição das funcionalidades.
4. Definição das regras de negócio.
5. Especificação dos cenários BDD com Cucumber.
6. Padronização de commits e Pull Requests.
7. Documentação das atividades na Wiki.
8. Criação da Release e do Pull Request final.

---



## 3. Funcionalidades selecionadas — Sprint 1

Nesta Sprint foram especificadas seis funcionalidades
do sistema UnB RU, sendo cinco funcionalidades
principais (MVP) e uma funcionalidade bônus.

Os cenários de aceitação utilizam BDD, Gherkin
e Cucumber.

### 3.1. Resumo das funcionalidades

| Issue | Funcionalidade | Categoria | Responsável |
| :---: | :--- | :--- | :--- |
| #1 | Cadastro de usuário | MVP | Eduardo |
| #2 | Recarga de saldo | MVP | Pablo |
| #4 | Autenticação do funcionário | MVP | Hagatta |
| #6 | Validação de entrada | MVP | Luiz |
| #7 | Histórico local da catraca | Bônus | Victor |
| #8 | Gestão de restaurantes e catracas | MVP | Victor |
| #10 | Cardápio da refeição atual | Bônus | Luiz |
| #11 | Exportação em PDF do histórico do estudante | Bônus | Pablo |
| #15 | Notificação de Sorteio FastPass | Bônus | Eduardo |
| Bônus | Avaliação da Refeição | Bônus | Hagatta |

### 3.1. Cadastro de usuário — Issue #1

Permitir que estudantes criem uma conta utilizando
sua matrícula.

**Regras especificadas nos cenários:**

- Matrícula com 9 dígitos numéricos.
- Matrícula única no sistema.
- Nome obrigatório.
- Senha com no mínimo 8 caracteres.
- Rejeição de matrículas inválidas ou duplicadas.

**Testes:** cadastro válido, matrícula inválida,
matrícula duplicada e senha curta.

### 3.2. Recarga de saldo — Issue #2

Permitir que estudantes adicionem créditos
por PIX ou cartão de crédito.

**Regras especificadas nos cenários:**

- Valor mínimo de R$ 5,00.
- Valor máximo de R$ 200,00.
- Aceitar PIX e cartão de crédito.
- Não creditar pagamentos recusados ou expirados.
- Atualizar o saldo após confirmação do pagamento.

**Testes:** recargas válidas, valores inválidos,
ausência de forma de pagamento, cartão recusado
e PIX expirado.

### 3.3. Autenticação do funcionário — Issue #4

Permitir login seguro na aplicação de controle.

**Regras especificadas nos cenários:**

- Autenticação por matrícula funcional e senha.
- Rejeição de credenciais inválidas.
- Validação de campos obrigatórios.
- Restrição de acesso sem autenticação.

**Testes:** login válido, senha incorreta,
matrícula inexistente, campos vazios e tentativa
de acesso sem autenticação.

### 3.4. Validação de entrada — Issue #6

Permitir a entrada de estudantes mediante
identificação, verificação do saldo e comunicação
com a catraca.

**Regras especificadas nos cenários:**

- Verificar se o aluno está cadastrado.
- Exigir saldo suficiente para a refeição.
- Enviar comando de liberação à catraca.
- Debitar somente após confirmação da passagem.
- Não debitar quando a passagem não ocorrer.

**Observação:** os testes utilizam R$ 5,00 como
preço ilustrativo da refeição.

**Testes:** entrada válida, saldo exatamente
suficiente, saldo insuficiente, identificação
desconhecida e ausência de passagem.

### 3.5. Gestão de restaurantes e catracas — Issue #8

Permitir ao administrador gerenciar os
restaurantes e suas respectivas catracas.

**Regras especificadas nos cenários:**

- Cadastrar, editar e remover restaurantes.
- Impedir nomes de restaurantes duplicados.
- Cadastrar, editar e remover catracas.
- Exigir vínculo entre catraca e restaurante.
- Impedir identificadores de catracas duplicados.
- Restringir a gestão a administradores.
- Disponibilizar catracas cadastradas na
  aplicação de controle.

**Testes:** operações de cadastro, edição,
remoção, validação de dados, associação
com restaurantes e controle de acesso.

### 3.6. Notificação de Sorteio FastPass — Issue #15

**História de usuário:**

Como estudante, quero ser notificado se ganhei
ou não o FastPass uma hora antes do turno, para
que eu possa planejar meu horário de ida ao RU.

**Objetivo:**

Informar antecipadamente o resultado do sorteio
FastPass, permitindo que o estudante organize
seu deslocamento ao Restaurante Universitário.

**Regras de negócio:**

- O estudante deve ser informado se foi sorteado.
- O estudante também deve ser informado caso
  não tenha sido sorteado.
- A notificação deve ocorrer uma hora antes
  do início do turno.

**Regras adicionais propostas para validação:**

- Apenas estudantes inscritos recebem notificações.
- Cada estudante recebe uma notificação por sorteio.
- O estudante sorteado recebe o horário do FastPass.
- Notificações não devem ser enviadas antecipadamente.
- O sistema deve evitar notificações duplicadas.

**Arquivo de especificação:**

`features/notificacao_de_sorteio.feature`

**Cenários BDD propostos:**

1. Estudante sorteado recebe notificação (feliz).
2. Estudante não sorteado recebe notificação (feliz).
3. Notificação antes do horário programado (triste).
4. Estudante não inscrito no sorteio (triste).
5. Tentativa de envio de notificação duplicada (triste).

**Situação:**

Especificação BDD elaborada, pendente de confirmação
de integração à branch `sprint-1` e de validação
das regras adicionais pelo grupo.


## 4. Distribuição de responsabilidades

| Issue | Funcionalidade | Responsável | Story Points |
| :---: | :--- | :--- | :---: |
| #1 | Cadastro de usuário | Eduardo de Brito Ruas | 3 (proposta)  |
| #2 | Recarga de saldo | Pablo Trajano Batista Silva | 5 (proposta) |
| #4 | Autenticação do funcionário | Hagatta Amorim Reis | 3 (proposta) |
| #6 | Validação de entrada | Luiz Felipe Bessa | 3 (proposta) |
| #7 | Histórico local da catraca (bônus) | Victor Rodrigues Malta | 3 (proposta) |
| #8 | Gestão de restaurantes e catracas | Victor Rodrigues Malta | 5 (proposta) |
| #10 | Cardápio da refeição atual (bônus) | Luiz Felipe Bessa | A estimar |
| #11 | Exportação em PDF do histórico (bônus) | Pablo Trajano Batista Silva | A estimar |
| #15 | Notificação FastPass (bônus) | Eduardo de Brito Ruas  | 3 (proposta)  |
| Bônus | Avaliação da Refeição (bônus) | Hagatta Amorim Reis | A estimar |
 
**Total:** 10 funcionalidades selecionadas,
sendo 5 principais e 5 bônus.
 
Os Story Points marcados como "proposta" devem ser
confirmados pelo grupo.



## 5. Especificação dos testes BDD

### 5.1. Tecnologias utilizadas

- BDD — Behavior-Driven Development.
- Cucumber — ferramenta de testes de aceitação.
- Gherkin — linguagem de especificação dos cenários.

### 5.2. Organização dos arquivos

```text
features/
├── autenticacao_do_funcionario.feature
├── cadastro_de_usuario.feature
├── gestao_de_restaurantes_e_catracas.feature
├── notificacao_de_sorteio.feature
├── recarga_de_saldo.feature
└── validacao_de_entrada.feature
```

### 5.3. Cobertura dos cenários

| Issue | Casos de aceitação |
| :---: | :---: |
| #1 | 7 |
| #2 | 11 |
| #4 | 5 |
| #6 | 5 |
| #8 | 12 |
| #15 (bônus) | 5 |
| **Total** | **45** |

Os 40 casos referentes às cinco funcionalidades
principais foram identificados nos arquivos
do repositório.

Os cinco casos da Issue #15 foram especificados
separadamente e devem ser adicionados ao GitHub.

A existência dos cenários não significa que os
testes automatizados foram executados ou aprovados.

## 6. Padrão de commits

A equipe adotará o padrão **Conventional Commits**,
sujeito à confirmação dos integrantes.

### 6.1. Tipos de commits

| Tipo | Finalidade |
| :--- | :--- |
| `feat` | Nova funcionalidade |
| `fix` | Correção de erro |
| `test` | Adição ou alteração de testes |
| `docs` | Documentação |
| `refactor` | Refatoração de código |
| `chore` | Manutenção do projeto |

### 6.2. Exemplos

```bash
git commit -m "test: add user registration scenarios"
```

```bash
git commit -m "docs: update sprint 1 wiki"
```

```bash
git commit -m "feat: add employee authentication"
```

---

## 7. Política de branches e revisão

### 7.1. Organização das branches

O grupo utilizará a seguinte proposta:

```text
main
  |
  └── sprint-1
        |
        ├── feature/cadastro-usuario
        |
        ├── feature/recarga-saldo
        |
        └── feature/validacao-entrada
```

As branches individuais serão criadas conforme as
funcionalidades realmente atribuídas aos integrantes.

### 7.2. Fluxo de desenvolvimento

1. Criar a branch `sprint-1` no fork do grupo.
2. Criar branches individuais para cada funcionalidade.
3. Realizar commits seguindo Conventional Commits.
4. Abrir Pull Requests para a branch `sprint-1`.
5. Solicitar revisão de outro integrante.
6. Integrar as alterações aprovadas.
7. Criar uma tag de Release ao finalizar a Sprint.
8. Abrir PR para a branch `main` do repositório principal.

### 7.3. Política de revisão

**Proposta:**

- Todo Pull Request deverá ser revisado por outro aluno.
- Verificar a aderência às histórias de usuário.
- Conferir os cenários felizes e tristes.
- Conferir a estrutura dos arquivos.
- Verificar a clareza dos commits.

---

## 8. Story Points e Velocity

### 8.1. Story Points

As histórias serão estimadas conforme:

- Complexidade da funcionalidade.
- Esforço de implementação.
- Incerteza técnica.
- Dependências entre funcionalidades.

A equipe poderá utilizar uma escala baseada em
Fibonacci, como 1, 2, 3, 5, 8 e 13 pontos.

### 8.2. Velocity

A Velocity representa a soma dos Story Points
das histórias concluídas durante uma Sprint.

**Exemplo ilustrativo:**

| História | Pontos | Situação |
| :--- | :---: | :--- |
| Cadastro | 3 | Concluída |
| Autenticação | 5 | Concluída |
| Validação | 8 | Não concluída |

Nesse exemplo, a Velocity seria de **8 pontos**.

Os valores acima são apenas demonstrativos e não
representam o progresso real do grupo.

---

## 9. Registro do uso de inteligência artificial

### 9.1. Ferramenta utilizada

**ChatGPT — OpenAI**

### 9.2. Finalidade

A ferramenta foi utilizada como apoio para:

- Análise das histórias de usuário.
- Organização das funcionalidades.
- Estruturação da documentação Markdown.
- Elaboração da proposta inicial da Wiki.

### 9.3. Estratégia

Foram utilizadas as descrições das Issues do
repositório GitHub como referência.

A IA auxiliou na classificação das funcionalidades
e na organização das seções exigidas no roteiro.

### 9.4. Validação

Os integrantes deverão revisar o conteúdo
gerado com auxílio de IA.

As decisões técnicas, estimativas, critérios
de aceitação e demais entregas serão validados
pela equipe antes da submissão.

Outros usos de IA durante o desenvolvimento
também deverão ser registrados.

---

## 11. Referências

- [Repositório UnB RU](https://github.com/neatzzy/UnB_RU)
- [Issues do projeto](https://github.com/neatzzy/UnB_RU/issues)
- Enunciado da Sprint 1 disponibilizado na disciplina.

---

## 12. Apêndice: Detalhamento Individual — Luiz Felipe Bessa

**Matrícula:** 231011687  
**Responsabilidades na Sprint 1:** Issue #6 — Validação de Entrada; Issue #10 — Cardápio da refeição atual.  
**Branch:** `feat/bdd-validacao-entrada-e-cardapio`, baseada em `sprint-1`.  
**Pull Request:** [#4 — validação de entrada e cardápio atual](https://github.com/Eduardoruas04/UnB_RU/pull/4), aberto para revisão em `sprint-1`.  

### Escopo da entrega
Especificação dos cenários de aceitação em Gherkin para a primeira etapa da Sprint 1, em 16/10/2026. A contribuição revisa a base existente da #6 e acrescenta a especificação da #10.

### #6 — Validação de Entrada (MVP)
[História de usuário](https://github.com/neatzzy/UnB_RU/issues/6) · [Arquivo da contribuição](https://github.com/Eduardoruas04/UnB_RU/blob/feat/bdd-validacao-entrada-e-cardapio/features/validacao_de_entrada.feature)

- Ler a identificação e verificar se o estudante possui saldo suficiente.
- Enviar o comando de liberação quando o saldo for suficiente, inclusive se for igual ao preço.
- Manter o saldo antes da confirmação da passagem e debitar a refeição após a confirmação.
- Impedir a liberação para saldo insuficiente ou identificação desconhecida.
- Manter o saldo quando a tentativa de entrada terminar sem passagem.

O preço de R$ 5,00 é um dado ilustrativo dos cenários, sem definir o preço oficial da refeição.

**Cobertura:** seis cenários/esquemas, correspondentes a sete casos com os exemplos: autorização com saldo maior e igual ao preço; débito após passagem com dois saldos; saldo insuficiente; identificação desconhecida; tentativa sem passagem.

### #10 — Cardápio da refeição atual (extra)
[História de usuário](https://github.com/neatzzy/UnB_RU/issues/10) · [Arquivo da contribuição](https://github.com/Eduardoruas04/UnB_RU/blob/feat/bdd-validacao-entrada-e-cardapio/features/cardapio_da_refeicao_atual.feature)

- Mostrar o cardápio do dia e da refeição em atendimento.
- Incluir as opções padrão, ovolactovegetariana e vegetariana estrita.
- Distinguir o cardápio atual dos cardápios de outras refeições.

Os exemplos usam os dados de segunda-feira já presentes em `cardapio.json` para café da manhã, almoço e jantar. A refeição em atendimento é uma condição dos cenários; horários de funcionamento não foram definidos nesta contribuição.

**Propostas para os caminhos tristes:** informar quando o cardápio estiver indisponível ou quando não houver refeição em atendimento, sem exibir outra refeição como se fosse a atual. Esses comportamentos estão identificados como propostas nos cenários para revisão do grupo.

**Cobertura:** quatro cenários/esquemas, correspondentes a sete casos com os exemplos: três refeições; seleção da refeição atual; cardápio não cadastrado ou inacessível; ausência de refeição em atendimento.

### Estimativas e revisão

| História | Story Points propostos |
| :--- | :---: |
| #6 — Validação de Entrada | 3 |
| #10 — Cardápio da refeição atual | 2 |

As estimativas são iniciais e dependem de alinhamento do grupo. Não representam pontos concluídos nem devem ser somadas à Velocity antes da aceitação das histórias.

No ciclo informado pelo grupo, Luiz revisará o PR de Hagatta. O integrante que revisará o PR de Luiz ainda será definido pelo grupo.

### Verificação realizada
Os dois arquivos passaram pela análise sintática e compilação dos exemplos com o parser Gherkin do Cucumber. Os nove valores de opções do cardápio foram conferidos com o JSON existente. Essa verificação não executa os comportamentos da aplicação e não indica implementação concluída.

# Sprint 1 — Luiz Felipe Bessa

**Matrícula:** 231011687

**Responsabilidades:** #6 — Validação de Entrada; #10 — Cardápio da refeição atual.

**Branch:** `feat/bdd-validacao-entrada-e-cardapio`, baseada em `sprint-1`.

**Pull Request:** [#4 — validação de entrada e cardápio atual](https://github.com/Eduardoruas04/UnB_RU/pull/4), aberto para revisão em `sprint-1`.

## Escopo da entrega

Especificação dos cenários de aceitação em Gherkin para a primeira etapa da Sprint 1, em 16/10/2026. A contribuição revisa a base existente da #6 e acrescenta a especificação da #10.

## #6 — Validação de Entrada (MVP)

[História de usuário](https://github.com/neatzzy/UnB_RU/issues/6) · [Arquivo da contribuição](https://github.com/Eduardoruas04/UnB_RU/blob/feat/bdd-validacao-entrada-e-cardapio/features/validacao_de_entrada.feature)

- Ler a identificação e verificar se o estudante possui saldo suficiente.
- Enviar o comando de liberação quando o saldo for suficiente, inclusive se for igual ao preço.
- Manter o saldo antes da confirmação da passagem e debitar a refeição após a confirmação.
- Impedir a liberação para saldo insuficiente ou identificação desconhecida.
- Manter o saldo quando a tentativa de entrada terminar sem passagem.

O preço de R$ 5,00 é um dado ilustrativo dos cenários, sem definir o preço oficial da refeição.

**Cobertura:** seis cenários/esquemas, correspondentes a sete casos com os exemplos: autorização com saldo maior e igual ao preço; débito após passagem com dois saldos; saldo insuficiente; identificação desconhecida; tentativa sem passagem.

## #10 — Cardápio da refeição atual (extra)

[História de usuário](https://github.com/neatzzy/UnB_RU/issues/10) · [Arquivo da contribuição](https://github.com/Eduardoruas04/UnB_RU/blob/feat/bdd-validacao-entrada-e-cardapio/features/cardapio_da_refeicao_atual.feature)

- Mostrar o cardápio do dia e da refeição em atendimento.
- Incluir as opções padrão, ovolactovegetariana e vegetariana estrita.
- Distinguir o cardápio atual dos cardápios de outras refeições.

Os exemplos usam os dados de segunda-feira já presentes em `cardapio.json` para café da manhã, almoço e jantar. A refeição em atendimento é uma condição dos cenários; horários de funcionamento não foram definidos nesta contribuição.

**Propostas para os caminhos tristes:** informar quando o cardápio estiver indisponível ou quando não houver refeição em atendimento, sem exibir outra refeição como se fosse a atual. Esses comportamentos estão identificados como propostas nos cenários para revisão do grupo.

**Cobertura:** quatro cenários/esquemas, correspondentes a sete casos com os exemplos: três refeições; seleção da refeição atual; cardápio não cadastrado ou inacessível; ausência de refeição em atendimento.

## Estimativas e revisão

| História | Story Points propostos |
| :--- | :---: |
| #6 — Validação de Entrada | 3 |
| #10 — Cardápio da refeição atual | 2 |

As estimativas são iniciais e dependem de alinhamento do grupo. Não representam pontos concluídos nem devem ser somadas à Velocity antes da aceitação das histórias.

No ciclo informado pelo grupo, Luiz revisará o PR de Hagatta. O integrante que revisará o PR de Luiz ainda será definido pelo grupo.

## Verificação realizada

Os dois arquivos passaram pela análise sintática e compilação dos exemplos com o parser Gherkin do Cucumber. Os nove valores de opções do cardápio foram conferidos com o JSON existente. Essa verificação não executa os comportamentos da aplicação e não indica implementação concluída.

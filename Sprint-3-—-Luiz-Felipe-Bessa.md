**Matrícula:** 231011687  
**Papel no Grupo:** Desenvolvedor Full-Stack  
**Responsabilidades na Sprint 3:** refatoração, testes e documentação do código das issues da Sprint 2
- **Issue #6 (MVP):** Validação de Entrada na Catraca
- **Issue #10 (Extra):** Cardápio da Refeição Atual

---

## 1. Resumo das Contribuições

| Item | Branch | Pull Request | Status |
| :--- | :--- | :---: | :--- |
| Refatoração, testes e RDoc das issues #6 e #10 | `refactor/issue-06-catraca-luiz` | [#15](https://github.com/Eduardoruas04/UnB_RU/pull/15) | Aguardando revisão |

Arquivos analisados (código implementado por mim na Sprint 2):

| Issue | Arquivos |
| :---: | :--- |
| **#6** | `app/controllers/catraca_operacao_controller.rb`, `app/models/acesso.rb`, `app/models/turno.rb` |
| **#10** | `app/controllers/cardapios_controller.rb`, `app/models/item_cardapio.rb` |

As medições de "antes" foram feitas no commit `4d211da` da branch `sprint-2`; as de "depois", na branch `refactor/issue-06-catraca-luiz`, que parte da `sprint-3`.

## 2. O que foi refatorado

Só um método passava dos limites da sprint: `CatracaOperacaoController#ler`, com ABC acima de 20. Ele buscava a catraca, o turno e o aluno, testava as três situações de recusa e criava o `Acesso` em dois ramos quase iguais, tudo no mesmo método.

| Mudança | Antes | Depois |
| :--- | :--- | :--- |
| Criação do acesso | `Acesso.create!` repetido em dois ramos do controller | `Acesso.registrar_leitura!` no model decide se libera ou recusa |
| Regra de saldo | `aluno.carteira.saldo_centavos < preço` no controller e `carteira.saldo_centavos >= preço` no model | `Carteira#cobre?(valor)` usado nos dois lugares |
| Débito | `carteira.update!(saldo_centavos: carteira.saldo_centavos - preço)` | `Carteira#debitar!(valor)` |
| Motivos de bloqueio | cadeia de `if/elsif` dentro de `ler` | método privado `motivo_de_bloqueio` |
| Redirecionamento final | dentro de `ler` | método privado `redirecionar_apos_leitura` |
| Busca de catraca e aluno | consultas repetidas em `show` e `ler` | métodos privados `catraca_ativa` e `estudante_lido` |

`Acesso#confirmar_passagem!` estava abaixo de 20, mas perto do limite. Ele passou a usar `Carteira#cobre?` e `Carteira#debitar!` e deixou de ler o saldo duas vezes.

## 3. Métricas antes e depois

### 3.1 Complexidade ciclomática (Saikuro, limite < 10)

| Método | Antes | Depois |
| :--- | :---: | :---: |
| `CatracaOperacaoController#ler` | 4 | **2** |
| `CatracaOperacaoController#show` / `#confirmar` / `#encerrar` | 1 / 2 / 2 | 1 / 2 / 2 |
| `CatracaOperacaoController#motivo_de_bloqueio` (novo) | — | 3 |
| `CatracaOperacaoController#redirecionar_apos_leitura` (novo) | — | 2 |
| `CatracaOperacaoController#catraca_ativa` / `#estudante_lido` (novos) | — | 1 / 1 |
| `Acesso.registrar_leitura!` (novo) | — | 2 |
| `Acesso#confirmar_passagem!` | 3 | 3 |
| `Acesso#aguardando_passagem?` / `#encerrar_sem_passagem!` | 1 / 2 | 1 / 2 |
| `Carteira#cobre?` / `#debitar!` (novos) | — | 1 / 1 |
| `Turno.em_atendimento` | 2 | 2 |
| `CardapiosController#atual` | 2 | 2 |
| `ItemCardapio#opcao` / `#tipo` | 2 / 2 | 2 / 2 |

### 3.2 ABC Score (RubyCritic, limite < 20)

O RubyCritic mostra a complexidade de cada método pelo Flog, que é um ABC com pesos. Para conferir, também foi medido o ABC puro com `Metrics/AbcSize` do RuboCop.

| Método | Flog antes | Flog depois | ABC antes | ABC depois |
| :--- | :---: | :---: | :---: | :---: |
| `CatracaOperacaoController#ler` | **40,5** | **9,8** | **29,1** | **9,5** |
| `Acesso#confirmar_passagem!` | 16,5 | 12,0 | 12,8 | 10,6 |
| `Turno.em_atendimento` | 14,1 | 14,1 | 9,2 | 9,2 |
| `CardapiosController#atual` | 12,1 | 12,1 | 10,8 | 10,8 |
| `CatracaOperacaoController#confirmar` | 11,0 | 11,0 | 9,3 | 9,3 |
| `CatracaOperacaoController#encerrar` | 9,5 | 9,5 | 8,3 | 8,3 |
| `CatracaOperacaoController#redirecionar_apos_leitura` (novo) | — | 8,7 | — | 7,3 |
| `Acesso#aguardando_passagem?` | 8,2 | 8,2 | 6,3 | 6,3 |
| `CatracaOperacaoController#estudante_lido` (novo) | — | 7,0 | — | 5,0 |
| `Acesso.registrar_leitura!` (novo) | — | 6,5 | — | 5,9 |
| `CatracaOperacaoController#show` | 6,4 | 6,4 | 5,8 | 5,8 |
| `ItemCardapio#opcao` / `#tipo` | 6,2 / 3,7 | 6,2 / 3,7 | 5,2 / 3,2 | 5,2 / 3,2 |
| `Carteira#debitar!` / `#cobre?` (novos) | — | 3,6 / 2,2 | — | 3,0 / 1,4 |
| `CatracaOperacaoController#motivo_de_bloqueio` (novo) | — | 3,0 | — | 3,0 |
| `Acesso#encerrar_sem_passagem!` | 2,2 | 2,2 | 2,2 | 2,2 |
| `CatracaOperacaoController#catraca_ativa` (novo) | — | 1,0 | — | 1,0 |

Nota do RubyCritic por arquivo:

| Arquivo | Antes | Depois |
| :--- | :---: | :---: |
| `catraca_operacao_controller.rb` | B (83,16) | B (85,92) |
| `acesso.rb` | A (93,26) | A (92,79) |
| `cardapios_controller.rb` | A (96,97) | A (96,97) |
| `turno.rb` | A (96,48) | A (96,48) |
| `item_cardapio.rb` | A (97,52) | A (97,52) |

O controller continua com nota B por avisos de estilo do Reek (por exemplo, `ler` com 7 instruções e `catraca_ativa` não usar estado do controller), e não por complexidade: todos os métodos estão abaixo dos limites.

### 3.3 Cobertura de testes (SimpleCov, limite > 90%)

| Arquivo | Antes | Depois |
| :--- | :---: | :---: |
| `app/controllers/catraca_operacao_controller.rb` | 96,43% (27/28) | **100%** (35/35) |
| `app/controllers/cardapios_controller.rb` | 100% (8/8) | 100% (8/8) |
| `app/models/acesso.rb` | 100% (21/21) | 100% (25/25) |
| `app/models/turno.rb` | 100% (9/9) | 100% (9/9) |
| `app/models/item_cardapio.rb` | 100% (8/8) | 100% (8/8) |

A linha que faltava era o caminho triste de `encerrar`: tentar encerrar um acesso que já não aguarda passagem.

### 3.4 Documentação (RDoc)

| Medida | Antes | Depois |
| :--- | :---: | :---: |
| Classes documentadas | 2 de 5 | 5 de 5 |
| Constantes documentadas | 0 de 2 | 2 de 2 |
| Métodos documentados | 2 de 11 | 16 de 16 |
| Cobertura (`rdoc -C --all`) | 22,22% | **100%** |

Cada método tem uma descrição curta e as seções **Argumentos**, **Retorno** (inclusive quando há mais de um retorno possível) e **Efeitos colaterais** (redirecionamentos, gravações no banco e exceções levantadas).

## 4. Happy Path e Sad Path

As features do Cucumber (`validacao_de_entrada.feature` e `cardapio_da_refeicao_atual.feature`) **não foram alteradas**. Os 107 cenários do projeto continuam passando depois da refatoração.

Foram adicionados 10 exemplos RSpec (de 98 para 108 no projeto, todos passando):

| Arquivo | Happy Path | Sad Path |
| :--- | :--- | :--- |
| `spec/models/acesso_leitura_spec.rb` (novo) | libera o aluno cujo saldo cobre a refeição, sem debitar | recusa por saldo insuficiente; recusa o aluno sem carteira |
| `spec/models/carteira_saldo_spec.rb` (novo) | `cobre?` com valor igual e menor que o saldo; `debitar!` desconta do saldo | `cobre?` com valor maior que o saldo; `debitar!` recusa deixar o saldo negativo |
| `spec/requests/catraca_operacao_spec.rb` | — | nega aluno sem carteira; não encerra um acesso que já teve a passagem confirmada |

Os specs que já existiam (`acesso_passagem_spec.rb`, `turno_em_atendimento_spec.rb`, `catraca_operacao_spec.rb`, `item_cardapio_opcao_spec.rb` e `cardapios_spec.rb`) já cobriam os dois caminhos e continuam passando.

## 5. Como reproduzir as medições

```bash
# Complexidade ciclomática
gem install Saikuro
saikuro -c -t -i app/controllers/catraca_operacao_controller.rb -o tmp/saikuro

# Flog/ABC por arquivo (rodar um arquivo por vez)
gem install rubycritic
rubycritic --no-browser -f console app/controllers/catraca_operacao_controller.rb

# Cobertura (SimpleCov iniciado antes do rails_helper)
bundle exec rspec

# Documentação
bundle exec rdoc --all app/controllers/catraca_operacao_controller.rb app/controllers/cardapios_controller.rb app/models/acesso.rb app/models/turno.rb app/models/item_cardapio.rb
bundle exec rdoc -C --all app/controllers/catraca_operacao_controller.rb app/controllers/cardapios_controller.rb app/models/acesso.rb app/models/turno.rb app/models/item_cardapio.rb
```

**Observação sobre o Saikuro:** a versão 1.1.0 é de 2008 e não roda direto no Ruby 3.3, porque depende de `RubyToken` (removido do `irb` moderno), `e2mmap` e `rdoc/usage`. Para rodar, foi preciso instalar `irb` 1.0.0 e `e2mmap` e criar um arquivo vazio para `rdoc/usage`.

## 6. Uso de IA

Utilizei o Claude (Anthropic), via Claude Code, como assistente nesta sprint. Ele instalou e configurou as ferramentas de métricas, incluindo a adaptação necessária para o Saikuro rodar no Ruby 3.3, e mediu os valores de antes e depois.

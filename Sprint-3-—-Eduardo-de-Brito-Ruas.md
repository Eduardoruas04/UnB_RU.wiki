- Matrícula: 222023535
- Papel no Grupo: Desenvolvedor Full-Stack
- Responsabilidades na Sprint 3: refatoração, testes e documentação do código das issues da Sprint 2.
  - Issue #1: Cadastro de usuário
  - Issue #15: Notificação de sorteio do FastPass

## 1. Resumo das Contribuições

| Item | Branch | Pull Request | Status |
|---|---|---|---|
| Issue #1 — Cadastro de usuário | sprint-3-issues-1-15 | #17 | Entrega validada, PR aberto |
| Issue #15 — Notificação de sorteio do FastPass | sprint-3-issues-1-15 | #17 | Entrega validada, PR aberto |

| Issue | Arquivos |
|---|---|
| #1 — Cadastro de usuário | Controller: app/controllers/usuarios_controller.rb<br>Models: app/models/usuario.rb, app/models/carteira.rb |
| #15 — Notificação de sorteio do FastPass | Controller: app/controllers/notificacoes_controller.rb<br>Models: app/models/usuario.rb, app/models/notificacao.rb, app/models/inscricao_fastpass.rb, app/models/sorteio_fastpass.rb<br>Serviço e job: app/services/notificar_resultado_fastpass.rb, app/jobs/notificar_fastpass_job.rb<br>Auxiliares de Cucumber: features/step_definitions/cadastro_de_usuario_steps.rb (#1) e features/step_definitions/notificacao_de_sorteio_steps.rb (#15) |

Os dois fluxos usam dependências compartilhadas como ApplicationController e, no FastPass, Turno. A entrega não tem helpers dedicados em app/helpers/.

As medições de antes usaram origin/sprint-2 no commit 4d211da89364433977e450997241d01e72277ebc, e as de depois usaram sprint-3-issues-1-15 no commit da29242936499868fede326d59cb6ec3489ce788.

## 2. O que foi refatorado

NotificarResultadoFastpass.call tinha ABC 28,37 e Flog 51,2. O método reunia a seleção de sorteios, a checagem da janela de envio, o controle transacional, a elegibilidade das inscrições e a persistência da mensagem. A extração de métodos reduziu o ABC de call para 7,21. Entre os métodos preservados, os maiores ABCs foram 15,03 em SorteioFastpass#horario_fastpass e 13,93 em UsuariosController#create. Ambos ficaram abaixo do corte de atenção de 16.

| Mudança | Antes | Depois |
|---|---|---|
| Seleção dos sorteios candidatos | call convertia o horário, calculava o intervalo de datas e processava cada sorteio no mesmo bloco. | call calcula a data local uma vez, consulta os sorteios candidatos e delega o processamento de cada um. |
| Janela de envio e trava transacional | A janela de um minuto e a segunda verificação de status ficavam dentro de call. | processar_sorteio checa a janela de envio e confirma sob trava que o sorteio continua realizado. |
| Seleção de inscrições elegíveis | A iteração e os filtros por papel e resultado estavam aninhados na transação. | notificar_inscritos percorre as inscrições de estudantes com resultado definido. |
| Registro idempotente | A busca ou criação da notificação estava no mesmo bloco que selecionava os inscritos. | registrar_notificacao concentra a busca ou criação do aviso e preserva a proteção contra duplicidade. |
| Mensagem do resultado | Os textos de sorteado e não sorteado eram escolhidos durante a persistência. | mensagem_resultado monta o texto correspondente e inclui o horário do FastPass para quem foi sorteado. |

## 3. Métricas antes e depois

### 3.1 ABC Score (RubyCritic, limite < 20)

O RubyCritic 5.0.0 usa Flog para a análise de complexidade. A tabela inclui também o ABC calculado pelo Metrics/AbcSize do RuboCop 1.92.2. O limite de 20 se aplica à coluna ABC. Todos os métodos explícitos medidos ficaram abaixo desse limite após a refatoração. — indica que o método ainda não existia.

| Método | Flog antes | Flog depois | ABC antes | ABC depois |
|---|---:|---:|---:|---:|
| NotificarResultadoFastpass.call | 51,2 | 8,2 | 28,37 | 7,21 |
| NotificarResultadoFastpass.processar_sorteio | — | 16,9 | — | 8,54 |
| NotificarResultadoFastpass.notificar_inscritos | — | 16,8 | — | 8,60 |
| NotificarResultadoFastpass.registrar_notificacao | — | 8,4 | — | 5,10 |
| NotificarResultadoFastpass.mensagem_resultado | — | 6,8 | — | 4,24 |
| SorteioFastpass#horario_fastpass | 19,4 | 19,4 | 15,03 | 15,03 |
| UsuariosController#create | 16,3 | 16,3 | 13,93 | 13,93 |

| Arquivo | Antes | Depois |
|---|:---:|:---:|
| app/controllers/usuarios_controller.rb | A | A |
| app/controllers/notificacoes_controller.rb | A | A |
| app/models/usuario.rb | A | A |
| app/models/carteira.rb | A | A |
| app/models/notificacao.rb | A | A |
| app/models/inscricao_fastpass.rb | A | A |
| app/models/sorteio_fastpass.rb | A | A |
| app/jobs/notificar_fastpass_job.rb | A | A |
| app/services/notificar_resultado_fastpass.rb | B | B |

### 3.2 Cobertura de testes (SimpleCov, limite > 90%)

| Arquivo | Antes | Depois |
|---|---:|---:|
| app/controllers/usuarios_controller.rb | 100% (17/17) | 100% (17/17) |
| app/controllers/notificacoes_controller.rb | 100% (10/10) | 100% (10/10) |
| app/models/usuario.rb | 100% (15/15) | 100% (15/15) |
| app/models/carteira.rb | 100% (4/4) | 100% (4/4) |
| app/models/notificacao.rb | 100% (4/4) | 100% (4/4) |
| app/models/inscricao_fastpass.rb | 100% (4/4) | 100% (4/4) |
| app/models/sorteio_fastpass.rb | 100% (12/12) | 100% (12/12) |
| app/jobs/notificar_fastpass_job.rb | 100% (4/4) | 100% (4/4) |
| app/services/notificar_resultado_fastpass.rb | 100% (16/16) | 100% (26/26) |

A cobertura de branches do serviço FastPass subiu de 90% (9/10) para 100% (10/10) com o teste de cancelamento entre a seleção do sorteio e a aquisição da trava.

### 3.3 Documentação (RDoc)

A medição inclui os nove arquivos de aplicação das duas issues, os dois arquivos de steps do Cucumber e a migração do índice único das notificações FastPass.

| Medida | Antes | Depois |
|---|---:|---:|
| Classes documentadas | 0/10 | 9/10 |
| Constantes documentadas | 0/0 | 0/0 |
| Métodos documentados | 1/12 | 16/16 |
| Cobertura via rdoc -C --all | 4,35% (1/23) | 92,59% (25/27) |

Os 16 métodos foram documentados com descrição, argumentos, retorno e efeitos colaterais. A cobertura geral do RDoc inclui uma classe e um módulo que ficaram sem comentário próprio. O relatório final registrou zero métodos sem documentação.

## 4. Happy Path e Sad Path

As features do Cucumber das Issues #1 e #15 não foram alteradas. O diff em relação a origin/sprint-2 confirmou que todos os .feature permaneceram intactos. A suíte completa passou com 107 cenários e 772 passos antes e depois.

Foram escritos 11 exemplos RSpec, substituindo cinco exemplos pendentes de model por dez testes executáveis e acrescentando um teste ao serviço FastPass. No recorte das duas issues, o RSpec passou de 33 exemplos, 0 falhas e 5 pendentes para 39 exemplos, 0 falhas e 0 pendentes. A suíte completa passou de 98 para 104 exemplos, com zero falhas nas duas medições e 9 pendentes fora do escopo ao final.

| Arquivo | Happy Path | Sad Path |
|---|---|---|
| spec/requests/usuarios_spec.rb | Exibe o formulário e cria estudante ativo com carteira zerada. | Rejeita dados inválidos e matrícula duplicada. Desfaz o cadastro se a criação da carteira falhar. |
| spec/models/usuario_spec.rb | Persiste estudante válido e autentica com a senha correta. | Recusa senha incorreta na autenticação e e-mail duplicado no cadastro. |
| spec/models/carteira_spec.rb | Persiste carteira com saldo inicial zero. | Rejeita saldo negativo. |
| spec/requests/notificacoes_spec.rb | Exibe os avisos enviados ao estudante autenticado e o estado vazio quando aplicável. | Redireciona visitantes, responde com 403 para funcionários e oculta avisos pendentes ou de outro estudante. |
| spec/models/sorteio_fastpass_spec.rb | Calcula o envio na véspera para um turno que começa após meia-noite. | Rejeita quantidade negativa de vagas. |
| spec/models/inscricao_fastpass_spec.rb | Persiste inscrição pendente vinculada ao estudante e ao sorteio. | Rejeita inscrição sem status. |
| spec/models/notificacao_spec.rb | Persiste notificação vinculada ao estudante e ao sorteio. | Rejeita notificação sem mensagem. |
| spec/services/notificar_resultado_fastpass_spec.rb | Registra, na janela prevista, as mensagens de sorteado e não sorteado. | Impede duplicidade e suprime o envio fora da janela, para sorteios pendentes ou cancelados e para inscrições ou usuários inelegíveis. |
| spec/jobs/notificar_fastpass_job_spec.rb | Aciona o serviço com o horário corrente de execução. | Os casos de bloqueio do envio são exercitados no spec do serviço. |

## 5. Como reproduzir as medições

Os comandos abaixo devem ser executados na raiz do repositório, com as dependências instaladas em .bundle/gems. As duas revisões são medidas em cópias temporárias. As ferramentas de análise usam as mesmas versões travadas na branch final. O RSpec e o Cucumber usam o bundle de cada revisão. Na Sprint 2, o SimpleCov é carregado antes do RSpec por um arquivo temporário, pois o spec_helper.rb daquele commit ainda não o inicializava.

set -e
repo=$PWD
medicoes=$(mktemp -d /tmp/unb-wiki.XXXXXX)

git clone --quiet --shared --no-checkout "$repo" "$medicoes/antes"
git clone --quiet --shared --no-checkout "$repo" "$medicoes/depois"
git -C "$medicoes/antes" checkout --quiet --detach 4d211da89364433977e450997241d01e72277ebc
git -C "$medicoes/depois" checkout --quiet --detach da29242936499868fede326d59cb6ec3489ce788

cat >"$medicoes/simplecov.rb" <<'RUBY'
require "simplecov"

SimpleCov.start "rails" do
  skip "/spec/"
  skip "/config/"
  skip "/db/"
  enable_coverage :branch
end
RUBY

cat >"$medicoes/abc.rb" <<'RUBY'
require "rubocop"

ARGV.each do |path|
  source = RuboCop::ProcessedSource.from_file(path, 3.3)
  abort source.diagnostics.inspect unless source.valid_syntax?

  source.ast&.each_node(:def, :defs) do |method|
    score, vector = RuboCop::Cop::Metrics::Utils::AbcSizeCalculator.calculate(method.body)
    puts [path, method.first_line, method.method_name, format("%.2f", score), vector].join("\t")
  end
end
RUBY

export BUNDLE_PATH="$repo/.bundle/gems" BUNDLE_FROZEN=true

app=(
  app/controllers/{usuarios,notificacoes}_controller.rb
  app/models/{usuario,carteira,notificacao,inscricao_fastpass,sorteio_fastpass}.rb
  app/jobs/notificar_fastpass_job.rb
  app/services/notificar_resultado_fastpass.rb
)
escopo=(
  "${app[@]}"
  features/step_definitions/{cadastro_de_usuario,notificacao_de_sorteio}_steps.rb
  db/migrate/20261111180000_add_unique_fastpass_notification_index.rb
)
specs=(
  spec/requests/{usuarios,notificacoes}_spec.rb
  spec/models/{usuario,carteira,notificacao,inscricao_fastpass,sorteio_fastpass}_spec.rb
  spec/jobs/notificar_fastpass_job_spec.rb
  spec/services/notificar_resultado_fastpass_spec.rb
)

for estado in antes depois; do
  (
    cd "$medicoes/$estado"

    BUNDLE_GEMFILE="$medicoes/depois/Gemfile" \
      bundle exec rubycritic --no-browser --format json \
        --path "$medicoes/critic-$estado" "${app[@]}"
    BUNDLE_GEMFILE="$medicoes/depois/Gemfile" \
      bundle exec flog -a -m "${escopo[@]}" >"$medicoes/flog-$estado.txt"
    BUNDLE_GEMFILE="$medicoes/depois/Gemfile" \
      bundle exec ruby "$medicoes/abc.rb" "${escopo[@]}" >"$medicoes/abc-$estado.tsv"

    if [ "$estado" = antes ]; then
      bundle exec ruby -r "$medicoes/simplecov.rb" -S rspec
    else
      bundle exec rspec
    fi
    cp coverage/.resultset.json "$medicoes/coverage-$estado.json"

    bundle exec cucumber
    BUNDLE_GEMFILE="$medicoes/depois/Gemfile" bundle exec rdoc -C --all "${escopo[@]}"
    bundle exec rspec "${specs[@]}"
  )
done

git diff --exit-code 4d211da da29242 -- ':(glob)features/*.feature'

## 6. Uso de IA

Usei o Codex (OpenAI) como assistente para apoiar a refatoração do serviço FastPass, ampliar os testes de sucesso e erro, redigir os comentários RDoc e coletar as métricas de antes e depois. Os valores publicados foram obtidos pela execução das ferramentas nas duas revisões do repositório.
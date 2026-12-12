# Treino — tracker de academia

App de treino em um único arquivo (`index.html`), sem dependências, feito pra usar no celular na academia.

## O que faz

- **Treinos A e B** (corpo inteiro) com aquecimento, um exercício principal, dois pares alternados e um **finisher** (WOD com core) no fim.
- **Ciclo** (hoje de 7 semanas) com periodização embutida: a cada semana o app muda séries, faixa de reps, descanso, técnica e o formato dos blocos. No fim do ciclo, você manda treinos novos e inicia outro ciclo.
- **Registro de cargas**: em cada exercício aparece o que você fez da última vez (kg × reps por série) e os campos já vêm preenchidos com a carga anterior.
- **Sugestão de carga**: usa o treino mais recente do exercício (a Adaptação conta; o deload não) e a série típica dele, não a mais pesada. Quando a faixa de reps muda, calcula a carga pelo 1RM estimado com 5 % de folga. Na mesma faixa, se bateu o topo das reps em todas as séries, sugere subir a carga (toque pra aplicar). Na semana de Adaptação, sugere −15 %.
- **Timer de descanso**: o ✓ de cada série marca como feita e dispara o timer com o descanso do exercício naquela semana (principal, par ou isolado), com aviso sonoro e vibração.
- **Histórico** por sessão, com volume total e detalhe das séries.
- **Progresso** por exercício: melhor carga, 1RM estimado (Epley) e gráfico da evolução.
- **Exportar CSV** (uma linha por série) e **backup/restauração em JSON**.
- Tudo fica salvo **localmente no navegador** (localStorage). O rascunho do treino em andamento também persiste se fechar a aba.

## Ciclo 3 (14/12/2026 a 31/01/2027)

7 semanas, um formato por semana, pra o treino não se repetir. O app começa o ciclo sozinho em 14/12.

- **Treino A:** principal de empurrar → bloco no banco (remada, ombro, isolado) → perna → finisher.
- **Treino B:** principal de quadril → bloco na puxada (puxada + bíceps) → bloco na remada (remada + tríceps) → finisher.

As variações trocam a cada 2 semanas (bloco `EX` no `index.html`), e a semana 7 volta à base pra medir. Variação nova começa sem sugestão de carga; na 2ª semana do bloco o app já sugere. Com `planned: true`, o treino começa na variação do plano e as outras ficam como troca (ex.: stiff no lugar do terra se a lombar reclamar).

| Treino | Sem 1 e 7 | Sem 3–4 | Sem 5–6 |
|---|---|---|---|
| A principal | supino com halteres | supino inclinado com halteres | supino com barra, pausa embaixo |
| A bloco | serrote, desenvolvimento, elevação lateral | remada apoiada, desenvolvimento unilateral, crucifixo invertido | gorilla, Arnold, elevação lateral 1¼ |
| A perna | leg press | búlgaro | goblet 1¼ |
| B principal | hip thrust (sem 7: stiff) | stiff | terra |
| B puxada | puxada aberta + rosca | barra fixa + rosca martelo | puxada unilateral + rosca inclinada |
| B remada | remada máquina + tríceps francês | remada no cabo + tríceps na polia | remada unilateral + mergulho |

| Sem | Formato | Principal | Blocos | Perna (A) |
|----:|---------|-----------|--------|-----------------|
| 1 | Base | 4 × 8 | pares 3 × 10–12 | 3 × 10 |
| 2 | Fora (viagem) | treino de hotel: EMOM 20 (A) e AMRAP 15 (B), sem equipamento | | |
| 3 | Volume | 4 × 10 | EMOM: A 12 min; B 2 × 8 min | 3 × 10 |
| 4 | EMOM pesado | EMOM 10 min × 4 | pares 3 × 8–10 | 3 × 8 |
| 5 | Força | 5 × 5 | densidade: A 8 min; B 2 × 6 min | 3 × 8 |
| 6 | EMOM + | EMOM 8 min × 3 | EMOM: A 12 min; B 2 × 8 min | 3 × 6–8 |
| 7 | Teste | top set 3–5 + 2 back-off | A pares 2 × 8–10; B 2 × 6 min | 2 × 8 |

- **Finisher diferente em cada treino** (cap de 8 min). Na semana 7, o A repete o chipper da semana 3 e o B repete o dado da semana de volta; o app mostra a marca anterior.
- **Recado da semana** no treino A: um exercício, como fazer e pra que serve.
- **Meta do ciclo:** 21 treinos, 3 por semana (A, B e um livre); a meta vem antes da carga. O card do topo mostra a semana, quantas fecharam e o total, e lembra da versão curta (~25 min) pra dia corrido; o botão "+ Treino livre" registra bike, corrida, pedal ou caminhada.
- **Duração:** o app guarda quanto durou cada treino, do primeiro ✓ até o "Concluir" (coluna `min_treino` no CSV). Meta: ~45 min.
- No EMOM do principal, a carga sugerida é a de ~8 reps (semana 4) ou ~7 reps (semana 6), pelo 1RM estimado.

### Treino próprio de uma semana

Uma fase pode trocar o treino inteiro naquela semana com `plan: { A: {...}, B: {...} }` (exercícios, ordem, finisher, aquecimento). Exercícios com o mesmo `pair` podem ganhar um `groups[pair]` com texto próprio e um **relógio**: `every: 60` vira EMOM (apita a cada minuto e mostra a estação da vez); sem `every`, é uma contagem regressiva (blocos e finisher). Com relógio, o ✓ só marca a série. Um finisher com `dice: true` ganha o botão de rolar o dado, e o app conta as rolagens.

A semana é calculada pela data de início do ciclo (Ajustes → Ciclo). Dá pra trocar a semana manualmente no card do ciclo, por exemplo se pulou uma semana. As fases ficam no bloco `PHASES` do `index.html`.

## Como usar

1. Abra `index.html` no navegador do celular (ou hospede no GitHub Pages e adicione à tela inicial).
2. Escolha A ou B no topo. O app sugere o próximo com base no último treino salvo.
3. Preencha kg e reps; toque no ✓ ao terminar cada série (se deixar em branco, ele assume os valores da última vez).
4. No finisher, anote o tempo (ou rounds) e as cargas usadas.
5. **Concluir treino** salva a sessão no histórico.

## Exportar pro R

Em **Ajustes → Exportar CSV**. Colunas: `data, treino, ciclo, semana, fase, exercicio, serie, kg, reps, segundos, score, cargas, obs_exercicio, obs_treino`.

```r
library(data.table)
dt <- fread("treinos_2026-09-07.csv")
dt[!is.na(kg), .(melhor_kg = max(kg), e1rm = max(kg * (1 + reps / 30))), by = .(exercicio, data)]
```

## Baserow (opcional)

O app pode mandar cada treino salvo pra uma tabela sua no [Baserow](https://baserow.io), uma linha por treino. Assim o Claude lê os dados (pelo conector do Baserow) e acompanha a meta e as cargas sem você exportar CSV. O histórico continua no aparelho como sempre; o Baserow é uma cópia.

**Colunas da tabela:** `sessao, data, treino, semana, fase, ciclo, minutos, resumo, finisher, notas, json`. `sessao` é a chave (evita duplicar); `resumo` traz as séries em texto (`Supino reto: 40×8 / 42,5×6`); `json` é a sessão completa, como no backup.

1. No Baserow, crie a tabela importando o [`baserow-modelo.csv`](baserow-modelo.csv) (primeira linha é cabeçalho) e apague a linha de exemplo.
2. Crie um **token do banco** (Configurações → Tokens do banco) com Criar, Ler e Atualizar, só pra essa tabela. Apagar fica desligado.
3. No app, **Ajustes → Baserow**: cole o ID (ou o link) da tabela e o token, e toque em **Enviar agora**. Na primeira vez ele sobe todo o histórico.

Depois disso ele envia sozinho quando você conclui um treino, quando abre o app e quando a internet volta. O token fica só no localStorage do aparelho (fora do backup JSON e do repositório). Apagar um treino no app não apaga a linha no Baserow.

```r
library(data.table); library(httr2)
res <- request("https://api.baserow.io/api/database/rows/table/SEU_ID/") |>
  req_url_query(user_field_names = "true", size = 200) |>
  req_headers(Authorization = paste("Token", Sys.getenv("BASEROW_TOKEN"))) |>
  req_perform() |> resp_body_json(simplifyVector = TRUE)
dt <- as.data.table(res$results)
dt[, .N, by = .(ciclo, semana, treino)]
```

## Alterar os treinos

Os treinos estão no bloco `WORKOUTS`, no início do `<script>` em `index.html`. Cada exercício aceita:

| campo  | exemplo               | significado                                         |
|--------|-----------------------|-----------------------------------------------------|
| `name` | `'Supino reto'`       | nome (vira a chave do histórico)                    |
| `sets` | `3`                   | número de séries                                    |
| `reps` | `[8, 10]`             | faixa de reps (`[10, 10]` mostra "3 × 10")          |
| `time` | `[30, 45]`            | exercício por tempo, em segundos (prancha)          |
| `alt`  | `['Agachamento', 'Leg press']` | variantes; cada uma tem histórico próprio  |
| `each` | `'cada perna'`        | só rótulo                                           |
| `role` | `'main'`              | `'main'` principal, `'comp'` par, `'iso'` isolado   |
| `pair` | `'Par 1'`             | exercícios com o mesmo `pair` são feitos alternados |
| `iso`  | `true`                | isolado: usa a faixa de reps mais alta do ciclo     |
| `cat`  | `'fixed'`             | não muda com a semana (mantém sets/reps)            |

O `finisher` tem `format`, `cap`, `movements`, `score` (`'time'` ou `'rounds'`), `loads` (texto de ajuda pro campo de cargas) e `weeks` (formato em cada uma das 6 semanas).

Mudar a estrutura dos treinos não apaga o histórico: os registros são ligados pelo nome do exercício.

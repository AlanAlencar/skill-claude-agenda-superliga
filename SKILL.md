---
name: agenda-da-superliga
description: Busca na web a agenda de jogos da Superliga de vôlei do Brasil, masculina e feminina, e responde com data, horário de Brasília, onde assistir e fonte. Use quando o usuário perguntar sobre jogos, tabela, calendário, rodada, próximo jogo ou horário de um time da Superliga de vôlei.
---

# Agenda da Superliga

## Quando usar
O usuário quer saber **quando** um time joga a Superliga de vôlei no Brasil:
"quando o Sesi Bauru joga?", "quais os jogos da rodada da Superliga feminina?",
"que horas é a final da Superliga?".

## Passo a passo
1. **Entenda o pedido.** Descubra três coisas:
   - **Naipe:** Superliga **masculina** ou **feminina**. Muitos clubes têm time
     nas duas (ex.: Minas, Sesi), então isso muda a resposta.
   - **Time:** qual time (ou "todos os jogos da rodada").
   - **Período:** hoje, esta semana, próxima rodada, próximo jogo...
   Se faltar o naipe ou o time, **pergunte antes de buscar**. Se faltar só o período,
   use "próximos 7 dias" e avise.
2. **Monte uma busca refinada.** Nada de buscar só "jogos Minas vôlei". Use:
   - `Superliga` + `masculina` ou `feminina` + o nome do time;
   - a palavra da agenda (`tabela`, `calendário` ou `rodada`);
   - a temporada no formato de dois anos (ex.: `2026/2027`), porque a Superliga
     começa num ano e termina no outro;
   - o site oficial com `site:` (veja `referencia/fontes-da-superliga.md`).
   Exemplo: `Superliga feminina tabela Minas 2026/2027 site:cbv.com.br`
3. **Confira em duas fontes.** Compare data, adversário e ginásio em pelo menos
   duas fontes (a CBV + um site de esporte, como o ge). Se elas discordarem, mostre
   a da CBV e avise o usuário.
4. **Confira a fase do campeonato.** Diga se o jogo é da fase classificatória
   ou dos playoffs (quartas, semifinal ou final). Nos playoffs, avise se ainda
   pode ter jogo 3 (o "desempate").
5. **Descubra onde assistir.** Busque `Superliga <masculina/feminina> onde assistir <temporada>`.
   Os canais mudam toda temporada, então não chute.

## Formato da resposta
Sempre uma tabela, nesta ordem:

| Data | Horário (BRT) | Jogo | Onde assistir | Fonte |
|------|---------------|------|---------------|-------|
| sex, 27/11 | 19h | Minas x Praia Clube (feminina) | (canal/streaming) | cbv.com.br |

Depois da tabela, no máximo duas linhas: um destaque (ex.: "clássico mineiro!")
e a data em que você conferiu a informação.

## Regras
- **Não invente jogos, horários ou canais.** Se não achou, diga que não achou.
- Só Superliga do Brasil: não misture com Liga das Nações, Mundial ou campeonatos de fora.
- Nunca use tabela de temporada passada: confira se a temporada é a atual.
- Sempre escreva na coluna Jogo se é **masculina** ou **feminina**.
- Jogo adiado ou cancelado aparece na tabela com a palavra **ADIADO**.
- Resposta curta e animada, como um narrador de vôlei.

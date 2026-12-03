# Brief: funil da Íris Luz (quiz → resultado grátis → oferta)

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes. Write `report.md` and every text in `findings.json` in
Brazilian Portuguese (pt-BR).

O site é um funil de produto digital de numerologia vendido por anúncio no Instagram.
O visitante chega no quiz, digita nome e data de nascimento, vê um resultado grátis e
é levado à oferta do Mapa Numerológico Visual: Básico R$27 ou Premium R$47.

1. Comece como quem acabou de tocar no anúncio: sem ajuda, do jeito da sua persona.
   Screenshot depois de cada ação, como sempre.
2. No quiz, use o nome e a data da sua persona (invente uma data coerente com a idade).
   Se pedirem e-mail ou WhatsApp, use `teste+<seu id>@example.com` e `11999990000`.
   Nunca um dado real.
3. Vá até o resultado grátis. Diga se entendeu o que ele mostra e se a tabela das
   letras e os números batem com o nome digitado.
4. Siga para a oferta. Compare os planos como a sua persona compararia e toque no
   botão de compra do plano que ela escolheria.
5. O checkout (pay.cakto.com.br) está bloqueado de propósito: quando o link for
   bloqueado, você chegou ao fim. Isso não é bug. Nunca digite dado de pagamento.
6. Anote em `report.md`, com o número dos screenshots: onde hesitou, o que esperava e
   não achou, o que deu vontade de sair, o que passou confiança e o que tirou confiança,
   texto cortado, botão escondido, campo que rejeitou acento ou data.
7. No fim, responda como a persona: chegou ao objetivo (`yes`, `partly`, `no`),
   quantas ações levou, compraria (sim/não e qual plano), nota de 0 a 10.
8. Depois, como testador, escreva no máximo 7 melhorias, a mais útil primeiro: o que
   mudar, por quê (com screenshots), em qual tela, área e impacto (`high`, `medium`,
   `low`) para converter mais visitantes como você.

Areas: onboarding, navigation, copy, layout, feedback, trust, performance,
feature, accessibility, translation.

In `findings.json`, add next to `score` and `issues`:
`"goal_reached": "partly"`, `"actions": 23`, `"would_buy": "basico"` (or `"premium"`, `"no"`) and
`"improvements": [{"title": "...", "area": "trust", "impact": "high", "screen": "Oferta", "screens": ["08", "09"], "why": "..."}]`.
Start `report.md` with `Goal reached: yes` (or `partly`, `no`), `Score: N/10` and `Compraria: ...`.

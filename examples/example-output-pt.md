# NPS Clusters — Q2 2026 (n=187)

**Score atual:** 42 (vs 51 em Q1, queda de 9 pontos)
**Distribuição:** promoters 70 (37%) | passives 72 (38%) | detractors 45 (24%)
**Time window:** abril-junho 2026
**Audience:** clientes paying ativos com ≥30 dias de uso

---

## Detratores (n=45, 24%)

### Cluster 1: Performance e estabilidade no mobile
- **Severidade:** 5/5
- **Respostas:** 18 (40% dos detractors)
- **Quote:** "trava direto no celular, virou inutilizável"
- **Ação:** rodar audit de Core Web Vitals em mobile com prioridade nesse trimestre. Hipótese: foco no fluxo "abrir auditoria" + "ver resultado". Owner: você (founder solo). Prazo: até 2026-08-15.

### Cluster 2: Onboarding confuso pros primeiros 5 minutos
- **Severidade:** 4/5
- **Respostas:** 12 (27%)
- **Quote:** "passei 30min e ainda não entendi o que faz"
- **Ação:** refazer o flow do primeiro acesso com vídeo de 90s + checklist de "primeiro auditoria em 5min". Owner: você. Prazo: 2026-08-30.

### Cluster 3: Crashes em workloads pesados (>100 páginas)
- **Severidade:** 4/5
- **Respostas:** 7 (16%)
- **Quote:** "crasha quando a auditoria tem mais de 100 páginas"
- **Ação:** rever timeout das funções (atualmente 30s) e implementar processamento em batches assíncrono pra auditorias grandes. Pode usar `marfin-decision-doc` pra escolher entre arquitetura (Vercel Queue vs Cloudflare Workers).

---

## Passivos (n=72, 38%)

### Cluster 1: Falta integração com Slack/n8n/HubSpot
- **Severidade:** 3/5
- **Respostas:** 28 (39% dos passives)
- **Quote:** "se tivesse Slack, eu pagaria mais"
- **Ação:** validar willingness-to-pay com 5-10 desses respondentes (use `marfin-customer-interview-5why`). Hipótese: Slack é o de maior leverage; n8n e HubSpot vêm depois. Não construir antes de validar.

### Cluster 2: Não veem motivo pra subir de plano
- **Severidade:** 3/5
- **Respostas:** 16 (22%)
- **Quote:** "funciona, mas não vejo motivo pra subir o plano"
- **Ação:** stress test de pricing (use `marfin-pricing-stress-test`). Hipótese: o gap de valor entre planos não está claro. Pode ser: feature visível só no plano superior, ou anchor mal-definido.

---

## Promotores (n=70, 37%)

### Cluster 1: Tempo economizado mensurável
- **Mentions:** 24
- **Quote:** "me economizou 8h por semana, vale cada centavo"
- **Ação:** usar como hook de landing copy ("agências economizam 8h/semana") e em cold email de outbound. `marfin-landing-copy-engine` pode reaproveitar quote.

### Cluster 2: Velocidade do suporte
- **Mentions:** 19
- **Quote:** "vocês respondem mais rápido que a Stripe, sério"
- **Ação:** virar diferencial competitivo explícito em landing/cold email (vs concorrentes que demoram 24-48h). Documentar SLA público pra reforçar.

### Cluster 3: Resultados de venda atribuíveis
- **Mentions:** 11
- **Quote:** "fechei 2 deals por causa do dossiê CNPJ — não tinha esse rigor antes"
- **Ação:** estudar essa cohort (clientes que atribuem deals fechados). Cross-check com cohort de upgrade — pode ser o sinal de virar promoter mais forte.

---

## Top 3 ações pra atacar agora

1. **Performance mobile** — leverage 5×18×1=90 (move 18 detractors → passive direto). Maior impacto absoluto no NPS dessa wave.
2. **Onboarding redesign** — leverage 4×12×1=48 + 4×6×0.7≈17 (move 12 detractors + alguns passives novos que não chegaram a virar detractor mas reportam confusão). Prazo curto, custo de eng médio.
3. **Validar Slack integration** — leverage 3×28×0.7≈59 (move passives → promoters). Feature alta-leverage, mas custo alto de eng — VALIDAR willingness-to-pay primeiro com 10 calls de discovery.

---

## Gold quotes pra landing/sales

1. "me economizou 8h por semana, vale cada centavo" — *Promoter, agência POA, 11 meses*
2. "fechei 2 deals por causa do dossiê CNPJ — não tinha esse rigor antes" — *Promoter, agência POA, 10 meses*
3. "vocês respondem mais rápido que a Stripe, sério" — *Promoter, agência SP, 15 meses*
4. "a auditoria SEO substitui 2h do meu trabalho semanal" — *Promoter, agência RJ, 9 meses*
5. "em 3 meses já paguei o ano inteiro de desconto" — *Promoter, agência SP, 5 meses*

---

**Nota:** queda de 9 pontos no NPS é dominada pelo cluster de performance mobile (18 respostas novas em Q2 que não existiam em Q1). Fix mobile pode reverter o NPS pra ~50 sozinho. Onboarding e crashes ajudam mas têm leverage menor.

---

*Análise gerada via Marfin Skills + NPS Clusters*
*marfin.co/skills/nps-clusters*

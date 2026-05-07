# marfin-nps-clusters

3-5 clusters temáticos acionáveis a partir de 50+ respostas qualitativas de NPS — não sentiment-only, com leverage por tema.

## O que essa Skill faz

- Recebe NPS dataset (CSV de Typeform/Tally/Google Forms ou texto, ≥50 respostas com score + comentário)
- Separa em buckets: promoters (9-10) / passives (7-8) / detractors (0-6)
- Identifica 3-5 clusters por bucket com severidade (1-5), N respostas, % do bucket, quote textual, ação concreta
- Calcula leverage por cluster (`N × severidade × movement_potential`) — não confunde volume com impacto
- Top 3 ações pra atacar (ranqueadas por leverage)
- 3-5 gold quotes pra reaproveitar em landing/sales (com origem)

Recusa < 50 respostas. Recusa output sentiment-only ("X% positivo").

## Demo

Pergunta no Claude: *"cluster esse NPS Q2"* + cole o CSV.

Resposta: 11+ clusters + top 3 ações + 5 gold quotes. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner (recomendado)

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s nps-clusters
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-nps-clusters.git ~/.claude/skills/marfin-nps-clusters
```

## Pré-requisitos

- Nenhum obrigatório.
- **Recomendado:** Filesystem MCP — lê o CSV exportado direto do disco (Typeform/Tally/Google Forms) sem precisar colar centenas de linhas.
- **Recomendado:** GitHub MCP — posta as ações como draft issues no repo de roadmap, com o cluster context anexado.

## Quando usar

- Após coleta de NPS trimestral
- Quando NPS médio mudou e você não sabe por quê
- Antes de planejar roadmap com base em feedback real

## Quando NÃO usar

- < 50 respostas (lê na mão, anota seus 3 maiores insights)
- Survey sem score 0-10 (não é NPS, framework diferente)
- Sentiment-only ("% positivo") — informação rasa, não é o que essa skill faz
- Análise de transcript de call (use `marfin-call-postmortem`)
- Geração de copy de landing isolada (use `marfin-landing-copy-engine`)

## Princípios

- Quote textual SEMPRE (paráfrase do respondente = bug)
- Severity 1-5 com justificativa (não "alta severidade" sem explicar)
- Ação concreta ("refazer flow dos primeiros 5min") — não "melhorar onboarding"
- Leverage > volume (18 detractors num cluster severo movem mais NPS que 30 promoters elogiando)
- Buckets sempre separados (NÃO misturar promoters com detractors no mesmo cluster)

## Frases banidas

- "feedback positivo geral" / "satisfação alta"
- "pontos de melhoria identificados"
- "muitos elogios" / "NPS saudável"
- "plataforma bem avaliada" / "experiência satisfatória"

## Roadmap

- [x] V1: 3 buckets, 3-5 clusters cada, leverage scoring, top 3 ações, gold quotes
- [ ] V2: comparação automática vs wave anterior (delta por cluster, novos temas)
- [ ] V3: integração com `marfin-customer-interview-5why` — pra cada cluster forte, sugere pessoas pra entrevistar

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-customer-interview-5why](https://github.com/marfin-lab/skills-marfin-customer-interview-5why) | Roteiro 5-Why pra customer discovery |
| [marfin-pricing-stress-test](https://github.com/marfin-lab/skills-marfin-pricing-stress-test) | Stress test de pricing em 6 lentes |
| [marfin-call-postmortem](https://github.com/marfin-lab/skills-marfin-call-postmortem) | Postmortem de transcript de call |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.

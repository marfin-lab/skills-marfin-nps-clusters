---
name: marfin-nps-clusters
description: "Use this skill when the user has 50+ NPS responses with qualitative comments (CSV from Typeform/Tally/Google Forms, or pasted text) and wants 3-5 actionable thematic clusters per NPS bucket (promoters/passives/detractors), NOT a sentiment-only summary. Triggers include: 'analisa esse NPS', 'cluster esse feedback', 'NPS clusters', 'agrupa esses comentários por tema', 'NPS Q2', 'qualitative analysis of NPS', 'why is NPS down'. The skill takes raw NPS data (score + comment), splits into promoters (9-10) / passives (7-8) / detractors (0-6), identifies 3-5 recurring themes per bucket with severity (1-5), respondent count, verbatim quote, and a concrete next-action. Surfaces the 3 themes that move the NPS needle most, and flags 'gold quotes' usable in landing/sales copy. Do NOT use this skill for fewer than 50 responses (too few to find themes — just read them), generic survey responses without scores (use a different qualitative analyzer), follow-up call summaries (use marfin-call-postmortem), or for sentiment-only analysis ('% positive vs negative' is not what this does)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: Filesystem
    why: "reads NPS export CSV directly from disk (Typeform/Tally/Google Forms) instead of pasting hundreds of rows"
  - name: GitHub MCP
    why: "if the user tracks roadmap in GitHub issues, posts the suggested actions as draft issues with the cluster context attached"
---

# Marfin NPS Clusters

## What this skill does

Takes 50+ NPS responses (score + qualitative comment) and produces 3-5 thematic clusters per NPS bucket with severity, respondent count, verbatim quote, and one concrete next-action per cluster. Surfaces the 3 themes with the highest leverage on overall NPS movement, and flags gold-quote candidates usable in landing copy or sales conversations.

The skill refuses to analyze < 50 responses (too few for valid themes — read them by hand). It refuses sentiment-only outputs ("% positive vs negative" is information-poor and not what NPS feedback exists for).

## When to use

Trigger on:
- "analisa esse NPS" / "cluster esse feedback"
- "NPS Q1/Q2/Q3" + paste of CSV
- "por que o NPS caiu?"
- User pastes ≥50 rows of `score,comment` data
- "qualitative analysis of NPS responses"

Do NOT trigger for:
- < 50 responses (read directly, no need for a skill)
- Generic survey without NPS structure (no score 0-10)
- Follow-up call notes — use `marfin-call-postmortem`
- Sentiment-only analysis (% positive/negative — different problem)
- Marketing copy generation (use `marfin-landing-copy-engine`)

## Required setup

None. Pure-LLM skill. Accepts CSV from Typeform, Tally, Google Forms, SurveyMonkey, or pasted text.

If Filesystem MCP is enabled, the skill reads the export file directly (e.g., `~/Downloads/nps-q2.csv`).

## Workflow

### Step 1: Validate the dataset

Before analyzing, confirm:

- **Volume** — at least 50 responses. If less, refuse and say so.
- **Format** — score (0-10) + comment column at minimum. If only score, refuse: "Sem comentário, não dá pra clusterizar."
- **Time window** — quando essas respostas foram coletadas? (1 mês, 1 trimestre, 1 ano). NPS de 1 ano misturado é ruído.
- **Audience** — todos os respondentes são da mesma cohort (free vs paid, novos vs antigos, segmento)? Se não, ASK pra segmentar.

If any column is mislabeled (`5` and `Excellent` mixed, language inconsistent), normalize first or ask user to clean before analyzing.

### Step 2: Split into NPS buckets

Standard split:

- **Promoters:** score 9-10
- **Passives:** score 7-8
- **Detractors:** score 0-6

Compute:
- N per bucket + percentage
- NPS score: `% promoters - % detractors`
- Comparison to previous wave if user provides

If a bucket has < 10 responses, flag: "Promoters tem só 8 respostas — clusters aqui são frágeis, anota como insight inicial."

### Step 3: Cluster within each bucket

For each NPS bucket, identify 3-5 recurring themes. NOT 10 — past 5, each theme has < 5 respondents and signal is weak.

For each theme:

- **Theme name** — em 3-5 palavras, descritivo (não "Performance" — "Performance no mobile", "Performance em planos pesados")
- **Severity** — 1 (cosmético) a 5 (churn risk imediato)
- **Respondent count** — N respondentes desse tema dentro do bucket
- **% do bucket** — N / total bucket
- **Verbatim quote** — quote textual mais representativo (não invente, copie)
- **Next-action** — o que fazer essa semana ou esse trimestre

### Step 4: Identify the 3 leverage themes

Não confunda volume com leverage. Leverage = movimentação esperada do NPS se atacado. Calcule:

```
leverage = N_respondents × severity × movement_potential
```

Onde `movement_potential`:
- Tema em DETRACTORS → 1 (mover detractor pra passive já melhora NPS)
- Tema em PASSIVES → 0.7 (mover passive pra promoter)
- Tema em PROMOTERS → 0.3 (já é bom, marginal — só vale se aparece em outro bucket também)

Output as ranked list with WHY each leverages NPS.

### Step 5: Flag gold quotes

Identifica quotes que servem pra landing/sales copy. Critérios:

- **Específico** — cita ferramenta, comparação, número (não genérico tipo "amei!")
- **Resultado tangível** — "economizou 10h/sem", "fechei 3 deals em 1 semana"
- **Diferenciação** — "vocês respondem mais rápido que `<concorrente>`"
- **Anti-objeção** — "achei que ia ser caro mas..."

Liste 3-5 gold quotes com bucket de origem (sempre cite).

### Step 6: Output structure

Use this exact format:

```
NPS Clusters — <período> (n=<total>)

Score atual: <NPS> (vs <Q anterior> em <período anterior>)
Distribuição: promoters X | passives Y | detractors Z

DETRATORES (n=, %)
Cluster 1: <Nome>  · severidade /5 · N respostas (%)
  Quote: "<verbatim>"
  Ação: <concreta, semana ou Q>

[continua pra cada cluster]

PASSIVOS (n=, %)
[clusters]

PROMOTORES (n=, %)
[clusters]

Top 3 ações pra atacar agora
1. <Ação> (move N detractors / passives, leverage X)
2. ...

Gold quotes pra landing/sales
1. "<quote>" — <origem: bucket>
2. ...
```

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis. No hashtags. No em-dash (— ou –). Use dois pontos ou parênteses.
- **Banned phrases** (instant rewrite if found): "feedback positivo geral", "satisfação alta", "pontos de melhoria identificados", "muitos elogios", "NPS saudável", "plataforma bem avaliada", "experiência satisfatória".
- **Quote textual SEMPRE.** Paráfrase de respondente = bug. Se aspas, é exato.
- **Numbers per theme.** "18 respostas (40% dos detractors)" — não "muitos respondentes".
- **Severity 1-5 com justificativa.** Não "alta severidade" sem explicar o por quê.
- **Action concreta.** "Refazer o flow dos primeiros 5min" — não "melhorar onboarding".

## Error handling

| Situation | Action |
|---|---|
| < 50 respostas | Refuse: "Esse n não dá pra clusterizar com confiança. Lê na mão e anota seus 3 maiores insights — coleta mais antes da próxima." |
| Comentários em múltiplos idiomas | Confirm: "Tem comentários em pt e en. Faço cluster por idioma separado, ou misturo (perdendo nuance)?" Wait. |
| Bucket detractors com 0 ou 1 resposta | Flag explicitly: "Sem detractors substanciais nesse n. Foco vai pra movement de passives → promoters." |
| User só mandou os scores (sem comments) | Refuse: "Sem comentário, NPS é só número. Re-pergunte aos respondentes ou rode próxima wave com pergunta aberta obrigatória." |
| User pede pra "tirar os negativos" do output | Refuse: "Esconder detractor do output do NPS é como contar só vitória de campanha. Útil pra teatro, ruim pra decisão." |
| Dataset com viés óbvio (todos da mesma cohort que beneficia o produto) | Flag: "Respostas vêm só de power-users (X% têm > 6 meses de uso). Resultado é otimista. Próxima wave inclui novos signups." |
| User wants "quotes for the deck" without other analysis | Allow but warn: "Gold quotes sem cluster context viram cherry-pick. Topa que eu liste com bucket de origem pra honestidade?" |

## Examples

See `examples/` folder:
- `example-input-pt.md` — CSV fictício de Q2 2026 com 187 respostas (NPS de SaaS para agências digitais)
- `example-output-pt.md` — análise completa: 3 buckets, 11 clusters, top 3 ações, 5 gold quotes

## Files in this skill

```
marfin-nps-clusters/
├── SKILL.md
├── README.md
├── templates/
│   └── clusters.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```

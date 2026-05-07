# Input fictício — NPS Q2 2026 (SaaS B2B pra agências digitais)

> Cenário fictício usado pra calibrar o output da skill.

**Contexto**

- **Produto:** SaaS de skills do Claude pra agências digitais
- **Período:** abril-junho 2026 (Q2)
- **Audiência:** clientes paying ativos, mínimo 30 dias de uso
- **Wave anterior (Q1):** NPS 51 (n=142)
- **Total respostas Q2:** 187

**Pergunta enviada (igual em todas as waves):**
"Em uma escala de 0 a 10, quanto você indicaria a Marfin pra um colega founder/agência? E por quê?"

**Dataset (CSV simulado, 187 linhas, mostrando amostra)**

```csv
score,comment,segment,tenure_months
3,"trava direto no celular, virou inutilizável",agência SP,4
5,"passei 30min e ainda não entendi o que faz",agência SP,1
6,"interface confusa pra quem não conhece SEO",agência RJ,3
4,"crasha quando a auditoria tem mais de 100 páginas",agência BH,6
4,"feature do mobile parece beta",agência SP,2
3,"travou 3 vezes essa semana, vou cancelar",agência SP,5
6,"o que faz é bom, mas a UX precisa de carinho",agência POA,4
5,"complicado pra quem chegou agora — devia ter um onboarding melhor",agência SP,1
7,"é bom mas falta integração com Slack",agência RJ,8
8,"se tivesse Slack, eu pagaria mais",agência SP,12
7,"funciona, mas não vejo motivo pra subir o plano",agência BH,6
8,"ótimo, mas eu queria poder integrar com o n8n",agência SP,9
7,"falta integrar com o nosso CRM (HubSpot)",agência SP,7
9,"me economizou 8h por semana, vale cada centavo",agência POA,11
10,"vocês respondem mais rápido que a Stripe, sério",agência SP,15
9,"a auditoria SEO substitui 2h do meu trabalho semanal",agência RJ,9
10,"melhor decisão de ferramenta esse ano. Recomendei pra 3 colegas",agência BH,12
9,"o time de suporte é absurdamente bom",agência SP,8
10,"fechei 2 deals por causa do dossiê CNPJ — não tinha esse rigor antes",agência POA,10
9,"em 3 meses já paguei o ano inteiro de desconto",agência SP,5
[... continua até 187 linhas ...]
```

**Solicitação:** Cluster esse NPS Q2 e me dá top 3 ações.

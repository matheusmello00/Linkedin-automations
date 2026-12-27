<div align="center">

[English](README.md) · **🌐 Português** · [Español](README.es.md)

<img src="assets/banner.svg" alt="Automações LinkedIn — Matheus Mello" width="100%">

*Nove automações de LinkedIn com skills embutidas para agentes de IA que preparam tudo e não enviam nada sozinhas: posts, conexões, mensagens, aniversários e ocasiões, comentários, monitorização de vagas e auditoria de perfil, cada uma com aprovação humana, registo e regras claras de paragem.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/LinkedIn-Automations?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Comece pelo trabalho que tem em mãos

| Quer… | Use | Peça |
|---|---|---|
| Publicar um post sobre trabalho real | [`post-writer`](skills/post-writer/SKILL.md) | Escreve um post enxuto sobre este lançamento, só a partir destes factos. |
| Crescer a rede sem bater nos limites | [`connection-outreach`](skills/connection-outreach/SKILL.md) | Encontra pessoas da sua área e cidade, verifica cada perfil e mostra-me a lista antes de convidar alguém. |
| Dar as boas-vindas a quem aceitou convites | [`acceptance-thank-you`](skills/acceptance-thank-you/SKILL.md) | Vê quem aceitou, classifica cada perfil e mostra as mensagens de agradecimento. |
| Enviar uma mensagem ou fazer follow-up | [`direct-messages`](skills/direct-messages/SKILL.md) | Escreve uma primeira mensagem curta para esta pessoa, a partir do perfil dela. |
| Felicitar aniversários, novos cargos e promoções | [`occasion-greetings`](skills/occasion-greetings/SKILL.md) | Monta a lista de ocasiões de hoje com uma felicitação pessoal para cada pessoa, para eu aprovar. |
| Manter visibilidade com comentários de substância | [`comment-engagement`](skills/comment-engagement/SKILL.md) | Encontra posts onde tenho algo real a acrescentar e escreve os comentários. |
| Acompanhar vagas relevantes | [`job-monitor`](skills/job-monitor/SKILL.md) | Varre as vagas desta semana contra os meus critérios e verifica cada link. |
| Alinhar o perfil com o CV | [`profile-audit`](skills/profile-audit/SKILL.md) | Audita o meu perfil contra o meu CV e propõe um pacote único de aprovação. |

## 🤖 Automações (skills embutidas, prontas a correr)

Ninguém instala cinquenta skills; corre uma automação que resolve um
problema. Cada automação abaixo embute as skills de que precisa, mais
cadência, registo, gate de aprovação e regras de paragem. Comece por uma, em
dry-run primeiro ([START_HERE.md](START_HERE.md)).

| Automação | O que faz | Cadência |
|---|---|---|
| [`network-growth`](automations/network-growth/README.md) | Candidatos verificados, aprovação da lista inteira, lotes pequenos de convites, contagem de pendentes | Semanal |
| [`acceptance-thank-you`](automations/acceptance-thank-you/README.md) | Classifica novas conexões pelo perfil aberto, prévia, agradece uma vez | Diária |
| [`occasion-greetings`](automations/occasion-greetings/README.md) | Aniversários, novos cargos, promoções: lista pessoal, aprovada, enviada uma a uma | Diária |
| [`job-monitor`](automations/job-monitor/README.md) | Vagas e posts de contratação contra os seus critérios, cada link verificado, só relatório | Diária/semanal |
| [`weekly-content`](automations/weekly-content/README.md) | Um post enxuto + comentários de substância, aprovação do texto exato | Semanal |
| [`profile-audit`](automations/profile-audit/README.md) | Perfil contra o seu CV, um pacote de aprovação, verificado após reload | Mensal |
| [`inbox-triage`](automations/inbox-triage/README.md) | DMs e respostas classificadas, rascunhadas, aprovadas, registadas | Diária |
| [`post-analytics`](automations/post-analytics/README.md) | Autópsia semanal de posts, engajadores nomeados, próximo brief com dados | Semanal |
| [`signal-warm-list`](automations/signal-warm-list/README.md) | Visitas ao perfil, engajamento e mudanças de cargo em lista quente verificada | 2x por semana |

## 🔌 Corre no seu agente

O manual é um `SKILL.md` e o registo é um ficheiro simples, por isso estas
automações são portáteis entre agentes. O suporte depende de cinco
capacidades: browser logado, agendamento, registo persistente, manual
reutilizável e gate de aprovação. Matriz completa e setup por ferramenta:
[`docs/tools.md`](docs/tools.md) e [`adapters/`](adapters/README.md).
Verificado em dezembro de 2026.

| Ferramenta | Suporte | Nota |
|---|---|---|
| **Muse** | **Completo** | Runtime de referência: agendamento, registo, cartões de aprovação |
| **Manus** | **Completo, com notas** | Automations + Agent Skills; créditos medidos, prefira Browser Operator no LinkedIn |
| **Grok Bot** | **Completo, com notas** | Routines + skills + aprovações; desde $30/mês, bots partilham um computador na nuvem |
| Claude in Chrome / Cowork | Parcial | Execuções recorrentes exigem computador acordado com Chrome aberto |
| ChatGPT (agent / Work) | Parcial | Tarefas agendadas; disciplina do registo é sua |
| Gemini in Chrome + Tasks | Parcial | Importa `SKILL.md`; Tasks/auto browse ainda fora do EEE |
| Perplexity Comet / Computer | Parcial | Shortcuts são manuais; tarefas recorrentes são consultas |
| Fellou | Parcial | Tarefas de browser agendadas |
| Lindy / Gumloop / Relevance AI | Construtor | Monte o manual como workflow com passos de aprovação |
| n8n / Make / Zapier | Construtor | Adicione um passo de browser para ações no LinkedIn |
| Browser Use / Skyvern | Programador | Você hospeda agendamento, registo e gates |

## 🧱 Princípios de desenho

Estas skills nasceram de automações de LinkedIn a correr em produção, e das falhas que as moldaram: um link de perfil inválido, uma mensagem enviada com texto inventado, um limite semanal de convites atingido a meio de um lote. Cada regra abaixo codifica a correção.

1. **Rascunho primeiro, sempre.** O agente pesquisa, verifica e escreve. Nada é publicado, enviado ou convidado sem aprovação registada do conteúdo exato ou da lista inteira.
2. **Verificar e persistir.** Um perfil, link ou classificação verificado mas não guardado conta como não verificado. URLs finais e evidências ficam guardados com a data da verificação.
3. **O registo é a máquina de estados.** Cada pessoa tem um estado explícito, movido só quando a ação que o define aconteceu de facto, com evidência e data. Ninguém é convidado, agradecido ou felicitado duas vezes.
4. **Ambíguo fica ambíguo.** Um perfil que não abre ou não se classifica com evidência fica em espera e é reportado, nunca adivinhado.
5. **Parar limpo.** Limites da plataforma, avisos, checkpoints ou bloqueios de login param a execução de imediato, com relatório parcial exato. Sem sondar, sem contornar.
6. **Sem scraping, sem ações em massa.** Lotes pequenos, tetos diários e sinais que o utilizador já consegue ver. Estas skills aceleram o trabalho de julgamento; não disparam para estranhos.

## 📦 Como cada skill é construída

Todas seguem a especificação aberta [Agent Skills](https://agentskills.io/specification), por isso funcionam em qualquer assistente compatível (Claude Code, Codex, Cursor e outros). Cada skill é uma pasta com um `SKILL.md`: frontmatter mais o playbook que o agente segue.

## ⚠️ Uso responsável

Os termos do LinkedIn restringem atividade automatizada. Estas skills foram desenhadas para manter um humano no controlo de cada ação consequente e bem dentro dos limites da plataforma, mas a forma como as executa é da sua responsabilidade. Se a plataforma avisar ou restringir a sua conta, pare.

## 👤 Autor

Construídas e usadas por [Matheus Mello](https://www.linkedin.com/in/matheusmello00/), Senior Product Manager e Agile Coach. Licença MIT: use, adapte e mantenha os gates.

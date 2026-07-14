# Do EMR ao EKS: A Jornada da Plataforma de Dados da Olist

Slides e material de apoio da apresentação realizada pelo time de **Business Solutions & Analytics (BSA)** no **AWS UG Rio — Julho 2026** (https://www.meetup.com/pt-br/aws-user-group-rio/events/315579183/).

## Sobre a apresentação

Como o time de Engenharia de Dados da Olist migrou de uma arquitetura baseada em clusters Amazon EMR para uma plataforma Kubernetes-native no EKS, com GitOps, IaC e os próximos passos com GPU e IA.

**Resultado principal:** redução de mais de 53% no custo de infraestrutura, com escalabilidade elástica e menor necessidade de intervenção manual.

## Conteúdo

| # | Seção | Resumo |
|---|-------|--------|
| 1 | Contexto de Negócio | O ecossistema Olist e o papel da Engenharia de Dados |
| 2 | O Mundo Antes | Clusters EMR, os quatro grandes problemas e o custo real |
| 3 | A Grande Migração | A decisão por EKS + GitOps + IaC, nova arquitetura e Data Lake medallion |
| 4 | Os Resultados | Antes × Depois em números |
| 5 | O que vem a seguir | GPU-accelerated Spark (NVIDIA RAPIDS), plataforma de LLMs on-premise e fine-tuning como código |

## Arquivos

- [presentation.html](presentation.html) — slides interativos (Reveal.js, abrir no navegador)
- [links.html](links.html) — página de contatos do time

## Como abrir

Abra `presentation.html` diretamente no navegador. Nenhuma dependência local é necessária — os assets (Reveal.js, Mermaid, fontes) são carregados via CDN.

Navegação:
- `→` / `←` — próximo / slide anterior
- `F` — tela cheia
- `S` — modo apresentador (notas)
- `Esc` — visão geral dos slides

## Time

Apresentação desenvolvida pelo time BSA — Engenharia de Dados da Olist:

- Victor Macedo
- Verônica Pacheco
- Lucas Zimmerman
- Kalleby Ramos
- Thiago Tosto
- Lucas Balmant

## Stack abordada

AWS EKS · Amazon EMR · Apache Spark · Kubernetes · GitOps · Terraform · Data Lake Medallion · NVIDIA RAPIDS · LLMs on-premise

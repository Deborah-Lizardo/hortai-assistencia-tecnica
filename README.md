# Hortaí: Módulo de Assistência Técnica Digital

Base de conhecimento e conteúdo de FAQs e tutoriais para um assistente conversacional de **hortas urbanas**, construídos com **Scrum e Kanban** por uma equipe de 3 pessoas, em integração com outros 3 times de desenvolvimento.

Projeto acadêmico da disciplina **Gestão de Projetos e Metodologias Ágeis** (Ciência da Computação, PUCPR, 2026/2), como um dos módulos da plataforma integrada Hort.IA, desenvolvida por vários grupos da turma.

> **English summary.** Knowledge base and FAQ/tutorial content for a conversational assistant for urban gardening. I acted as **Product Owner and sub-project manager** of a 3-person team, running 3 Scrum sprints with a Kanban board, negotiating scope and data contracts with the AI, Front-End and Back-End teams, and curating a source-traceable dataset (20 crops, 27 pests and diseases, 51 companion-planting relations, 25 sources, mostly institutional). Every data point cites source and page.

---

## Destaques

| | |
| --- | --- |
| **Meu papel** | Product Owner e gerente do subprojeto |
| **Equipe** | 3 pessoas (Grupo 8) |
| **Integração** | Times de IA, Front-End e Back-End |
| **Método** | Scrum (3 sprints) + Kanban no Trello |
| **Base de conhecimento** | 20 culturas, 27 pragas e doenças, 51 relações entre plantas, 6 diretrizes, 25 fontes (publicações institucionais e artigos) |
| **Conteúdo para o app** | 60 FAQs e 7 tutoriais (35 passos), todos com fonte e página |
| **Regra central** | Nenhum dado sem fonte institucional e página; lacunas declaradas, nunca preenchidas por suposição |

## O problema

O assistente responde dúvidas de agricultores urbanos, muitos com pouca familiaridade com tecnologia. Uma resposta errada sobre praga, doença ou produto pode causar prejuízo real. Por isso o módulo de Assistência Técnica foi pensado para:

1. **Responder só o que tem fonte** (Embrapa, SENAR-PR, Epagri, EPAMIG), citando a página.
2. **Saber quando não responder**: sem doses, receitas ou defensivos químicos em respostas automáticas. Nesses casos, o usuário é encaminhado a um técnico.
3. **Ser rastreável**: cada registro tem status de validação e histórico de versões.

## O que eu fiz

**Gestão do produto e do time**
- Priorizei o Product Backlog (50 atividades da EAP) por número de dependências e conduzi Sprint Planning, Dailies e Retrospectives.
- Ajustei o Kanban a partir de métricas reais: limites de WIP por coluna, uma coluna "Aguardando terceiros" para dependências externas e uma **Definição de Pronto** (fonte e página conferidas, revisão cruzada e validação do grupo).
- Negociei escopo com o time de IA: respondi a 10 pedidos formais, aceitando 5, recusando 3 com justificativa nas premissas do projeto e redirecionando 2.

**Dados e conteúdo**
- Modelei e revisei a base de conhecimento em JSON e CSV, com vocabulários controlados, status de validação (`draft`, `validated_by_atd`) e rastreabilidade por fonte e página.
- Pesquisei e conferi fontes institucionais para sintomas de 10 doenças, classificação de insetos ambíguos (praga ou benéfico) e épocas de plantio.
- Montei o conteúdo de 60 FAQs e 7 tutoriais entregue ao time de Front-End, com IDs (`FAQ-xx`, `TUT-xx`) compatíveis com as rotas definidas para o Back-End.
- Criei um questionário para profissionais de agronomia validarem o vocabulário do assistente.

## Estrutura do repositório

```
├── knowledge-base/
│   ├── data/
│   │   ├── crops.json              # 20 culturas: épocas, espaçamento, germinação, rotação
│   │   ├── pests_diseases.json     # 27 pragas, doenças e benéficos, com sintomas e manejo
│   │   ├── companions.csv          # 51 relações de plantio companheiro e nível de evidência
│   │   ├── guidelines_novas.json   # 6 diretrizes gerais
│   │   └── sources_novas.json      # 25 fontes (institucionais e artigos)
│   ├── images/                     # manifesto de classes de imagem (sem as imagens)
│   └── CHANGELOG-base.md           # histórico de versões (v1, v2, v3) e pendências
├── content/
│   ├── faqs.csv                    # 60 FAQs (Cultivo, Solo, Irrigação, Pragas)
│   ├── tutoriais.csv / tutoriais_passos.csv
│   ├── calendario_sul.csv, fichas_culturas.csv, pragas_doencas.csv,
│   │   plantas_companheiras.csv, fontes.csv
│   ├── lacunas.csv                 # o que a base ainda não responde, e por quê
│   └── FAQ_Tutorial_Horta_ATD.xlsx # versão em planilha
└── docs/
    ├── gestao-do-projeto.md        # sprints, métricas, ajustes de Kanban e lições
    ├── decisoes.md                 # decisões de escopo e integração
    └── dicionario-de-dados.md      # campos, vocabulários e status
```

## Como o projeto evoluiu

| Sprint | Resultado | O que mudou na gestão |
| --- | --- | --- |
| 1 | 9 cartões produzidos, todos parados na revisão; nenhum concluído | Diagnóstico: revisão cruzada virou gargalo |
| 2 | Sem avanço nos cartões (semana de provas, pesquisa e estágio); alinhamento com o time de IA sobre imagens | Limites de WIP, escopo reduzido, coluna para dependências externas e Definição de Pronto |
| 3 | Backlog concluído: base v3, resposta formal ao time de IA, 60 FAQs e 7 tutoriais | Envio só depois da validação do grupo inteiro |

Detalhes e lições aprendidas em [`docs/gestao-do-projeto.md`](docs/gestao-do-projeto.md).

## Limites conhecidos

Registrados de propósito, em vez de preenchidos por suposição (ver [`content/lacunas.csv`](content/lacunas.csv)):
- 10 das 20 culturas não têm base de imagens com licença declarada; o assistente redireciona o usuário nesses casos.
- Preparados naturais (caldas, extratos) ficam fora das respostas automáticas: não existe período de carência universal para receitas caseiras.
- O conteúdo é conferido contra a fonte, mas **não tem aval agronômico**: a equipe não conta com profissional habilitado.

## Ferramentas

Trello (Kanban), planilhas, JSON e CSV, GitHub, Notion e documentação técnica.

## Equipe

Projeto em grupo (Grupo 8, Módulo de Assistência Técnica Digital):
- **Deborah Santos Lizardo**: Product Owner e gerente do subprojeto
- **Cecília Lucchesi Mardegan**
- **Leonardo Lino Guedes**: curadoria inicial da base de conhecimento

Disciplina ministrada pelo Prof. Rafael Carvalho Machado (PUCPR). Os outros módulos da plataforma (IA, Front-End e Back-End) foram desenvolvidos por outros grupos. Repositório relacionado: [rpgouveia/hort-ia](https://github.com/rpgouveia/hort-ia), do Módulo de IA.

## Fontes e direitos

Os dados resumem publicações da Embrapa, SENAR-PR, Epagri e EPAMIG. Os documentos originais **não** estão neste repositório: cada fonte aparece com título, instituição, ano e link em `knowledge-base/data/sources_novas.json` e `content/fontes.csv`.

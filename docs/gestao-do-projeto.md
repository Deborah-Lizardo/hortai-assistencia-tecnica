# Gestão do projeto

Registro de como o subprojeto foi conduzido, do planejamento ao encerramento (13/11/2026).

## Contexto

- **Equipe:** 3 pessoas, com carga de outras disciplinas, pesquisa e estágio.
- **Produto:** base de conhecimento e conteúdo do Módulo de Assistência Técnica Digital, consumidos pelos times de IA, Front-End e Back-End.
- **Ferramentas:** Trello (Kanban), planilhas de EAP e RACI, atas de reunião.

## Fase preditiva

Antes da execução ágil, o projeto passou pela gestão preditiva: termo de abertura, premissas, EAP com 50 atividades, matriz RACI, cronograma com estimativas PERT e log de mudanças. Telas e rotas do módulo foram especificadas e aceitas pelos times de Front-End e Back-End em 16/10/2026.

## Priorização do backlog

O Product Backlog no Trello reuniu as 50 atividades da EAP. O critério de prioridade foi o número de atividades dependentes de cada item:

| Prioridade | Atividades que dependem do item |
| --- | --- |
| Alta | 8 ou mais |
| Média | 3 a 7 |
| Baixa | 0 a 2 |

Assim, o primeiro foco foi o padrão de conteúdo e a curadoria da base, que destravam quase todo o resto.

## Sprints

### Sprint 1 (26/10 a 01/11)
- **Escopo:** padrão de conteúdo (categorias, identificadores, ficha, escopo de cobertura), curadoria e campos do contrato com a IA.
- **Resultado:** 9 cartões produzidos, nenhum concluído. Todos dependiam de revisão cruzada entre as duas frentes, que não aconteceu no prazo.
- **Diagnóstico:** a coluna de revisão virou gargalo.

### Sprint 2 (02/11 a 08/11)
- **Ajustes aplicados:** limite de WIP de 3 cartões por coluna e escopo reduzido.
- **Resultado:** nenhum cartão avançou. A semana coincidiu com prova, pesquisa e estágio dos três integrantes. Na segunda Daily, o time registrou o alinhamento com o time de IA: não havia base de imagens com licença para 10 das 20 culturas, e a base passou a redirecionar o usuário nesses casos.
- **Retrospectiva:** o planejamento não considerou a carga acadêmica real.

### Sprint 3 (09/11 a 13/11)
- **Ajustes aplicados:**
  - coluna **"Aguardando terceiros" (WIP 2)**, para dependências externas não ocuparem o WIP do time;
  - Revisão com **WIP 2**;
  - **Definição de Pronto**: fonte e página conferidas, revisão cruzada e validação do grupo inteiro antes de qualquer envio.
- **Resultado:** backlog concluído. Resposta formal aos 10 pedidos do time de IA, base de conhecimento v3, documento de validação de fontes, questionário para agrônomos e o conteúdo de 60 FAQs e 7 tutoriais entregue ao Front-End.

## Parâmetros do Kanban

| Coluna | Sprint 1 | Sprint 2 | Sprint 3 |
| --- | --- | --- | --- |
| Planejamento / Análise | sem limite | 3 | 3 |
| Pronto para iniciar | sem limite | 3 | 3 |
| Trabalho em andamento | sem limite | 3 | 3 |
| Aguardando terceiros | não existia | não existia | 2 |
| Revisão | sem limite (chegou a 9) | 3 | 2 |

## Lições aprendidas

- **O gargalo estava na revisão, não na produção.** Limitar o WIP da coluna de revisão foi o que fez os cartões andarem.
- **Dependência externa precisa de lugar no quadro.** Sem isso, cartões esperando outro time ocupam o limite do próprio time.
- **"Pronto" precisa ser explícito.** A Definição de Pronto evitou que conteúdo sem fonte conferida fosse enviado a outro módulo.
- **Capacidade real importa.** Planejar sem considerar provas, pesquisa e estágio fez a Sprint 2 não avançar. Na próxima vez, a disponibilidade de cada pessoa entra no Planning.
- **Dizer "não" com base documental funciona.** As recusas ao time de IA citaram premissas e atas já acordadas, o que manteve a relação entre os times sem conflito.

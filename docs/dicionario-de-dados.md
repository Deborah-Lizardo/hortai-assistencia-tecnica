# Dicionário de dados

## Arquivos da base (`knowledge-base/data/`)

| Arquivo | Registros | Campos principais |
| --- | --- | --- |
| `crops.json` | 20 culturas | `id`, `name_pt`, `scientific_name`, `family`, épocas por região, espaçamento, germinação, rotação, `sources`, `validation_status`, `notes` |
| `pests_diseases.json` | 27 entradas | `id`, `type`, `name_pt`, `crop_ids`, `crop_scope`, `beneficial`, `symptoms`, `management`, `sources`, `validation_status`, `notes` |
| `companions.csv` | 51 relações | `crop_a`, `crop_b`, `relation`, `mutual`, `mechanism`, `evidence`, `source_id`, `pages`, `validation_status`, `notes` |
| `guidelines_novas.json` | 6 diretrizes | `id`, `topic`, `statement_pt`, `applies_to_groups` ou `applies_to_crops`, `source`, `validation_status` |
| `sources_novas.json` | 25 fontes | `id`, `title`, `publisher`, `year`, `url`, `verified`, `notes` |

## Vocabulários controlados

| Campo | Valores | Significado |
| --- | --- | --- |
| `type` | `disease`, `pest`, `healthy`, `beneficial` | Tipo da entrada de praga ou doença |
| `crop_scope` | `all_vegetables`, `specific` | Se a fonte fala de hortaliças em geral ou cita culturas |
| `beneficial` | `true`, `false`, `null` | `null` = classe ambígua (reúne espécies praga e benéficas) |
| `evidence` | `traditional`, `technical`, `research` | Costume de quem planta, publicação técnica ou pesquisa |
| `validation_status` | `draft`, `validated_by_atd` | Ver abaixo |

## Status de validação

| Status | Significado |
| --- | --- |
| `draft` | Registrado, ainda sem conferência completa ou sem decisão do grupo |
| `validated_by_atd` | Conferido contra a fonte e a página citadas, com revisão cruzada e validação do grupo. Não é aval agronômico |

## Situação atual (v3)

| Arquivo | `validated_by_atd` | `draft` |
| --- | --- | --- |
| `crops.json` | 17 | 3 |
| `pests_diseases.json` | 19 | 8 |
| `companions.csv` | 14 | 37 (relações de costume de plantio) |

## Conteúdo para o app (`content/`)

| Arquivo | Uso |
| --- | --- |
| `faqs.csv` | Tela de FAQ: ID, categoria, título, resumo curto, resposta completa, fonte e página, situação |
| `tutoriais.csv` e `tutoriais_passos.csv` | Tela de tutoriais: um passo por linha, ligado pelo ID do tutorial |
| `lacunas.csv` | O que a base ainda não responde e por quê |

Categorias das FAQs: Cultivo, Solo, Irrigação e Pragas (inclui doenças). A coluna "Observação para o curador" é de uso interno.

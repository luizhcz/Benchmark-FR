# Guia de Anotação — Benchmark RAG Financeiro (FR-only, PT-BR)

## 1. Escopo
Esta fase utiliza **exclusivamente Fatos Relevantes (FR)** arquivados em **CVM/B3/Fundos.NET** como fonte de verdade.
Outros documentos poderão ser incorporados em fase futura.

## 2. Critérios
- **Fidelidade factual:** a resposta não introduz informação fora do FR citado, nem o contradiz.
- **Relevância:** a resposta atende diretamente à pergunta e o(s) trecho(s) citado(s) justificam a resposta.
- **Completude:** a resposta cobre todos os elementos solicitados (ex.: valor e data).
- **Citação válida:** formato padronizado e ponteiro preciso para o FR.

## 3. Padrão de citação (FR)
`doc_type:FR | issuer:CNPJ <CNPJ> | ticker:<TICKER> | fr_id:<ID_OFICIAL/HASH> | fr_date:<YYYY-MM-DD> | page:<n> | para:<âncora> | url:<link_oficial>`

## 4. Conflitos/retificações
- Em caso de **FR retificado**, prevalece a **versão mais recente** (comparar `fr_date` e `version_no`).
- Se múltiplos FR no mesmo dia, use o FR mais **específico** à pergunta.
- Mantenha `retificacao_of_fr_id` quando aplicável.

## 5. Campos mínimos (por item)
- `issuer_cnpj`, `ticker`, `fr_id`, `fr_date` (ISO), `page`, `paragraph_anchor`, `url`.
- Conteúdo-alvo conforme categoria (proventos, emissão, dívida, etc.).

## 6. Exemplos rápidos
- ✅ **Citação válida:** “doc_type:FR | issuer:CNPJ 00.000.000/0001-00 | ticker:XXXX11 | fr_id:2025-03-15-001 | fr_date:2025-03-15 | page:3 | para:§2 | url:https://...”
- ❌ **Inválida:** “Segundo a imprensa...” (não é FR; sem ponteiro).

## 7. Política IDK
Se o FR **não contém** a evidência direta para a pergunta (ex.: só referencia um documento externo sem detalhar), marcar **IDK** e “Citação válida: Não”.

## 8. IAA (piloto)
- Anotar ≥30 itens, 2–3 anotadores; calcular **Cohen’s kappa** por critério.
- Revisar guia até kappa ≥ 0,7 em pelo menos 3 dos 4 critérios.

## Apêndice B — Dicionário de Campos do CSV (FR-only)

A tabela abaixo descreve cada coluna do arquivo `benchmark_perguntas_FR_only.csv`.

| Campo | Descrição | Tipo/Exemplo | Regras/Observações |
|---|---|---|---|
| `evento` | Categoria do evento financeiro ao qual a pergunta pertence (ex.: Proventos, Emissão, Dívida). | `Proventos (dividendos/JCP/distribuições)` | Escolher entre os 7 blocos predefinidos. |
| `pergunta` | Texto da pergunta canônica a ser respondida usando o FR. | `Qual o valor por cota distribuído neste evento?` | Pergunta canônica, não personalize por emissor. |
| `multi_hop` | Indica se a pergunta exige cruzar múltiplos trechos/FRs (yes/no). | `yes` | Valores permitidos: `yes` ou `no`. |
| `fonte_alvo` | Fonte primária esperada — neste projeto, sempre 'Fato Relevante (CVM/B3)'. | `Fato Relevante (CVM/B3)` | Neste projeto, fixo como FR; não alterar. |
| `fr_id` | Identificador do FR no repositório oficial (hash/ID único do arquivo FR). | `2025-03-15-001` | Obrigatório quando o item é testado/avaliado. |
| `fr_date_iso` | Data do FR em formato ISO-8601 (YYYY-MM-DD). | `2025-03-15` | Formato ISO-8601: `YYYY-MM-DD` (usar `parse_date_iso`). |
| `fr_url` | URL oficial do FR (CVM/B3/Fundos.NET). | `https://.../fr/2025-03-15-001.pdf` | Preferir link oficial (CVM/B3/Fundos.NET). |
| `fr_page` | Número da página do FR onde está a evidência principal. | `3` | Inteiro ≥ 1. |
| `fr_paragraph_anchor` | Coniserando o tipo texto qual o bloco que ele está. lembranco que começa do bloco 0 | `§2` | Se não existir, usar `-` e justificar na anotação. |
| `retificacao_of_fr_id` | Se for FR retificador, ID do FR original que está sendo retificado. | `2025-03-10-007` | Preencher apenas quando o FR for retificador. |
| `version_no` | Versão do documento (quando disponível no repositório). | `v2` | Quando o repositório fornecer versão explícita. |
| `split_temporal` | Partição temporal do item (ex.: train/dev/test), para controlar vazamento temporal. | `train` | Definir conforme políticas de split por tempo (evitar vazamento). |

## Normalizar

Normalizar os Lvls do heading para seguir uma sequencia por pagina
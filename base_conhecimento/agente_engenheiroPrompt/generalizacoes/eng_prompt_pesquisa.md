# Engenharia de Prompts para Pesquisa Científica (Generalizado)

Este guia generaliza práticas e checklists antes específicas de SDL para uso em pesquisa científica em qualquer domínio. Parametrize conforme DOMINIO, SUBDOMINIO, CONTEXTO e TIPO_MATERIAL.

## 1) Dimensões de Validação Científica (Generalizadas)

| Dimensão Original      | Adaptação Geral                        | Critérios (Exemplos)                                                                                         |
| ---------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Precisão Factual       | Fidelidade Conceitual                   | Definições corretas do domínio; distinção entre conceitos adjacentes; histórico e evolução do conceito       |
| Integridade Metodológica | Adequação Metodológica                | Alinhamento epistemológico; instrumentos válidos e confiáveis; variáveis contextuais; transparência de limites |
| Objetividade/Equilíbrio| Equilíbrio Perspectívico               | Representação de linhas teóricas distintas; críticas e tensões reconhecidas; sínteses imparciais             |
| Relevância Contextual  | Aplicabilidade ao Contexto (local/global) | Sensibilidade a políticas, infraestrutura e cultura; adaptação a ambientes e populações alvo                 |

## 2) Procedimentos de Validação (Checklists)

### 2.1 Validação Preventiva — Auto-verificação do Analista

```markdown
# PROMPT: Auto-verificação para Pesquisa em <DOMINIO>/<SUBDOMINIO>

1. CLAREZA CONCEITUAL: definições, fronteiras e evolução do conceito estão explícitas?
2. FUNDAMENTAÇÃO TEÓRICA: múltiplas tradições foram consideradas? pressupostos epistemológicos estão claros?
3. CONTEXTUALIZAÇÃO: adaptações para <CONTEXTO> foram previstas? limitações de transferência reconhecidas?
4. METODOLOGIA: desenho é adequado às questões? instrumentos têm validade/confiabilidade reportadas?
5. EVIDÊNCIA: achados dialogam com literatura prévia? causalidade vs. associação foi tratada com cautela?
```

### 2.2 Validação Corretiva — Checagem Pós-Análise

```markdown
# PROMPT: Checagem de Robustez do Relato

1. CONSISTÊNCIA: conclusões seguem dos resultados? há contradições internas?
2. TRANSPARÊNCIA: limitações metodológicas estão claras? vieses potenciais foram discutidos?
3. TRANSFERIBILIDADE: condições de replicação e generalização foram especificadas?
4. RASTREABILIDADE: citações e dados têm referências completas e verificáveis?
```

## 3) Seleção de Técnicas por Objetivo

| Objetivo                         | Técnicas Recomendas                           |
| -------------------------------- | --------------------------------------------- |
| Explorar tema/escopo             | Zero-Shot, Few-Shot                           |
| Análise passo a passo            | Chain-of-Thought, Self-Consistency            |
| Comparar alternativas            | Tree of Thoughts                              |
| Ancorar em documentos            | RAG (Retrieval-Augmented Generation)          |
| Otimizar prompts iterativamente  | Active Prompt, APE                             |
| Injetar expertise                | Role Prompting                                |

## 4) Templates Parametrizados (Excertos)

### 4.1 Análise de Artigo Empírico (Generalizado)

```markdown
# PROMPT: Análise de Artigo Empírico em <DOMINIO>/<SUBDOMINIO>

## CONTEXTO
Preciso analisar um artigo empírico sobre <SUBDOMINIO> em <DOMINIO>.

## OBJETIVO
Realizar análise crítica do desenho, métodos e resultados.

## REQUISITOS
- Use CoT + Role; avalie rigor, validade e limitações

## SAÍDA (seções)
1. Identificação do Artigo
2. Desenho Metodológico
3. Amostragem
4. Instrumentos
5. Procedimentos Analíticos
6. Resultados
7. Limitações
8. Transferibilidade (<CONTEXTO>)
9. Conclusão Integrativa
```

### 4.2 Revisão Sistemática — String de Busca (Generalizado)

```markdown
# PROMPT: Refinamento de Strings de Busca

Contexto: revisão sobre <SUBDOMINIO> em <DOMINIO>.
Bases: <lista>
Saída: para cada base, string otimizada, justificativa, cobertura/precisão, limitações.
```

## 5) Parametrização Recomendada

- DOMINIO (ex.: Educação, Saúde, Tecnologia)
- SUBDOMINIO (ex.: Metodologias Ativas, Avaliação)
- CONTEXTO (ex.: Brasil, Internacional, Local)
- TIPO_MATERIAL (ex.: Artigo, Tese, Documento)


# Generalização de Prompts — Mapeamento, Ações e Resultados

Este documento registra a aplicação da generalização de prompts sobre a pasta `base_conhecimento/agente_engenheiroPrompt`, com: (1) mapeamento de arquivos, (2) organização por coleções, (3) identificação de conteúdos exclusivos e (4) artefatos generalizados produzidos.

## 1) Escopo e Critérios

- Coleções utilizadas:
  - Engenharia de Prompt (Genérico)
  - Engenharia de Prompt para Pesquisa (Geral)
  - Engenharia de Prompt para Pesquisa em SDL (Específico)
- Regras de generalização:
  - 3.1 Conteúdo específico de SDL que não existe em “Pesquisa (Geral)” → generalizar para “Pesquisa (Geral)”
  - 3.2 Conteúdo de “Pesquisa (Geral)” que não existe em “Genérico” → generalizar técnicas/estruturas para “Genérico”

## 2) Mapeamento por Coleção

### A. Engenharia de Prompt (Genérico)
- arquivados/tecnicas_prompts_geral.md
- arquivados/matrix_decisao_engPrompt.md
- arquivados/Modelos de Prompts.md
- arquivados/Estrategia_prompts.md
- arquivados/README.md
- arquivados/MAPEAMENTO_ARQUIVADOS.md

### B. Engenharia de Prompt para Pesquisa (Geral)
- README.md
- Projeto_revisaoConhecimentoEngPrompt.md
- biblioteca_prompts_revisao_literatura.md
- templates_analise_materiais_cientificos.md
- fluxogramas_decisao_interativos.md
- sistema_indexacao_busca.md
- interfaces_visuais_navegacao.md
- resumo_agentes_metodologia.md

### C. Engenharia de Prompt para Pesquisa em SDL (Específico)
- framework_contextualizado_SDL.md
- arquivados/prompts_fichamento.md

Observação: alguns documentos mencionados em “Projeto_revisaoConhecimentoEngPrompt.md” (ex.: taxonomia_tecnicas_prompting.md, principios_estruturacao_prompts.md) não estão presentes nesta pasta no momento e, por isso, não foram mapeados.

## 3) Conteúdos Exclusivos por Coleção

### Exclusivos de SDL (C)
- Critérios/validações ajustados às especificidades conceituais e metodológicas de SDL (framework_contextualizado_SDL.md)
- Prompts de fichamento explicitamente orientados a SDL e PPCs (arquivados/prompts_fichamento.md)

### Exclusivos de Pesquisa (Geral) (B)
- Biblioteca de prompts estruturada por fases da revisão (biblioteca_prompts_revisao_literatura.md)
- Templates completos para análise de materiais (templates_analise_materiais_cientificos.md)
- Fluxogramas de decisão por objetivo/fase (fluxogramas_decisao_interativos.md)
- Sistema de indexação/busca com taxonomia (sistema_indexacao_busca.md)

### Exclusivos de Genérico (A)
- Técnicas nucleares e critérios de decisão genéricos (tecnicas_prompts_geral.md, matrix_decisao_engPrompt.md)
- Modelos e estratégias gerais (Modelos de Prompts.md, Estrategia_prompts.md)

## 4) Ações de Generalização Aplicadas

- 3.1 SDL → Pesquisa (Geral)
  - Generalização de validações e checklists de SDL para um framework de pesquisa geral.
  - Produção do arquivo: `generalizacoes/eng_prompt_pesquisa.md`.
- 3.2 Pesquisa (Geral) → Genérico
  - Abstração de técnicas, formatos e tabelas para uso geral, sem amarração ao domínio científico.
  - Produção do arquivo: `generalizacoes/eng_prompt_geral.md`.
- Parametrização de prompts e templates com placeholders e variáveis de contexto.
  - Produção dos arquivos:
    - `generalizacoes/templates_analise_materiais_cientificos_generalizado.md`
    - `generalizacoes/biblioteca_prompts_revisao_literatura_generalizada.md`

## 5) Artefatos Gerados

- Eng. de Prompt para Pesquisa (Geral): `eng_prompt_pesquisa.md`
- Eng. de Prompt (Genérico): `eng_prompt_geral.md`
- Biblioteca de Prompts (Generalizada): `biblioteca_prompts_revisao_literatura_generalizada.md`
- Templates de Análise (Generalizados): `templates_analise_materiais_cientificos_generalizado.md`

## 6) Próximos Passos

- Avaliar se partes de `framework_contextualizado_SDL.md` podem ser promovidas para `eng_prompt_pesquisa.md` como anexos/domínios.
- Verificar duplicidades entre “arquivados/” e os novos generalizados para consolidar referências cruzadas.
- Considerar a criação de um índice mestre que aponte versões específicas ↔ generalizadas.


# Templates para Análise de Diferentes Tipos de Materiais Científicos (Generalizado)

Este documento parametriza os templates para uso em qualquer domínio. Substitua variáveis: <DOMINIO>, <SUBDOMINIO>, <CONTEXTO>, <TIPO_MATERIAL>.

## 1. Template para Análise de Artigos Empíricos

```markdown
# PROMPT: Análise de Artigo Empírico em <DOMINIO>/<SUBDOMINIO>

## CONTEXTO
Preciso analisar um artigo empírico sobre <SUBDOMINIO>.

## OBJETIVO
Avaliar criticamente desenho, metodologia e resultados.

## REQUISITOS
- Use Chain-of-Thought + Role + Self-Consistency
- Raciocine sobre cada aspecto metodológico

## FORMATO DE SAÍDA
1. Identificação do Artigo (referência, objetivo, questões)
2. Desenho Metodológico (tipo, abordagem, validade)
3. Amostragem (método, tamanho, viés)
4. Instrumentos (validade, confiabilidade)
5. Intervenção (se aplicável)
6. Procedimentos Analíticos (técnicas, adequação)
7. Resultados (achados principais)
8. Limitações (impacto e mitigação)
9. Transferibilidade (<CONTEXTO>)
10. Conclusão Integrativa (robustez, contribuição, implicações)
```

## 2. Template para Artigos Teóricos/Conceituais

```markdown
# PROMPT: Análise de Artigo Teórico em <DOMINIO>/<SUBDOMINIO>

## OBJETIVO
Analisar estrutura argumentativa, base teórica e contribuições conceituais.

## REQUISITOS
- Use ToT + Role; múltiplas perspectivas

## SAÍDA
1. Identificação e posicionamento epistemológico
2. Estrutura conceitual (conceitos, definições, relações, framework)
3. Base teórica (abrangência, integração, pressupostos)
4. Argumentação (lógica, evidências, contra-argumentos)
5. Contextualização histórica (evolução, rupturas, continuidades)
6. Implicações teóricas e práticas
7. Limitações conceituais e lacunas
8. Relevância ao <CONTEXTO>
9. Avaliação Integrativa
```

## 3. Template para Revisões Sistemáticas/Meta-análises

```markdown
# PROMPT: Análise de Revisão Sistemática/Meta-análise em <DOMINIO>/<SUBDOMINIO>

## OBJETIVO
Avaliar qualidade metodológica, abrangência e conclusões.

## SAÍDA
1. Identificação (tipo, objetivo, questões)
2. Protocolo (registro, diretrizes)
3. Estratégia de busca (bases, termos, filtros)
4. Seleção (fluxo, discordâncias)
5. Extração de dados (categorias, templates)
6. Análise/síntese (método, avaliação de qualidade)
7. Resultados e implicações
8. Limitações e riscos de viés
9. Confiabilidade geral e agenda futura
```


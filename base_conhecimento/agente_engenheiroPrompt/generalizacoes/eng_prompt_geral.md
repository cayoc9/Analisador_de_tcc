# Engenharia de Prompts (Genérico) — Técnicas, Decisão e Padrões

Este guia abstrai práticas de “Engenharia de Prompt para Pesquisa” para uso geral, independente de domínio acadêmico.

## 1) Técnicas Nucleares (Resumo Prático)

- Zero-Shot: instruções diretas para tarefas simples e bem definidas
- Few-Shot: exemplos para ensinar padrão/estilo/estrutura
- Chain-of-Thought: raciocínio passo a passo para problemas com múltiplas etapas
- Tree of Thoughts: exploração de alternativas e comparação de caminhos
- Self-Consistency: múltiplas amostras para robustez/consistência
- Role Prompting: injetar características de persona/experiência
- RAG: incorporar conhecimento externo/documentos
- Active Prompt/APE: iterar e otimizar prompts com feedback/avaliação

## 2) Matriz de Decisão (Regra de Bolso)

| Precisa…                          | Considere…                          |
| --------------------------------- | ----------------------------------- |
| Decompor problema                | Chain-of-Thought                    |
| Comparar alternativas            | Tree of Thoughts                    |
| Alta precisão/consistência       | Self-Consistency                    |
| Estilo/estrutura específicos     | Few-Shot                            |
| Conhecimento externo             | RAG                                 |
| Especialização de persona        | Role Prompting                      |
| Iterar/otimizar                  | Active Prompt/APE                   |

## 3) Padrões de Estruturação

- Objetivo claro + restrições explícitas (tempo, tokens, formato)
- Seções numeradas e marcadores semânticos
- Exemplos mínimos de alta qualidade (quando Few-Shot)
- Formatos de saída especificados (tabela, JSON, Markdown)
- Critérios de avaliação/verificação embutidos

## 4) Checklist Genérico de Qualidade

1. Clareza: instruções sem ambiguidade; termos definidos
2. Estrutura: seções/etapas bem delimitadas
3. Contexto: dados e limites do problema visíveis
4. Verificação: critérios objetivos para checar a saída
5. Robustez: fallback/variações quando necessário

## 5) Snippets Reutilizáveis

### 5.1 Cabeçalho de Tarefa
```
# TAREFA: <nome>
Objetivo: <…>
Contexto: <…>
Restrições: <…>
Formato de Saída: <…>
Critérios de Avaliação: <…>
```

### 5.2 Modo CoT Condicional
```
Se a tarefa exigir múltiplas etapas, explicite o raciocínio passo a passo e verifique a consistência ao final.
```

### 5.3 Ancoragem em Documentos
```
Baseado nos trechos a seguir, responda e cite o trecho utilizado:
[trecho 1]
[trecho 2]
```


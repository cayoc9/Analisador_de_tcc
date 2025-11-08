# Biblioteca de Prompts para Revisão de Literatura (Generalizada)

Coleção estruturada de prompts para revisão sistemática/escopo, parametrizada por <DOMINIO>, <SUBDOMINIO>, <CONTEXTO>.

## 1) Planejamento da Revisão

### 1.1 Definição de Escopo e Questões
```markdown
# PROMPT: Definição de Escopo para Revisão
Contexto: revisão sobre <SUBDOMINIO> em <DOMINIO> (<CONTEXTO>).
Objetivo: definir escopo, questões e critérios.
Requisitos: Zero-Shot + Role (metodologia científica)
Saída: escopo; 3–5 questões; critérios inclusão/exclusão; justificativa metodológica.
```

### 1.2 Protocolo de Revisão
```markdown
# PROMPT: Protocolo de Revisão
Contexto: revisão sobre <SUBDOMINIO>.
Requisitos: CoT + Role; detalhar busca, seleção, extração, síntese.
Saída: bases; strings; fluxo de seleção; categorias de extração; abordagem de síntese; avaliação de qualidade.
```

## 2) Busca e Seleção

### 2.1 Refinamento de Strings
```markdown
# PROMPT: Refinamento de Strings
Bases-alvo: <lista>.
Saída por base: string; justificativa; cobertura/precisão; limitações.
```

### 2.2 Avaliação de Relevância (Títulos/Resumos)
```markdown
# PROMPT: Triagem de Relevância
Critérios: <inclusão/exclusão>.
Saída: decisão (incluir/excluir/duvidoso) + justificativa breve.
```

## 3) Extração e Fichamento

### 3.1 Fichamento Estruturado por Tipo de Material
```markdown
# PROMPT: Fichamento Estruturado em <TIPO_MATERIAL>
Saída: campos padronizados (dados bibliográficos; objetivo; método; resultados; limitações; citações).
```

### 3.2 Síntese e Integração
```markdown
# PROMPT: Síntese Integrativa
Entrada: fichamentos; objetivo de síntese.
Saída: categorias temáticas; convergências/divergências; lacunas; agenda futura.
```

## 4) Relato e Validação

### 4.1 Estruturação do Relato
```markdown
# PROMPT: Estruturação do Relato da Revisão
Saída: esqueleto de seções; tabelas/figuras propostas; apêndices (strings, fluxos PRISMA, etc.).
```

### 4.2 Validação de Robustez
```markdown
# PROMPT: Validação de Robustez
Checklist: consistência; transparência; reproducibilidade; transferibilidade; limitações.
```


# Modelo de README — Sistema de Referências e Fichamentos

Este documento é um modelo de README para orientar o uso e a manutenção do sistema de controle de referências, fichamentos e análises de PPCs. Adapte os trechos entre <…> conforme seu contexto.

## Objetivo

- Centralizar o cadastro de referências bibliográficas relevantes a <tema_do_projeto>.
- Rastrear fichamentos (artigos, livros, capítulos, etc.).
- Documentar análises de Projetos Pedagógicos de Curso (PPCs).

## Arquivos Principais

- `Gerenciamento_Referencias.csv` — Base principal de referências (artigos, livros, teses, etc.).
- `Controle_Fichamentos.csv` — Itens fichados (artigos/livros/capítulos) com metadados do fichamento.
- `Controle_Fichamentos_PPC.csv` — PPCs analisados e sua ênfase em Aprendizagem Autodirigida.

Modelos prontos para popular:

- `modelos/Modelo_Gerenciamento_Referencias.csv`
- `modelos/Modelo_Controle_Fichamentos.csv`
- `modelos/Modelo_Controle_Fichamentos_PPC.csv`

## Esquemas de Dados

### Gerenciamento_Referencias.csv

Colunas (ordem exata):

1. `DOI`
2. `Title`
3. `Authors`
4. `Journal`
5. `Year`
6. `Abstract`
7. `LitmapsId`
8. `Cited By`
9. `References`
10. `PubMedId`
11. `Tags`
12. `Categoria`
13. `Relevancia`  ← sem acento, manter assim
14. `Acesso`      ← "Completo" | "Parcial"
15. `Tipo_Documento` (ex.: "Artigo", "Livro", "Tese", "Revisão")

Notas:

- Use aspas para campos com vírgulas internas (ex.: `Title`, `Authors`, `Tags`).
- `Tags`: separe por vírgula, mantendo o campo entre aspas (ex.: "aprendizagem autodirigida, saude").
- `Year` numérico (YYYY). IDs externos (LitmapsId, PubMedId) podem ficar vazios.

### Controle_Fichamentos.csv

Colunas (ordem exata):

1. `ID`
2. `Título`
3. `Autores`
4. `Ano`
5. `Categoria`
6. `Relevância`   ← com acento
7. `Tipo_Documento` (ex.: "Artigo", "Tese", "Revisão de Literatura", "Capítulo de Livro", "Resenha")
8. `Status_Fichamento` ("Pendente" | "Fichado")
9. `Caminho_Fichamento` (preferencialmente relativo ao repositório)
10. `Data_Fichamento` (formato DD/MM/AAAA)
11. `Observações`

### Controle_Fichamentos_PPC.csv

Colunas (ordem exata):

1. `ID`
2. `Instituição`
3. `Documento` (ex.: "PPC de Licenciatura em Computação")
4. `Ano`
5. `Modalidade` ("Presencial" | "EAD" | "Híbrido")
6. `Status_Fichamento` ("Pendente" | "Fichado")
7. `Caminho_Fichamento` (preferencialmente relativo)
8. `Data_Fichamento` (DD/MM/AAAA)
9. `Ênfase_SDL` ("Baixa" | "Média" | "Alta")
10. `Observações`

## Padrões e Boas Práticas

- Formato: CSV, separador vírgula, codificação UTF-8.
- Aspas: envolva com aspas campos que contenham vírgulas, ponto e vírgula ou quebras de linha.
- Datas: `DD/MM/AAAA` (ex.: `24/03/2024`).
- Caminhos: prefira caminhos relativos (ex.: `analise_fichamento/artigos/Fichamento_<titulo>.md`).
- Cabeçalho: mantenha exatamente os nomes das colunas (atenção a acentos e espaços, ex.: `Cited By`).
- Linhas em branco: evite linhar vazias entre registros.
- IDs: mantenha `ID` numérico incremental e único por arquivo.

## Fluxo de Trabalho Sugerido

1. Adicionar nova referência em `Gerenciamento_Referencias.csv`.
2. Produzir fichamento (`.md`) e salvar em `analise_fichamento/<categoria>/`.
3. Registrar o fichamento em `Controle_Fichamentos.csv` (com `Caminho_Fichamento` e `Data_Fichamento`).
4. Para PPCs: registrar em `Controle_Fichamentos_PPC.csv` com `Ênfase_SDL`.
5. Revisar categorias/tags para manter consistência terminológica.

## Convenções de Nomenclatura

- Fichamentos de artigos/livros: `Fichamento_<Titulo_Sanitizado>.md`
- Fichamentos de PPC: `Fichamento_PPC_<Instituicao>_<Ano>.md`
- Evite espaços e caracteres especiais nos nomes; use `_` ou `-`.

## Exemplos de Linhas (placeholders)

```csv
# Gerenciamento_Referencias.csv
"10.xxxx/xxxx","<Título>","<Autor A, Autor B>","<Periódico>",2024,"<Resumo>",,"",,"","tag1, tag2","<Categoria>","Alta","Completo","Artigo"

# Controle_Fichamentos.csv
1,"<Título>","<Autor>",2024,"<Categoria>","Alta","Artigo","Fichado","analise_fichamento/artigos/Fichamento_<Titulo>.md","24/03/2024","<Observações>"

# Controle_Fichamentos_PPC.csv
1,"<Instituição>","PPC de Licenciatura em Computação",2024,"Presencial","Fichado","analise_fichamento/ppc/Fichamento_PPC_<Instituicao>_2024.md","24/03/2024","Média","<Observações>"
```

## Checklist de Qualidade

- Colunas e ordem conferem com os esquemas acima.
- Datas no padrão `DD/MM/AAAA`.
- Campos textuais com vírgulas estão entre aspas.
- `Relevância`/`Relevancia` respeitam a grafia de cada arquivo.
- `Cited By` e outros campos com espaço preservados exatamente.
- `Caminho_Fichamento` aponta para um arquivo existente.

## Atualização e Versão

- Responsável: <nome_do_responsavel>
- Última revisão: <DD/MM/AAAA>
- Observações: <notas_gerais>

---

Para um ponto de partida imediato, utilize os arquivos em `modelos/` e preencha os placeholders antes de mover para os CSVs oficiais.


# Changelog

Todas as mudanças relevantes deste repositório-modelo são documentadas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

---

## [Não lançado]

### Adicionado
- **Elementos pré-textuais completos (NBR 14724)** em `tcc`, `dissertacao` e `tese`, seguindo o modelo de TCC da CDN/UFPB no Overleaf:
  - capa (`\imprimircapa`) e folha de rosto (`\imprimirfolhaderosto*`) geradas a partir dos metadados do abnTeX2 (`\titulo`, `\autor`, `\orientador`, `\instituicao`, `\preambulo`, `\local`, `\data`), sem a capa montada à mão em `\titulo{}`;
  - ficha catalográfica (marcador para o PDF da Biblioteca da UFPB), errata comentada, folha de aprovação com banca configurável (`\examinadorA`, ...), dedicatória, agradecimentos e epígrafe;
  - Lista de quadros (ambiente `quadro`, com exemplo no texto), Lista de abreviaturas e siglas (`siglas`), Lista de símbolos (`simbolos`) e **Sumário** (`\tableofcontents*`).
- **Sumário, listas e siglas** em `livro`, `projeto` e `relatorio`.
- Anexo de exemplo (`anexosenv`) em `tcc`, `dissertacao` e `tese`.

### Alterado
- Pós-textuais na ordem da NBR 14724 (referências, apêndices, anexos, índice), com `\postextual`, `apendicesenv` e `anexosenv` no lugar de `\appendix` + `\part*`.
- Links do PDF em preto (`\hypersetup`), sem as caixas coloridas do hyperref.

### Corrigido
- **Pipeline (scripts 05 e 06):** tabelas e figuras eram gravadas em `tex/<doc>/` em vez de `latex/<doc>/`, então `make latex` não encontrava as figuras geradas por `make pipeline`. Agora vão para `latex/<doc>/tabelas/` e `latex/<doc>/figuras/`, apenas nos documentos que existem em `latex/` (pastas apagadas pelo aluno não são recriadas). As tabelas geradas terminam com quebra de linha (hook `end-of-file-fixer`).
- **AGENTS.md:** caminhos de saída do pipeline corrigidos para `latex/<doc>/`.

## [2.1.1] — 2026-08-18

### Corrigido
- **README.md:** tabela "Tipos de Documento Suportados" trocava "capítulos" por "seções" na coluna Estrutura para `tcc`, `dissertacao`, `tese` e `livro`, conforme a divisão em seções prevista na NBR 14724.
- **`docs/diario_pesquisa.md`:** corrigido "sessão de trabalho" para "seção de trabalho" nas instruções de uso.

### Adicionado
- **`docs/guia_escrita_cientifica.md`:**
  - Subseção "Verbos para Objetivo Geral e Objetivos Específicos" (seção 4), com exemplos de verbos por nível.
  - Nova seção "9. Formatação ABNT: Títulos, Ilustrações e Documentos Complementares", cobrindo maiúsculas em títulos, ausência de ponto final em títulos, numeração/título/fonte obrigatórios em ilustrações, diferença entre tabela e quadro, título de tabela segundo a norma do IBGE, apresentação de valores monetários (nacionais e estrangeiros) e diferença entre Anexo e Apêndice.

## [2.1.0] — 2026-06-07

### Adicionado
- **Diretório `docs/`** com 10 templates Markdown para organização da pesquisa:
  - Diário de pesquisa, anotação de experimento, brainstorm, planejamento semanal
  - Fichamento de artigo/livro, ata de reunião de orientação
  - Checklist de defesa/entrega, guia de escrita científica, glossário de termos
- **READMEs explicativos** em `dados/`, `dados/brutos/` e `dados/processados/`
- **README detalhado** em `scripts/` com tabela de E/S, diagramas e dicas de adaptação
- **CHANGELOG.md** (este arquivo)
- Seções "Como adaptar" nas docstrings de todos os 6 scripts Python

### Melhorado
- **Dicas pedagógicas expandidas** em todos os 8 templates LaTeX (`latex/*/main.tex`):
  - Orientações detalhadas (8-15 linhas) por seção/capítulo
  - Perguntas-guia, exemplos de boas e más práticas, erros comuns
  - Cobertura: Resumo, Introdução, Fundamentação, Metodologia, Resultados, Conclusão
- **README.md principal** reescrito como guia autocontido:
  - Seção "Início Rápido" com 5 comandos
  - Instruções de instalação de LaTeX por SO
  - FAQ / Troubleshooting
  - Diagrama visual do fluxo de trabalho

---

## [2.0.0] — 2026-05-XX

### Adicionado
- Arquitetura multi-documento: 8 tipos de documento LaTeX (tcc_artigo, tcc, artigo, dissertação, tese, livro, relatório, projeto)
- Cada documento é autocontido com figuras, tabelas e referências próprias
- Comandos `make latex-all`, `make list-docs`, `make new-doc TYPE=x`
- Ambiente `{dica}` para orientações pedagógicas nos templates LaTeX
- Fallback automático sklearn quando LightGBM não está disponível

### Melhorado
- Pipeline gera figuras e tabelas diretamente em cada `latex/<doc>/`
- Makefile com cores ANSI e menu de ajuda estilizado

---

## [1.0.0] — 2026-04-XX

### Adicionado
- Estrutura inicial do repositório
- Pipeline de 6 scripts Python (coleta → exportação EPS)
- Template LaTeX com classe abnTeX2
- Makefile com automação de pipeline e compilação
- pyproject.toml com gerenciamento via uv
- CONTRIBUTING.md com diretrizes de contribuição
- .gitignore abrangente para Python, LaTeX e dados

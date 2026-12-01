# Portal Interativo de Estudo — `anthropics/formal-math`

Portal web offline/online para leitura, exploração visual de provas **Lean 4** e estudo estruturado do repositório **[anthropics/formal-math](https://github.com/anthropics/formal-math)** (commit `487d55985d80f85f6b749248c513ec43eae38336`).

🌐 **Acesse o Portal Visual (GitHub Pages):** https://cadubarbosabr.github.io/formal-math-estudo/

## O que está disponível no portal

- **Mapa de Estudo Interativo** (Fase 0 + 5 trilhas progressivas com salvamento automático de progresso no navegador).
- **8 Diagramas Arquiteturais SVG Interativos** (ecossistema geral, pipeline Palomar/Comparator/Nanoda/Landrun, trilha de estudo e 1 diagrama interno clicável para cada subprojeto).
- **Visualizador Estrutural Lean 4 para todos os 6.464 arquivos `.lean`** (`120.701` declarações formais e `26.797` conexões de `import` resolvidas):
  - Cartões visuais de `theorem`, `lemma`, `def`, `abbrev`, `structure`, `inductive`, `class` e `instance` com docstrings formatadas e provas expansíveis;
  - Grafo interativo SVG de dependências (1 e 2 níveis);
  - Código-fonte com destaque de sintaxe Lean 4.
- **Todos os 22 Documentos Markdown (`.md`)** formatados com sumário lateral (TOC) e links internos.
- **Leitor integrado dos 6 Artigos Científicos em PDF** (`eth/paper.pdf`, `vp-vnp/paper.pdf` e `lattices/papers/01..04.pdf`).
- **Explorador Completo** dos **6.556 arquivos** do repositório original em `formal-math/`.

## Estrutura deste repositório

- `index.html` / `formal-math-guia-completo.html` — Portal interativo principal.
- `portal-data/` — 25 chunks JSONP offline com todos os arquivos `.lean` de prova para carregamento sob demanda.
- `formal-math/` — Cópia completa do repositório [`anthropics/formal-math`](https://github.com/anthropics/formal-math) (`3sum-apsp/`, `vp-vnp/`, `zeta23/`, `eth/`, `lattices/`).

## Licença e Atribuição

Todo o conteúdo em `formal-math/` pertence aos respectivos autores (Anthropic e autores dos papers citados) sob a licença **Apache-2.0** — veja [LICENSE](LICENSE) e os arquivos `NOTICE` em cada subprojeto.

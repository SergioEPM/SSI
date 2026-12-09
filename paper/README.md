# Walk2Unlock — Artigo IEEE (LaTeX)

Estrutura modular em `IEEEtran` (`conference`) para o artigo do projeto **Walk2Unlock**, baseada em `../project.md` e `../referencia.md`.

## Estrutura

- `main.tex` — Documento principal (título, autores, resumo, palavras-chave, secções e bibliografia).
- `sections/01_introduction.tex` — Introdução e contribuições.
- `sections/02_related_work.tex` — Estado da arte (gamificação, posicionamento/acelerómetros, WSN/IoT).
- `sections/03_architecture.tex` — Arquitetura em 3 camadas (Wearable, Home Base, Cloud).
- `sections/04_methodology.tex` — Protótipo e metodologia de avaliação (energia, autonomia, precisão, alcance).
- `sections/05_results.tex` — Resultados e tabela comparativa com dispositivos comerciais.
- `sections/06_conclusion.tex` — Conclusão e trabalho futuro.
- `references.bib` — Referências BibTeX iniciais (completar metadados antes da submissão).
- `figures/` — Pasta para figuras (diagramas, fotos do protótipo, gráficos).

## Como usar no Prism / Overleaf

1. Comprimir o conteúdo da pasta `paper/` (ou fazer upload direto dos ficheiros mantendo `sections/` e `figures/`).
2. Definir `main.tex` como documento principal e o compilador como `pdfLaTeX`.

## Compilação local (opcional)

Se tiver o TeX Live ou MiKTeX instalado:

```powershell
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Ou com `latexmk`:

```powershell
cd paper
latexmk -pdf main.tex
```

# Site de cours et sujets de maths

Site statique généré avec [Quarto](https://quarto.org), publié automatiquement sur GitHub Pages à chaque `git push`.

## Structure

```
_quarto.yml                 configuration (menu, thème, maths)
index.qmd                   page d'accueil
cours/terminale/*.qmd       chapitres de Terminale (Markdown + LaTeX)
cours/l2/*.qmd              chapitres de L2
sujets/index.qmd            tableau des sujets (liens vers les PDF)
sujets/<niveau>/<nom>/      sujet.tex et corrige.tex
.github/workflows/          compilation LaTeX + génération + mise en ligne
```

## Ajouter un chapitre de cours

Créer `cours/terminale/mon-chapitre.qmd` avec un en-tête :

```yaml
---
title: "Mon chapitre"
description: "Résumé en une ligne"
order: 2
---
```

Il apparaît automatiquement dans la liste des chapitres.

## Ajouter un sujet

1. Créer `sujets/terminale/mon-sujet/sujet.tex` (et `corrige.tex`).
2. Ajouter une ligne au tableau de `sujets/index.qmd`.
3. `git push` : les PDF sont compilés et le site mis à jour en ~3 minutes.

Attention : tout ce qui est dans le dépôt est public (dépôt public = sources visibles).
Ne pousser un corrigé que quand il peut être publié.

## Prévisualiser en local

```
quarto preview
```

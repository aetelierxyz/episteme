# aetelier-tex

Official LaTeX template for white papers published by [aetelier.xyz](https://aetelier.xyz), Convective Systems, L.L.C.

Based on the Official IEEE Conference Template ([Overleaf](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhncsfqn)), class `IEEEtran` in conference mode. The layout of the IEEE template is kept unchanged; `aetelier.sty` adds the aetelier.xyz banner, first page note, link colors and colophon.

## Files

| File | Role |
|---|---|
| `main.tex` | Template paper with guidance text |
| `aetelier.sty` | aetelier.xyz branding and package set |
| `references.bib` | Sample bibliography, `IEEEtran` style |

## Build

```sh
latexmk -pdf main.tex
```

Requires TeX Live with `IEEEtran`, `tikz` and `hyperref`.

## New paper

```sh
cp -r white-papers/aetelier/aetelier-tex/. white-papers/aetelier/<paper>-v<major>.<minor>/
```

Set in the preamble of `main.tex`:

| Macro | Example |
|---|---|
| `\paperid` | `aetelier-wp-0001` |
| `\paperversion` | `0.1` |
| `\paperdate` | `December 2026` |
| `\paperyear` | `2026` |

Title with `\aeteliertitle{...}`. aetelier.xyz authors use `\aetelieraffiliation{City, Country}{email or ORCID}`. Remove all guidance text, including the red notice, before publishing.

## Published papers

| Folder | Status |
|---|---|
| `convection-v0.1` | Not yet written |

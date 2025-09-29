

<!-- README.md is generated from README.Rmd. Please edit the Rmd file -->

<!--  quarto render README.Rmd --to gfm -->

# Welcome to your thesis

This repository is where all codes and text for your thesis will get
developed and stored. It features the templates to produce your thesis
in <a href="https://quarto.org/" target="_blank">Quarto</a> and the
basic project structure. You are free to use whatever (open source)
language you want to use in your thesis. If you stick with R, you can
use <a href="https://posit.co/products/open-source/rstudio/?sid=1"
target="_blank">RStudio</a> as your IDE. You can also use
<a href="https://posit.co/products/ide/positron/"
target="_blank">Positron</a>, which works well with R projects but also
supports other languages such as Python.

The beauty of Quarto is that it allows to create a fully reproducible
research project from a Quarto document (`.qmd`) to the final output
(usually `.pdf`). For your thesis, a dedicated template makes sure that
the final document fulfills the requirements of a thesis. You do not
need to worry about the in-between steps.

<img src="quarto_flow_current.png" width="350" />

## Requirements

For the package to work properly,
<a href="https://cran.r-project.org/" target="_blank">R</a> (≥ 4.0),
<a href="https://posit.co/download/rstudio-desktop/"
target="_blank">Rstudio</a> (≥ 2024.04.0) or
<a href="https://posit.co/products/ide/positron/"
target="_blank">Positron</a> (≥ 2025.09.0),
<a href="https://quarto.org/docs/get-started/"
target="_blank">Quarto</a> (≥ 1.7) and
<a href="https://quarto.org/docs/output-formats/pdf-engine.html"
target="_blank">LaTeX</a> (e.g. TeX Live or tinytex, but definitely a
distribution that features XeLaTex) need to be installed.

## Setup

The structure for your thesis is the following:

    /Thesis_Folder
    ├── A_Orig
    ├── B_Prog
    │   └── 0setup.R
    ├── C_Temp
    ├── D_Out
    ├── Thesis
    │   └── thesis.qmd
    │   └── FAUThesisTemplate.tex
    ├── references.bib

The general setup is the following:

- Raw data from `A_Orig` is used for data wrangling and estimations
  through scripts in `B_Prog`.

- Intermediate files are stored in `C_Temp` and the final output goes
  into `D_Out` as `.rds` files.

- The Quarto document `thesis.qmd` takes the results from `D_Out` and
  integrates them in the final documents. Using `.rds` files here allows
  for final adjustments. The structure of `thesis.qmd` is such that all
  data needed to compile the final `pdf` file of your thesis will
  automatically be filled in using the `FAUThesisTemplate.tex` template.
  You should not need to change things in `FAUThesisTemplate.tex`.

- `0setup.R` loads all packages needed in the project and defines the
  ggplot2 style.

- Each script in `B_Prog` sources the setup, but does not load any
  additional packages.

- Each script in `B_Prog` starts with a fresh environment and ends with
  an empty environment.

- `references.bib` is your literature database synched from
  <a href="https://www.zotero.org/" target="_blank">Zotero</a>.

> [!NOTE]
>
> ### To Do
>
> After you cloned this repository to your local machine, open the
> `thesis.qmd` document and render it (`cmd + shift + k`). If this
> works, your general setup is fine.

In this repository, there is a full example where tables and figures are
generated and used in the final thesis document. The examples all have
the prefix `z_Example`.

    /Thesis_Folder
    ├── z_Example_A_Orig
    ├── z_Example_B_Prog
    │   └── 0setup.R
    ├── z_Example_C_Temp
    ├── z_Example_D_Out
    ├── z_Example_Thesis
    │   └── example_thesis.qmd
    │   └── FAUThesisTemplate.tex
    ├── zExamplereferences.bib

> [!NOTE]
>
> ### To Do
>
> Open the `example_thesis.qmd` document in the `z_Example_Thesis`
> folder and render it (`cmd + shift + k`). If this works, your general
> setup is fine. Make yourself familiar with the general structure of
> the examples, in particular how the sripts work and how output is
> interated in the document. You should be able to run each of the `.R`
> scripts in isolation.

There are a couple of other files that you do not necessarily need to
touch:

- `air.toml`: Minor changes from the default for the
  [Air](https://posit-dev.github.io/air/) formatter (recommended). It
  takes takes the
  <a href="https://style.tidyverse.org/" target="_blank">default tidyverse
  linter</a> but loosens the line length restriction to 120.
- `.vscode`: Loads “format on save” for Air in Positron or VScode.
- `.lintr`: Minor changes from the default for
  [lintr](https://lintr.r-lib.org/) and
  [styler](https://github.com/r-lib/styler) if you use this formatter
  (if you do not want to use Air). It takes the
  <a href="https://style.tidyverse.org/" target="_blank">default tidyverse
  linter</a> but loosens the line length restriction to 120.
- `.gitignore`: This should just work. More info
  [here](https://git-scm.com/docs/gitignore).
- `ThesisTitle.Rproj`: The `Rproj` file tells RStudio that this is a
  project. Not necessary in Positron.

### YAML headers

The YAML header at the beginning of the `.qmd` document contains
information that is used either by Quarto to render the document or
pasted into the `tex` file from which the final PDF is generated. Most
of the entries are self-explanatory.

- `pdf-engine:` Which LaTeX distribution to use. Everything works fine
  with `XeLaTeX` while other engines have caused problems.
- `cap-location:` While Quarto allows for figure and table captions to
  be at the bottom of the output, the very sensible default here is
  `top` since we have notes to write at the bottom.
- `add-tex:` We do automatically load the most common `TeX` packages in
  the template files. However, if you need something in addition or want
  to input some raw `TeX` in the document preamble, this is the space to
  do it.
- `editor:` Quarto has a `visual` editor that can be helpful. It can
  however also mess around with your code, so the default is `source`.

### References

You can use the <a href="https://pandoc.org/MANUAL.html#citation-syntax"
target="_blank">pandoc syntax</a> for referencing, so `@key` is for text
cites and `[@key]` is for indirect references.
<a href="https://www.zotero.org/" target="_blank">Zotero</a> is well <a
href="https://quarto.org/docs/visual-editor/technical.html#citations-from-zotero"
target="_blank">integrated in Quarto</a>.

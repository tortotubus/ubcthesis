# UBC Thesis Class

Assembled by Jeremy Wong, January 2024.

This repository packages the UBC thesis class in a TeX Directory Structure
inspired layout and keeps a sample thesis in `examples/sample-thesis`.

Please note that it is ultimately your responsibility to ensure that your
thesis conforms to the guidelines published by the Faculty of Graduate and
Postdoctoral Studies.

## Layout

- `tex/latex/ubcthesis/`: generated runtime class files used by LaTeX.
- `source/latex/ubcthesis/`: documented source and installer files.
- `examples/sample-thesis/`: editable sample thesis project.

The generated class files are tracked intentionally so users can compile a
thesis without first running `latex ubcthesis.ins`.

## Using The Sample Thesis

From `examples/sample-thesis`, run:

```sh
latexmk -pdf main.tex
```

The example has its own `.latexmkrc` that adds `../../tex/latex/ubcthesis` to
LaTeX's input path, so the document can keep the normal class declaration:

```tex
\documentclass[masc,oneside]{ubcthesis}
```

The degree option defines the program. Supported options include:

- `phd`: Doctor of Philosophy
- `msc`: Master of Science
- `masc`: Master of Applied Science
- `ma`: Master of Arts
- `meng`: Master of Engineering

## Using As A Submodule

In another thesis project, add this repository as a submodule, for example:

```sh
git submodule add <repo-url> vendor/ubcthesis
```

Then add this to the consuming project's `.latexmkrc`:

```perl
$ENV{'TEXINPUTS'} = './vendor/ubcthesis/tex/latex/ubcthesis//:' . ($ENV{'TEXINPUTS'} || '');
```

The consuming thesis can then use:

```tex
\documentclass[masc,oneside]{ubcthesis}
```

* Quarto+Julia: https://nsiccha.github.io/earlynuts/main
* Quarto+R: https://nsiccha.github.io/anna/epilepsi

Put .qmd after the link to download the qmd file.

## Quarto tricks

### Wrapping code and output in PDF output
A [github discussion](https://github.com/quarto-dev/quarto-cli/discussions/4121),
suggest adding this to the YAML header of the quarto document. It seems to work.

```
---
format:
  pdf:
    keep-tex: true
    include-in-header: 
      text: |
        \usepackage{fvextra}
        \DefineVerbatimEnvironment{Highlighting}{Verbatim}{breaklines,commandchars=\\\{\}}
    include-before-body:
      text: |
        \RecustomVerbatimEnvironment{verbatim}{Verbatim}{
          showspaces = false,
          showtabs = false,
          breaksymbolleft={},
          breaklines
        }
---
```
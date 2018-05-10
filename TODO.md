# Notes

When using an HTML/CSS-to-PDF-engine, --css affects the output. If wkhtmltopdf is used, then the variables margin-left, margin-right, margin-top, margin-bottom, footer-html, header-html and papersize will affect the output.

## CLI commands
> `--list-extensions[=FORMAT]` List supported extensions, one per line, preceded by a + or - indicating whether it is enabled by default in FORMAT. If FORMAT is not specified, defaults for pandoc’s Markdown are given.

--file-scope
Parse each file individually before combining for multifile documents. This will allow footnotes in different files with the same identifiers to work as expected. If this option is set, footnotes and links will not work across files. Reading binary files (docx, odt, epub) implies --file-scope.


## Filters
- https://github.com/jgm/pandocfilters

- Graphviz
  - https://www.graphviz.org/
  - wikipedia: https://en.wikipedia.org/wiki/Graphviz
  - gallery: https://graphviz.gitlab.io/gallery/

- plantuml
  - http://plantuml.com/

#TODO
## Docker image
### CLI completion

> `--bash-completion` Generate a bash completion script. To enable bash completion with pandoc, add this to your .bashrc: `eval "$(pandoc --bash-completion)"`

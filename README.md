# Linguify Documentation - Developing Intelligent Agents

---

## Overview

This is the research [documentation](src/thesis.pdf) for the [Soundsation](https://github.com/Soundsation/pipeline) architecture and pipeline project.

## Development

### Bibliogrpahy and Citations

#### Unused or Missing

To identify unused or missing citations in your LaTeX project, you can use [`checkcites`](https://ctan.org/pkg/checkcites).

1. Compile your LaTeX document (e.g., with `pdflatex` or `latexmk`) to generate the `.aux` file.
2. Run `checkcites` with the `.aux` file:

```bash
checkcites src/thesis.aux
```

#### Similarity and Duplicates

To check for very similar titles across multiple `.bib` files, use this feature from [Codeflux](https://github.com/josephchay/codeflux.git) Execute this script:

```bash
pip install git+https://github.com/josephchay/codeflux.git
codeflux src/bibliography -bd
```

By default the `similarity_threshold` is minimum of 0.9, you can customize it like this:

```bash
pip install git+https://github.com/josephchay/codeflux.git
codeflux src/bibliography -bd -st 0.8
```

The script will print pairs of entries with very similar titles (similarity > 0.9), along with their similarity score.

### LaTeX Auxiliary File Cleanup Command

To remove common LaTeX auxiliary and temporary files generated during the compilation process, use the following command:

```bash
cd src
rm -f *.aux *.blg *.log *.out *.toc *.lof *.lot *.mtc* *.mlt* *.mlf*
```

This command deletes:

1. General auxiliary files: `.aux`, `.log`, `.toc`, `.lof`, `.lot`, `.out`
2. Numbered metadata files: `.mtc1`, `.mlt2`, `.mlf3`, etc., matched using wildcard patterns

> [!Note]
> The `-f` flag forces deletion and suppresses warnings or errors when files do not exist. Use this option with care, especially in directories
> where critical files may share similar naming patterns.

If you only want to match extensions with numeric suffixes (like `.mtc1`, not `.mtcX`), you can be more specific:

```bash
cd src
rm -f _.aux _.blg _.log _.out _.toc _.lof _.lot _.mtc[0-9]_ _.mlt[0-9]_ _.mlf[0-9]_
```

### PDF Bugs

Sometimes even after compiling the PDF, you may find that the PDF is not generated correctly. 
Try deleting the pdf file and its `synctex.gz` file, and then recompile the document.

# LaTeX Automation Script

`compile_latex.sh` is a Linux shell script that runs all the steps needed to compile a complex LaTeX document, such as the Tufte-style book included here as an example. There is also a Perl version for testing, or for systems that compile only through `.pl` scripts.

## Overview

A LaTeX document often needs several passes of `pdflatex`, `bibtex`, and `makeindex` before these parts are correct:
-   Bibliographies and citations.
-   The table of contents, list of figures, and list of tables.
-   Cross-references and page numbers.
-   Indices.

`compile_latex.sh` runs the 5 steps (three `pdflatex` passes, `bibtex`, and `makeindex`) with one command. It uses "non-stop mode", so the run doesn't hang on minor warnings or formatting errors.

## Requirements

-   Linux (Ubuntu/Debian recommended).
-   TeX Live or a similar LaTeX distribution.
-   `pdflatex`, `bibtex`, and `makeindex` available in your PATH.

## How to use it from the command line

1.  Make the script executable, if it is not already:
    ```bash
    chmod +x compile_latex.sh
    ```

2.  Run the script with your `.tex` file as the argument. You can use the Bash or Perl version:
    ```bash
    # Bash version
    ./compile_latex.sh hello.tex

    # Perl version
    ./compile_latex.pl hello.tex
    ```

3.  The script then does the following:
    -   It changes to the file's directory, which avoids LaTeX's security restrictions on absolute paths.
    -   It runs `pdflatex` three times, with `-shell-escape` on for packages that may need it. After the first run it also runs `bibtex` when the document has citations, and `makeindex` when it has an index.
    -   It opens the resulting PDF.

## Included example

The repository includes `hello.tex`, the sample book from the tufte-latex package (The Tufte-LaTeX Developers, Apache License 2.0). It uses:
-   The `tufte-book` document class.
-   Citations and bibliography entries.
-   An index and cross-references.
-   Margin figures and full-width environments.

The sample book's figures and bibliography file are not included, so it compiles with empty frames or gaps in place of the figures and without a reference list. Use it to see the script run every step.

---

## The Perl script: compile_latex.pl

This script does the same steps as the shell script, for systems without Bash. It uses Perl's
Cwd and File::Basename modules for platform-independent path handling. Before it runs `bibtex`
and `makeindex`, it reads the .aux file to check for citations and looks for an .idx file. Like
the Bash version, it changes to the file's directory so that TeX Live can write its output files.

Example:

```bash
./compile_latex.pl /path/to/hello.tex
```

## Author

**Eric A. Booth**
- 🏛️ Sr Researcher, Texas 2036
- 📧 [eric.a.booth@gmail.com](mailto:eric.a.booth@gmail.com)
- 🌐 [www.eric-booth.com](http://www.eric-booth.com)
- 💼 [GitHub Profile](https://github.com/ericabooth)

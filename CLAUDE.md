# Project Rules

## Auto Commit and Push

After every single change to any file in this project, immediately commit and push to origin. Do not batch changes — each change gets its own commit and push.

## Compile Command

When the user types "compile", run `pdflatex -interaction=nonstopmode resume.tex` and move the auxiliary files (`.aux`, `.log`, `.out`) into the `build/` folder.

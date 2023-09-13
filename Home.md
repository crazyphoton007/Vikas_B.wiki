Run renv::consent(TRUE)
  

renv: Project Environments for R

Welcome to renv! It looks like this is your first time using renv.
This is a one-time message, briefly describing some of renv's functionality.

renv will write to files within the active project folder, including:

  - A folder 'renv' in the project directory, and
  - A lockfile called 'renv.lock' in the project directory.

In particular, projects using renv will normally use a private, per-project
R library, in which new packages will be installed. This project library is
isolated from other R libraries on your system.

In addition, renv will update files within your project directory, including:

  - .gitignore
  - .Rbuildignore
  - .Rprofile

Finally, renv maintains a local cache of data on the filesystem, located at:

  - "~/.cache/R/renv"

This path can be customized: please see the documentation in `?renv::paths`.

Please read the introduction vignette with `vignette("renv")` for more information.
You can browse the package documentation online at [https://rstudio.github.io/renv/.](https://rstudio.github.io/renv/)
- "~/.cache/R/renv" has been created.
Error: Error: This project does not contain a lockfile.
Have you called `snapshot()` yet?
Execution halted
Traceback (most recent calls last):
5: renv::restore()
4: lockfile %||% renv_lockfile_load(project = project, strict = TRUE)
3: renv_lockfile_load(project = project, strict = TRUE)
2: abort(c("This project does not contain a lockfile.", i = "Have you called `snapshot()` yet?"))
1: stop(fallback)
Error: Process completed with exit code 1.
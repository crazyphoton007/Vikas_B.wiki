Run Rscript .github/scripts/deploy.R
  
Error in `rsconnect::addServer()`:
! `url` does not appear to be a Posit Connect server.
Backtrace:
    ▆
 1. └─rsconnect::addServer(url = "https://rsconnect-prod.science-at-scale.io/", name = "rsconnect.prod.science-at-scale.io")
 2.   └─cli::cli_abort("{.arg url} does not appear to be a Posit Connect server.")
 3.     └─rlang::abort(...)
Execution halted
Error: Process completed with exit code 1.
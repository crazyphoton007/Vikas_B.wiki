Run Rscript .github/scripts/deploy.R
  
Error in `rsconnect::addServer()`:
! `url` does not appear to be a Posit Connect server.
Backtrace:
    ▆
 1. └─rsconnect::addServer(...)
 2.   └─cli::cli_abort("{.arg url} does not appear to be a Posit Connect server.")
 3.     └─rlang::abort(...)
Execution halted
Error: Process completed with exit code 1.
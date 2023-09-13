Run Rscript .github/scripts/deploy.R
Error in `findServer()`:
! Can't find `server` with name
  "https://rsconnect-prod.science-at-scale.io/connect".
ℹ Known servers are "shinyapps.io" and "posit.cloud".
Backtrace:
    ▆
 1. └─rsconnect::connectApiUser(...)
 2.   └─rsconnect:::findServer(server)
 3.     └─cli::cli_abort(...)
 4.       └─rlang::abort(...)
Execution halted
Error: Process completed with exit code 1.
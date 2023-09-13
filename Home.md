Error in `rsconnect::writeManifest()`:
! No content to deploy.
✖ `appDir` is empty.
Backtrace:
    ▆
 1. └─rsconnect::writeManifest(appDir = "/mnt/CFP_4.6.X")
 2.   └─rsconnect::listDeploymentFiles(appDir, appFiles = appFiles, appFileManifest = appFileManifest)
 3.     └─rsconnect (local) no_content("{.arg appDir} is empty.")
 4.       └─cli::cli_abort(c("No content to deploy.", x = message), call = error_call)
 5.         └─rlang::abort(...)
Execution halted
Error: Process completed with exit code 1.
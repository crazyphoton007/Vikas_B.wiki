Run Rscript .github/scripts/deploy.R
  Rscript .github/scripts/deploy.R
  shell: /usr/bin/bash -e {0}
  env:
    R_LIBS_USER: /home/runner/work/_temp/Library
    TZ: UTC
    _R_CHECK_SYSTEM_CLOCK_: FALSE
    NOT_CRAN: true
    GITHUBCONNECT_API_KEY: ***
    AWS_ACCESS_KEY_ID: ***
    AWS_SECRET_ACCESS_KEY: ***
    AWS_DEFAULT_REGION: us-east-1
  
Error in rsconnect::connectApiUser(key = Sys.getenv("RSCONNECTAPI")) : 
  unused argument (key = Sys.getenv("RSCONNECTAPI"))
Execution halted
Error: Process completed with exit code 1.
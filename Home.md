Run Rscript /mnt/CFP_4.6.X/.github/scripts/deploy.R
  Rscript /mnt/CFP_4.6.X/.github/scripts/deploy.R
  shell: /usr/bin/bash -e {0}
  env:
    APP_NAME: CFP_X_test
    APP_DIR: .
    EMAIL_ID: vikasdeep.shukla.ext@bayer.com
    CONNECT_SERVER: ***
    CONNECT_API_KEY: ***
    AWS_ACCESS_KEY: 
    AWS_SECRET_KEY: 
    AWS_DEFAULT_REGION: ***
    R_LIBS_USER: /home/runner/work/_temp/Library
    TZ: UTC
    _R_CHECK_SYSTEM_CLOCK_: FALSE
    NOT_CRAN: true
Fatal error: cannot open file '/mnt/CFP_4.6.X/.github/scripts/deploy.R': No such file or directory
Error: Process completed with exit code [2](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6168410019/job/16740853776#step:6:2).
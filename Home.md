Run Rscript -e "source('deploy.R')"
  Rscript -e "source('deploy.R')"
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
Error in file(filename, "r", encoding = encoding) : 
  cannot open the connection
Calls: source -> file
In addition: Warning message:
In file(filename, "r", encoding = encoding) :
  cannot open file 'deploy.R': No such file or directory
Execution halted
Error: Process completed with exit code 1.
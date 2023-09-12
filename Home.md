name: Deploy RShiny App to rsconnect

on: push

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repo
      uses: actions/checkout@v2

    - name: Set up R
      uses: r-lib/actions/setup-r@v2
      with:
        r-version: '4.0.3'

    - name: Install system dependencies
      run: sudo apt-get install -y libcurl4-openssl-dev

    - name: Install dependencies
      run: |
        Rscript -e "install.packages('remotes', dependencies = NA)"
        Rscript -e "remotes::install_deps(dependencies = NA)"
        
    - name: Install additional R packages
      run: |
        Rscript -e "install.packages(c('rsconnect', 'ellipsis', 'httr', 'here', 'tidyverse', 'rlang', 'stringr', 'dplyr', 'tidyr', 'data.table', 'reactable', 'aws.s3', 'shiny', 'DT'), dependencies = NA)"

    - name: Deploy to rsconnect
      env:
        RSCONNECTAPI: ${{ secrets.RSCONNECTAPI }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_DEFAULT_REGION: 'us-east-1' 
      run: Rscript .github/scripts/deploy.R






if(!requireNamespace("rsconnect", quietly = TRUE)) {
  
  install.packages("rsconnect")
  
}

library(rsconnect)


rsconnect::connectUser(
  api_key = Sys.getenv("RSCONNECTAPI")
)

deployApp(
  
  appDir = "/mnt/CFP_4.6.X",
  appName = "CFP_X_test"
)

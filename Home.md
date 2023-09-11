name: Deploy RShiny App

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Check out repository code
      uses: actions/checkout@v2

    - name: Set up R environment
      uses: r-lib/actions/setup-r@v2
      with:
        r-version: '4.0.3' 

    - name: Install system dependencies
      run: |
        sudo apt-get install -y libcurl4-openssl-dev libssl-dev libxml2-dev libsodium-dev

    - name: Install R packages
      run: Rscript -e "install.packages(c('remotes', 'rsconnect', 'ellipsis', 'httr', 'here', 'tidyverse', 'rlang', 'stringr', 'dplyr', 'tidyr', 'data.table', 'reactable', 'aws.s3', 'shiny', 'DT'), dependencies = TRUE)"

    - name: Deploy to RStudio Connect
      env:
        GITHUBCONNECT: ${{ secrets.GITHUBCONNECT }}
      run: Rscript .github/scripts/deploy.R

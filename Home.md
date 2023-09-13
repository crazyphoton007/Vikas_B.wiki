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
        CONNECT_API_KEY: ${{ secrets.CONNECT_API_KEY }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_DEFAULT_REGION: 'us-east-1' 
      run: Rscript .github/scripts/deploy.R





on:
  push:
    branches:
      - main

name: deploy-to-connect

jobs:
  deploy-to-connect:
    runs-on: ubuntu-latest
    env:
      APP_NAME: "CFP_X_test"
      APP_DIR: "/mnt/CFP_4.6.X"
      EMAIL_ID: "vikasdeep.shukla.ext@bayer.com"
      CONNECT_SERVER: ${{ secrets.CONNECT_SERVER }}
      CONNECT_API_KEY: ${{ secrets.CONNECT_API_KEY }}
      AWS_ACCESS_KEY: ${{ secrets.AWS_ACCESS_KEY }}
      AWS_SECRET_KEY: ${{ secrets.AWS_SECRET_KEY }}
      AWS_DEFAULT_REGION: ${{ secrets.AWS_DEFAULT_REGION }}
    steps:
      - uses: actions/checkout@v2

      - uses: r-lib/actions/setup-r@v2


      - name: Install shinytest dependencies
        run: |
          shinytest::installDependencies()
        shell: Rscript {0}

      - name: Run shinytest tests
        run: |
          shinytest::testApp("${{ env.APP_DIR }}")
        shell: Rscript {0}

      - name: Generate manifest.json
        run: |
          rsconnect::writeManifest(appDir = "${{ env.APP_DIR }}")
        shell: Rscript {0}

      - name: Deploy to RStudio Connect
        run: |
          source('deploy.R')
        shell: Rscript {0}

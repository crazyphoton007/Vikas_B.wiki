name: deploy-to-connect

on:
  push:
    branches:
      - main

jobs:
  deploy-to-connect:
    runs-on: ubuntu-latest
    env:
      APP_NAME: "CFP_X_test"
      APP_DIR: "."
      EMAIL_ID: "vikasdeep.shukla.ext@bayer.com"
      CONNECT_SERVER: ${{ secrets.CONNECT_SERVER }}
      CONNECT_API_KEY: ${{ secrets.CONNECT_API_KEY }}
      AWS_ACCESS_KEY: ${{ secrets.AWS_ACCESS_KEY }}
      AWS_SECRET_KEY: ${{ secrets.AWS_SECRET_KEY }}
      AWS_DEFAULT_REGION: ${{ secrets.AWS_DEFAULT_REGION }}
      
    steps:
      - uses: actions/checkout@v2

      - name: Setup R Environment
        uses: r-lib/actions/setup-r@v2
      
      - name: Install System Dependencies
        run: sudo apt-get install -y libcurl4-openssl-dev

      - name: Install R Packages
        run: |
          Rscript -e "install.packages(c('rsconnect', 'ellipsis', 'httr', 'here', 'tidyverse', 'rlang', 'stringr', 'dplyr', 'tidyr', 'data.table', 'reactable', 'aws.s3', 'shiny', 'DT'), dependencies = NA)"

      - name: Deploy to RStudio Connect
        run: |
          Rscript /mnt/CFP_4.6.X/.github/scripts/deploy.R

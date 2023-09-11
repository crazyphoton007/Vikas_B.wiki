name: Deploy RShiny App to RSConnect

on:
  push:
    branches:
      - main  # or whichever branch you want to trigger the deployment

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up R
        uses: r-lib/actions/setup-r@v2
        with:
          r-version: 4.0.3

      - name: Install system dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y libcurl4-openssl-dev libssl-dev libxml2-dev

      - name: Install R packages
        run: |
          install.packages(c("remotes", "rsconnect", "ellipsis", "httr", "here", "tidyverse", "rlang", "stringr", "dplyr", "tidyr", "data.table", "reactable", "aws.s3", "shiny", "DT"), dependencies = TRUE)

      - name: Deploy to RSConnect
        run: Rscript .github/scripts/deploy.R
        env:
          RSCONNECT_ACCOUNT_NAME: GITHUBCONNECT
          RSCONNECT_API_KEY: ${{ secrets.RSCONNECT_API_KEY }}
          RSCONNECT_SERVER: 'https://your-rsconnect-server-url' # Replace with your actual RSConnect server URL

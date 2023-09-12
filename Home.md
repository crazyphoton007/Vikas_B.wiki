name: Deploy R App

on:
  push:
    branches:
      - main # or whichever branch you want this action to run on

jobs:
  deploy_job:
    runs-on: ubuntu-latest

    env:
      CONNECT_API_KEY: ${{ secrets.CONNECT_API_KEY }}
      CONNECT_SERVER: ${{ secrets.CONNECT_SERVER }}

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up R environment
      uses: r-lib/actions/setup-r@v1

    - name: Install dependencies
      run: |
        install.packages("httr")

    - name: Run deploy.R
      run: Rscript .github/scripts/deploy.R

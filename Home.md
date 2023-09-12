name: Deploy to Posit Connect

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up R
      uses: r-lib/actions/setup-r@v1

    - name: Install dependencies
      run: |
        install.packages("httr")

    - name: Deploy to Posit Connect
      run: Rscript .github/scripts/deploy.R
      env:
        CONNECT_API_KEY: ${{ secrets.CONNECT_API_KEY }}


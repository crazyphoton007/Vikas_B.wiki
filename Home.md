name: Deploy RShiny App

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

    - name: Setup R
      uses: r-lib/actions/setup-r@v2
      with:
        r-version: '4.0.3'

    - name: Install dependencies
      run: |
        sudo apt-get install -y libssl-dev libcurl4-openssl-dev libxml2-dev libsodium-dev
        Rscript -e "install.packages(c('remotes', 'rsconnect'))"
        Rscript -e "remotes::install_deps(dependencies = TRUE)"

    - name: Deploy app to rsconnect
      env:
        RSCONNECT_API_KEY: ${{ secrets.GITHUBCONNECT }}
      run: Rscript .github/scripts/deploy.R





name: Rshiny CI/CD

on:
  push:
    branches:
      - main # or your default branch

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Setup R
      uses: r-lib/actions/setup-r@v2

    - name: Check R library paths
      run: Rscript -e "print(.libPaths())"

    - name: Install system libraries
      run: |
        sudo apt-get update
        sudo apt-get install -y libcurl4-openssl-dev libssl-dev libxml2-dev libicu-dev libpq-dev libsodium-dev

    - name: Install R packages
      run: |
        install.packages("remotes")
        remotes::install_cran("rsconnect")

    - name: Run deployment script
      run: Rscript .github/scripts/deploy.R
      env:
        GITHUB_PAT: ${{ secrets.GITHUB_PAT }}
        RSCONNECT_API_KEY: ${{ secrets.GITHUBCONNECT }}

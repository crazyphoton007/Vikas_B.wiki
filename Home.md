name: Deploy to RStudio Connect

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
      
    - name: Install system dependencies
      run: sudo apt-get install -y libsodium-dev

    - name: Install R packages
      run: Rscript -e "install.packages('rsconnect')"

    - name: Deploy to RStudio Connect
      run: Rscript .github/scripts/deploy.R
      env:
        RSCONNECT_API: ${{ secrets.GITHUBCONNECT }}

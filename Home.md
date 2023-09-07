name: Deploy RShiny App to RStudio Connect

on:
  push:
    branches:
      - master


jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Setup R
      uses: r-lib/actions/setup-r@v1

    - name: Install dependencies
      run: |
        Rscript -e 'install.packages("rsconnect", repos = "https://cloud.r-project.org/")'

    - name: Deploy to RStudio Connect
      run: |
        Rscript -e '
          library(rsconnect);
          rsconnect::setAccountInfo(name="<YOUR_NAME>", token="<YOUR_API_TOKEN>", secret="<YOUR_API_SECRET>");
          rsconnect::deployApp(appDir = ".", appName = "<YOUR_APP_NAME>", account = "<YOUR_NAME>");
        '
      env:
        YOUR_API_TOKEN: ${{ secrets.YOUR_API_TOKEN }}
        YOUR_API_SECRET: ${{ secrets.YOUR_API_SECRET }}

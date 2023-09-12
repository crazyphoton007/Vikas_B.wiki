library(httr)

# Environment variables
connectServer <- Sys.getenv("CONNECT_SERVER")
apiKey <- Sys.getenv("RSCONNECTAPI")

# Make the GET request
result <- GET(paste0(connectServer, '__api__/v1/content'),
              add_headers(Authorization = paste("Key", apiKey)))

# Check the result status code
if (result$status_code == 200) {
  cat("Successfully connected to RStudio Connect API!\n")
} else {
  cat("Failed to connect to RStudio Connect API with status code:", result$status_code, "\n")
}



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

    - name: Install dependencies
      run: |
        Rscript -e "install.packages('remotes', dependencies = NA)"
        Rscript -e "remotes::install_deps(dependencies = NA)"

    - name: Install additional R packages
      run: |
        Rscript -e "install.packages(c('rsconnect', 'httr'), dependencies = NA)"

    - name: Deploy to rsconnect
      env:
        CONNECT_SERVER: 'https://rsconnect-prod.science-at-scale.io'
        RSCONNECTAPI: ${{ secrets.RSCONNECTAPI }}
      run: Rscript .github/scripts/deploy.R

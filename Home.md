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
        CONNECT_SERVER: ${{ secrets.CONNECT_SERVER }} # Add this lin
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_DEFAULT_REGION: 'us-east-1' 
      run: Rscript .github/scripts/deploy.R







if (!require(httr)) {
  install.packages("httr", dependencies = TRUE)
}
library(httr)
library(rsconnect)

# Get environment variables
connectServer <- Sys.getenv("CONNECT_SERVER")
apiKey <- Sys.getenv("CONNECT_API_KEY")

# Ensure they are not empty
if (connectServer == "" || apiKey == "") {
  stop("API key or server URL is missing!")
}

# Make the API request
result <- GET(
  url = paste0(connectServer, '__api__/v1/content'),
  add_headers(Authorization = paste("Key", apiKey))
)

# Check the response
if (http_status(result)$category == "Success") {
  print(content(result))
} else {
  print(http_status(result)$message)
  print(content(result, "text")) 
  stop("Failed to retrieve content!")
}




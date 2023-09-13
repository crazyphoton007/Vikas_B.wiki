library(httr)
library(rsconnect)

# Ensure the required package is installed and loaded
if (!require(httr)) {
  install.packages("httr", dependencies = TRUE)
}
library(httr)

# Constants
BASE_URL <- "https://rsconnect-prod.science-at-scale.io/__api__"
API_KEY <- "ecAvc30knPUjCnjhh9WkepfYKS8QPKYv" 
EMAIL_ID <- "vikasdeep.shukla.ext@bayer.com" # Directly specify the email ID here
HEADERS <- add_headers(Authorization = paste("Key", API_KEY))

# Deploy to Rsconnect
deploy_response <- POST(paste0(BASE_URL, "/deploy"), HEADERS, body = list(
  app_dir = "/mnt/CFP_4.6.X",
  app_name = "CFP_X_test",
  email = EMAIL_ID # Using the hardcoded email ID
))

# Check deployment response
if (http_status(deploy_response)$category != "Success") {
  cat("Status Code:", http_status(deploy_response)$status, "\n")
  stop("Deployment failed: ", content(deploy_response, "text"))
} else {
  cat("Deployment succeeded.\n")
  # Print the full response for inspection
  print(content(deploy_response))
}

connectServer <- Sys.getenv("CONNECT_SERVER")
apiKey <- Sys.getenv("CONNECT_API_KEY")

result <- GET(paste0(connectServer, '__api__/v1/content'),
              add_headers(Authorization = paste("Key", apiKey)))

print(content(result))



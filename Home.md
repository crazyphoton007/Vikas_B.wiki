library(httr)
library(rsconnect)

# Environment Variables
BASE_URL <- Sys.getenv("RSCONNECT_URL")
API_KEY <- Sys.getenv("RSCONNECT_APIKEY")
EMAIL_ID <- "vikasdeep.shukla.ext@bayer.com"
HEADERS <- add_headers(Authorization = paste("Key", API_KEY))

# Deploy to Rsconnect
deploy_response <- POST(paste0(BASE_URL, "/deploy"), HEADERS, body = list(
  app_dir = Sys.getenv("APP_DIR"),
  app_name = Sys.getenv("APP_NAME"),
  email = EMAIL_ID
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

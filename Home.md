library(httr)
library(rsconnect)

# Environment Variables
BASE_URL <- Sys.getenv("CONNECT_SERVER")
API_KEY <- Sys.getenv("CONNECT_API_KEY")
ACCOUNT_NAME <- Sys.getenv("ACCOUNT_NAME")  # Ensure this is set in your GitHub Actions
EMAIL_ID <- "vikasdeep.shukla.ext@bayer.com"
HEADERS <- add_headers(Authorization = paste("Key", API_KEY))

# Connect to RStudio Connect server
rsconnect::connectApiUser(
  server = BASE_URL,
  account = ACCOUNT_NAME,
  apiKey = API_KEY
)

# Print the constructed URL (for debugging)
cat("Deployment URL:", paste0(BASE_URL, "/deploy"), "\n")

# Deploy to Rsconnect
deploy_response <- POST(paste0(BASE_URL, "/deploy"), HEADERS, body = list(
  app_dir = Sys.getenv("APP_DIR"),
  app_name = Sys.getenv("APP_NAME"),
  email = EMAIL_ID
))

# Print request details (excluding sensitive data for security)
cat("Request Details:\n")
print(list(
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

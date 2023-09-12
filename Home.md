library(httr)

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
  print(content(result, "text")) # print the result as text for debugging
  stop("Failed to retrieve content!")
}

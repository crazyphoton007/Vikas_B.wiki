library(rsconnect)

# Get environment variables
connectServer <- Sys.getenv("CONNECT_SERVER")
apiKey <- Sys.getenv("CONNECT_API_KEY")

# Ensure they are not empty
if (connectServer == "" || apiKey == "") {
  stop("API key or server URL is missing!")
}

# Set Server Information
rsconnect::setConnectInfo(
  host = connectServer,
  apiKey = apiKey,
  protocol = "https"
)

# Deploy the application
rsconnect::deployApp(
  appDir = ".", 
  appName = "YourAppNameHere", # Replace with your desired app name
  account = "YourAccountNameHere" # Replace with your RStudio Connect account name
)

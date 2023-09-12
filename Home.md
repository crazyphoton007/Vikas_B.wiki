library(rsconnect)

# Add the server
rsconnect::addServer(url = "https://connect.my-company.io/__api__", name = "connect.my-company.io")

# Connect using API
rsconnect::connectApiUser(account = "jeff.keller@my-company.com", server = "connect.my-company.io", apiKey = Sys.getenv("RSCONNECTAPI"))

# Deploy the app
deployApp(
    appDir = "/mnt/CFP_4.6.X",
    appName = "CFP_X_test"
)

https://rsconnect-prod.science-at-scale.io/connect/#/content/listing?filter=min_role:viewer&filter=content_type:all&view_type=compact

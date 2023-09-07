# New Deployment Code
  observeEvent(input$btnDeploy, {
    # Set your AWS environment variables
    Sys.setenv(AWS_ACCESS_KEY_ID = "YOUR_AWS_ACCESS_KEY_ID")
    Sys.setenv(AWS_DEFAULT_REGION = "YOUR_AWS_DEFAULT_REGION")
    Sys.setenv(AWS_SECRET_ACCESS_KEY = "YOUR_AWS_SECRET_ACCESS_KEY")
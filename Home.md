# install.packages("shiny")
# install.packages("rsconnect") # Ensure rsconnect package is installed
library(shiny)
library(rsconnect)

ui <- fluidPage(
  titlePanel("GitOps via RShiny in Domino"),
  
  sidebarLayout(
    sidebarPanel(
      selectInput("file_selector", "Choose File:", choices = list.files("/mnt/Myproject")),
      textInput("commitMessage", "Commit Message", ""),
      actionButton("btnAdd", "Add"),
      actionButton("btnCommit", "Commit"),
      actionButton("btnPush", "Push"),
      hr(), # Adding a horizontal line for visual separation
      actionButton("deployBtn", "Deploy to RStudio Connect") # Deployment button
    ),
    mainPanel(
      textOutput("operationFeedback")
    )
  )
)

server <- function(input, output) {
  
  setwd("/mnt/Myproject")
  
  # ... [Other observeEvent blocks remain unchanged]

  observeEvent(input$deployBtn, {
    # Set the AWS environment variables
    Sys.setenv(AWS_ACCESS_KEY_ID = "YOUR_AWS_ACCESS_KEY_ID")
    Sys.setenv(AWS_DEFAULT_REGION = "YOUR_AWS_DEFAULT_REGION")
    Sys.setenv(AWS_SECRET_ACCESS_KEY = "YOUR_AWS_SECRET_ACCESS_KEY")

    # Deployment logic
    library(rsconnect)
    rsconnect::setAccountInfo(name="<YOUR_NAME>", token="<YOUR_API_TOKEN>", secret="<YOUR_API_SECRET>")
    deployOutput <- rsconnect::deployApp(appDir = ".", appName = "<YOUR_APP_NAME>", account = "<YOUR_NAME>")
    
    if ("error" %in% tolower(deployOutput)) {
      output$operationFeedback <- renderText(paste("Error during deployment:", deployOutput))
    } else {
      output$operationFeedback <- renderText("Deployed to RStudio Connect!")
    }
  })

}

shinyApp(ui = ui, server = server)

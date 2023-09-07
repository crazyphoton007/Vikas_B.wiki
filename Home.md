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
  
  observeEvent(input$btnAdd, {
    # Logic for Git Add
    gitAddOutput <- system(paste0("git add ", input$file_selector), intern = TRUE)
    # ... (rest remains unchanged)

  # ... (rest of your server logic)

  observeEvent(input$deployBtn, {
    # Deployment logic
    library(rsconnect)
    rsconnect::setAccountInfo(name="<YOUR_NAME>", token="<YOUR_API_TOKEN>", secret="<YOUR_API_SECRET>")
    deployOutput <- rsconnect::deployApp(appDir = ".", appName = "<YOUR_APP_NAME>", account = "<YOUR_NAME>")
    output$operationFeedback <- renderText("Deployed to RStudio Connect!")
  })

}

shinyApp(ui = ui, server = server)

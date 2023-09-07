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
    
    if ("error" %in% tolower(gitAddOutput)) {
      output$operationFeedback <- renderText(paste("Error adding file:", gitAddOutput))
    } else {
      output$operationFeedback <- renderText(paste(input$file_selector, "added to staging."))
    }
  })
  
  observeEvent(input$btnCommit, {
    # Logic for Git Commit
    if (nchar(input$commitMessage) > 0) {
      gitCommitOutput <- system(paste0("git commit -m '", input$commitMessage, "'"), intern = TRUE)
      
      if ("nothing to commit, working tree clean" %in% gitCommitOutput) {
        output$operationFeedback <- renderText("Nothing to commit. Your working tree is clean.")
      } else if ("error" %in% tolower(gitCommitOutput)) {
        output$operationFeedback <- renderText(paste("Error during commit:", gitCommitOutput))
      } else {
        output$operationFeedback <- renderText("Commit successful!")
      }
    } else {
      output$operationFeedback <- renderText("Please provide a commit message.")
    }
  })
  
  observeEvent(input$btnPush, {
    # Logic for Git Push
    gitPushOutput <- system("git push origin main", intern = TRUE)
    
    if ("error" %in% tolower(gitPushOutput)) {
      output$operationFeedback <- renderText(paste("Error pushing to repository:", gitPushOutput))
    } else {
      output$operationFeedback <- renderText("Pushed to repository!")
    }
  })

  observeEvent(input$deployBtn, {
    # Deployment logic
    library(rsconnect)
    rsconnect::setAccountInfo(name="<YOUR_NAME>", token="<YOUR_API_TOKEN>", secret="<YOUR_API_SECRET>")
    deployOutput <- rsconnect::deployApp(appDir = ".", appName = "<YOUR_APP_NAME>", account = "<YOUR_NAME>")
    
    # This will only display a success message, add error handling for better user feedback
    output$operationFeedback <- renderText("Deployed to RStudio Connect!")
  })

}

shinyApp(ui = ui, server = server)

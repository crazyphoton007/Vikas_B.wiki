# install.packages("shiny")
library(shiny)


ui <- fluidPage(
  titlePanel("GitOps via RShiny in Domino"),
  
  sidebarLayout(
    sidebarPanel(
      selectInput("file_selector", "Choose File:", choices = list.files("/mnt/Myproject")),
      textInput("commitMessage", "Commit Message", ""),
      actionButton("btnAdd", "Add"),
      actionButton("btnCommit", "Commit"),
      actionButton("btnPush", "Push")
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
    gitAddOutput <- system("git add <path-to-file>", intern = TRUE) # Replace <path-to-file> with actual path
    if ("error" %in% tolower(gitAddOutput)) {
      output$operationFeedback <- renderText("Error adding files! Check if the paths are correct.")
    } else {
      output$operationFeedback <- renderText("Files added successfully!")
    }
  })
  
  observeEvent(input$btnCommit, {
    # Logic for Git Commit
    gitCommitOutput <- system(paste0("git commit -m '", input$commitMessage, "'"), intern = TRUE)
    if ("nothing to commit, working tree clean" %in% gitCommitOutput) {
      output$operationFeedback <- renderText("Nothing to commit. Your working tree is clean.")
    } else if ("error" %in% tolower(gitCommitOutput)) {
      output$operationFeedback <- renderText("Error during commit!")
    } else {
      output$operationFeedback <- renderText("Commit successful!")
    }
  })
  
  observeEvent(input$btnPush, {
    # Check if local repo is behind the remote
    gitStatusOutput <- system("git status", intern = TRUE)
    if ("Your branch is behind" %in% gitStatusOutput) {
      output$operationFeedback <- renderText("Error pushing! Your branch is behind the remote. Pull changes first.")
    } else {
      # Logic for Git Push
      gitPushOutput <- system("git push origin master", intern = TRUE) # Pushes to the master branch by default
      if ("error" %in% tolower(gitPushOutput)) {
        output$operationFeedback <- renderText("Error pushing to repository!")
      } else {
        output$operationFeedback <- renderText("Pushed to repository!")
      }
    }
  })
}

shinyApp(ui = ui, server = server)
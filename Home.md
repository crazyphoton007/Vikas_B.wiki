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
}


shinyApp(ui = ui, server = server)
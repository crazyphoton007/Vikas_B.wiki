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
  observeEvent(input$git_action, {
    # Use the filepath from selectInput directly
    file_path <- input$file_selector
    
    # Add file to git
    system(paste0("git add ", file_path))
    
    # Commit with user message
    system(paste0("git commit -m '", input$commit_message, "'"))
    
    # Push to remote (assuming you're pushing to the 'main' branch)
    result <- system("git push origin main", intern = TRUE)
    
    output$git_result <- renderText({
      result
    })
  })
}

shinyApp(ui = ui, server = server)
}

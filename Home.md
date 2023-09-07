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

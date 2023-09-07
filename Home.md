ui <- fluidPage(
    titlePanel("Git Operations Automation"),
    
    sidebarLayout(
        sidebarPanel(
            fileInput('files', 'Select files:', multiple = TRUE),
            textInput("commitMessage", "Commit Message:", value = ""),
            actionButton("executeGit", "Execute Git Operations")
        ),
        
        mainPanel(
            verbatimTextOutput("output")
        )
    )
)

server <- function(input, output) {
    observeEvent(input$executeGit, {
        tryCatch({
            # Git Add Operation
            files <- paste(input$files$datapath, collapse=" ")
            system(paste("git add", files))
            
            # Git Commit Operation
            commit_message <- input$commitMessage
            system(paste("git commit -m '", commit_message, "'"))
            
            # Git Push Operation
            system("git push origin master")
            
            output$output <- renderText("Git operations executed successfully!")
        }, error = function(e) {
            output$output <- renderText(paste("Error:", e$message))
        })
    })
}

shinyApp(ui = ui, server = server)


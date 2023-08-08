server <- function(input, output, session) {
  # ... [Your existing server code here] ...

  reactive_data <- reactive({
    # Read and process the data as you currently do
    log_df <- fread(paste0(app_dir,'/',log_file), colClasses='character', na.strings = c('', NA, 'NA'))

    # ... rest of your data processing ...

    # If search_input is not empty, filter the dataframe based on the value
    if (input$search_input != "") {
      log_df <- log_df %>%
        dplyr::filter(
          stringr::str_detect(CROP, regex(input$search_input, ignore_case = TRUE)) | 
          stringr::str_detect(questioncode, regex(input$search_input, ignore_case = TRUE))
        )
    }

    log_df
  })

  output$usage_log <- renderDataTable({
    reactive_data()
  })

  # ... [Rest of your server code] ...
}

# Load necessary libraries
library(rmarkdown)
library(aws.s3)
library(tidyverse)

# Set the timezone
Sys.setenv(TZ = "America/Chicago")

# Function to get the current week from a given date_to_week_mapping data frame
get_current_week <- function(date_to_week_mapping) {
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d") 
    )
  this_week_value <- this_week$week[1]
  return(this_week_value)
}

# Fetch the date-to-week mapping from the S3 bucket
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)

# Obtain the current week using the above-defined function
actual_week <- get_current_week(date_to_week_mapping)

# Construct the filename for the report
st = format(Sys.time(), "%b_%d_%Y")
outfile <- paste0("NA_2022_Corn_Commercial_Product_Performance_Report_", st, "_", actual_week, ".pdf")

# Render the R markdown file to generate the report
rmarkdown::render("Corn_Commercial_Report.Rmd", 
                 output_format = "pdf_document",
                 output_file = paste0("outputfiles_2022/commercial_2022/", outfile),
                 envir = new.env())

# Upload the generated report to the S3 bucket
put_object(file = paste0("outputfiles_2022/commercial_2022/", outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2022", 
           object = outfile)

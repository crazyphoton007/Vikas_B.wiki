library(rmarkdown)
library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/corn_date_to_week_mapping.csv",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
this_week <- this_week[1, 2]

# overwrite this week for testing
#this_week <- "week01"
st=format(Sys.time(), "%b_%d_%Y")
# outfile = paste0("NA_2022_Corn_Commercial_Product_Performance_Report_",st, "_", this_week, ".pdf")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_",st, "_", this_week, ".pdf")
rmarkdown::render("Corn_Commercial_Report_with_comments.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())
put_object(file=paste0("outputfiles_2023/commercial_2023/", outfile),
           # bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2022",
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2023",
           object = outfile)

While running this file, I'm getting this error

Error in generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/",  : 
  mutiple week data anailable


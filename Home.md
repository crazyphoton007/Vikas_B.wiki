library(rmarkdown)
library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
this_week <- this_week[1, 2]

# overwrite this week for testing : WARNING - make sure to comment this out
#this_week <- "week99"
st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2022_Corn_Commercial_Product_Performance_Report_",st, "_", this_week, ".pdf")
rmarkdown::render("Corn_Commercial_Report.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2022/commercial_2022/", outfile),
                  envir = new.env())
put_object(file=paste0("outputfiles_2022/commercial_2022/", outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2022", 
           object = outfile)


################################################################################################################################################################
#generate HTML in a string
# s <- "mailto:matthew.brandt@monsanto.com"
# html_string <- paste0("
# <head>
#   <title>",Sys.Date()," - Corn Commercial Product Performance Report without Comments","</title>
# </head>
# <body>
#   <h2>2019 Corn Product Performance Report </h2>
#   <h3>For any questions or comments please contact: </h3> 
#   <a href=",s,"> Matthew Brandt </a>
# </body>
# ")
# write(html_string, "email.html")

##################################################




library(rmarkdown)
library(aws.s3)
st=format(Sys.time(), "%b_%d_%Y")
# outfile = paste0("NA_2022_Corn_Breeding_Performance_Report_",st, ".pdf")
outfile = paste0("NA_2023_Corn_Breeding_Performance_Report_",st, ".pdf")
# rmarkdown::render("Corn_breeding_daily_report.Rmd", output_format = "pdf_document",
#                   output_file = paste0('outputfiles_2022/breeding_2022/', outfile),
#                   envir = new.env())

rmarkdown::render("Corn_breeding_daily_report.Rmd", output_format = "pdf_document",
                  output_file = paste0('outputfiles_2023/breeding_2023/', outfile),
                  envir = new.env())

# put_object(file=paste0('outputfiles_2022/breeding_2022/', outfile),
#            bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/breeding_2022",
#            object = outfile)

put_object(file=paste0('outputfiles_2023/breeding_2023/', outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/breeding_2023",
           object = outfile)
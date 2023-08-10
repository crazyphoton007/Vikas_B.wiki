get.plot.data <- data.table(DBI::dbGetQuery(con, get.plot.data.query))
write.csv(get.plot.data, 'NA_Soy_P3_P4_Plot_Yield_2022_CSW.csv', row.names =FALSE)
###########################################################################################################
plot.df <- fread("NA_Soy_P3_P4_Plot_Yield_2022_CSW.csv")
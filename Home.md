unit_dt <- fread(paste0(app_dir,"/","unit_conversion.txt",na.strings = ""))[
][,REGION:=ifelse(is.na(REGION),'NA',REGION)]
unify_column_name(unit_dt,'l')
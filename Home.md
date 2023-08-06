# install.packages("here")
library(here)
library(jsonlite)
library(data.table)
library(bigrquery)
library(DBI)
# library(base64)
# library(RCurl)
library(dplyr)
library(lubridate)
library(aws.s3)
# library(countrycode)
# countrycode("South Africa",'country.name','iso3c')
library(bit64)
library(ggplot2)

####################

unify_column_name <- function(df,u_or_l='l',replacement_of_non_alnum='_') {
  setnames(df,names(df),gsub("[^[:alnum:]]+",
                             replacement_of_non_alnum,
                             switch(u_or_l,'l'=tolower(names(df)),'u'=toupper(names(df))
                             )
  )
  )
}

df2gcp_table <- function(df){
  # no column names as r in df
  # names(df)
  setDT(df)
  mode_dt<-as.data.table(summary.default(df))[V2=='Mode',]
  
  o1 <- sapply(1:dim(mode_dt)[1], function(i){
    c_name <- mode_dt[i,]$V1
    if (mode_dt[i,]$N == 'character') {
      paste( "t_", i, " AS (SELECT * FROM ",
             paste("UNNEST([", paste("'",df[,get(c_name)],"'", sep = "",collapse = ","), "])", sep = "",collapse = ""),
             " AS ", c_name, " WITH OFFSET AS r ORDER BY r) ", sep = "",collapse = "")
    } else if (mode_dt[i,]$N == 'numeric') {
      paste( "t_", i, " AS (SELECT * FROM ",
             paste("UNNEST([", paste(df[,get(c_name)], sep="",collapse=","), "])", sep="",collapse=""),
             " AS ", c_name, " WITH OFFSET AS r ORDER BY r) ", sep = "",collapse = "")
    }
  }
  )
  
  with_table <- paste("WITH ", paste(o1, sep="",collapse=","), sep="",collapse="")
  
  o2 <- sapply(1:dim(mode_dt)[1], function(i){
    c_name <- mode_dt[i,]$V1
    paste("t_",i,".",c_name," as ",c_name,sep="", collapse=",")
  })
  
  select_statement <- paste("SELECT ", paste(o2,sep="", collapse=","))
  
  o3 <- sapply(1:dim(mode_dt)[1], function(i){
    c_name <- mode_dt[i,]$V1
    paste("t_",i,sep="", collapse=",")
  })
  
  from_statement <-ifelse(length(o3)==1,
                          paste(" FROM t_1 "),
                          paste(" FROM t_1 JOIN ", paste(o3[2:length(o3)], " using (r)", sep="", collapse=" JOIN "))
  )
  
  oo <- paste(with_table, select_statement, from_statement)
  oo
  
}


put_to_s3=function(in_file, key, bucket=NULL){
  # file like '/mnt/klt.txt' , only filename 'klt.txt' is loaded, path is striped
  # bucket like "bay-breeding-np-nadit-635590664227"
  # key is the same as targetPath like '/applications/R_SHINY/KLT' # with prefix but no suffix slash
  ofile_0=gsub(".*/","",in_file)
  ofile = paste0(key,'/',ofile_0)
  uploadStatus<-put_object(file = in_file,
                           object = ofile,
                           bucket = bucket,
                           headers = list(`x-amz-server-side-encryption` = 'AES256'))
  return (uploadStatus)
}



###################
get_latest <- function (fileName,app_dir) {
  
  # targetBucket <- 'breeding-scratch-space'
  # targetPath <- '/nntao/aws_transfer'
  targetBucket<-'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  
  # targetBucket <- 'breeding-perm-space'
  # targetPath <- '/projects/nabd/shared/data/R_SHINY/product_performance_report'
  # bucketlist()
  # get_bucket(targetBucket)
  
  # fileName<-'GPP_USER_LOG.csv'
  
  savedObject <- paste0(app_dir,'/',fileName)
  targetObject <- paste0(targetPath,'/',fileName)
  h<-head_object(targetObject, bucket = targetBucket)
  
  
  # etag <- unlist(list(attributes(h)[["etag"]]))
  # z <- get_bucket_df(targetBucket,prefix='projects/nabd/shared/data/R_SHINY', max=1000)
  
  last_modified <- unlist(list(attributes(h)[["last-modified"]]))
  
  timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
  
  if(file.exists(timestampfile)) {
    old_last_modified<-readLines(timestampfile)
  } else {
    old_last_modified<-''
  }
  
  if (! identical(last_modified,old_last_modified) ) {
    # downloadedFile<-save_object(targetObject, bucket = targetBucket, file = "www/NA_Corn_Harvest_Progress_Report_PC.pdf")
    # write(last_modified,file='last_modified.txt',ncolumns=1,append=FALSE,sep="")
    downloadedFile<-save_object(targetObject, bucket = targetBucket, file = savedObject)
    write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
  }
}


put_latest <- function (fileName,app_dir) {
  
  # targetBucket <- 'breeding-scratch-space'
  # targetPath <- '/nntao/aws_transfer'
  # targetBucket <- 'breeding-perm-space'
  # targetPath <- '/projects/nabd/shared/data/R_SHINY/product_performance_report'
  
  targetBucket<-'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  savedObject <- paste0(app_dir,'/',fileName)
  targetObject <- paste0(targetPath,'/',fileName)
  
  # h<-head_object(targetObject, bucket = targetBucket)
  # 
  # # etag <- unlist(list(attributes(h)[["etag"]]))
  # 
  # last_modified <- unlist(list(attributes(h)[["last-modified"]]))
  last_modified <- as.character(file.info(savedObject)$ctime)
  
  timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
  
  if(file.exists(timestampfile)) {
    old_last_modified<-readLines(timestampfile)
  } else {
    old_last_modified<-''
  }
  
  if (! identical(last_modified,old_last_modified) ) {
    # downloadedFile<-save_object(targetObject, bucket = targetBucket, file = "www/NA_Corn_Harvest_Progress_Report_PC.pdf")
    # write(last_modified,file='last_modified.txt',ncolumns=1,append=FALSE,sep="")
    # downloadedFile<-save_object(targetObject, bucket = targetBucket, file = savedObject)
    
    # put file to s3
    retryCount<-0
    uploadStatus<-FALSE
    
    while ( retryCount < 5 & uploadStatus==FALSE) {
      uploadStatus<-put_object(file = savedObject,
                               object = targetObject,
                               bucket = targetBucket,
                               headers = list(`x-amz-server-side-encryption` = 'AES256'))
      
      retryCount<-retryCount+1
      write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
    }
  }
  
  if (uploadStatus == FALSE) {
    print(paste0("Upload problem"))
  }
}




####################
# connect to GCP using a service account

# bq_auth(path = RCurl::base64Decode(Sys.getenv('csw_gcp_secret')))
bq_auth(path = rawToChar(jsonlite::base64_dec(Sys.getenv('csw_gcp_secret'))))


curr_date <- format(Sys.time(), "%Y%m%d")
curr_year_c <- format(Sys.time(),"%Y")
curr_year <- as.integer(curr_year_c)

# curr_year_c <- '2020'

top_dir <- here::here()

repo_dir <- "/repos/product_performance_data_in_velocity"
file_to_search_for_dir <- 'get_gcp_velocity_performance_data.R'

app_dir <- ifelse(file.exists(paste0(top_dir,'/',file_to_search_for_dir)),top_dir,
                  ifelse(file.exists(paste0(top_dir,'/inst/app/',file_to_search_for_dir)),paste0(top_dir,'/inst/app'),
                         ifelse(file.exists(paste0(repo_dir,'/',file_to_search_for_dir)),paste0(repo_dir),
                                ifelse(file.exists(paste0('/mnt/',file_to_search_for_dir)),paste0('/mnt'),
                                       'NOT_SURE_WHERE_IS_APP_DIR')
                         )
                  )
)

nodename <- gsub("-","_",Sys.info()[['nodename']])
if(nodename %in% c("PC0LSKSS","MJ09LSTA","WUSC031120") ) {
  app_dir <- "C:/Users/NNTAO/work/good_r"
}


my_ref <- rbind(data.table(c=c('stage','stage','stage','stage','stage','stage','stage','stage','stage','stage','stage'),
                           k=c('Pre-Screening','Screening 0','Screening 1','Screening 2','Pre-Commercial 0','Pre-Commercial 1','Pre-Commercial 2','Pre-Commercial 2.5','Pre-Commercial 3','Pre-Commercial 4','Commercial'),
                           v=c('PSC','SC0','SC1','SC2','PS0','PS1','PS2','PS2.5','PS3','PS4','CM'),
                           # v=c('PSC','S0','S1','S2','P0','P1','P2','P2.5','P3','P4','CM'),
                           r=1:11
),
data.table(c=c('regional_hub','regional_hub','regional_hub','regional_hub','regional_hub'),
           k=c('Asia Pacific','Europe Middle East Africa','Latin America','North America','South America'),
           v=c('AP','EMEA','LA','NA','SA'), # South America may not be needed
           r=1:5
),
data.table(c=c('answermethod','answermethod','answermethod','answermethod','answermethod'),
           k=c('Predicted','System Calculated','equipment Generated','Image Analysis Generated','User Collected'),
           v=c('P','S','E','I','U'),
           r=1:5)
)
# data.table(c=c('region','region','region','region','region','region','region','region','region'),
#            k=c('US','North America','Brazil','Africa','Asia','EME','LAS','LAN','Canada'),
#            v=c('North America','North America','Brazil','Africa','Asia','EME','LAS','LAN','North America')
#            )


trait_dt <- rbind(data.table(
  crop=c('Cotton','Cotton','Cotton'),
  questioncode=c('LP','LYLD_BE','SDCYLD_BE')
),
data.table(
  crop=c('Wheat','Wheat','Wheat'),
  # questioncode=c('MST_SA','TWT_SA','GYLD_SA')
  questioncode=c('MST','TWT_BE','GYLD_BE')
),
data.table(
  crop=c('OSR-Canola','OSR-Canola','OSR-Canola'),
  questioncode=c('MST_BE','TWT','GYLD_BE')
),
data.table(
  crop=c('Soybeans','Soybeans','Soybeans'),
  questioncode=c('MST_BE','TWT_BE','PLTDT')
),
data.table(
  crop=c('Corn','Corn','Corn'),
  questioncode=c('MST_BE','TWT_BE','PLTDT')
  
)
)

country_region_dt <- data.table(country=c('Brazil','Bangladesh','Paraguay','India','Philippines','Vietnam',
                                          'Canada','Thailand','South Africa','United States of America','Pakistan'),
                                region=c("LA","AP","LA","AP","AP","AP","NA","AP","EMEA","NA","AP"))


# unit_dt<-data.table(
#   crop=c('Cotton','Cotton','Cotton'),
#   questioncode=c('LP','LYLD_BE','SDCYLD_BE'),
#   from_unit=c('PCT','KG_PER_HA','KG_PER_HA'),
#   to_unit=c('PCT','BU_PER_AC','BU_PER_AC'),
#   conversion_factor=c(1,1,1)
# )


uom_file <- 'unit_conversion.txt'
get_latest(uom_file,app_dir)


unit_dt <- fread(paste0(app_dir,"/","unit_conversion.txt",na.strings = ""))[
][,REGION:=ifelse(is.na(REGION),'NA',REGION)]
unify_column_name(unit_dt,'l')



crop_v<-c("OSR-Canola","Cotton","Wheat","Soybeans","Corn")
# crop <- 'Wheat'
# crop <-'Cotton'
# country_v <- c('United States of America','Canada','South Africa','Brazil', 'India','Paraguay','Bangladash')
# country_v <- c('South Africa')
country_v <- c('United States of America','Canada')

# ctry <- country_v[3]
# entry_sql_file <- paste0(app_dir,'/','gcp_velocity_entry_performance_data_1.sql')
# entry_sql_file <- paste0(app_dir,'/','gcp_velocity_entry_performance_data_1a.sql')
entry_sql_file <- paste0(app_dir,'/','gcp_velocity_entry_performance_data.sql')
entry_sql <- readr::read_file(entry_sql_file)
# entry_query <- sqlInterpolate(ANSI(), entry_sql, crop=crop, country=ctry, planting_year=curr_year)
# entry_query <- sqlInterpolate(ANSI(), entry_sql, crop=crop, planting_year=curr_year)


v_crop<-crop_v
# v_crop<-c("Cotton")
# v_crop<-c("Wheat")
interpolated_crop <- paste("'",v_crop,"'",sep="",collapse=",")
# v_country<-c("South Africa")
v_country <- country_v
interpolated_country <- paste("'",v_country,"'",sep="",collapse=",")
v_questioncode<-c("ACHDT"
                  ,"MST"
                  ,"MST_BE"
                  ,"MST_SA"
                  ,"PLTDT"
                  ,"TWT"
                  ,"TWT_BE"
                  ,"TWT_SA"
                  ,"TGWT"
                  ,"TGWT_SA"
                  ,"TGWT_BE"
                  # ,"GYLD"
                  ,"GYLD_BE"
                  ,"GYLD_SA"
                  ,"LP"
                  ,"SDCYLD_SA"
                  ,"LYLD_SA"
                  ,"SDCYLD_BE"
                  ,"LYLD_BE"
)
# v_questioncode<-c("PLTDT","ACHDT")
interpolated_questioncode <- paste("'",v_questioncode,"'",sep="",collapse=",")
interpolated_crop_upper <- paste("'",toupper(v_crop),"'",sep="",collapse=",")
interpolated_country_upper <- paste("'",toupper(v_country),"'",sep="",collapse=",") # not in use

entry_query <- sqlInterpolate(ANSI(), entry_sql, 
                              crop=SQL(interpolated_crop), 
                              country=SQL(interpolated_country),
                              planting_year=curr_year-1,  # at least one year , at most two year data
                              questioncode=SQL(interpolated_questioncode),
                              # country_upper=SQL(interpolated_country_upper),
                              crop_upper=SQL(interpolated_crop_upper)
)
entry_dt_0 <- bq_table_download(bq_dataset_query(
  "bcs-breeding-datasets.velocity",
  entry_query,
  destination_table = NULL,
  billing = NULL,
  quiet = NA
),
# page_size = 10000,
bigint="integer64"
)
setDT(entry_dt_0)
names(entry_dt_0)


# ############## BEG_QC
# # comment out in the end
# z1<-entry_dt_0[!is.na(value),][,.N,.(ese_isdeactivated,ese_deactivationreason,ese_deactivationreason_coded,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc)
#                            ][order(ese_isdeactivated,ese_deactivationreason,ese_deactivationreason_coded,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc)
#                              ]
# 
# entry_dt_0[!is.na(value),][,.N,.(crops,planting_year,season,questioncode)
#                            ][order(crops,planting_year,season,questioncode)
#                              ]
# entry_dt_0[!is.na(value),][,.N,.(crops,planting_year,questioncode)
#                            ][order(crops,planting_year,questioncode)
#                              ][,N:=NULL
#                                ][!questioncode %in% c('ACHDT','PLTDT')
#                                  ][]
# 
# z<-entry_dt_0[!is.na(value),][,.N,.(crops,planting_year,field_name,homesite_name,questioncode,product_name,brand_name,cm_rm)
#                            ][order(crops,planting_year,questioncode,product_name,brand_name,cm_rm)
#                              ][,N:=NULL
#                                ][!questioncode %in% c('ACHDT','PLTDT')
#                                  ][]
# 
# 
# ############## END_QC


# ####################### 
# interpolated_crop_upper <- paste("'",toupper(v_crop),"'",sep="",collapse=",")
# interpolated_country_upper <- paste("'",toupper(v_country),"'",sep="",collapse=",")
# entry_sql_file2 <- paste0(app_dir,'/','gcp_velocity_entry_performance_data_2.sql')
# entry_sql2 <- readr::read_file(entry_sql_file2)
# entry_query2 <- sqlInterpolate(ANSI(), entry_sql2, crop=SQL(interpolated_crop), 
#                               country=SQL(interpolated_country),
#                               planting_year=2020#,
#                               # questioncode=SQL(interpolated_questioncode)#,
#                               # country_upper=SQL(interpolated_country_upper),
#                               # crop_upper=SQL(interpolated_crop_upper)
#                               )
# entry_dt_2 <- bq_table_download(bq_dataset_query(
#   "bcs-breeding-datasets.velocity",
#   entry_query2,
#   destination_table = NULL,
#   billing = NULL,
#   quiet = NA
# ),
# page_size = 40000,
# bigint="integer64"
# )
# setDT(entry_dt_2)
# names(entry_dt_2)
# 
# 
# t2 <- bq_table_download(bq_dataset_query(
#   "bcs-breeding-nam-data-team.tmp_dataset1",
#   "select * from t2",
#   destination_table = NULL,
#   billing = NULL,
#   quiet = NA
# ),
# page_size = 40000,
# bigint="character"
# )
# setDT(t2)
# t2[,.N,.(crops)]
#######################


# wheat has mixed stages
# entry_dt_0[,.N,.(crop_material_stage)]
# crop_material_stage     N
# 1:                                        Screening 1 54452
# 2:                                   Pre-Commercial 4 11311
# 3:                                         Commercial  9195
# 4:                                   Pre-Commercial 3 22301
# 5:                                   Pre-Commercial 1 22887
# 6: Pre-Commercial 2,Pre-Commercial 3,Pre-Commercial 4   400
# 7:                                   Pre-Commercial 2 11006
# 8:                  Pre-Commercial 3,Pre-Commercial 4   215
# 9:                                        Screening 2 16349
# 10:                  Pre-Commercial 2,Pre-Commercial 3   837
# 


# # also see combined values like "Pre-Commercial 2,Pre-Commercial 3"
# entry_dt_0[,.N,.(crop_material_stage)]
# entry_dt_0[,.N,.(questioncode,planting_year,country)]
# entry_dt_0[,.N,.(regional_hub)]
# entry_dt_0[,.N,.(iscontrol)]
# entry_dt_0[,.N,.(rep)]
# entry_dt_0[,.N,.(pedigree)]
# entry_dt_0[,.N,.(organization)]
# entry_dt_0[,.N,.(season)]
# entry_dt_0[,.N,.(crops)]
# entry_dt_0[,.N,.(market,sub_market)]
# entry_dt_0[,.N,.(ese_deactivationreason)] # just jibberish
# entry_dt_0[,.N,.(ese_deactivationreason_coded)] # just jibberish
# entry_dt_0[,.N,.(ea_isdeactivated)] # True False <NA>
# entry_dt_0[,.N,.(isdeactivated_dsr)] # True, False,<NA>
# entry_dt_0[,.N,.(isdeactivated_qaqc)] # False, <NA>

# entry_dt_0[,ese_isdeactivated:=ifelse(is.na(ese_deactivationreason),'False','True'),
#            ][,.N,.(ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc)
#              ][,total:=sum(N),
#                ][
#                ]

# entry_dt_1<-copy(entry_dt_0)[
#   ][
#     # !(pedigree=='Z_FILLER'),
#     # ][iscontrol=='False',
#     # ][,is_planted:=ifelse(is.na(questioncode),0,1),
#     ][,ese_isdeactivated:=ifelse(is.na(ese_deactivationreason),'False','True'),
#       ]


entry_dt_1 <- merge(merge(merge(entry_dt_0,
                                my_ref[c=='stage',][,.(k,stage=v,stage_lev=r)],
                                by.x=c('crop_material_stage'),
                                by.y=c('k'),
                                all.x=TRUE),
                          my_ref[c=='regional_hub',][,.(k,region=v,region_lev=r)],
                          by.x=c('regional_hub'),
                          by.y=c('k'),
                          all.x=TRUE),
                    my_ref[c=='answermethod',][,.(k,answermethod_code=v,answermethod_lev=r)],
                    by.x=c('answermethod'),
                    by.y=c('k'),
                    all.x=TRUE
)[
][ea_isdeactivated=='false' | ea_isdeactivated=='False' | is.na(ea_isdeactivated), # needed to remove duplicate rows for same plot_id,questioncode; 
  # OK, it should not affect total plot_id counts
][order(planting_year,plot_id,questioncode,product_name,brand_name,answermethod_lev,-value)
][,`:=`(r=1:.N,t=.N), # try to remove duplicate rows with just different answermethod based on order in my_ref; if multiple value, take the max
  .(planting_year,
    field_name,homesite_name,county,state,county,regional_hub,
    #market,
    questioncode,
    value,
    #answermethod,
    product_name,
    brand_name,
    plot_id)][
      # ][t>1, # for inspection
    ][r==1,
    ]

dim(entry_dt_1)
# dim(unique(entry_dt_1))

# #dim(
#   y<-entry_dt_1[
#     # ][!(questioncode %in% c('PLTDT','ACHDT')),
#                 ][ea_isdeactivated=='False' | is.na(ea_isdeactivated),
#                 ][,`:=`(rn=1:.N,t=.N),
#                   .(field_name,homesite_name,county,state,county,regional_hub,
#                      #market,
#                      planting_year,questioncode,
#                      value,
#             #answermethod,
#                   product_name,
#                   brand_name,
#                      plot_id)][
#                        order(plot_id,questioncode,product_name,brand_name)
#                      ][t>1,]
#   #)


entry_dt_2 <- entry_dt_1[
][((ese_isdeactivated=='False' | ese_isdeactivated=='false') & 
     (ea_isdeactivated=='False' | ea_isdeactivated=='false' | is.na(ea_isdeactivated)) &
     (isdeactivated_dsr=='False' | isdeactivated_dsr=='false' | is.na(isdeactivated_dsr)) &
     (isdeactivated_qaqc=='False' | isdeactivated_qaqc=='false' | is.na(isdeactivated_qaqc))
),]

# need to take care of answermethod
# looks like there are duplicates, need to sort by answermethod
# entry_dt_0[,.N,.(answermethod)]
#           answermethod      N
# 1: Equipment Generated 301357
# 2:      User Collected 182984
# 3:           Predicted 149510
# 4:   System Calculated 445482
# choose only unique value


# not needed for this project, but the date related data could be useful
# Please note that if a column is not needed in the summary, such as market leave it out in the group-by, as some plotid could be in multiple markets
# taking max date for each plotid
# if just ovalall, can leave out maturity, stage
# entry_dt_plotid_date <- entry_dt_1[questioncode %in% c('PLTDT','ACHDT'),
#                             ][,
#                               value1:=lubridate::as_date(value),
#                             ][,.(cnt_date=.N, multi_date=paste0(unique(value),collapse=","),v_date=max(value1,na.rm=TRUE)),
#                               .(regional_hub,
#                       # crop_material_stage,
#                                 # capacity_request_id,
#                                 crops,
#                                 # maturity, # may include maturity if needed
#                                 organization,season,
#                                 country,
#                                 market,
#                                 planting_year,
#                                 # iscontrol,
#                                 #sub_country,sub_sub_country,
#                                 state,county,
#                                 sub_site_id,field_name,homesite_name,
#                                 plot_id,
#                                 #br_loc_ref_id,grower_name,
#                                 # ese_deactivationreason,
#                                 # ese_deactivationreason_coded,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc,
#                                 questioncode,
#                                 # value,
#                                 # ese_isdeactivated,
#                       # stage,stage_lev,
#                                 region,region_lev
#                                 ),
#                               # ][cnt_date>1,
#                                 # ][capacity_request_id==62488,
#                                     ]    
# 
# 
# # planting and harvest progress, count of uniques plotid by date after taking max date for each plotid
# entry_dt_plotid_date_summary <- entry_dt_plotid_date[
#   ][questioncode %in% c('PLTDT','ACHDT'),
#     ][,.(cnt_plotid=.N),
#       .(regional_hub,
#                               # crop_material_stage,
#                                        # capacity_request_id,
#                                        crops,
#                                        # maturity, # may include maturity if needed
#                                        organization,season,
#                                        country,
#                                        market,
#                                        planting_year,
#                                        # iscontrol,
#                                        #sub_country,sub_sub_country,
#                                        state,county,
#                                        sub_site_id,field_name,homesite_name,
#                                     #plot_id,
#                                        #br_loc_ref_id,grower_name,
#                                        # ese_deactivationreason,
#                                        # ese_deactivationreason_coded,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc,
#                                        questioncode,
#         v_date,
#                                        # value,
#                                        # ese_isdeactivated,
#                               # stage,stage_lev,
#                                        region,region_lev
#       ),
#                                              # ][cnt_date>1,
#                                              # ][capacity_request_id==62488,
#                                              ][
#                                                ][order(regional_hub,crops,planting_year,season,v_date),
#                                                  ][,cum_cnt:=cumsum(cnt_plotid),.(region,crops,planting_year,season,questioncode)
#                                                    ]    
# 
# p1<-ggplot(data=entry_dt_plotid_date_summary,aes(x=v_date,y=cum_cnt,color=questioncode)) + geom_point() +
#   # facet_grid(crops ~ ., scales='free')
#   facet_grid(market ~ ., scales='free')
# 
# print(p1)

entry_dt_trait_0 <- entry_dt_2[
][,in_use:=ifelse( (crops=='Cotton'), 
                   # ifelse( ((substr(set_name,1,3)=='NTB') & (substr(product_name,1,2)=='DP')),1,0),
                   ifelse( (substr(set_name,1,3)=='NTB'), 
                           ifelse( !(stage=='CM') , 1, 
                                   ifelse((stage=='CM') & (substr(product_name,1,2)=='DP'), 1, 0)),
                           0),
                   1), # may add other constraints for different crops
][in_use==1,
][,in_use:=NULL,
  # ][questioncode %in% c("MST","MST_BE","MST_SA","TWT","YLD","GYLD","GYLD_BE"),
]

entry_dt_trait_1 <- merge(merge(entry_dt_trait_0,
                                trait_dt,
                                by.x=c("crops","questioncode"),
                                by.y=c("crop","questioncode")
)[,value:=as.numeric(value),],
unit_dt,
by.x=c("region","crops","uomcode"),
by.y=c("region","crop","unit_old")
)[
][,value:=round(value*adjustment,2),
]


entry_dt_trait<-entry_dt_trait_1[
  # ][questioncode %in% v_questioncode,
  #     ][!(questioncode %in% c('PLTDT','ACHDT')),
][,
  # .(cnt_trait=.N,multi_trait=paste0(unique(value),collapse=","),
  .(cnt_trait=.N,multi_trait=paste0(value,collapse=","),  # keep all values
    v_trait=round(mean(as.numeric(value),na.rm = TRUE),2)
  ),.(regional_hub,crop_material_stage,cms,
      # capacity_request_id,
      crops,maturity,organization,season,country,
      #market,
      planting_year,
      # set_name,
      # iscontrol,
      owners,
      state,county,
      # sub_site_id,
      field_name,homesite_name,
      # br_loc_ref_id,grower_name,
      # ese_deactivationreason,
      #  ese_deactivationreason_coded,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc,
      questioncode,
      unit,
      # ese_isdeactivated,
      ###entryid,sets_material_id,
      # origin,pedigree,
      product_name,brand_name,
      prod_type,
      #cm_rm,
      product_rm,
      stack_abbreviation,stack_description,
      ###plot_id,
      # grower,originator,
      stage,stage_lev,region,region_lev),
  # ][cnt_trait>1,
  # ][capacity_request_id==62488,
][!is.na(product_name),
][prod_type=='Commercial',
] 


trait_file <- 'velocity_product_performance_detail.txt'
fwrite(entry_dt_trait,paste0(app_dir,'/',trait_file),sep="\t")

# 
# targetBucket<-'bay-breeding-np-nadit-635590664227'
# targetPath <- '/applications/R_SHINY/product_performance'
# 
# put_to_s3(paste0(app_dir,'/velocity_product_performance_detail.txt'),
#           targetPath,
#           targetBucket)

put_latest(trait_file,app_dir)

# 
# # entry_dt_trait[,.N,.(SN=substr(set_name,1,3))]
# 
# # warnings()
# # there will be a column NA for those rows questioncode is.na
# 
# # do the following in the app
# paste0(names(entry_dt_trait),collapse="+")
# entry_dt_trait_w <- dcast(entry_dt_trait,
#                           # regional_hub+
#                             # crop_material_stage+
#                             crops+maturity+organization+season+country+state+county+
#                             # sub_site_id+
#                             field_name+homesite_name+
#                             planting_year+owners+
#                             # origin+pedigree+
#                             product_name+brand_name+prod_type+product_rm+stack_abbreviation+
#                             # stack_description+
#                             stage+region~questioncode, value.var='v_trait')
# 
# 
# fwrite(entry_dt_trait_w,'cotton_product_detail_20220120.txt',sep="\t")
# 






# # 
# # 
# # entry_dt_w <- entry_dt_2[,.N,.(regional_hub,crop_material_stage,capacity_request_id,crops,maturity,organization,season,country,
# #                                market,planting_year,
# #                                # iscontrol,
# #                                state,county,sub_site_id,field_name,homesite_name,
# #                                # br_loc_ref_id,grower_name,
# #                                # ese_deactivationreason,ese_deactivationreason_coded,ea_isdeactivated,
# #                                # isdeactivated_dsr,isdeactivated_qaqc,reason_dsr,reason_qaqc,ese_isdeactivated,
# #                                stage,stage_lev,region,region_lev
# # )
# # ][,N:=NULL,]
# # 
# # 
# # # the keys
# # entry_dt_date_w <- data.table::dcast(entry_dt_plotid_date,
# #                                      regional_hub+crops+organization+season+country+
# #                                        market+planting_year+
# #                                        # iscontrol+
# #                                        state+county+sub_site_id+field_name+homesite_name+
# #                                        # br_loc_ref_id+grower_name+
# #                                        # ese_deactivationreason+ese_deactivationreason_coded+ea_isdeactivated+
# #                                        # isdeactivated_dsr+isdeactivated_qaqc+reason_dsr+reason_qaqc+ese_isdeactivated+
# #                                        region+region_lev
# #                                      # +cnt_trait+multi_trait
# #                                      ~questioncode,
# #                                      fun.aggregate=max,
# #                                      value.var='v_date')
# # 
# # entry_dt_trait_w <- data.table::dcast(entry_dt_trait,
# #                                       regional_hub+crop_material_stage+capacity_request_id+crops+maturity+organization+season+country+
# #                                         market+planting_year+
# #                                         # iscontrol+
# #                                         state+county+sub_site_id+field_name+homesite_name+
# #                                         # br_loc_ref_id+grower_name+
# #                                         # ese_deactivationreason+ese_deactivationreason_coded+ea_isdeactivated+
# #                                         # isdeactivated_dsr+isdeactivated_qaqc+reason_dsr+reason_qaqc+ese_isdeactivated+
# #                                   ###entryid+sets_material_id+
# #                                         origin+pedigree+
# #                                   ###plot_id+
# #                                         # grower+originator+
# #                                         stage+stage_lev+region+region_lev
# #                                       # +cnt_trait+multi_trait
# #                                       ~questioncode,
# #                                       fun.aggregate=max,
# #                                       value.var='v_trait')
# # 
# # # sub_site_id:{a6342c01-7c7d-46a6-a7b6-caaa886ed0e4}
# # # pedigree:(11X444-B3R2-DGT-T1D4:@.)^(11X444-B3R2-DGT-TD-2:@.)
# # # LYLD_BE
# 
# o_entry_dt<-merge(merge(entry_dt_w,
#                         entry_dt_date_w,
#                         by=names(entry_dt_w),
#                         all.x=TRUE),
#                   entry_dt_trait_w,
#                   by=names(entry_dt_w),
#                   all.x=TRUE)
# 
# names(o_entry_dt)
# 
# if('NA' %in% names(o_entry_dt)) {
#   o_entry_dt[,`NA`:=NULL,]
# }
# 
# if (!( 'PLTDT' %in% names(o_entry_dt))) {
#   o_entry_dt[,PLTDT:=NA]
# }
# 
# if (!( 'ACHDT' %in% names(o_entry_dt))) {
#   o_entry_dt[,ACHDT:=NA]
# }
# 
# # some has ACHDT but not PLTDT, use (is.na(PLTDT) & is.na(ACHDT))
# o_entry_dt[,`:=`(is_planted=ifelse((is.na(PLTDT) & is.na(ACHDT)),0,1),
#                  is_harvested=ifelse(is.na(ACHDT),0,1))]
# 
# o_entry_dt[, STATUS:= ifelse( (is_planted==0),'NOT_PLANTED',
#                               ifelse((! is.na(GYLD_BE)),'HAS_GYLD_BE_DATA',
#                                      ifelse((is_harvested==1),'PLANTED_AND_HARVESTED','PLANTED_NOT_HARVESTED'
#                                      )
#                               )
# )
# ]
# 
# 
# entry_dt_0[!is.na(value),][,.N,.(crops,planting_year,season,questioncode)
#                            ][order(crops,planting_year,season,questioncode)
#                              ]
# o_entry_dt[,.N,.(crops,planting_year,season,STATUS)]
# 
# names(o_entry_dt)
# 
# unify_column_name(o_entry_dt,'u')
# 
# assign(paste0('velocity_df_in_',curr_year),copy(o_entry_dt))
# 
# plot_summary_rdata_file <- paste("Velocity_global_all_crops_planting_",curr_year,"_location_summary_v2.RData",sep="",collapse=":")
# 
# 
# # list_object_to_be_saved <- c(paste0('df_in_',curr_year),paste0('udr_df_',curr_year))
# list_object_to_be_saved <- c(paste0('velocity_df_in_',curr_year))
# 
# save(list=list_object_to_be_saved,file=plot_summary_rdata_file,version=2)
# 
# targetBucket <- 'bay-breeding-np-nadit-635590664227'
# targetPath <- '/applications/R_SHINY/planting_report'
# 
# targetObject_velocity_data <- paste0(targetPath,'/',plot_summary_rdata_file )
# uploadStatus_velocity_data<-put_object(file = plot_summary_rdata_file,
#                                        object = targetObject_velocity_data,
#                                        bucket = targetBucket,
#                                        headers = list(`x-amz-server-side-encryption` = 'AES256'),
#                                        check_region = F)
# 
# # 
# # # can't do the following
# # # planting_dt<- entry_dt_1[questioncode=='PLTDT',
# # #                          ]
# #   
# # # entry_dt_1[,.N,.(crops,planting_year,country,planted)][order(crops,country,planting_year,planted)]
# # 
# # cotton_dt <- entry_dt_2[crops=='Cotton',]
# # 
# # cotton_20210504<-copy(cotton_dt)
# # 
# # # cotton_dt[,.N,.(crops,planting_year,country,planted)][order(crops,country,planting_year,planted)]
# # # 
# # # entry_key_no_pedigree_dt <- copy(cotton_dt)[
# # #     ][,
# # #     .N,
# # #     .(crops
# # #       ,vcr_id
# # #       ,planting_year
# # #       # ,region
# # #       ,organization
# # #       ,season
# # #       ,country
# # #       ,market
# # #       ,sub_market
# # #       ,originator
# # #       # ,grower,
# # #       # ,crop_material_stage,iscontrol
# # #       # ,sub_country,sub_sub_country,field_name
# # #       ,total_plots,plots_per_site 
# # #       ,planted
# # #       # ,ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc
# # #     )]
# # 
# # 
# # 
# # planting_dt0 <- copy(entry_dt_2)[
# #    ][(is.na(questioncode) | (questioncode=='PLTDT')),
# #   # ][,region:=ifelse(region=='US','North America',region)
# #     ][,
# #       .(num_plots=sum(num_plot)),
# #       .(crops,region,organization,maturity,season,country,market,planting_year,
# #         #crop_material_stage,
# #         stage,
# #         # origin,pedigree,
# #         # iscontrol,
# #         # rep,
# #         sub_country,sub_sub_country,field_name,
# #         ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #         is_planted,
# #         pltdt=round_date(lubridate::as_date(value),'week')
# #         )][,z1:=1,]
# # 
# # zz<-merge(planting_dt1,
# #       planting_dt[,z:=0],
# #       all.x=TRUE)
# # 
# # 
# # 
# # ###########################################################################
# # 
# # # crop region
# # crop_region_summary <- copy(planting_dt)[
# #   ][,total_plots:=sum(num_plots),.(crops,region,organization,season,planting_year),
# #     ][is_planted==1,
# #       ][,.(planted_plots=sum(num_plots)),
# #         .(crops,region,organization,season,planting_year,
# #           # ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #           #planted
# #           total_plots
# #         )][order(crops,region,organization,season,planting_year)
# #                ][,pct_planted:=round(100*planted_plots/total_plots,2),
# #                  ]
# # 
# # crop_region_progress <- copy(planting_dt)[
# #   ][,total_plots:=sum(num_plots),.(crops,region,organization,season,planting_year),
# #     ][is_planted==1,
# #       ][,.(planted_plots=sum(num_plots)),
# #         .(crops,region,organization,season,planting_year,
# #           # ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #           #planted
# #           total_plots,
# #           pltdt
# #         )][order(crops,region,organization,season,planting_year,pltdt)
# #            ][,pct_planted:=round(100*planted_plots/total_plots,2),
# #              ][,cumu_pct:=cumsum(pct_planted),.(crops,region,organization,season,planting_year)
# #              ]
# # 
# # 
# # 
# # 
# # # crop region market
# # crop_region_market_summary <- copy(planting_dt)[
# #   ][,total_plots:=sum(num_plots),.(crops,region,organization,season,planting_year,market),
# #     ][is_planted==1,
# #       ][,.(planted_plots=sum(num_plots)),
# #         .(crops,region,organization,season,planting_year,
# #           # ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #           #planted
# #           market,
# #           total_plots
# #         )][order(crops,region,organization,season,planting_year,market)
# #            ][,pct_planted:=round(100*planted_plots/total_plots,2),
# #              ]
# # 
# # # may need to do a left join using all markets, as a market that has no plots planted should show zero, not disappeared
# # 
# # 
# # # crop region stage
# # crop_region_stage_summary <- copy(planting_dt)[
# #   ][,total_plots:=sum(num_plots),.(crops,region,organization,season,planting_year,stage),
# #     ][is_planted==1,
# #       ][,.(planted_plots=sum(num_plots)),
# #         .(crops,region,organization,season,planting_year,
# #           # ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #           #planted
# #           stage,
# #           total_plots
# #         )][order(crops,region,organization,season,planting_year,stage)
# #            ][,pct_planted:=round(100*planted_plots/total_plots,2),
# #              ]
# # 
# # 
# # # crop region maturity
# # crop_region_maturity_summary <- copy(planting_dt)[
# #   ][,total_plots:=sum(num_plots),.(crops,region,organization,season,planting_year,maturity),
# #     ][is_planted==1,
# #       ][,.(planted_plots=sum(num_plots)),
# #         .(crops,region,organization,season,planting_year,
# #           # ese_isdeactivated,ea_isdeactivated,isdeactivated_dsr,isdeactivated_qaqc,
# #           #planted
# #           maturity,
# #           total_plots
# #         )][order(crops,region,organization,season,planting_year,maturity)
# #            ][,pct_planted:=round(100*planted_plots/total_plots,2),
# #              ]
# # 
# # 
# # 
# # 
# # 
# # 
# # 
# # 
# # 
# # # the following join conditions need to be modified based on content in t1
# # joined_sql2 <- paste0(" 
# #                select distinct 
# # cr.crops as crop
# # ,cr.region as region
# # ,cr.organization as pipelinefunction
# # ,cr.season as season
# # ,sg.l0_name as country
# # ,cr.market as market
# # ,cr.sub_market as submarket
# # ,cr.protocolid protocol_id
# # ,ese.experiment_name as experiment_name
# # ,cr.capacity_request_id as vcr_id
# # ,cr.harvest_type
# # ,ese.access_growergroups as ese_grower
# # ,ese.access_usergroups as originator
# # ,cr.planting_year as planting_year
# # ,ese.setid as setid
# # ,ese.set_name as setname
# # ,cr.crop_material_stage as experiment_stage
# # ,ese.entryid as entryid
# # ,ese.sets_material_id as material_id
# # ,ese.linetype
# # ,ese.linecode
# # ,ese.pedigree as pedigree
# # ,ese.origin as origin
# # ,ese.iscontrol as is_chk
# # ,ese.rep as rep_num
# # ,sg.l1_name as sub_country
# # ,sg.l2_name as sub_sub_country
# # ,sg.sub_site_id
# # ,sg.field_name as subsite_name
# # ,ese.deactivationreason as plot_deactivated
# # ,ea.questioncode as obsrtvtn_ref_cd
# # ,ea.answermethod as technology_name
# # ,ea.attribute
# # ,ea.localizedvalue
# # ,ea.value num_value
# # ,ea.uomcode as units
# # ,ea.valuetype
# # ,sg.ranges
# # ,sg.columns
# # ,ea.isdeactivated
# # ,ese.deactivationreason
# # ,prod.geoadmL0
# # ,prod.type as prod_type
# # ,prod.product_name
# # ,prod.brand_name
# # ,prod.brand_family
# # ,prod.cm_rm
# # ,prod.marketing_name
# # ,prod.stack_abbreviation
# # ,prod.stack_description
# # from t1 
# # inner join bcs-breeding-datasets.velocity.capacity_request cr 
# #         on (t1.crop=cr.crops and t1.year=cr.planting_year)
# # inner join bcs-breeding-datasets.velocity.experiment_sets_entries ese 
# #         on (cr.capacity_request_id = ese.capacity_request_id and cr.protocolid=ese.protocolid)
# # ----inner join bcs-breeding-datasets.velocity.parentage p on ese.germplasmid = p.germplasmid
# # inner join bcs-breeding-datasets.velocity.sets_geography sg 
# #         on (t1.country=sg.l0_name and ese.setid = sg.setid and ese.entryid = sg.entryid)
# # left join bcs-breeding-datasets.velocity.entry_answers ea 
# #         on (ese.entryid = ea.entryid)
# # ----inner join bcs-breeding-datasets.velocity.qa_groups qg on ea.instanceseq = qg.instanceseq
# # ----inner join bcs-breeding-datasets.velocity.qa_legacymappings ql on ea.instanceseq = ql.instanceseq
# # left join (
# #   SELECT distinct
# #    products.geoadmL0,
# #    products.type, products.name as product_name,
# #    brands.name as brand_name, brands.brand_family,
# #    products.relative_maturity as cm_rm,
# #    --his.status as lifecycle, his.year as lifecycle_year,
# #    products.trait_details.marketing_name,
# #    products.trait_details.stack_abbreviation,
# #    products.trait_details.stack_description,
# #    --cp.germplasm.midas_germplasm_id,
# #    germplasms.legacy_attributes.pedigree,
# #    an.value as crop
# # from `product360-datasets.products.ProductsV1` as products
# #   join
# #     unnest(products.composition) cp
# #   join
# #     unnest(products.annotations) an
# # --cross join
# # --unnest(products.lifecycle.history) his
# # left join `product360-datasets.products.BrandsV1` as brands
# # on products.brand_detail.brand_id = brands.brand_id
# # left join `product360-datasets.pipeline.GermplasmV1` as germplasms
# # on cp.germplasm.midas_germplasm_id = germplasms.legacy_attributes.germplasm_id
# # ) as prod on (    upper(t1.country) = prod.geoadmL0
# #               and ese.pedigree=prod.pedigree
# #               and lower(cr.crops) = lower(prod.crop))
# # where
# # (ea.isdeactivated is null or ea.isdeactivated='False')
# # and ese.deactivationreason is null
# #                ")
# # 
# # 
# # 
# # ref_sf <- data.table::CJ(crop=c("Corn"),year=2019,country=c('South Africa'))
# # # ref_sf <- data.table::CJ(crop=c("Corn"),year=2019,country=c('South Africa'),
# # #                          questioncode=c('YLD','TWT','MST','ACHDT','PLTDT'))
# # 
# # 
# # nest_sf <- df2gcp_table(ref_sf)
# # 
# # sql_sf <- paste0("with t1 as (",
# #                  nest_sf,
# #                  ")",joined_sql2)
# # 
# # 
# # entry_dt_sf1 <- bq_table_download(bq_dataset_query(
# #   "bcs-breeding-datasets.velocity",
# #   sql_sf,
# #   destination_table = NULL,
# #   billing = NULL,
# #   quiet = NA
# # ),bigint="integer64"
# # )
# # setDT(entry_dt_sf1)
# # names(entry_dt_sf1)
# # entry_dt_sf1[,.N,.(product_name)]
# # 
# # 
# # prod_dt0 <- copy(entry_dt_sf1)
# # prod_dt0[,.N,.(obsrtvtn_ref_cd)][order(obsrtvtn_ref_cd)]
# # prod_dt0[,.N,.(experiment_stage)][order(experiment_stage)]
# # 
# # 
# # # unit_dt <- data.table(crop=c("Corn"),
# # #                       region=c("Africa"),
# # #                       trait=c("YLD"),
# # #                       from_unit=c("Q_HA_0"),
# # #                       to_unit=c(""))
# # 
# # 
# # unit_dt <- fread("C:\\Users\\NNTAO\\work\\product_peformance_data\\unit_conversion.txt",na.strings = c(""))
# # 
# # prod_dt<-prod_dt0[!is.na(num_value),
# #                   # ][is.numeric(num_value),
# #                   ][experiment_stage %in% c('Commercial'),
# #                     ][brand_name %in% 'DEKALB',
# #                       ][obsrtvtn_ref_cd %in% c('YLD','TWT','MST'),
# #                         ][,.(n=.N, v=mean(as.numeric(num_value))),
# #                           .(planting_year,crop,season,experiment_stage,region,
# #                             country,sub_country,sub_sub_country,subsite_name,
# #                             originator,ese_grower,cm_rm,stack_abbreviation,
# #                             obsrtvtn_ref_cd,product_name,brand_name,units)]
# # 
# # o_dt <- merge(prod_dt,
# #               unit_dt,
# #               by.x=c("region","crop","units"),
# #               by.y=c("REGION","CROP","UNIT_OLD"),
# #               all.x=TRUE)[
# #                 ][,v:=round(ADJUSTMENT*v,2),
# #                   ][,units:=NULL,
# #                     ]
# # 
# # oo_dt <- data.table::dcast(o_dt,
# #                            region+crop+planting_year+season+experiment_stage+country+sub_country+sub_sub_country+
# #                              subsite_name+originator+ese_grower+cm_rm+stack_abbreviation+product_name+brand_name+n~obsrtvtn_ref_cd, value.var="v")
# # 
# # 
# # 
# # 
# # 
# # 
# # # pedline<-bq_table_download(bq_dataset_query(
# # #   "bcs-breeding-datasets.breeding_pipeline",
# # #   "SELECT lineName,lineAttributeRefId,lineAttributeValue FROM `bcs-breeding-datasets.breeding_pipeline.pedline`
# # #   where cropid=65601536 and lineType='Inbred' ",
# # #   destination_table = NULL,
# # #   billing = NULL,
# # #   quiet = NA
# # # ),bigint="integer64"
# # # )
# # # setDT(pedline)
# # 
# # 
# # 
# # 
# # sql1 <- paste0("select count(distinct setid) from bcs-breeding-datasets.velocity.experiment_sets_entries 
# # where setid not in (select distinct ese.setid from bcs-breeding-datasets.velocity.set_answers sa
# # join bcs-breeding-datasets.velocity.experiment_sets_entries ese on sa.setid = ese.setid
# # join bcs-breeding-datasets.velocity.capacity_request cr on ese.capacity_request_id = cr.capacity_request_id where questioncode = 'PLTDT' 
# # and planting_year = 2021 )
# # ")
# 
# 
# 
# 
# # explore products
# # product360 more complete, contains FTS data for all crops, region
# prod_sql <- "SELECT distinct
#    products.geoadmL0,
#    products.type, products.name as product_name,
#    brands.name as brand_name, brands.brand_family,
#    products.relative_maturity as cm_rm,
#    --his.status as lifecycle, his.year as lifecycle_year,
#    products.trait_details.marketing_name,
#    products.trait_details.stack_abbreviation,
#    products.trait_details.stack_description,
#    --cp.germplasm.midas_germplasm_id,
#    germplasms.legacy_attributes.pedigree,
#    an.value as crop
# from `product360-datasets.products.ProductsV1` as products
#   join
#     unnest(products.composition) cp
#   join
#     unnest(products.annotations) an
# --cross join
# --unnest(products.lifecycle.history) his
# left join `product360-datasets.products.BrandsV1` as brands
# on products.brand_detail.brand_id = brands.brand_id
# left join `product360-datasets.pipeline.GermplasmV1` as germplasms
# on cp.germplasm.midas_germplasm_id = germplasms.legacy_attributes.germplasm_id"
# 
# prod_dt_0 <- bq_table_download(bq_dataset_query(
#   "product360-datasets.products",
#   prod_sql,
#   destination_table = NULL,
#   billing = NULL,
#   quiet = NA
# ),
# page_size = 40000,
# bigint="integer64"
# )
# 
# setDT(prod_dt_0)
# names(prod_dt_0)
# prod_dt_0[,.N,.(geoadmL0)]
# prod_dt_0[,.N,.(crop)][order(-N)]
# 
# 
# 
# prod_sql2<-"SELECT  products.geoadmL0,
#    products.type, products.name as product_name, an.key, an.value 
# FROM `product360-datasets.products.ProductsV1` as products
#   join
#     unnest(products.composition) cp
#   join
#     unnest(products.annotations) an"
# 
# prod_dt_2 <- bq_table_download(bq_dataset_query(
#   "product360-datasets.products",
#   prod_sql2,
#   destination_table = NULL,
#   billing = NULL,
#   quiet = NA
# ),
# page_size = 40000,
# bigint="integer64"
# )
# 
# setDT(prod_dt_2)
# names(prod_dt_2)
# 
# prod_dt_2[key=='LegacyCropName',.N,.(value)]
# prod_dt_2[value=='CORN',.N,.(key)]

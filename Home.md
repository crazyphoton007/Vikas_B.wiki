
unify_column_name <- function(df,u_or_l='l',replacement_of_non_alnum='_') {
  setnames(df,names(df),gsub("[^[:alnum:]]+",
                             replacement_of_non_alnum,
                             switch(u_or_l,'l'=tolower(names(df)),'u'=toupper(names(df))
                             )
  )
  )
}

df2gcp_table <- function(df){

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


put_to_s3=function(in_file, key, bucket=NULL){  # bucket like "bay-breeding-np-nadit-635590664227"
  ofile_0=gsub(".*/","",in_file)
  ofile = paste0(key,'/',ofile_0)
  uploadStatus<-put_object(file = in_file,
                           object = ofile,
                           bucket = bucket,
                           headers = list(`x-amz-server-side-encryption` = 'AES256'))
  return (uploadStatus)
}

get_latest <- function (fileName,app_dir) {
  
  targetBucket<-'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  
  
  savedObject <- paste0(app_dir,'/',fileName)
  targetObject <- paste0(targetPath,'/',fileName)
  h<-head_object(targetObject, bucket = targetBucket)
  
  
  
  last_modified <- unlist(list(attributes(h)[["last-modified"]]))
  
  timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
  
  if(file.exists(timestampfile)) {
    old_last_modified<-readLines(timestampfile)
  } else {
    old_last_modified<-''
  }
  
  if (! identical(last_modified,old_last_modified) ) {
    downloadedFile<-save_object(targetObject, bucket = targetBucket, file = savedObject)
    write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
  }
}


put_latest <- function (fileName,app_dir) {
  
  
  targetBucket<-'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  savedObject <- paste0(app_dir,'/',fileName)
  targetObject <- paste0(targetPath,'/',fileName)
  
  last_modified <- as.character(file.info(savedObject)$ctime)
  
  timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
  
  if(file.exists(timestampfile)) {
    old_last_modified<-readLines(timestampfile)
  } else {
    old_last_modified<-''
  }
  
  if (! identical(last_modified,old_last_modified) ) {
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


trait_dt <- rbind(data.table(
  crop=c('Cotton','Cotton','Cotton'),
  questioncode=c('LP','LYLD_BE','SDCYLD_BE')
),
data.table(
  crop=c('OSR-Canola','OSR-Canola','OSR-Canola'),
  questioncode=c('MST_BE','TWT','GYLD_BE')
),
data.table(
  crop=c('Wheat','Wheat','Wheat'),
  # questioncode=c('MST_SA','TWT_SA','GYLD_SA')
  questioncode=c('MST','TWT_BE','GYLD_BE')

),
data.table(
  crop=c('Wheat','Wheat','Wheat'),
  # questioncode=c('MST_SA','TWT_SA','GYLD_SA')
  questioncode=c('MST','TWT_BE','GYLD_BE')
),
data.table(
  crop=c('Wheat','Wheat','Wheat'),
  # questioncode=c('MST_SA','TWT_SA','GYLD_SA')
  questioncode=c('MST','TWT_BE','GYLD_BE')
)
)

country_region_dt <- data.table(country=c('Brazil','Bangladesh','Paraguay','India','Philippines','Vietnam',
                                          'Canada','Thailand','South Africa','United States of America','Pakistan'),
                                region=c("LA","AP","LA","AP","AP","AP","NA","AP","EMEA","NA","AP"))

uom_file <- 'unit_conversion.txt'
get_latest(uom_file,app_dir)

unit_dt <- fread(paste0(app_dir,"/","unit_conversion.txt",na.strings = ""))[
][,REGION:=ifelse(is.na(REGION),'NA',REGION)]
unify_column_name(unit_dt,'l')

crop_v<-c("OSR-Canola","Cotton","Wheat","Corn","Soybeans")
country_v <- c('United States of America','Canada')

entry_sql_file <- paste0(app_dir,'/','gcp_velocity_entry_performance_data.sql')
entry_sql <- readr::read_file(entry_sql_file)

v_crop<-crop_v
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

entry_dt_2 <- entry_dt_1[
][((ese_isdeactivated=='False' | ese_isdeactivated=='false') & 
     (ea_isdeactivated=='False' | ea_isdeactivated=='false' | is.na(ea_isdeactivated)) &
     (isdeactivated_dsr=='False' | isdeactivated_dsr=='false' | is.na(isdeactivated_dsr)) &
     (isdeactivated_qaqc=='False' | isdeactivated_qaqc=='false' | is.na(isdeactivated_qaqc))
),]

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

put_latest(trait_file,app_dir)

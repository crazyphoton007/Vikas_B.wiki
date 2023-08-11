date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/soybean_date_to_week_mapping.csv",
  stringsAsFactors = F
)

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  this_week <- date_to_week_mapping %>% 
    filter(
      date == as.character(format(Sys.time(), "%Y-%m-%d"))
    )
  this_week <- this_week[1, 2]
  
  # overwrite this week for testing
  #this_week <- "week98"
  
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}

file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2022_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2021_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr3 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2020_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr4 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2019_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

# file_name_previous_yr5 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2018_weeklydata/",
#                                                      date_to_week_mapping = date_to_week_mapping)

dfS <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name, 
              stringsAsFactors = F)

if(length(file_name_previous) == 0) {
  dfS.previous <- dfS[0, ]
} else {
  dfS.previous <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous, stringsAsFactors = F)
}

if(length(file_name_previous_yr3) == 0) {
  dfS.previous.yr3 <- dfS[0, ]
} else {
  dfS.previous.yr3 <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_yr3, stringsAsFactors = F)
}

if(length(file_name_previous_yr4) == 0) {
  dfS.previous.yr4 <- dfS[0, ]
} else {
  dfS.previous.yr4 <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_yr4, stringsAsFactors = F)
}

# if(length(file_name_previous_yr5) == 0) {
#   dfS.previous.yr5 <- dfS[0, ]
# } else {
#   dfS.previous.yr5 <- s3read_using(FUN = read.csv,
#               bucket = "bay-breeding-np-nadit-635590664227",
#               object = file_name_previous_yr5, stringsAsFactors = F)
# }

#dfS <- dfS[0, ]
dfS.three.years <- dfS %>% 
  select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag) %>% 
  bind_rows(
    dfS.previous %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
  ) %>% 
  bind_rows(
    dfS.previous.yr3 %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
  ) %>% 
  bind_rows(
    dfS.previous.yr4 %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
   ) # %>% 
  # bind_rows(
  #   dfS.previous.yr5 %>% 
  #     select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
  #        SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
  #        ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
  #        YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
  #        CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
  #        CM_Trait_Matched_Flag)
  # )


dfS <- as.data.table(dfS)
dfS.previous <- as.data.table(dfS.previous)
dfS.three.years <- as.data.table(dfS.three.years)

# to map XtendFlex trait with common term across years
# > unique(dfS$CM_Trait_Group_H)
# [1] "XF"     "RR2X"   "ENLIST"

# > unique(dfS.previous$CM_Trait_Group_H)
# [1] "HT3"  "RR2X" "N/A" 

# > unique(dfS.three.years$CM_Trait_Group_H)
# [1] "XF"     "RR2X"   "ENLIST" "HT3"    "N/A"   
dfS.previous[, CM_Trait_Group_H := ifelse(CM_Trait_Group_H == 'HT3', 'XF', CM_Trait_Group_H)]
dfS.previous[, CM_Trait_Group_C := ifelse(CM_Trait_Group_C == 'HT3', 'XF', CM_Trait_Group_C)]
dfS.three.years[, CM_Trait_Group_H := ifelse(CM_Trait_Group_H == 'HT3', 'XF', CM_Trait_Group_H)]
dfS.three.years[, CM_Trait_Group_C := ifelse(CM_Trait_Group_C == 'HT3', 'XF', CM_Trait_Group_C)]
```

Quitting from lines 578-723 (Soy_Commercial_Report.Rmd) 
Error in generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2022_weeklydata/",  : 
  mutiple week data available
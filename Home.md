library(data.table) 
#install.packages("bit64")
library(bit64)
library(aws.s3)
library(tidyverse)
library(readxl)
# disable sicentific notation
options(scipen=999)  
##################################################################################################
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
this_week <- this_week[1, 2]

# overwrite this week for testing
#this_week <- "week99"

####################################################################################
# to do: need to update with 2022 data
td.data <- unique(data.table(s3read_using(FUN = read.csv,
                       bucket = "bay-breeding-np-nadit-635590664227",
                       object = "projects/nabd/commercial_report/commercial_H2H/TD_2023_Corn_Product_Performance_original.csv",
                       stringsAsFactors = F
                       )))



setnames(td.data, c("Crop.Name.SHH",                    
                    "Season.Name.SHH",                 
                    "Sub.Country.Name..State.Name.",
                    "Sub.Sub.Country.Name..County.Name.",
                    "Field.Location",
                    "Seed.Region.Name",
                    "Harvest.Type.SHH",
                    "Is.Irrigated.SHH",
                    "Test.Set.Stage.Name.SHH",
                    "Previous.Crop.Name.SHH",
                    "Field.Planting.Date.SHH",
                    "Test.Set.Name.SHH",
                    "Field.Name.SHH",
                    "Rep.Is.Relinquished.SHH",          
                    "Entry.Number..Check.",
                    "Seed.Brand.Name..Check.",          
                    "Seed.Product.Name..Check.",
                    "Seed.Trait.Name..Check.",
                    "Maturity.Rating..Check.",
                    "Obs.Rating..Check...English.",
                    "Entry.Number..Other.",
                    "Seed.Brand.Name..Other.",
                    "Seed.Product.Name..Other." ,
                    "Seed.Trait.Name..Other.",
                    "Maturity.Rating..Other.",
                    "Obs.Rating..Other...English.",
                    "Moisture.Rating..Check.",
                    "Moisture.Rating..Other." 
                    ),
c("CROP_NAME",                     
  "SEASON_YEAR",                   
  "SUBCOUNTRY_NAME" ,    
  "SUBSUBCOUNTRY_NAME",
  "BR_LOCN_NAME" ,                   
  #"BR_LOCN_REF_ID"  ,             
  "REGION_NAME" ,                
  "HARVEST_TYPE_NAME",                  
  "IS_IRRIGATED" ,                 
  "TEST_SET_STAGE",           
  "PREVIOUS_CROP_NAME" ,           
  "PLANTING_DATE" ,          
  "TEST_SET_NAME",                 
  "BR_FIELD_NAME",                    
  "REP_IS_RELINQUISHED" ,          
  #"REP_IS_ABANDONED",                  
  #"REP_IS_FINAL" ,                     
  "ENTRY_NUM_H" ,             
  "BRAND_NAME_H" ,          
  "PRODUCT_NAME_H" ,        
  "CM_TRAIT_H" ,          
  "CM_RM_H" ,          
  "YIELD_H",      
  "ENTRY_NUM_C",              
  "BRAND_NAME_C" ,          
  "PRODUCT_NAME_C" ,        
  "CM_TRAIT_C",           
  "CM_RM_C" ,          
  "YIELD_C",
  "MST_C",
  "MST_H"))

td.data <- td.data[!is.na(YIELD_H)&!is.na(YIELD_C)]

# td.data <- td.data %>% 
#   filter(
#     !PRODUCT_NAME_H %in% c("DKC51-99RIB", "DKC51-99", "206-11STXRIB", "206-11STX")
#   )
# t1 <- td.data[, list(CM_TRAIT_H)]
# t2 <- td.data[, list(CM_TRAIT_C)]
# setnames(t1, 'CM_TRAIT_H', 'CM_TRAIT')
# setnames(t2, 'CM_TRAIT_C', 'CM_TRAIT')
# t <- unique(rbind(t1, t2))
# write.csv(t, 't2.csv')
######################################################## remove specific products

# read in brand list for H2H, no duplicated brand
head.comp.brand.lst  <- unique(data.table(s3read_using( FUN = read.csv,
                        bucket = "bay-breeding-np-nadit-635590664227",
                        #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/Licensee_2020_corn.csv",
                        #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/Licensee_2021_corn.csv",
                        # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/Licensee_2022_corn.csv",
                        object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/Licensee_2023_corn.csv",
                        stringsAsFactors = F)))

# no duplicated trait
# trait.group  <- unique(data.table(s3read_using(FUN = read.csv,
#                         bucket = "bay-breeding-np-nadit-635590664227",
#                         #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/Competitive Product Trait Grouping.csv")))
#                 object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/Competitive Product Trait Grouping.csv")))

trait.group  <- unique(data.table(s3read_using(FUN = read.csv,
                                               bucket = "bay-breeding-np-nadit-635590664227",
                                               #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/Competitive Product Trait Grouping.csv")))
                                               # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/corn_trait_code_map.csv")))
                                               object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_trait_code_map.csv")))


############ product segment
# need another check for whether the county name has short cut which causes inconsitency
# no duplicated state, county combination
prod.segmt.raw <- data.table(unique(s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/product_segment_tccwarehouse.csv",
  #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/na_corn_soy_loc_rm_segment_2020_2021_BigQuery.csv",
  # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/na_corn_soy_loc_rm_segment_2021_2022_BigQuery.csv",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/na_corn_soy_loc_rm_segment_2022_2023_BigQuery.csv",
  stringsAsFactors = F
)))

# corn product segments
corn.prodsegmt <- unique(prod.segmt.raw[crop == 'Corn' & !is.na(product_segment), list(planting_year, country, State, County, product_segment)])

# to remove a county has two or more prodsegment assigned by different years
corn.prodsegmt[, prodsegmt_count := length(unique(product_segment)), by = c('country', 'State', 'County')]
prod.segmt <- corn.prodsegmt[prodsegmt_count == 1 | (prodsegmt_count >1 & planting_year == 2022)]

# keep single record if a county has multiple product segment
prod.segmt[, product_segment := paste0(sort(unique(product_segment)), collapse="|"), by = c('country', 'State', 'County')]
prod.segmt[,  c('planting_year', 'prodsegmt_count') := NULL]
setkey(prod.segmt, NULL)
prod.segmt <- unique(prod.segmt)
# colnames(prod.segmt) <- toupper(colnames(prod.segmt))
# setnames(prod.segmt, 'PRODUCT_SEGMENT', 'NA_ProdSegmt')


#prod.segmt <- unique(prod.segmt.raw[crop == 'Corn' & planting_year == 2021 & !is.na(product_segment), list(country, State, County, product_segment)])
setnames(prod.segmt, c('State', 'County'), c('subcountry_name', 'subsubcountry_name'))
prod.segmt <- prod.segmt %>% 
  distinct(subcountry_name, subsubcountry_name, product_segment) %>% 
  mutate(
    subsubcountry_name = case_when(
      (subsubcountry_name == "Virginia Beach" & subcountry_name == "Virginia") ~ "Virginia Beach City",
      (subsubcountry_name == "Suffolk" & subcountry_name == "Virginia") ~ "Suffolk City",
      (subsubcountry_name == "DeKalb" & subcountry_name == "Illinois") ~ "De Kalb",
      (subsubcountry_name == "DeWitt" & subcountry_name == "Illinois") ~ "De Witt",
      (subsubcountry_name == "LaSalle" & subcountry_name == "Illinois") ~ "La Salle",
      (subsubcountry_name == "LaPorte" & subcountry_name == "Indiana") ~ "La Porte",
      (subsubcountry_name == "O'Brien" & subcountry_name == "Iowa") ~ "O Brien",
      (subsubcountry_name == "Lac qui Parle" & subcountry_name == "Minnesota") ~ "Lac Qui Parle",
      (subsubcountry_name == "DeKalb" & subcountry_name == "Missouri") ~ "De Kalb",
      (subsubcountry_name == "LaMoure" & subcountry_name == "North Dakota") ~ "La Moure",
      T ~ subsubcountry_name
    )
  )

colnames(prod.segmt) <- toupper(colnames(prod.segmt))
setnames(prod.segmt, 'PRODUCT_SEGMENT', 'NA_ProdSegmt')

# prod.segmt <- prod.segmt %>% 
#   distinct(subcountry_name, subsubcountry_name, product_segment = product_segment_tccwarehouse) %>% 
#   mutate(
#     product_segment = gsub("NA-ProdSegmt-", "", product_segment),
#     subsubcountry_name = case_when(
#       (subsubcountry_name == "Virginia Beach" & subcountry_name == "Virginia") ~ "Virginia Beach City",
#       (subsubcountry_name == "Suffolk" & subcountry_name == "Virginia") ~ "Suffolk City",
#       (subsubcountry_name == "DeKalb" & subcountry_name == "Illinois") ~ "De Kalb",
#       (subsubcountry_name == "DeWitt" & subcountry_name == "Illinois") ~ "De Witt",
#       (subsubcountry_name == "LaSalle" & subcountry_name == "Illinois") ~ "La Salle",
#       (subsubcountry_name == "LaPorte" & subcountry_name == "Indiana") ~ "La Porte",
#       (subsubcountry_name == "O'Brien" & subcountry_name == "Iowa") ~ "O Brien",
#       (subsubcountry_name == "Lac qui Parle" & subcountry_name == "Minnesota") ~ "Lac Qui Parle",
#       (subsubcountry_name == "DeKalb" & subcountry_name == "Missouri") ~ "De Kalb",
#       (subsubcountry_name == "LaMoure" & subcountry_name == "North Dakota") ~ "La Moure",
#       T ~ subsubcountry_name
#     )
#   )
# colnames(prod.segmt) <- toupper(colnames(prod.segmt))

# with duplicated state, county
# prod.segmt.api <- unique(s3read_using(
#   read.csv,
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/product_segment_api.csv",
#   stringsAsFactors = F
# ))
# 
# 
# prod.segmt.api <- prod.segmt.api %>% 
#   distinct(subcountry_name, subsubcountry_name, product_segment_api)
# 
# colnames(prod.segmt.api) <- toupper(colnames(prod.segmt.api))

###################### location rm
loc.rm.corn <- unique(prod.segmt.raw[crop == 'Corn' & !is.na(location_rm), list(planting_year, country, State, County, location_rm)])

# to remove a county has two or more prodsegment assigned by different years
loc.rm.corn[, loc_rm_count := length(unique(location_rm)), by = c('country', 'State', 'County')]
loc.rm.2022.corn <- loc.rm.corn[loc_rm_count == 1 | (loc_rm_count >1 & planting_year == 2022)]

# keep single record if a county has multiple product segment
loc.rm.2022.corn[,  c('planting_year', 'loc_rm_count') := NULL]
# remove duplicte RM record in same county
loc.rm.2022.corn[, loc_RM := min(location_rm), by = c('country', 'State', 'County')]
loc.rm <- unique(loc.rm.2022.corn[, list(country, State, County, loc_RM) ])
#colnames(loc.rm) <- toupper(colnames(loc.rm))

#loc.rm.2021 <- unique(prod.segmt.raw[crop == 'Corn' & planting_year == 2021 & !is.na(location_rm), list(country, State, County, location_rm)])
# remove duplicte RM record in same county
#loc.rm.2021[, loc_RM := min(location_rm), by = c('country', 'State', 'County')]
#loc.rm <- unique(loc.rm.2021[, list(State, County, loc_RM) ])

loc.rm <- loc.rm %>%
  distinct(State, County, location_rm = loc_RM) %>%
  mutate(
    County = case_when(
      (County == "Suffolk" & State == "Virginia") ~ "Suffolk City",
      T ~ County

    )
  )
setnames(loc.rm, c('State', 'County'), c('subcountry_name', 'subsubcountry_name'))
colnames(loc.rm) <- toupper(colnames(loc.rm))

# # with duplicated state, county
# loc.rm <- unique(s3read_using(
#   read.csv,
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/location_rm_tccwarehouse.csv",
#   stringsAsFactors = F
# ))
# 
# 
# loc.rm <- loc.rm %>% 
#   distinct(subcountry_name, subsubcountry_name, location_rm = location_rm_tccwarehouse) %>% 
#   mutate(
#     location_rm = as.integer(gsub("RM-", "", location_rm, fixed = T)),
#     subsubcountry_name = case_when(
#       (subsubcountry_name == "Suffolk" & subcountry_name == "Virginia") ~ "Suffolk City",
#       T ~ subsubcountry_name
# 
#     )
#   )
# 
# colnames(loc.rm) <- toupper(colnames(loc.rm))

# with duplicated State and county
# loc.rm.api <- unique(s3read_using(read.csv,
#               bucket = "bay-breeding-np-nadit-635590664227",
#               object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/location_rm_api.csv",
#               stringsAsFactors = F
# ))
# 
# loc.rm.api <- loc.rm.api %>% 
#   distinct(subcountry_name, subsubcountry_name, location_rm_api)
# 
# colnames(loc.rm.api) <- toupper(colnames(loc.rm.api))

# actual.rm.api <- unique(s3read_using(read.csv,
#                                      bucket = "bay-breeding-np-nadit-635590664227",
#                                      object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/actual_rm_api.csv",
#                                      stringsAsFactors = F
# ))
# colnames(actual.rm.api) <- toupper(colnames(actual.rm.api))

actual.rm <- unique(prod.segmt.raw[crop == 'Corn' & planting_year == 2022 & !is.na(actual_rm), list(field_id, actual_rm)])
setnames(actual.rm, c("field_id", "actual_rm"), c("MIDAS_FIELD_ID", "ACTUAL_RM"))

# actual.rm.raw <- unique(s3read_using(read_xlsx,
#                                  bucket = "bay-breeding-np-nadit-635590664227",
#                                  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/TD_NA_2020_actual_rm.xlsx",
#                              
# ))
# 
# actual.rm <- actual.rm.raw %>% 
#   distinct(subcountry_name = State, subsubcountry_name = County, br_field_name = field_name, actual_rm)
# colnames(actual.rm) <- toupper(colnames(actual.rm))

################ product age
# no duplicated head product name
prod.age.h.raw <- unique(data.table(s3read_using(FUN = read.csv,
            bucket = "bay-breeding-np-nadit-635590664227",            
            #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/2020_US_CORN_AGE.csv",
            #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/2021_US_CORN_AGE.csv",
            # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/2022_US_CORN_AGE.csv",
            object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/2023_US_CORN_AGE.csv",
            stringsAsFactors = F)))

prod.age.h <- prod.age.h.raw[!is.na(PROJECTED_AGE)]
prod.age.h <- prod.age.h %>% 
  select(PRODUCT_NAME, PROJECTED_AGE_H = PROJECTED_AGE) %>% 
  mutate(
    PRODUCT_NAME_Alias_H = gsub("RIB","",PRODUCT_NAME),
    PROJECTED_AGE_H = as.character(PROJECTED_AGE_H)
  ) %>% 
  select(-PRODUCT_NAME) %>% 
  distinct()

# no duplicated competitor product name
prod.age.c.raw <- unique(data.table(s3read_using(FUN = read.csv,
                                            bucket = "bay-breeding-np-nadit-635590664227",            
                                            #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/PN_Commercial_Age_2020.csv",
                                            #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/PN_Commercial_Age_2021.csv",
                                            # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/PN_Commercial_Age_2022.csv",
                                            object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/PN_Commercial_Age_2023.csv",
                                            stringsAsFactors = F)))

# Update on 8/29/2022: need to update to Product_Age_2023 = Product_Age_2022 + 1
# prod.age.c <- prod.age.c.raw %>% 
#   select(PRODUCT_NAME_Alias_C = hybrid, PROJECTED_AGE_C = (Product_Age_2022 + 1)) %>% 
#   distinct()

prod.age.c.raw[, Product_Age_2023 := Product_Age_2022 + 1]
prod.age.c <- unique(prod.age.c.raw[, list(hybrid, Product_Age_2023)])
setnames(prod.age.c, c('hybrid', 'Product_Age_2023'), c('PRODUCT_NAME_Alias_C', 'PROJECTED_AGE_C'))
  
#### disease class
disease.class <- unique(data.table(s3read_using(FUN = read.csv,
                                    bucket = "bay-breeding-np-nadit-635590664227",            
                                    #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/corn_disease_class_2020.csv",
                                    #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/corn_disease_class_2021.csv",
                                    # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/corn_disease_class_2022.csv",
                                    object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_disease_class_2023.csv",
                                    stringsAsFactors = F)))


disease.class.brandgroup <- disease.class %>%
  left_join(head.comp.brand.lst %>%
              select(BRAND, Brand_Group), by = c("brand" = "BRAND"))

disease.class.brandgroup <- disease.class.brandgroup %>%
  rowwise() %>%
  mutate(
    Disease_Class_Nomenclature = if_else(Brand_Group == "Dekalb",
                                         "Disease Shield",
                                         if_else(Brand_Group == "Channel",
                                                 "Channel Protexus",
                                                 if_else(Brand_Group == "Regional",
                                                         "Regional Brands FortiField",
                                                         'Unknown'))
                                         )
  ) %>%
  rename(Product = product) %>%
  data.table()
disease.class.brandgroup[, PRODUCT_NAME_Alias := gsub("RIB", "", Product)]
###################################################################################################################################################
# stress <- data.table(s3read_using(read.csv,
#                                   object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2021/usa_2021_corn_md_field_es.csv",
#                                   bucket = "bay-breeding-np-nadit-635590664227"))
# stress.2021 <- unique(stress[year == 2021, list(field_id, vegetative_drought_stress_level, flowering_drought_stress_level, grainfill_drought_stress_level, overall_drought_stress_level, 
#                                                 overall_heat_stress_level, comb_stress_score_cat, field_weather_scenario, field_soil_scenario, field_env_scenario)])
# setnames(stress.2021, 'field_id', "FIELD_ID")
# stress.2021[, FIELD_ID := as.character(FIELD_ID)]
# trait.mean.data <- merge(trait.mean.data, stress.2021, by = "BR_FIELD_ID", all.x = TRUE)
################################################################################################################################################
# read in CRW field classification based on pest trap data
# crw.c <- data.table(s3read_using(read_xlsx,
#                                  object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2021/NF-locations-CRWRisk-withFLAGS.xlsx",
#                                  bucket = "bay-breeding-np-nadit-635590664227"))
# 
# setnames(crw.c, c("CRW Risk value", "Risk Estimated", "CRW Class"), c("CRW_Risk_value", "Risk_Estimated", "CRW_Class"))
# crw.c <- unique(crw.c[!(is.na(CRW_Class) | CRW_Class == 'NA'), list(FieldID, CRW_Class)])
# crw.c[, BR_FIELD_ID := gsub("F", "", FieldID)]
# crw.c[, FieldID := NULL]
#################################################################################################################################################

head.brands <- head.comp.brand.lst[Brand_Company =='BAYER']
head.brands[, Brand_Company := NULL]
setnames(head.brands, c('BRAND', 'Brand_Group'), c('BRAND_NAME_H', 'BRAND_GROUP_H'))
comp.brands <- head.comp.brand.lst[Brand_Company =='Competitor']
comp.brands[, Brand_Company := NULL]
setnames(comp.brands, c('BRAND', 'Brand_Group'), c('BRAND_NAME_C', 'BRAND_GROUP_C'))

# merge data
h2h.h <- merge(td.data, head.brands, by = "BRAND_NAME_H")
h2h.hc <- merge(h2h.h, comp.brands, by = "BRAND_NAME_C")


head.trait <- copy(trait.group)
setnames(head.trait, c('COMP_TRAIT', 'COMP_Grouping'), c('CM_TRAIT_H', 'CM_Trait_Group_H'))
comp.trait <- copy(trait.group)
setnames(comp.trait, c('COMP_TRAIT', 'COMP_Grouping'), c('CM_TRAIT_C', 'CM_Trait_Group_C'))


h2h.hc.trait1 <- merge(h2h.hc, head.trait, by = 'CM_TRAIT_H', all.x = TRUE)
h2h.hc.trait2 <- merge(h2h.hc.trait1, comp.trait, by = 'CM_TRAIT_C', all.x = TRUE)
h2h.hc.trait2$CM_Trait_Group_H <- as.character(h2h.hc.trait2$CM_Trait_Group_H)
h2h.hc.trait2$CM_Trait_Group_C <- as.character(h2h.hc.trait2$CM_Trait_Group_C)

h2h.hc.trait2[, CM_Trait_Group_H := ifelse(is.na(CM_Trait_Group_H) | CM_Trait_Group_H == 'NA', 'N/A', CM_Trait_Group_H)]
h2h.hc.trait2[, CM_Trait_Group_C := ifelse(is.na(CM_Trait_Group_C) | CM_Trait_Group_C == 'NA', 'N/A', CM_Trait_Group_C)]

# compute RM and trait value difference between comparison and head
h2h.hc.trait2[, c("RM_Diff", "Yield_Diff", "MST_Diff") := list((CM_RM_C - CM_RM_H), (YIELD_H - YIELD_C), (MST_H - MST_C))]

h2h.final <- h2h.hc.trait2[abs(RM_Diff) <= 2]
h2h.final$PRODUCT_NAME_H <- as.character(h2h.final$PRODUCT_NAME_H)
h2h.final$PRODUCT_NAME_C <- as.character(h2h.final$PRODUCT_NAME_C)
# to remove duplicate records
h2h.final <- h2h.final[PRODUCT_NAME_H != PRODUCT_NAME_C]

h2h.final[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]

#
h2h.final[, Yld_Diff_Less75_flag := ifelse(abs(Yield_Diff) <= 75, T, F)]
h2h.final[, Yld_Diff_Less100_flag := ifelse(abs(Yield_Diff) < 100, T, F)]

h2h.final[, CM_Trait_Matched_Flag := ifelse(CM_Trait_Group_H == CM_Trait_Group_C, T, F)]

h2h.final[, Prod_RM_Group := as.character(cut(CM_RM_H, breaks=c(60, 77, 82, 87, 92, 97, 102, 107, 112, 117, 122, 127, 132),
                                              labels = c(75, 80, 85, 90, 95, 100, 105, 110, 115, 120, 125, 130),
                                              include.lowest=TRUE, right = TRUE))]





h2h.final[, PRODUCT_NAME_Alias_H := gsub("RIB", "", PRODUCT_NAME_H)]
h2h.final[, PRODUCT_NAME_Alias_C := gsub("RIB", "", PRODUCT_NAME_C)]

# remove any head product name with RIB sicne product age file does not have 'RIB' as part of product name
h2h.final <- merge(h2h.final, prod.age.h, by = 'PRODUCT_NAME_Alias_H', all.x = TRUE)

# add competitor product age
h2h.final <- merge(h2h.final, prod.age.c, by = 'PRODUCT_NAME_Alias_C', all.x = TRUE)


# merge with disease classification data
dis.prod <- unique(disease.class.brandgroup[, list(PRODUCT_NAME_Alias, Disease_Class_Nomenclature)])
setnames(dis.prod, 'PRODUCT_NAME_Alias', 'PRODUCT_NAME_H')

h2h.final <- merge(h2h.final, dis.prod, by = 'PRODUCT_NAME_H', all.x = TRUE)

# merge with CRW_Class data


# remove duplicate records
setkey(h2h.final, NULL)

h2h.final <- unique(h2h.final)

outfile = paste0("TD_2021_Corn_H2H_Report_",format(Sys.Date(),format = "%b_%d_%Y"), "_", this_week,".csv")
s3write_using(h2h.final, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              # object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/",outfile),row.names= FALSE)
              object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",outfile),row.names= FALSE)


# add product segment from api and tccwarehouse, one county belongs to two prod segmt might cause extra data points
# verify it when 2020 data comes
h2h.final.prodsegmt <- h2h.final %>% 
  left_join(prod.segmt, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # left_join(prod.segmt.api, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # mutate(PRODUCT_SEGMENT = if_else(is.na(PRODUCT_SEGMENT) & !is.na(PRODUCT_SEGMENT_API),
  #                                  PRODUCT_SEGMENT_API,
  #                                  PRODUCT_SEGMENT)) %>% 
  # select(-PRODUCT_SEGMENT_API) %>% 
  distinct()


# add loc rm from api and tccwarehouse, one county two location rm
h2h.final.prodsegmt.locRM <- h2h.final.prodsegmt %>% 
  left_join(loc.rm, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # left_join(loc.rm.api, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # mutate(LOCATION_RM = if_else(is.na(LOCATION_RM) & !is.na(LOCATION_RM_API),
  #                              LOCATION_RM_API,
  #                              LOCATION_RM)) %>% 
  # select(-LOCATION_RM_API) %>% 
  distinct()


# add actual rm 
setnames(actual.rm, "MIDAS_FIELD_ID", "BR_FIELD_NAME")
actual.rm[, BR_FIELD_NAME := as.character(BR_FIELD_NAME)]
h2h.final.prodsegmt.locRM.actualRM <- h2h.final.prodsegmt.locRM %>% 
  #left_join(actual.rm, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME", "BR_FIELD_NAME")) %>% 
  left_join(actual.rm, by =  "BR_FIELD_NAME") %>% 
  #mutate(SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME))
  distinct()

# merge with stress data
# substrRight <- function(x, n){
#   substr(x, nchar(x)-n+1, nchar(x))
# }
# 
# h2h.final.prodsegmt.locRM.actualRM [, FIELD_ID := as.character(substrRight(BR_FIELD_NAME, 15))]
# h2h.final.prodsegmt.locRM.actualRM <- merge(h2h.final.prodsegmt.locRM.actualRM, stress.2021, by ='FIELD_ID', all.x = TRUE)

# h2h.final.prodsegmt.locRM.actualRM <- h2h.final.prodsegmt.locRM %>% 
#   left_join(actual.rm, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME", "BR_FIELD_NAME")) %>% 
#   mutate(SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME))

  # left_join(
  #   actual.rm.api %>%
  #     distinct(SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, ACTUAL_RM_API = ACTUAL_RM, BR_FIELD_NAME = FIELD_NAME),
  #   by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME", "BR_FIELD_NAME")
  # )

# h2h.previous.year <- s3read_using(
#   read.csv, 
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Dec_29_2020_week14.csv",
#   stringsAsFactors = F
# )

# h2h.previous.year.subset <- h2h.previous.year %>% 
#   mutate(
#     Prod_RM_Group = as.character(Prod_RM_Group),
#     PROJECTED_AGE_H = Age_in_2020,
#     PRODUCT_NAME_Alias_H = PRODUCT_NAME_Alias
#   ) %>% 
#   select(-Age_in_2020, -PRODUCT_NAME_Alias) %>% 
#   left_join(loc.rm %>%
#               mutate(SUBCOUNTRY_NAME = tolower(SUBCOUNTRY_NAME),
#                      SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME)), by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>%
#   # left_join(loc.rm.api %>%
#   #             mutate(SUBCOUNTRY_NAME = tolower(SUBCOUNTRY_NAME),
#   #                    SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME)), by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>%
#   # mutate(LOCATION_RM = if_else(is.na(LOCATION_RM) & !is.na(LOCATION_RM_API),
#   #                              LOCATION_RM_API,
#   #                              LOCATION_RM)) %>%
#   # select(-LOCATION_RM_API) %>%
#   distinct()

# h2h.two.years <- h2h.final.prodsegmt.locRM.actualRM %>% 
#   bind_rows(h2h.previous.year.subset)
# 
# 
# #write the final H2H file to s3
# s3write_using(h2h.two.years, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
# object = "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Spotfie.csv",row.names= FALSE)

s3write_using(h2h.final.prodsegmt.locRM.actualRM, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
               # object = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Spotfie.csv",row.names= FALSE)
               object = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Spotfie.csv",row.names= FALSE)

# # write data to 2020 folder so that do not need to update Spotfire              
# s3write_using(h2h.final.prodsegmt.locRM.actualRM, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
#               # object = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Spotfie.csv",row.names= FALSE)
#               object = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Spotfie.csv",row.names= FALSE)

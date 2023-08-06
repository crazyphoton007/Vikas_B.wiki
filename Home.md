unique(entry_dt_trait_0$crops)
unique(trait_dt$crop)


first_merge <- merge(entry_dt_trait_0, trait_dt, 
                     by.x=c("crops","questioncode"), 
                     by.y=c("crop","questioncode"))
unique(first_merge$crops)


second_merge <- merge(first_merge, unit_dt, 
                      by.x=c("region","crops","uomcode"), 
                      by.y=c("region","crop","unit_old"))
unique(second_merge$crops)


unique(first_merge[first_merge$crops %in% c('soyabeans', 'corn'), ]$uomcode)
unique(unit_dt[unit_dt$crop %in% c('soyabeans', 'corn'), ]$unit_old)


unique(entry_dt_trait_0$crops
+ )
[1] "Wheat"      "Cotton"     "OSR-Canola" "Corn"       "Soybeans"  
> unique(trait_dt$crop)
[1] "Cotton"     "Wheat"      "OSR-Canola" "Soybeans"   "Corn"      
> first_merge <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
> unique(first_merge$crops)
[1] "Corn"       "Cotton"     "OSR-Canola" "Soybeans"   "Wheat"     
> second_merge <- merge(first_merge, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old"))
> unique(second_merge$crops)
[1] "Cotton"     "OSR-Canola" "Wheat"     
> unique(first_merge[first_merge$crops %in% c('soyabeans', 'corn'), ]$uomcode)
character(0)
> unique(unit_dt[unit_dt$crop %in% c('soyabeans', 'corn'), ]$unit_old)
character(0)

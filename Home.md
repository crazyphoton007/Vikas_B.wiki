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

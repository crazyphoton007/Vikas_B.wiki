corn_soy_test_trait <- merge_test_trait[merge_test_trait$crops %in% c("Corn", "Soybeans"),]

corn_soy_test_unit <- merge(corn_soy_test_trait, 
                            unit_dt, 
                            by.x=c("region","crops","uomcode"), 
                            by.y=c("region","crop","unit_old")
                            )


print(unique(corn_soy_test_unit$crops))

unique(corn_soy_test_trait[,c("region", "crops", "uomcode")])

unique(unit_dt[unit_dt$crop %in% c("Corn", "Soybeans"), c("region", "crop", "unit_old")])

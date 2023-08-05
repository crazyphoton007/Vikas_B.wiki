corn_soy_test_trait$uomcode[corn_soy_test_trait$uomcode == "KG_PER_HL"] <- "Kilograms/Hectoliter"

corn_soy_test_unit <- merge(corn_soy_test_trait, 
                            unit_dt, 
                            by.x=c("region","crops","uomcode"), 
                            by.y=c("region","crop","unit_old")
                            )
print(unique(corn_soy_test_unit$crops))

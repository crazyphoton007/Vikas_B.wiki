corn_soy_test_trait[corn_soy_test_trait$uomcode == "DATE", ]





filtered_trait <- corn_soy_test_trait[corn_soy_test_trait$uomcode != "DATE", ]
corn_soy_test_unit_2 <- merge(filtered_trait, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old"))
print(unique(corn_soy_test_unit_2$crops))



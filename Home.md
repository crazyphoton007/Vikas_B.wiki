merge_test_trait <- merge(entry_dt_trait_0,
                          trait_dt,
                          by.x=c("crops","questioncode"),
                          by.y=c("crop","questioncode")
                          )
print(unique(merge_test_trait$crops))


merge_test_unit <- merge(merge_test_trait,
                         unit_dt,
                         by.x=c("region","crops","uomcode"),
                         by.y=c("region","crop","unit_old")
                         )
print(unique(merge_test_unit$crops))

sum(is.na(merge_test_trait$value))
sum(is.na(merge_test_unit$value))

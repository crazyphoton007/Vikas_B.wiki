sum(entry_dt_trait_0$crops == "Corn" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))
sum(entry_dt_trait_0$crops == "Soybeans" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))

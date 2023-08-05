sum(entry_dt_trait_0$crops == "Corn" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))
sum(entry_dt_trait_0$crops == "Soybeans" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))

unique(unit_dt$crop)
[1] "Corn"       "Soybeans"   "Wheat"      "OSR-Canola" "Cotton"    
> unique(trait_dt$crop)
[1] "Cotton"     "Wheat"      "OSR-Canola" "Soybeans"   "Corn"      
> sum(entry_dt_trait_0$crops == "Corn" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))
[1] 0
> sum(entry_dt_trait_0$crops == "Soybeans" & !(entry_dt_trait_0$region %in% unit_dt$region) & !(entry_dt_trait_0$uomcode %in% unit_dt$unit_old))
[1] 0
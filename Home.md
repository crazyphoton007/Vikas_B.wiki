> corn_soy_test_trait <- merge_test_trait[merge_test_trait$crops %in% c("Corn", "Soybeans"),]
> corn_soy_test_unit <- merge(corn_soy_test_trait, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old") )
> print(unique(corn_soy_test_unit$crops))
character(0)
> unique(corn_soy_test_trait[,c("region", "crops", "uomcode")])
   region    crops   uomcode
1:     NA     Corn       PCT
2:     NA     Corn      DATE
3:     NA     Corn KG_PER_HL
4:     NA Soybeans      DATE

unique(unit_dt[unit_dt$crop %in% c("Corn", "Soybeans"), c("region", "crop", "unit_old")])

region     crop             unit_old
 1:     NA     Corn              Percent
 2:     NA     Corn     Quintals/Hectare
 3:     NA     Corn Kilograms/Hectoliter
 4:     NA Soybeans              Percent
 5:     NA Soybeans     Quintals/Hectare
 6:     AF     Corn              Percent
 7: Africa     Corn                  PCT
 8:     AF     Corn     Quintals/Hectare
 9: Africa     Corn               Q_HA_0
10:     AF     Corn Kilograms/Hectoliter
11: Africa     Corn            KG_PER_HL
12:     AF Soybeans              Percent
13:     AF Soybeans     Quintals/Hectare
14:     AP     Corn              Percent
15:     AP     Corn     Quintals/Hectare
16:     AP     Corn Kilograms/Hectoliter
17:     AP Soybeans              Percent
18:     AP Soybeans     Quintals/Hectare
19:     EU     Corn              Percent
20:     EU     Corn     Quintals/Hectare
21:     EU     Corn Kilograms/Hectoliter
22:     EU Soybeans              Percent
23:     EU Soybeans     Quintals/Hectare
24:     LA     Corn              Percent
25:     LA     Corn     Quintals/Hectare
26:     LA     Corn Kilograms/Hectoliter
27:     LA Soybeans              Percent
28:     LA Soybeans     Quintals/Hectare
    region     crop             unit_old
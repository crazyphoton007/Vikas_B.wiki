> unique(tolower(entry_dt_0$crops))
[1] "cotton"     "wheat"      "osr-canola"
> nrow(entry_dt_0)
[1] 3160514
> unique(entry_dt_0$crops)
[1] "Cotton"     "Wheat"      "OSR-Canola"
> unique(entry_dt_0[grepl("(?i)soybean", crops)$crops)
Error: unexpected ')' in "unique(entry_dt_0[grepl("(?i)soybean", crops)$crops)"
> sum(is.na(entry_dt_0$crops))
[1] 0
> table(entry_dt_0$crops)

    Cotton OSR-Canola      Wheat 







echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile









/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"




/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install --with-libcurl r


remove.packages("RCurl")
install.packages("RCurl")

sudo apt-get update
sudo apt-get install libcurl4-openssl-dev

brew install curl


install.packages("RCurl")

install.packages("RCurl", lib = .libPaths()[1])

install.packages("RCurl", type="source")

















runApp()
Warning in FUN(X[[i]], ...) :
  Failed to infer source for package 'RCurl'; using latest available version on CRAN instead
Warning: Unable to package DESCRIPTION files: Couldn't find DESCRIPTION file for RCurl
Error: 
* Content depends on package "RCurl" but it is not installed. Please resolve before continuing.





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
**********************
> for (crop in names(allowed_brands)) {
+     print(crop)
+     print(unique(second_merge[second_merge$crops == crop,]$brand_name))
+     print(allowed_brands[[crop]])
+ }
[1] "Corn"
 [1] NA                         "DEKALB"                  
 [3] "MONSANTO"                 "PIONEER"                 
 [5] "CORN STATES"              "STONE SEED"              
 [7] "FONTANELLE"               "STEWART"                 
 [9] "LEWIS HYBRIDS"            "CHANNEL"                 
[11] "SPECIALTY HYBRIDS"        "HUBNER"                  
[13] "KRUGER"                   "GOLD COUNTRY"            
[15] "JUNG"                     "REA"                     
[17] "BREVANT"                  "DEKALB PRE-COMM ALT-CODE"
[19] "TRELAY"                   "WYFFELS HYBRIDS"         
[21] "HARTZ"                    "ASGROW"                  
[23] "CROW'S"                   "LICENSEE"                
[1] "Dekalb"  "Channel"
[1] "Soybean"
character(0)
[1] "Asgrow"  "Channel" "Deklab" 
[1] "Cotton"
[1] NA          "MONSANTO"  "DELTAPINE" "FIBERMAX" 
[1] "Deltapine"
[1] "Wheat"
 [1] "LIMAGRAIN CEREAL SEEDS"    "MONSANTO"                 
 [3] "WESTBRED, LLC"             "PUBLIC"                   
 [5] "LICENSEE"                  "SYNGENTA"                 
 [7] NA                          "PFLANZENZUCHT OBERLIMPURG"
 [9] "AGRIPRO"                   "PLAINSGOLD"               
[11] "HUBNER"                    "AGRIMAXX"                 
[13] "PIONEER"                  
[1] "Wesbred"
[1] "Canola"
character(0)
[1] "Dekalb"
entry_dt_trait_0 <- entry_dt_2[
+ ][,in_use:=ifelse( (crops=='Cotton'), 
+                    # ifelse( ((substr(set_name,1,3)=='NTB') & (substr(product_name,1,2)=='DP')),1,0),
+                    ifelse( (substr(set_name,1,3)=='NTB'), 
+                            ifelse( !(stage=='CM') , 1, 
+                                    ifelse((stage=='CM') & (substr(product_name,1,2)=='DP'), 1, 0)),
+                            0),
+                    1), # may add other constraints for different crops
+ ][in_use==1,
+ ][,in_use:=NULL,
+   # ][questioncode %in% c("MST","MST_BE","MST_SA","TWT","YLD","GYLD","GYLD_BE"),
+ ]
> entry_dt_trait_1 <- merge(merge(entry_dt_trait_0,
+                                 trait_dt,
+                                 by.x=c("crops","questioncode"),
+                                 by.y=c("crop","questioncode")
+ )[,value:=as.numeric(value),],
+ unit_dt,
+ by.x=c("region","crops","uomcode"),
+ by.y=c("region","crop","unit_old")
+ )[
+ ][,value:=round(value*adjustment,2),
+ ]
Warning message:
In eval(jsub, SDenv, parent.frame()) : NAs introduced by coercion
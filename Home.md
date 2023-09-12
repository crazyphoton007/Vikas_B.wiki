Create the Script
In the IDE, create an R script file (File —>  New File —>  R Script) with the below contents and run the entire block. 

---
title: "Get Content List"
output: html_notebook
---

```{r}
connectServer <- Sys.getenv("CONNECT_SERVER")
apiKey <- Sys.getenv("CONNECT_API_KEY")

library(httr)

result <- GET(paste0(connectServer, '__api__/v1/content'),
add_headers(Authorization = paste("Key", apiKey)))

content(result)
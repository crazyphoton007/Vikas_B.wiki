> entry_dt_0 <- bq_table_download(bq_dataset_query(
+   "bcs-breeding-datasets.velocity",
+   entry_query,
+   destination_table = NULL,
+   billing = NULL,
+   quiet = NA
+ ),
+ # page_size = 10000,
+ bigint="integer64"
+ )
Running job 'bcs-breeding-datasets.job_HF9SCG-E8PEu-xSYjNIGkRUE9L0H.US'...
Complete
Billed: 47.73 GB
Downloading first chunk of data.
Received 15,722 rows in the first chunk.
Downloading the remaining 7,121,540 rows in 604 chunks of (up to) 11,791 rows.
Warning message:                                                          
In class(obj) <- c("scalar", class(obj)) :
  Setting class(x) to multiple strings ("scalar", "SQL", ...); result will no longer be an S4 object
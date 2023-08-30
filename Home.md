from google.cloud import bigquery

client = bigquery.Client()
table_id = 'bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily'

job = client.load_table_from_dataframe(h2h.match.df.final2, table_id)
job.result()  # Wait for the job to finish

if job.errors:
    for error in job.errors:
        print(error)

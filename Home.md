import boto3
import os
import pandas as pd
from datetime import datetime
import smtplib
import ssl
import time
from email import encoders
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email.mime.text import MIMEText
from email.utils import COMMASPACE, formatdate
os.environ['TZ'] = 'America/Chicago'
time.tzset()


s3 = boto3.client(
    service_name = 's3',
    region_name = os.environ['AWS_DEFAULT_REGION'],
    aws_access_key_id = os.environ['AWS_ACCESS_KEY_ID'],
    aws_secret_access_key = os.environ['AWS_SECRET_ACCESS_KEY']
)

this_date = datetime.today().strftime("%b_%d_%Y")
emails_list_response = s3.get_object(
    Bucket = "bay-breeding-np-nadit-635590664227",
    Key = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/emails_list_2023.csv"
)
emails = pd.read_csv(emails_list_response['Body'])
emails_list = list(emails.Daily_Emails.dropna())



html_message = "<body><p style='font-size:20px;''>All, <br> \
    <br> \
    Attached is the 2023 NA Corn commercial product performance daily summary. \
    The report provides a balanced measure of how Bayer commercial germplasm (launched products and new deploys)\
    performs relative to Pioneer commercial germplasm in the Breeding PCM4 and CM trials looking at like vs like trait packages \
    (Above Ground, Above and Below Ground). The report is 'live' and runs every day with whatever data has been harvested to that point.<br>\
    <br>\
    The Head to Head data and detail version of the summaries can be found in the <a href='http://spotfire-app.monsanto.com/spotfire/wp/OpenAnalysis?file=/Breeding/NA%20Breeding%20Insight/Corn/NA_Corn_2023_Breeding_Performance_Daily_Report_Dashboard'>Spotfire Link</a>. <br> \
    <br> \
    If you have any question on the report, please directly contact <a href='mailto:zhi.yin@bayer.com'>Zhi Yin</a> \
    <br> \
    Best Regards, <br> \
    NA Breeding Data and Insights Team </p> </body>"


objects = s3.list_objects_v2(
    Bucket = "bay-breeding-np-nadit-635590664227",
    Prefix = "projects/nabd/commercial_report/corn/outputfiles/breeding_2023/",
    StartAfter = "projects/nabd/commercial_report/corn/outputfiles/breeding_2023/"
)['Contents']

files = []
for obj in objects:
    if ((os.path.splitext(obj['Key'])[0][-11:] == this_date)):
        files.append(obj['Key'])
# extra_files = ["projects/nabd/commercial_report/corn/outputfiles/commercial_2021/document.pdf"]
# files.extend(extra_files)

if len(files) != 1:
    raise Exception("More or less than 1 pdf is available")
errro:
Exception                                 Traceback (most recent call last)
<ipython-input-7-a732257d1a04> in <module>
      1 if len(files) != 1:
----> 2     raise Exception("More or less than 1 pdf is available")

Exception: More or less than 1 pdf is available


https://spotfire-app.monsanto.com/spotfire/wp/OpenAnalysis?file=3c03ff79-541d-49a7-9966-8d409d26af28


html_message = """
<body>
    <p style='font-size:20px;'>
        All, <br> 
        <br> 
        Attached is the 2023 NA Corn commercial product performance daily summary. 
        The report provides a balanced measure of how Bayer commercial germplasm (launched products and new deploys)
        performs relative to Pioneer commercial germplasm in the Breeding PCM4 and CM trials looking at like vs like trait packages 
        (Above Ground, Above and Below Ground). The report is 'live' and runs every day with whatever data has been harvested to that point.<br>
        <br>
        The Head to Head data and detail version of the summaries can be found in the 
        <a href='https://spotfire-app.monsanto.com/spotfire/wp/OpenAnalysis?file=3c03ff79-541d-49a7-9966-8d409d26af28'>Spotfire Link</a>. <br>
        <br> 
        If you have any question on the report, please directly contact <a href='mailto:zhi.yin@bayer.com'>Zhi Yin</a> 
        <br> 
        Best Regards, <br> 
        NA Breeding Data and Insights Team 
    </p>
</body>
"""

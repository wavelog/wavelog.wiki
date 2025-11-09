**Why does the LoTW confirmation badge in logbook overview and logbook advanced show outdated data?**

Information regarding the last upload to LoTW for the DX station is based on so called "lotw-user-activity.csv" file. This file is provided by LoTW and contains the last upload date for every call. Apparently this file is only updated once a week around 1000z on Sundays. The Wavelog cron job for this is set to import the file once a week on Sundays This results in a time difference of up to a week. Last LoTW upload date and time for a specific callsign can be looked up on [Logbook Find Call](https://lotw.arrl.org/lotwuser/act?awg_id=&ac_acct=) or using the link "Last Upload" on the QSO details modal. This requires a valid and logged in LoTW account.

**The upload to LoTW was successful but the import failed according to LoTW status. Why are my QSOs sent as marked anyway?**

LoTW upload and processing of the log happen asynchronously. The log is uploaded and processed independently by the LoTW queue. Therefore Wavelog cannot process the results of the import. QSOs are marked as uploaded as soon as the upload of the file itself is successful.

**Uploads to LoTW work fine but LoTW download seems broken. Why?**

Check the credentials for your LoTW account. Uploads of logs are just using the LoTW certificate without username/password. The download instead uses username and password. If you changed your password on LoTW but not in Wavelog this results in failed downloads of matches from LoTW.
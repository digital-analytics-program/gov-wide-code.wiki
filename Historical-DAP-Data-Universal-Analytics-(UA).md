# How to Download historical DAP agency data from Universal Analytics (UA)

This page provides instructions for two options to export and download data from the DAP GA360 Gov-wide Universal Analytics property.

## Option A: ​​Export Your Data Manually (Note: this option has a limitation of 5000 rows)

1. Open the DAP Universal Analytics standard report of interest in your agency profile and customize it accordingly. 
* Example: I need to export my referral reports from Jan 2022 - March 2024 
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/bae91db8-1d16-4030-821e-c7c8ce8ce585)

2. Click EXPORT in the upper right corner and select your preferred file extension (.pdf, .xlsv, .csv)
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/4daa23f4-3ca3-4dcf-b48b-b50a99e2db16)


## **Option B:**  Google Sheets Add-on

1. Another option is Install the [Google Sheets add-on for Analytics](https://workspace.google.com/marketplace/app/google_analytics/477988381226)
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/bf81eafa-c123-40e6-a48b-b8b90ee67b65)

2. Make a copy of [this template report Google created](https://docs.google.com/spreadsheets/d/1zXEBEQQk6TPeGb7-Wm2J0uM0q0XnTdJqrfikCTmYs8c/copy)
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/142c87fd-da13-4f4c-9987-5e481c5aeae8)

3. Replace the 'View ID' in Row 3 with the View ID for your property and also update the date ranges. Note that adding significantly large date ranges might cause the add-on to fail. 
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/528dd119-cb87-4aaf-b413-7fdd6ed5cf56)

4. Then run the reports. This will export data for the most commonly used reports from the GA UI. You will need to repeat this process for every View of data you want to archive.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/bed4cbe8-f01c-4c0e-8c79-7dd2f77d7c1c)

# DAP Universal Analytics Historical Data Availability

Granularity | Start Date | End Date
-- | -- | --
Weekly and Monthly | 01/01/2021 | 01/24/2024
Monthly | 01/01/2021 | 01/01/2012

Events | Metrics |   |  
-- | -- | -- | --
Dimensions | Users | Sessions | Event Count
month | TRUE | TRUE | TRUE
year | TRUE | TRUE | TRUE
Event Type | TRUE | TRUE | FALSE

Acquisition | Metrics |   |   |   |  
-- | -- | -- | -- | -- | --
Dimensions | Sessions | Users | New Users | Avg. Session Duration | Bounce Rate
month | TRUE | TRUE | TRUE | TRUE | TRUE
year | TRUE | TRUE | TRUE | TRUE | TRUE
Source | TRUE | TRUE | TRUE | TRUE | TRUE
Medium | TRUE | TRUE | TRUE | TRUE | TRUE
Campaign | TRUE | TRUE | TRUE | TRUE | TRUE

Pages | Metrics |   |   |   |  
-- | -- | -- | -- | -- | --
Dimensions | Pageviews | Unique Pageviews | Avg. Time on Page | Entrances | % Exit
month | TRUE | TRUE | TRUE | TRUE | TRUE
year | TRUE | TRUE | TRUE | TRUE | TRUE
Page Path | TRUE | TRUE | TRUE | TRUE | TRUE
Page Title | TRUE | TRUE | TRUE | TRUE | TRUE
Page (URL) | TRUE | TRUE | TRUE | TRUE | TRUE

Demographics | Metrics |   |   |   |  
-- | -- | -- | -- | -- | --
Dimensions | Sessions | Users | New Users | Avg. Session Duration | Bounce Rate
month | TRUE | TRUE | TRUE | TRUE | TRUE
year | TRUE | TRUE | TRUE | TRUE | TRUE
Metro | TRUE | TRUE | TRUE | TRUE | TRUE
Region | TRUE | TRUE | TRUE | TRUE | TRUE
Language | TRUE | TRUE | TRUE | TRUE | TRUE
City | TRUE | TRUE | TRUE | TRUE | TRUE


SEARCH | Metrics |  
-- | -- | --
Dimensions | Sessions | Users
month | TRUE | TRUE
year |   |  
Visits Without Site Search | TRUE | TRUE
Visits With Site Search | TRUE | TRUE

Attribution 2 | Metrics |   |   |   |   |  
-- | -- | -- | -- | -- | -- | --
Dimensions | bounces | newUsers | pageviews | sessionDuration | sessions | users
month | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
year | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
deviceCategory | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
medium | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
referralPath | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
source | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
campaign | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
fullReferrer | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE
landingPagePath | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE

Engagement | Metrics |  
-- | -- | --
Dimensions | pageviews | sessions
month | TRUE | TRUE
year | TRUE | TRUE
medium | TRUE | TRUE
source | TRUE | TRUE
sessionDurationBucket | TRUE | TRUE

Device | Metrics |  
-- | -- | --
year | Sessions | Users
month | TRUE | TRUE
deviceCategory | TRUE | TRUE
webBrowser | TRUE | TRUE
OS | TRUE | TRUE






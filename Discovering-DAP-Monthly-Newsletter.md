![image with logos for DAP and analytics.usa.gov that reads "Discovering DAP Monthly Newsletter"](https://github.com/user-attachments/assets/5a47159c-a9b0-4b10-95bc-ec206043d57f)

Read our monthly newsletter to stay up to date on the latest announcements and advice from the Digital Analytics Program (DAP). The newsletter is sent via email to active users of DAP.


# 2024
* [November 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#november-2024-newsletter)

* [October 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#october-2024-newsletter)

* [September 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#september-2024-newsletter)

* [August 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discover-DAP-Monthly-Newsletter#august-2024-newsletter)

* [July 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discover-DAP-Monthly-Newsletter#july-2024-newsletter)

***

## November 2024 Newsletter

### Analysis: Assessment of the Accuracy of the DAP Code Implementation on Federal Government Websites
#### Scope of Assessment
Since DAP started, over 40 versions of the DAP code have been released. As Google phased out Universal Analytics in July 2024, DAP moved to Google Analytics 4 (GA4). Despite communication efforts, not all government websites have updated their DAP code, and some still use older tracking methods or incorrect parameters, making it hard to track data consistently.The assessment investigated how many federal websites have updated to the latest DAP code. The findings of the assessment answer the following 3 questions;
1. How many websites use the most recent DAP code?
2. How many websites use parallel GA4 tracking?
3. How many websites use agency and subagency parameters for accurate reporting?
#### Assessment Key Findings
* Over 80% of websites use the latest DAP code.
* About 5% of websites use the correct parallel GA4 tracking and about 7% of websites are still using parallel UA tracking.
*  16% of websites do not have agency parameters, and over 50% are missing subagency parameters.
* Naming conventions for agencies and subagencies vary, leading to inconsistent data.
#### Next Steps
The DAP team will:
* Work with agencies to update outdated DAP code.
> [!IMPORTANT]
> **Check Your DAP Code Version**: [Instructions for how to check if your website is using the latest DAP code version](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Version).
*  Help standardize agency and subagency parameters for better data tracking.

### What's New on analytics.usa.gov
* Check out the new [About page on analytics.usa.gov](http://analytics.usa.gov/about)!
* All the user demographic reports have been updated based on either active users or total users metrics. The user demographics reports can be [downloaded by JSON or CSV](https://analytics.usa.gov/data). 

###  Office Hours
DAP will host monthly office hours to provide support to federal agencies. 
* Next Session: November 19, 2024 11:00 am Eastern Time. 
* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJItd-quqDwuGU2GZ3c6SLT4A0THN91ayeU) (Federal government employees and federal contractors ONLY).

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

### Latest Release Updates
* For information on DAP's latest release, please visit our [Release Notes Wiki Page](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Release-Notes).
* For information on analytics.usa.gov latest release, please visit our [Release Notes](https://github.com/18F/analytics.usa.gov/releases).
* For information on Google Analytics releases, please visit [What’s New in Google Analytics](https://support.google.com/analytics/answer/9164320?sjid=10904434349438998383-NA#110724).


## October 2024 Newsletter

### New Blog
> [!IMPORTANT]
> **National Park Services (NPS) Blog!**

*  Check out this new blog titled "[Making targeted improvements to NPS.gov: A case study from the National Park Service](https://digital.gov/2024/10/11/making-targeted-improvements-to-nps-gov-a-case-study-from-the-national-park-service/)".

* This blog was a collaboration between DAP and NPS that discusses the value of combining DAP and [Touchpoints](https://touchpoints.digital.gov/) customer feedback data to better serve customers.

### DAP Latest Release Update

> [!IMPORTANT]
> **NEW: Added Automatic HTML5 Media Tracker!**

* New functionality was added to automatically track HTML5 Media interactions. 

* The tracker is turned on by default, however users can disable it by setting the default value of the "htmlvideo" parameter to “false”. Please see the code snippet below as an example of how to disable the html5 video/audio tracker and visit [our wiki page](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Capabilities-Summary#automatic-html5-media-tracking) for more information.

> <script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&htmlvideo=false"></script>

* For more information on DAP's latest release, please visit our [Release Notes Wiki Page](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Release-Notes).


### What's New in Google Analytics
> [!IMPORTANT]
> **Realtime Pages Report:**

* The new realtime pages report shows you which pages on your website or app are currently being viewed and how many users are on each page. Use this information to identify popular content, assess marketing campaign performance, and quickly address any website or app issues. [Learn more about the Realtime pages report](https://support.google.com/analytics/answer/15315925).

* The DAP team is planning on adding some features of this new reporting functionality on analytics.usa.gov.

> [!IMPORTANT]
> **GA360 Unsampled Quota Enhancements and API:**

* Google Analytics 360 users now have access to significantly more unsampled data in the interface. Daily quotas have increased from 12,500 to 20,000 tokens and the limit per-query increased from 2,500 to 5,000 tokens.

### New Features on analytics.usa.gov

Check out new features on [analytics.usa.gov](http://analytics.usa.gov/)

* Added "Top Screen Resolutions" data and visual under the "User Device Demographics" section. Screen resolution is the width and height (in pixels) of the screen from which user activity originates.

![Screenshot image showing the new feature of top screen resolution added on analytics.usa.gov](https://github.com/user-attachments/assets/5ee2aa67-c5b5-40a8-82dc-5c33def158e2)

###  Office Hours

DAP will host monthly office hours to provide support to federal agencies. 

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

* Next Session: October 22, 2024 at 1:00 PM Eastern Time. 

* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIsc-2qrjIqGUzddtdbJbYVMlDhCsse7dA) (Federal government employees and federal contractors ONLY).

###  Coming soon
> [!NOTE] 
> * The DAP team is conducting an in-depth analysis to assess the accuracy of the DAP code implementation on federal government websites.  We will share the results to the analysis as well as next steps to ensure accuracy and compliance for federal agencies participating in DAP.

***

## September 2024 Newsletter

### DAP Latest Release Update

> [!IMPORTANT]
> **Enable Youtube Video Tracking!**

* DAP makes it easy to track Youtube Videos by simply adding a custom parameter (yt=true) in your DAP tag. 

* Below is an example of a modified tag that you need to use to begin tracking your YouTube videos as part of the DAP code.

`<script id="_fed_an_ua_tag" text="" charset="" type="text/javascript" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=CFPB&yt=true"></script>`

### New Features

Check out new features on [analytics.usa.gov](http://analytics.usa.gov/)

* Added "Is this page helpful?" survey on every page to collect page level feedback from the public on analytics.usa.gov!

* Added screen resolution data! Screen resolution shows the break down of active users by the screen resolution, which is the width and height (in pixels) of the screen from which user activity originates. This data can be downloaded by [JSON](https://analytics.usa.gov/data/live/screen-resolution.json) or [CSV](https://analytics.usa.gov/data/live/screen-resolution.csv)

###  Office Hours

DAP will host monthly office hours to provide support to federal agencies. 

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

* Next Session: September 17, 2024 at 11:00 AM Eastern Time. 

* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIsduysrTgiGiKwGBCvZ4-RHsnOYS_0CY8) (Federal government employees and federal contractors ONLY).

***

## August 2024 Newsletter

### DAP Latest Release Update

> [!IMPORTANT]
> **Changes to the DAP Custom Event Tracking**

* DAP custom events tracking has a new function: gas4(). See [step by step instructions for updating the gas4() here.](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking)

### New Features

Check out new features on [analytics.usa.gov](http://analytics.usa.gov/)

* Top 10 video plays added!

* Take this [short survey](https://touchpoints.app.cloud.gov/touchpoints/fc3c127a/submit) to help DAP expand the tracking and reporting of agency video plays on government websites

###  Office Hours

DAP will host monthly office hours to provide support to federal agencies. 

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

* Next Session: August 20, 2024 at 11:00 AM Eastern Time. 

* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIscOGurjIoEhjlCQHhIOk8tJgOIXzv49Y#/registration) (Federal government employees and federal contractors ONLY).

### Survey: Help Us Make Your Data More Meaningful

> [!CAUTION] 
> **Please ONLY take if you are a federal employee or federal contractor user of DAP**

Take [this survey](https://touchpoints.app.cloud.gov/touchpoints/fc3c127a/submit) to help us expand tracking and reporting of agency video plays on government websites! 

Your feedback will help ensure that DAP captures agency video plays and provides accurate and actionable data for agencies and the public!   

***

## July 2024 Newsletter

### DAP Latest Release Update

> [!IMPORTANT]
> **DAP migrated to Google Analytics 4 (GA4)**

As of July 1, 2024 Google Analytics has stopped all access to Universal Analytics (UA) properties world-wide, the only access available now is through the Google Analytics 4 (GA4) platform. DAP has successfully [released a new major code version 8.1](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Quick-Technical-Guide), focused primarily on the removal of the Universal Analytics (UA) code. Information on DAP’s latest release can be found on our [wiki page](https://github.com/digital-analytics-program/gov-wide-code/wiki). 

### New Features

Check out new features on [analytics.usa.gov](http://analytics.usa.gov/)

* More agencies added to the dashboard

* [Download Universal Analytics historical data](https://analytics.usa.gov/historical-data-download)

### Office Hours

DAP will host monthly office hours to provide support to federal agencies. 

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

* Next Session: July 15, 2024 at 11:00 AM Eastern Time

* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIscOGurjIoEhjlCQHhIOk8tJgOIXzv49Y#/registration) (Federal government employees and federal contractors ONLY).

### Survey: Help Us Make Your Data More Meaningful

> [!CAUTION] 
> **Please ONLY take if you are a federal employee or federal contractor user of DAP**

Please [take this survey](https://touchpoints.app.cloud.gov/touchpoints/d95bc673/submit) to help us understand your needs to access historical Universal Analytics data.

***

#### For questions, please email dap@gsa.gov
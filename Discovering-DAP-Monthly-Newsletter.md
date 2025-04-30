![image with logos for DAP and analytics.usa.gov that reads "Discovering DAP Monthly Newsletter"](https://github.com/user-attachments/assets/5a47159c-a9b0-4b10-95bc-ec206043d57f)

Read our monthly newsletter to stay up to date on the latest announcements and advice from the Digital Analytics Program (DAP). The newsletter is sent via email to active users of DAP.

***

# **Monthly News Letters**

* [April 2025 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#april-2025-newsletter)
* [February 2025 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#February-2025-newsletter)

* [January 2025 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#January-2025-newsletter)
* [December 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#december-2024-newsletter)

* [November 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#november-2024-newsletter)

* [October 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#october-2024-newsletter)

* [September 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discovering-DAP-Monthly-Newsletter#september-2024-newsletter)

* [August 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discover-DAP-Monthly-Newsletter#august-2024-newsletter)

* [July 2024 Newsletter](https://github.com/digital-analytics-program/gov-wide-code/wiki/Discover-DAP-Monthly-Newsletter#july-2024-newsletter)

***

## April 2025 Newsletter

### 🛰️ **What's New in DAP?**  

#### 👥 GA4 Audiences
- DAP has added new Audiences listed below. These have been applied, if applicable, to all CFO Act Agencies and will be added shortly to the rest of the sub-properties.
     - **Form Starters** - Users who started a form but did not submit
     - **Form Submitters** - Users who submitted a form
     - **Video Starters** - Users who started a video but did not complete
     - **Highly Engaged Video Viewers** - Users who watched a video greater than 75%
     - **Internal Search Users (Last 30 Days)** - Users who performed a site search at any point in time (30 days)
- Audiences can be used in report comparisons for better analysis, monitoring and user behavior insights.
- For further information on GA4 Audiences visit the [Introduction to audiences in Google Analytics](https://support.google.com/analytics/answer/12799087?hl=en) page. 
- If you would like to add an audience please reach out to the help desk at dap@gsa.gov.

#### 📁 GA4 Filters
- Some sub-properties have had their domain filters adjusted. This applies to head agencies that have sub-agencies listed in DAP (e.g. DOD -> DOD Army, DOD Marines, etc.). You may notice a drop off in traffic at the head agency level. However, no data as been lost. This is to ensure we are centralizing all relative metrics.
     - Example: *.marines.mil has been removed from the **DOD Agency** property. All metrics for *.marines.mil will now only exist under the **DOD Marines** sub-property.
- As always you can use the **GA4 - Gov Wide DAP Property** to view your metrics without a disruption in a time frame between these adjustment periods. 
     
⚠️ **Note**: You have a greater chance of sampling under the Gov Wide property. However create an exploration to generate an unsampled report.

#### 📃 Wiki Updates
- There have been multiple updates within DAP's wiki pages
     - [DAP Code Capabilities Summary](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Capabilities-Summary): Added examples under features and reformatted the example code to make it easier to copy
     - [DAP Quick Technical Guide](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Quick-Technical-Guide): General formatting update along with example code formatting update to make it easier to copy
     - [How to Find Your Agency's Data](https://github.com/digital-analytics-program/gov-wide-code/wiki/GA4-%E2%80%90-Finding-Agency-Specific-Data): Added a How to Find Your Agency's Data section. This is a quick how to, to help users get started in their GA4 journey.
     - [GA4 ‐ Explorations](https://github.com/digital-analytics-program/gov-wide-code/wiki/GA4-%E2%80%90-Explorations): Updated and added more explanations on GA4 Explorations.

#### 🔍 GSA Google Identity accounts
- The creation of new GSA Google Identity accounts has been put on pause. Users can still log into GA4 via the typical sign in process.

***

## February 2025 Newsletter

### 🚀 **What's New in DAP?**  

#### 🔹 **[Important Changes to Your DAP Login](https://github.com/digital-analytics-program/gov-wide-code/wiki/Important-Change-to-Your-DAP-Login)**  
- DAP is transitioning users to a **new login method** using **GSA Google Identity accounts** `apps.gsa.gov`.   
- For full details, visit **[this wiki page](https://github.com/digital-analytics-program/gov-wide-code/wiki/Important-Change-to-Your-DAP-Login)**.

---

#### 🔹 **[DAP Version 8.6 Released!](https://github.com/digital-analytics-program/gov-wide-code/releases/tag/v8.6.0)**  
 
- **Unified Hostnames**:  
  - DAP has combined `www` and `non-www` traffic into a single view in GA4.  
  - Example: Instead of separate views for `gsaadvantage.gov` and `www.gsaadvantage.gov`, they will now appear as a single view for `gsaadvantage.gov`.  

  ⚠️ **Note** : This change affects how data is collected going forward when the new code is installed on a website (i.e., the change is not retroactive).

  ⚠️ **Note** : If your website uses DAP centralized hosting, the change is already in effect.
 > [!IMPORTANT]
 > **Check Your DAP Code Version**: [Instructions to check if your website is using the latest DAP code version](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Version).

- **Enhanced Form Interaction**:
  - DAP has enabled the enhanced measurements for form interactions. 
  - New Exploration Reports are available for the [government-wide property](https://analytics.google.com/analytics/web/?utm_source=OGB&utm_medium=app&authuser=0#/analysis/p393249053/edit/WlcDSOOFTgak6XUkKYbhlg) and all sub-properties.  

---

### 📊 **What's New on [analytics.usa.gov?](http://analytics.usa.gov/)** 

#### 🔹 **[New Data Visualization](https://analytics.usa.gov/visualizations)**  

- **Explore millions of government pages and thousands of websites with [interactive visualizations](https://analytics.usa.gov/visualizations)**  
  - Filter by government-wide, a specific agency, date ranges, and metrics to analyze trends.  
  - Discover the most visited websites and identify effectiveness of webpages!

![Bubble chart displaying government-wide hostnames and page paths by page views](https://github.com/user-attachments/assets/dcf8492b-8d6d-47ea-921d-80a899c5b393)

---

#### 🔹 **New Time Filters for Dashboard Data** - Users can now filter and download data for these time ranges:   

   * 30 minutes(real-time data)  
   * Yesterday, Last 7 days, Last 30 days, and Last 90 days 
   * Previous & Current Fiscal Year
   * Previous & Current Calendar Year  

---

#### 🔹 **Newly Added Subagencies** - The following subagencies are now featured on the dashboard: 
 
  * Forest Service 
  * Defense Health Agency 
  * Centers for Disease Control and Prevention (CDC)  
  * U.S. Fish and Wildlife Service (FWS) 
  * U.S. Food and Drug Administration (FDA) 

---

#### 🔹 **Customer Feedback & Transparency**  

We’re enhancing user experience based on your feedback!  

- Use the **“Is This Page Helpful?”** survey on the bottom of each page to submit feedback.  
- For transparency, the **aggregate customer satisfaction results** from the past 30 days are now displayed and updated **daily**.  

![Circle chart displaying customer feedback satisfaction](https://github.com/user-attachments/assets/f0438748-dbd5-437f-90e8-b33ca3143384)  

***

## January 2025 Newsletter

### What's New in DAP? 
> [!IMPORTANT]
> **NEW CODE RELEASE: DAP Released Version 8.5**

* DAP has introduced Core Web Vitals measurement for DAP-participating websites (homepages only as part of phase 1). 
* Core Web Vitals measure three key aspects of web performance to help agencies improve user experience with websites:
   * Loading Performance
   * Interactivity
   * Visual Stability 
* DAP is currently creating detailed Web Vitals [Custom Reports](https://analytics.google.com/analytics/web/?authuser=0#/p393249053/reports/reportinghub?params=_u..nav%3Dmaui%26_r.2..seldim%3D%5B%22firstUserDefaultChannelGrouping%22%5D%26_r.4..seldim%3D%5B%22sessionDefaultChannelGrouping%22%5D) for all of the agency sub-properties and gov-wide data.
* For more information on Core Web Vitals, please visit [this wiki page](https://github.com/digital-analytics-program/gov-wide-code/wiki/Understanding-data-and-metrics-reported-for-Web-Vitals-in-GA4).

> [!IMPORTANT]
> **What's New on analytics.usa.gov**:

* Added an onsite search engine!
* Added functionality to download reports from the main dashboard.
* Added new subagencies:
   * National Library of Medicine (NLM)
   * U.S. Patent Trademark Office (USPTO)
   * National Institute of Standards and Technology (NIST)
   * Food and Nutrition Service (FNS)
   * Occupational Safety and Health Review Commission (OSHRC)
   * U.S. Navy
   * U.S. Army
   * U.S. Air Force

> [!IMPORTANT]
> **Check Your DAP Code Version**: [Instructions for how to check if your website is using the latest DAP code version](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Version).

* For more information on the latest DAP release, please visit our [Release Notes](https://github.com/digital-analytics-program/gov-wide-code/releases/tag/v8.5.0).
* For information on analytics.usa.gov latest release, please visit our [Release Notes](https://github.com/18F/analytics.usa.gov/releases).
* For information on Google Analytics releases, please visit [What’s New in Google Analytics](https://support.google.com/analytics/answer/9164320?sjid=5170899429380564124-NC).

###  Office Hours
DAP will host monthly office hours to provide support to federal agencies. 
* Next Session: January 22, 2025 11:00 am Eastern Time. 
* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIscuirrT4qG0RTddn5LsmZ3hQ6SMmZV9A)

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

***

## December 2024 Newsletter

### What's New in DAP? 

> [!IMPORTANT]
> **New Features on analytics.usa.gov:**

* [New real-time metrics](https://analytics.usa.gov/about)!
* [We added definitions and report descriptions](https://analytics.usa.gov/definitions). 
* We set up Axe and pa11y accessibility scanning to identify any accessibility improvements during the development process.
* We added the ability to collapse reports on the dashboard!

> [!IMPORTANT]
> **What's Next?**

* The next DAP code release (version 8.5) is scheduled for later this month and includes a new addition: **page load time metrics**. Collecting and reporting website performance metrics in DAP across different user platforms (e.g. desktop vs. mobile devices) will help agencies identify page performance pain points and improve user experience with government websites (_note: the initial release is limited to website's homepages only_).
* Improving the [analytics.usa.gov](http://analytics.usa.gov/) website: based on user feedback, we will be iteratively and incrementally adding the following features:
> * a search engine
> * time filters
> * fiscal year data
> * more visuals
> * additional agencies

###  Office Hours
DAP will host monthly office hours to provide support to federal agencies. 
* Next Session: December 19, 2024 11:00 am Eastern Time. 
* [Registration Required](https://gsa.zoomgov.com/meeting/register/vJIsdemorTMqG0-0nj2anE3i7VEtQ3YDTmQ#/registration).

> [!CAUTION] 
> **Registration is ONLY open to federal employees and federal contractors with an active DAP account.**

### Latest Release Updates
* For information on DAP's latest release, please visit our [Release Notes Wiki Page](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Release-Notes).
* For information on analytics.usa.gov latest release, please visit our [Release Notes](https://github.com/18F/analytics.usa.gov/releases).
* For information on Google Analytics releases, please visit [What’s New in Google Analytics](https://support.google.com/analytics/answer/9164320?sjid=5170899429380564124-NC).

***

## November 2024 Newsletter

### Analysis: DAP Code Implementation Assessment on Federal Government Websites

Following the migration to a new web analytics platform (GA4) and sunset of Universal Analytics in June 2024, the DAP team conducted its first comprehensive government-wide DAP code implementation assessment. The purpose of this assessment was to examine the DAP code implementation across all of the participating federal government websites and produce a set of specific recommendations and calls to action for participating agencies. Specific objectives included 1) identification of DAP-participating websites with out-of-date and obsolete DAP code versions, 2) evaluation of the use of Agency/subagency parameters on DAP-participating websites, and 3) discovery of websites that should be participating in DAP but are not.  

#### Assessment Key Findings
* More than 80% of websites with the DAP tag use the latest DAP code version(s). The websites with the out-of-date DAP code use a self-hosting option where the code is hosted locally on their servers and has to be updated by agency teams.
* Most (84%) of participating in DAP websites use the required custom agency name parameter.
> However, due to the lack of consistency in agency acronym conventions, reporting by agency parameter remains to be a challenge.
* More than half (53%) of websites participating in DAP (4,438 websites) do not use subagency parameters. 
> Those that use subagency parameters also showed inconsistent naming conventions for organizational hierarchy and abbreviation. _It is important to note that subagency parameters are optional as they do not apply to all websites._
* Nearly 11% of websites (886 websites) use parallel tracking, leveraging the DAP code to send data to their local GA account in parallel.
> However, nearly half of those websites have not updated from Universal Analytics to GA4 for their parallel tracking, so they are not collecting any web analytics in their local GA account.
* Federal agencies self-reported to OMB/OFCIO that only one-third (5,300) of the 15,459 publicly discoverable websites in GSA’s Site [Scanning weekly snapshot file](https://api.gsa.gov/technology/site-scanning/data/weekly-snapshot.csv) were public-facing (hence required to participate in DAP). Notably, the DAP tag was detected on only 62% (3,288) of those, but appeared on 5,036 other websites that agencies marked as either non-public (356) or provided no information at all (4,680).

#### Next Steps
The DAP team will:
* Work with agencies to update out-of-date DAP code.
* Reach out to agencies with the list of websites currently not participating in DAP but should be as per M-23-22.
* Share the analysis results with OFCIO and request a single source for agency acronym naming convention. 
* Continue to perform DAP code implementation assessment on a quarterly basis as part of the DAP data quality assurance.
* Help standardize agency and subagency parameters for better data tracking.

> [!IMPORTANT]
> **Check Your DAP Code Version**: [Instructions for how to check if your website is using the latest DAP code version](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Code-Version).


### What's New on analytics.usa.gov
* Check out the new [About page on analytics.usa.gov](http://analytics.usa.gov/about)!
* All the user demographic reports have been updated based on either active users or total users metrics. The user demographics reports can be [downloaded by JSON or CSV](https://analytics.usa.gov/data). 
* Help us improve the website by taking this [short survey](https://touchpoints.app.cloud.gov/touchpoints/9ba383fd/submit)!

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
***

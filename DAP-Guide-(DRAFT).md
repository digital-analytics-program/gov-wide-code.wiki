**DAP Code v7.0 Quick Guide**

# Introduction

This Quick Guide accompanies the Digital Analytics Program (DAP) Universal Analytics (UA) / GA4 code. It intends to allow agencies participating in the GSA DAP program to quickly understand, test, and deploy the latest JavaScript file to implement DAP UA/GA4 Code.

Note that as of version 3.0, agencies have the ability to implement the GSA DAP code from within Google Tag Manager (GTM). For more information on the Google Tag Manager implementation, see the “Google Tag Manager Quick Guide”.

If you are new to DAP, please visit ["What is DAP"](https://digital.gov/guides/dap/)

For agencies updating to the latest version of the DAP code, please read the latest ["Release Notes"](https://github.com/digital-analytics-program/gov-wide-code/blob/master/documentation/GSA%20DAP%206.9%20-%20Release%20Notes.pdf).

# DAP Code Deployment Steps
Agencies can choose one of the deployment options for the DAP code:
 1) use DAP’s centrally hosted URL (recommended), or 
 2) host the code locally... The DAP team strongly recommends that agencies use the [DAP Centrally hosted URL](https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js) to allow the DAP team to seamlessly push the latest versions of the DAP code to agencies. The DAP code gets frequent updates with new features, fixes, and enhancements, especially with the transition to GA4.

## DAP Centrally Hosted URL Implementation Instructions:
1) Create the Federated Analytics script block using
https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js as shown in the implementation examples below.
2) Insert the Federated Analytics script block in the <head> of all pages on your site. The best location for the script block is directly before the closing </head> tag. The script block must be inserted in a way that it appears on every page across the entire site,
including sub-domains (e.g.: ed.gov and www.ed.gov and www2.ed.gov,etc.) and on-site search sub-domains (e.g.: find.ed.gov, searchjustice.usdoj.gov, search.nasa.gov).
3) Please note that the script tag will not work correctly unless the src is specified with https://. The DAP code central host URL has been configured to only be called securely, and will not function unless being called over SSL.
4) Please note that changing or removing the ID attribute of the DAP code script tag will cause the DAP code to stop functioning.

## Local Host Implementation Instructions:
1) Download these **three** files from the DigitalGov.gov DAP implementation page and save them locally:
*  Federated.js.map
*  Universal-Federated-Analytics-min.js
*  Universal-Federated-Analytics.js
2) Copy the files to the same location as your agency site's other JavaScript files (typically a folder called /scripts or /javascript, etc.). The three files should be on the same server as the site's other files, and all share the same location.
3) Insert the Federated Analytics Script Block in the <head> of all pages on your site. The best location for the script block is directly before the closing </head> tag. The script block must be inserted in a way that it appears on every page across the entire site,
including sub-domains (e.g.: ed.gov and www.ed.gov and www2.ed.gov, etc.) and on-site search sub-domains (e.g.: find.ed.gov, searchjustice.usdoj.gov,search.nasa.gov)

**Note: **To load the DAP code asynchronously add the “async” attribute to the Federated Script block, like this:


![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/d4d938f6-7904-4c27-93fa-1aad01f04cee)

# DAP in Dev Environments

Running DAP code in DEV mode will report the traffic to a testing property to avoid having DEV/Staging data flow into the production properties. To enable DEV mode, add the querystring parameter key "dap-dev-env" to the page URL, and give it any value, if this parameter is detected, traffic will be directed to a Testing Property (GA4). 

**For Example**, https://www.example.com?dap-dev-env=true, 
[https://www.example.com?dap-dev-env=](https://www.example.com?dap-dev-env=)

# DAP's AutoTracker is supporting SPAs
AutoTracker was updated to support single-page applications with no need to recall the AutoTracker to track dynamically loaded content.

# Report custom page URL and Title
By default, the DAP code will report the default browser page's URL to GA. If an agency wishes to use the DAP code to track a custom page pathname, they may do so using the custurl and custitle parameters. The **custurl** and **custitle** parameters would be set to true
such as custurl=true, custitle=true **AND** set a variable containing the desired custom data as shown below

**Note:**
* **Please don't set custom_dap_data.URL to the full URL, page path + search is expected for the DAP to work properly.**
* **Don't change the variable the name of the variables(custom_dap_data, URL, title)**
* **The custom_dap_data must be added before the DAP code script tag**

**Example:**
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/d8f082ed-baa4-43fa-a745-67e67acf4721)

# Google Tag Manager
DAP 3.0 supports implementing the DAP code from within Google Tag Manager. Follow the simple instructions below (and in the rest of this document) in order to use Google Tag Manager to load the DAP code.

## GTM Account Creation/Insertion
If you do not already have a Google Tag Manager container/account, follow these instructions:

1. Go to tagmanager.google.com to create a Google Tag Manager account (or to
access an existing account).
2. Create a container for your agency site
3. Add the container snippet to your site after the opening <body> tag.
4. Remove any existing legacy Google Analytics code.

See [See this link from Google](https://support.google.com/tagmanager/answer/14842164?hl=en&visit_id=638506209229939976-1880892495&rd=2&ref_topic=14841964) on creating a new Google Tag Manager container if you need further assistance.

Here is an example of what your Google Tag Manager code may look like. **Do not use this example; use the code that you receive from the Google Tag Manager website for your account.**

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/fb1e6bb6-b15e-4ca4-a5f6-acca282e312d)

## DAP Code Placement in GTM

These steps outline the placement of DAP code within a Google Tag Manager container.

1. Click **New Tag **from the Container screen.
2. Select **“Custom HTML Tag”** as the tag type.
3. Give the tag a name, like **“DAP 6.9 Google Analytics Code” **so that you can
easily find it later if needed.
4. Copy and paste the DAP code snippet into the textbox. Note that you may
want to make some customizations based on the “DAP Script Implementation
Examples/Scenarios” shown below, as well as the “DAP Code Capabilities
Summary & Reference” guide.
5. Choose fire on **“All Pages”** as the triggering rule.
6. Click **“Create Tag”** to save.

Note that at this stage, the DAP code will not start to send data to Google Analytics until you **publish** your GTM container. Here is an example of what your GTM tag may look like:

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/46cebd1b-1837-4c88-95b8-7fbc11c8e48f)

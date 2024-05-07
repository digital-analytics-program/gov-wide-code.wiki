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
*  [Federated.js.map](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Federated.js.map)
*  [Universal-Federated-Analytics-min.js](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Universal-Federated-Analytics-Min.js)
*  [Universal-Federated-Analytics.js](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Universal-Federated-Analytics.js)
2) Copy the files to the same location as your agency site's other JavaScript files (typically a folder called /scripts or /javascript, etc.). The three files should be on the same server as the site's other files, and all share the same location.
3) Insert the Federated Analytics Script Block in the <head> of all pages on your site. The best location for the script block is directly before the closing </head> tag. The script block must be inserted in a way that it appears on every page across the entire site,
including sub-domains (e.g.: ed.gov and www.ed.gov and www2.ed.gov, etc.) and on-site search sub-domains (e.g.: find.ed.gov, searchjustice.usdoj.gov,search.nasa.gov)

**Note:** To load the DAP code asynchronously add the “async” attribute to the Federated Script block, like this:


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

## DAP Script Implementation Examples/Scenarios
Agencies must use the basic DAP script block implementation at a minimum and can add additional customization as part of the script block as needed. Several examples of customizations are provided in this section (Scenarios A and B) to demonstrate the use of
other custom parameters.

See the Query String Parameters & Default Values Reference at the bottom of this Quick Guide for the complete list of allowed customization parameters. For a more in-depth understanding of how these customizations relate to available DAP code features, read the “DAP Code Capabilities Summary & Reference” guide.

_**Default Scenario: Basic DAP script block implementation (minimum requirement).**_

* All sites’ script blocks will have these attributes: id="_fed_an_ua_tag"
language="text/javascript"
* All script blocks require an src, which will be either the central host URL
(shown below) or the local file path, to be specified.
* All script blocks must specify their agency’s standard abbreviation as shown
below.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/09dede98-b979-48d3-8f47-b88d666f5e9b)

If the website is also part of a sub-agency, the sub-agency value should be specified as
follows:

**Scenario A (Optional)**: The agency is implementing the PUA tracker, PGA4 tracker, and a visitor cookie expiration of 6 months.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/8cc2561f-77f4-4d11-895e-6760aac30e98)

**Scenario B (Optional)**: The agency is implementing additional Custom Search Parameters(sp), Download Extensions (exts), and Demographics.

**Example 1**: Adding a single custom search parameter and a single custom download extension.
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ec80f7ed-602d-4187-882c-1e8b4f2ef1f0)

**Example 2**: Adding multiple custom search parameters and multiple download extensions.
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/c210a93a-fe02-4204-944c-74002b0daefb)

_**Scenario C (Optional): The agency is implementing the PUA tracker, PGA4 tracker, site topic, and site platform.**_
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/20c94d52-52b0-4a45-b0e9-dfb1914330cd)

**Note**

1. The code is **not** case sensitive, e.g. Agency, agenCY, agency or agencY will all work properly.
2. The order of the querystring parameters does not matter, e.g. the sp parameter can come before exts and agency.

## Dynamically Inject DAP Library
You can use this alternate format of the DAP script tag when you want to dynamically build and inject the JavaScript library. A good example of this; if you want to include the YouTube tracking parameter (yt=true) on pages that match a specific condition. Here is an example:

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/4bfefa8b-88bc-4260-a9c4-b28724255c63)

# Query String Parameters & Default Values Reference
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| --- | --- |--- |--- |--- |
| agency | String | unspecified:domain.com | Agency Custom dimension value | Agency CD show up as "unspecified:domain.co m" in the reporting interface |
| subagency | String | unspecified:domain.com domain.com | Sub Agency custom dimension value | Sub-agency CD show up as "unspecified:domain.co m – domain.com" in the reporting interface |
| sitetopic | String | unspecified:domain.com | Site Topic custom dimension value | "unspecified:domain.co m" in the reporting interface|
| siteplatform | String | unspecified: domain.com | Site Platform custom | dimension value "unspecified:domain.co m" in the reporting interface |
| sp | Comma separated string |  | Additional search parameter | By default, these search parameters are automatically tracked: q, query, nasaInclude, k,querytext, keys, qt, search_input, search, globalSearch, goog, s, gsearch, search_keywords, SearchableText, sp_q, qs, psnetsearch, vlocate, lookup, search_api_views_fulltext, keywords,request,_3_keywords,searchString |
| exts | Comma separated string |  | Additional download extensions | By default, these file extensions will be included as downloads "doc, docx, xls, xlsx, xlsm, ppt, pptx, exe, zip, pdf, js, txt, csv, dxf, dwgd, rf, rvt, dwfx, dwg, wmv, jpg, msi, 7z, gz, tgz, wma, mov, avi, mp3, mp4, csv, mobi, epub, swf, rar |
| yt | boolean | false | Enable/Disable YouTube Tracker | YouTube videos will not be tracked. |
| sdor | String | auto | If “auto” cookie will be set as subdomain.domain.com. If set to custom value i.e.'sub.domain.com or site.com', all sub-domains of the current domain will be linked and links between these portals will be considered internal links. | Sub-domains on the same domain will be treated as separate sites. |
| pua | Tracking ID | | Parallel UA Trackers | No additional properties are tracked. |
| pga4 | Measurement ID | | Parallel GA4 Trackers | No additional properties are tracked. |
| Query String Parameter | String | Default Value | Description | Default Behavior |
| Query String Parameter | String | Default Value | Description | Default Behavior |
| autotracker | boolean | true | Enable/Disable | AutoTracker Downloads and outbound links are automatically tracked. |
| parallelcd | boolean | false | Send Custom Dimensions – Parallel Tracker (true/false)| The following 3 Custom Dimensions will be sent to the Parallel Tracker account. |
| palagencydim | number (custom dimension slot number) | 1 | Agency Custom Dimension Slot # (Parallel Tracker) | 1 | 
| palsubagencydim | number (custom dimension slot number) | 2 | Sub Agency Custom Dimension Slot # (Parallel Tracker) | 2 |
| palversiondim | number (custom dimension slot number) | 3 | Code Version Custom (Parallel Tracker) Dimension Slot # | 3 |
| paltopicdim | number (custom dimension slot number) | 4 | Site Topic Custom (Parallel Tracker) Dimension Slot # | 4 |
| palplatformdim | number | (custom dimension slot number) | 5 | Site Platform Custom (Parallel Tracker) Dimension Slot # | 5 |
| palscriptsrcdim | number (custom dimension slot number) | 6 | Script Source Slot # (Parallel Tracker) | 6 |
| palurlprotocoldim | number (custom dimension slot number) | 7 | URL Protocol Slot # (Parallel Tracker) | 7 |
| palinteractiontypedim | number (custom dimension slot number) | 8 | Interaction Type Slot # (Parallel Tracker) | 8 |
| cto | Integer (of months) | 24 | Ga cookie expiration in months | GA cookie expires from user's system after 2 of not being updated. **Note:** For Chrome it shouldn’t be more than 400 days ~ 13 months. |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |
| Query String Parameter | Data Type | Default Value | Description | Default Behavior |

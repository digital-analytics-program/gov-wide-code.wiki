**DAP Code v8.1 Quick Guide**

# Introduction

This Quick Guide accompanies the Digital Analytics Program (DAP) Universal Analytics GA4 code. It intends to allow agencies participating in the GSA DAP program to quickly understand, test, and deploy the latest JavaScript file to implement DAP GA4 Code.

Note that as of version 3.0, agencies have the ability to implement the GSA DAP code from within Google Tag Manager (GTM). For more information on the Google Tag Manager implementation, see the ["Google Tag Manager Quick Guide"](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP--Technical-Guide#google-tag-manager).

If you are new to DAP, please visit ["What is DAP"](https://digital.gov/guides/dap/)

For agencies updating to the latest version of the DAP code, please read the latest ["Release Notes"](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Release-Notes)

# DAP Code Deployment Steps
Agencies can choose one of the deployment options for the DAP code:
 1) Use [DAP's Centrally Hosted URL](https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js) (recommended), or 
 2) Host the code locally. The DAP team strongly recommends that agencies use the [DAP Centrally hosted URL](https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js) to allow the DAP team to seamlessly push the latest versions of the DAP code to agencies. The DAP code gets frequent updates with new features, fixes, and enhancements, especially with the transition to GA4.

## DAP Centrally Hosted URL Implementation Instructions:
1) Create the Federated Analytics script block using
https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js as shown in the implementation examples below.

2) Insert the Federated Analytics script block in the < head > of all pages on your site. The best location for the script block is directly before the closing </head> tag. The script block must be inserted in a way that it appears on every page across the entire site,
including sub-domains (e.g.: ed.gov and www.ed.gov and www2.ed.gov,etc.) and on-site search sub-domains (e.g.: find.ed.gov, searchjustice.usdoj.gov, search.nasa.gov).

 `<script async type="text/javascript" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=AGENCY" `
 `id="_fed_an_ua_tag"></script>`

 **Note:** Replace `AGENCY` with your agency's standard abbreviation, such as DHS or EPA.

3) Please note that the script tag will not work correctly unless the src is specified with https://. The DAP code central host URL has been configured to only be called securely, and will not function unless being called over SSL.

4) Please note that changing or removing the ID attribute of the DAP code script tag will cause the DAP code to stop functioning.

## Local Host Implementation Instructions:
1) Download these **three** files from the DigitalGov.gov DAP implementation page and save them locally:
*  [Federated.js.map](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Federated.js.map)
*  [Universal-Federated-Analytics-min.js](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Universal-Federated-Analytics-Min.js)
*  [Universal-Federated-Analytics.js](https://github.com/digital-analytics-program/gov-wide-code/blob/master/Universal-Federated-Analytics.js)

2) Copy the files to the same location as your agency site's other JavaScript files (typically a folder called /scripts or /javascript, etc.). The three files should be on the same server as the site's other files, and all share the same location.

3) Insert the Federated Analytics Script Block in the < head > of all pages on your site. The best location for the script block is directly before the closing </head> tag. The script block must be inserted in a way that it appears on every page across the entire site,
including sub-domains (e.g.: ed.gov and www.ed.gov and www2.ed.gov, etc.) and on-site search sub-domains (e.g.: find.ed.gov, searchjustice.usdoj.gov,search.nasa.gov)

`<script async type="text/javascript" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=AGENCY" id="_fed_an_ua_tag"></script>`

 **Note:** Replace `AGENCY` with your agency's standard abbreviation, such as DHS or EPA.

# DAP in Dev Environments

If an agency wishes to run the DAP code in DEV mode and drive the traffic to a testing property to avoid having DEV/Staging data flow into the production properties, they may do so by using one of the two approaches below:

* Add the the parameter "dapdev" to the DAP code script reference, and assign a true value to it. 

**Example:** `<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&dapdev=true"></script>`

* Add the query string parameter with the key "dap-dev-env" to the page URL, and give it any value, if this parameter is detected, traffic will be directed to a Testing Property (GA4). 

**Example:** [https://www.example.com?dap-dev-env=true](https://www.example.com/?dap-dev-env=true)

# DAP's AutoTracker is supporting SPAs
AutoTracker was updated to support single-page applications with no need to recall the AutoTracker to track dynamically loaded content.

# Report custom page URL and Title
By default, the DAP code will report the default browser page's URL to GA. If an agency wishes to use the DAP code to track a custom page pathname, they may do so using the custurl and custitle parameters. The **custurl** and **custitle** parameters would be set to true
such as custurl=true, custitle=true **AND** set a variable containing the desired custom data as shown below

**Note:**
* **Please don't set custom_dap_data.URL to the full URL, page path + search is expected for the DAP to work properly.**
* **Don't change the variable the name of the variables(custom_dap_data, URL, title)**
* **The custom_dap_data must be added before the DAP code script tag**

`<script type="text/javascript">`
`var custom_dap_data = {url : '/customURL?q=text', title : "custom --- title"};`
`</script>`

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&custurl=true&custitle=true"></script>`

# Google Tag Manager
DAP 3.0 supports implementing the DAP code from within Google Tag Manager. Follow the simple instructions below (and in the rest of this document) in order to use Google Tag Manager to load the DAP code.

## GTM Account Creation/Insertion
If you do not already have a Google Tag Manager container/account, follow these instructions:

1. Go to tagmanager.google.com to create a Google Tag Manager account (or to
access an existing account).
2. Create a container for your agency site
3. Add the container snippet to your site after the opening <body> tag.
4. Remove any existing legacy Google Analytics code.

See [_this link from Google_](https://support.google.com/tagmanager/answer/14842164?hl=en&visit_id=638506209229939976-1880892495&rd=2&ref_topic=14841964) on creating a new Google Tag Manager container if you need further assistance.

Here is an example of what your Google Tag Manager code may look like. **Do not use this example; use the code that you receive from the Google Tag Manager website for your account.**

`<!-- Google Tag Manager --> <noscript><iframe src="//www.googletagmanager.com/ns.html?id=GTM-XYZ123" height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>`
`<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.star t': new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0], j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true; j.src= '//www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.inser tBefore(j,f); })(window,document,'script','dataLayer','GTM- XYZ123');</script> <!-- End Google Tag Manager -->`


## DAP Code Placement in GTM

These steps outline the placement of DAP code within a Google Tag Manager container.

1. Click **New Tag** from the Container screen.
2. Select **“Custom HTML Tag”** as the tag type.
3. Give the tag a name, like **“DAP 6.9 Google Analytics Code”** so that you can easily find it later if needed.
4. Copy and paste the DAP code snippet into the textbox. Note that you may
want to make some customizations based on the “DAP Script Implementation
Examples/Scenarios” shown below, as well as the “DAP Code Capabilities
Summary & Reference” guide.
5. Choose fire on **“All Pages”** as the triggering rule.
6. Click **“Create Tag”** to save.

Note that at this stage, the DAP code will not start to send data to Google Analytics until you **publish** your GTM container. 

Here is an example of what your GTM tag may look like:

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

`<script async type="text/javascript" id="_fed_an_ua_tag"`
`src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS"></script>`

If the website is also part of a sub-agency, the sub-agency value should be specified as
follows:

`<script async type="text/javascript" id="_fed_an_ua_tag"`
`src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js ?agency=HHS&`
`subagency=FEMA"></script>`

_**__Scenario A (Optional): The agency is implementing PGA4 tracker, and a visitor cookie expiration of 6 months.__**_

`<script async type="text/javascript" id="_fed_an_ua_tag"`
`src="https://dap.digitalgov.gov/Universal-FederatedAnalytics-Min.js?agency=DHS& pga4=G-111111&cto=6"></script>`

_**Scenario B (Optional): The agency is implementing additional Custom Search Parameters(sp), Download Extensions (exts), and Demographics.**_

**Example 1**: Adding a single custom search parameter and a single custom download extension.

`<script async type="text/javascript" id="_fed_an_ua_tag"`
`src="https://dap.digitalgov.gov/Universal-Federated-AnalyticsMin.js?agency=DHS&sp=lookup&exts=mp3"></script>`

**Example 2**: Adding multiple custom search parameters and multiple download extensions.

`<script async type="text/javascript" id="_fed_an_ua_tag"`
`src="https://dap.digitalgov.gov/Universal-Federated-AnalyticsMin.js?agency=DHS&sp=lookup,locate&exts=tif,mp3"></ script>`

_**Scenario C (Optional): The agency is implementing the PUA tracker, PGA4 tracker, site topic, and site platform.**_

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=DHS&pga4=G-111111&sitetopic=Health&siteplatform=Federalist"></script>`

**Note**

1. The code is **not** case sensitive, e.g. Agency, agenCY, agency or agencY will all work properly.
2. The order of the querystring parameters does not matter, e.g. the sp parameter can come before exts and agency.

## Dynamically Inject DAP Library
You can use this alternate format of the DAP script tag when you want to dynamically build and inject the JavaScript library. A good example of this; if you want to include the YouTube tracking parameter (yt=true) on pages that match a specific condition. Here is an example:

`<script type="text/javascript”> (function() {`
`var s = document.createElement('script'); var params = '?'+'agency=DHS&yt=true'; s.type = 'text/javascript';`
`s.id = '_fed_an_ua_tag'; s.async = true;`
`s.src = 'Universal-Federated-Analytics-Min.js'+params; var x = document.getElementsByTagName('script')[0]; x.parentNode.insertBefore(s, x);`
`})();`
`</script>`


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
| pua | Tracking ID | | Parallel UA Trackers (will be deprecated) | No additional properties are tracked. |
| pga4 | Measurement ID | | Parallel GA4 Trackers | No additional properties are tracked. |
| autotracker | boolean | true | Enable/Disable | AutoTracker Downloads and outbound links are automatically tracked. |
| parallelcd | boolean | false | Send Custom Dimensions – Parallel Tracker (true/false)| The following 3 Custom Dimensions will be sent to the Parallel Tracker account. |
| palagencydim | number (custom dimension slot number) | 1 | Agency Custom Dimension Slot # (Parallel Tracker) | 1 | 
| palsubagencydim | number (custom dimension slot number) | 2 | Sub Agency Custom Dimension Slot # (Parallel Tracker) | 2 |
| palversiondim | number (custom dimension slot number) | 3 | Code Version Custom (Parallel Tracker) Dimension Slot # | 3 |
| paltopicdim | number (custom dimension slot number) | 4 | Site Topic Custom (Parallel Tracker) Dimension Slot # | 4 |
| palplatformdim | number (custom dimension slot number) | 5 | Site Platform Custom (Parallel Tracker) Dimension Slot # | 5 |
| palscriptsrcdim | number (custom dimension slot number) | 6 | Script Source Slot # (Parallel Tracker) | 6 |
| palurlprotocoldim | number (custom dimension slot number) | 7 | URL Protocol Slot # (Parallel Tracker) | 7 |
| palinteractiontypedim | number (custom dimension slot number) | 8 | Interaction Type Slot # (Parallel Tracker) | 8 |
| cto | Integer (of months) | 24 | Ga cookie expiration in months | GA cookie expires from user's system after 2 of not being updated. **Note:** For Chrome it shouldn’t be more than 400 days ~ 13 months. |
| ytm | number (one of the numbers 10, 20, or 25) | 25 | Update YouTube Tracker Milestones. | If set to any value other than the preset list (10, 20, 25), it'll be defaulted to 25 |
| custurl | Boolean | false | Customize page URL | Include only if custom URL is needed. This will impact all reports, so it should be used with caution, and in strictly limited scenarios |
| custitle | Boolean | false | Customize page title | Include only if custom Title is needed. This will impact all reports, so it should be used with caution and in strictly limited scenarios |
| dapdev | Boolean | false | Drive traffic to DEV property | Include only if you want to enable DEV mode, where traffic will be reported to a TEST/DEV environment instead. Typical use case is to enable this mode in pre-production / testing / staging sites. |

# DAP Code Capabilities Summary

The DAP program offers the DAP Code as a means for agencies to participate in DAP while also providing more advanced measurement capabilities for Google Analytics, in an easy-to-install format. The below section lists out advanced features of the DAP Code and links to their reference section for details on how to install it.

## Set Agency
This value is required to be implemented for every agency. This enables the DAP team to understand differences in web trends across participating agencies and enables the DAP team to create a filtered view for the agency to use and analyze.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS"></script`>

## Set Sub-Agency
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across participating sub-agencies.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&subagency=FEMA"></script>`

## Set Site Topic
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across different website topics, such as health or travel.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&sitetopic=health"></script>`

## Set Site Platform
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across different website platforms, such as Cloud.gov Pages.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&siteplatform=SitesUSA"></script>`

## Set Search Tracking
If your website utilizes a site search engine, you may be able to track the queries your users type into their site searches in your DAP agency reporting. In the examples shown below, assume that the user did a search for “money” and the site search results page had a URL that looks like this: [www.website.com/search?term=money](http://www.website.com/search?term=money)

In that case, “term” would be the value you would set for the sp parameter in your DAP Code tracking. Note that by default, these search parameters are automatically tracked: q, query, nasaInclude, k, querytext, keys, qt, search_input, search, globalSearch,  goog, s, gsearch, search_keywords, SearchableText, sp_q, qs, psnetsearch, locate, lookup, search_api_views_fulltext, keywords, request, _3_keywords, searchString

Note: _If needed, you can set the sp parameter to multiple values by separating them with a comma. Like this: sp=term,keyword,kw_

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&sp=term"></script>`

## Extended Document Download Tracking

By default, the DAP Code automatically tracks downloads for these file types (when users click on a link that contains one of these document extensions in the target URL):
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/dc0059c5-faf8-407b-a4d0-f58e31d8cde2)

However, if you need another file type to be measured (such as psd, for example), you can add it using the exts parameter.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&exts=psd"></script>`

## Automatic YouTube Tracking

By default, the DAP Code does not automatically track YouTube video interactions. You can enable this by setting the default value of the yt parameter to “true”. Possible YouTube interactions include play, pause, and finish, as well as tracking the % of the video completed on configured milestones defaulted to every 25% of the video duration.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&yt=false"></script>`

## Configure YouTube video milestones

If YouTube tracking is enabled, By default, the DAP Code will track YouTube video progress every 25% of the video duration. You can modify this setting to be every 10% or 20% instead. By setting the "ytm" parameter to the desired progression milestone from the acceptable va

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&ytm=20"></script>`

## Parallel Google Analytics (GA4) Properties

If an agency wishes to use the DAP code to implement an additional GA4 property (such as one that the agency owns and operates), they may do so by using the pga4 parameter. The pga4 parameter would be set to the GA4 measurement ID for their GA4 property, such as pga4=G-111111
Note: The DAP code is preventing the use of the main measurement id as parallel measurement id to avoid any potential duplication due to improper implementation.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&pga4=G-111111"></script>`


## Parallel Google Analytics (GA4) Property Custom Dimensions
When using a Parallel Google Analytics Property via the pga4 parameter and set parallelcd parameter to true, the following event parameters are used by default:

1. agency
2. sub_agency
3. version
4. site_topic
5. site_platform
6. script_source
7. protocol
8. Interaction_type
9. event_name_dimension (used to store the event name as an event parameter to facilitate custom reporting)
10. using_parallel_tracker

## Automatic Document Download & Outbound Link Tracking

By default, the DAP Code automatically tracks downloads for these file types (when users click on a link that contains one of these document extensions in the target URL):
![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/a9c1eea4-db8e-4ec7-81dd-3d3ff4d42659)

Outbound link clicks are also tracked. Outbound links are determined by comparing the link’s target URL with the current website domain and its sub-domains. Additionally, this feature measures email link clicks. These are determined as links that contain “mailto:” in the target URL.  With all of these different link events, both mouse clicks and Enter key keystrokes are tracked. An “Interaction Type” custom dimension is included with these hits so that the method used to open the link can be analyzed. If an agency would like to disable these features, they can do so by setting the autotracker parameter to false.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&autotracker=false"></script>`

## Set Cookie Expiration Date

By default, Google Analytics cookies for the user expire after 24 months (2 years). This means that if a user does not return to the website for 2 full years, they will be considered a new user when they return. If an agency would like to shorten this cookie window, so that a user is considered “new” again after 1 year’s absence from the website (for example), they can set the cto parameter to the new desired expiration in months. For example, cto=12 would set the cookie expiration date to 12 months from the date of the most recent hit.

`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&cto=12"></script>`

## Cookie Flags

By default, Google Analytics cookies have the following cookie settings:

- **SameSite= Strict**: Means that the browser sends the cookie only for same-site requests, that is, requests originating from the same site that set the cookie. If a request originates from a different domain or scheme (even with the same domain), no cookies with the SameSite=Strict attribute are sent.
- **Secure**: Indicates that the cookie is sent to the server only when a request is made with the https: scheme (except on localhost), and therefore, is more resistant to [man-in-the-middle](https://developer.mozilla.org/en-US/docs/Glossary/MitM) attacks.

## Report a custom page URL

By default, the DAP code will report the default browser page's URL to GA. If an agency wishes to use the DAP code to track a custom page pathname, they may do so using the custurl parameter. The custurl parameter would be set to true such as custurl=true AND set a variable containing the desired custom page path as shown below

**Note: **
* Please don't set custom_dap_data.url to the full URL, page path + search is expected for the DAP to work properly. 
* Don't change the variable the name of the variables(custom_dap_data, URL, title)
* The custom_dap_data must be added before the DAP code script tag

`<script type="text/javascript">`
`var custom_dap_data = {url : '/customURL?q=text', title : "custom --- title"};`
`</script>`
`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&custurl=true"></script>`

## Report a custom page title

By default, the DAP code will report the default browser page's title to GA. If an agency wishes to use the DAP code to track a custom page title, they may do so by using the custitle parameter. The custitle parameter would be set to true such as custitle=true AND set a variable containing the desired custom page title as shown below

**Note: **
* Don't change the variable the name of the variables(custom_dap_data, URL, title)
* The custom_dap_data must be added before the DAP code script tag

`<script type="text/javascript">`
`var custom_dap_data = {url : '/customURL?q=text', title : "custom --- title"};`
`</script>`
`<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&custitle=true"></script>`

## Query-string parameters

Whitelisting allows tracking of particular query-string parameters, by cross-referencing them with both the **"default" set** (containing Google's predefined and search terms query strings) and **specific agency Query String** such as "gsa", "dhs", "doc", "hhs", "hud", "nasa", "nsf", "va", **"dod", "opm"** 

If there is a new requirement to include additional custom query-string parameters, it is necessary to reach out to the GSA DAP team. Alternatively, agencies have the option to transmit these parameters using the query string SP key.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/49b8c6f4-a171-4e42-b9f4-fa73f88869b7)

## Source Mapping
As of version 4.0 of the DAP code, source mapping is supported. This allows the original file to be viewed and debugged within developer tools. There is nothing that agencies need to do to enable this.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ffa7c605-b10d-407e-a8a6-f2ea473da1ce)


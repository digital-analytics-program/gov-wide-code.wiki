## DAP GA4 Code Capabilities Summary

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


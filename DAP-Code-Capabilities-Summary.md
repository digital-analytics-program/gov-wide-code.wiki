## DAP GA4 Code Capabilities Summary

The DAP program offers the DAP Code as a means for agencies to participate in DAP while also providing more advanced measurement capabilities for Google Analytics, in an easy-to-install format. The below section lists out advanced features of the DAP Code and links to their reference section for details on how to install it.

## Set Agency
This **value is required** to be implemented for every agency. This enables the DAP team to understand differences in web trends across participating agencies and enables the DAP team to create a filtered view for the agency to use and analyze.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0059ea8c-7fff-a984-895b-519dec6b0879">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
agency | String | unspecified:domain.com | Agency custom dimension value | Agency custom dimension appears as "unspecified:domain.com" in the reporting interface

</b>

**Example: <...agency=HHS">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS"></script>
```

## Set Sub-Agency
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across participating sub-agencies.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7ce6dc87-7fff-0906-7f38-15852a12c13d">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
subagency | String | unspecified:domain.com domain.com | Sub-agency custom dimension value | Sub Agency custom dimension appears as "unspecified:domain.com – domain.com" in the reporting interface

</b>

**Example: <...agency=HHS&subagency=FEMA">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&subagency=FEMA"></script>
```

## Set Site Topic
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across different website topics, such as health or travel.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f969ddc0-7fff-d51a-a458-7197884db873">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
sitetopic | String | unspecified:domain.com | Site topic custom dimension value | Site Topic custom dimension appears as "unspecified:domain.com" in the reporting interface

</b>

**Example: <...agency=HHS&sitetopic=health">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&sitetopic=health"></script>
```

## Set Site Platform
This value is not required but is recommended to implement when applicable. This enables the DAP team to understand differences in web trends across different website platforms, such as Cloud.gov Pages.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4e5fda5d-7fff-17b8-5664-350f3c0f35c7">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
siteplatform | String | unspecified:domain.com | Site platform custom dimension value | Site platform custom dimension appears as "unspecified:domain.com" in the reporting interface

</b>

**Example: <..agency=HHS&siteplatform=SitesUSA">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&siteplatform=SitesUSA"></script>
```

## Set Search Tracking
If your website utilizes a site search engine, you may be able to track the queries your users type into their site searches in your DAP agency reporting. In the examples shown below, assume that the user did a search for “money” and the site search results page had a URL that looks like this: [www.website.com/search?term=money](http://www.website.com/search?term=money)

In that case, “term” would be the value you would set for the sp parameter in your DAP Code tracking. Note that by default, these search parameters are automatically tracked: q, query, nasaInclude, k, querytext, keys, qt, search_input, search, globalSearch,  goog, s, gsearch, search_keywords, SearchableText, sp_q, qs, psnetsearch, locate, lookup, search_api_views_fulltext, keywords, request, _3_keywords, searchString

Note: If needed, you can set the sp parameter to multiple values by separating them with a comma. Like this: sp=term,keyword,kw_
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7c78d6c5-7fff-87b5-a180-9dd7f6e27c15">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
sp | Comma separated string | By default, these search parameters are automatically tracked:q, query, nasaInclude, k, querytext, keys, qt, search_input, search, globalSearch,  goog, s, gsearch, search_keywords,  SearchableText, sp_q,  qs, psnetsearch, locate, lookup, search_api_views_fulltext, keywords, request, _3_keywords, searchString | Additional search parameter | By default, these search parameters are automatically tracked: q, query, nasaInclude, k, querytext, keys, qt, search_input, search, globalSearch,  goog, s, gsearch, search_keywords,  SearchableText, sp_q,  qs, psnetsearch, locate, lookup, search_api_views_fulltext, keywords, request, _3_keywords, searchString

</b>

**Example: <...agency=HHS&sp=term">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&sp=term"></script>
```

## Extended Document Download Tracking

By default, the DAP Code automatically tracks downloads for these file types (when users click on a link that contains one of these document extensions in the target URL):

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/dc0059c5-faf8-407b-a4d0-f58e31d8cde2)

However, if you need another file type to be measured (such as psd, for example), you can add it using the exts parameter.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-de6614a2-7fff-138f-6185-56fed4a3eb07">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
exts | Comma |   | Additional download | Only the pre-defined file extensions will be included as downloads. Note that if autotracking is disabled using the autotracker parameter, no file downloads will be recorded.

</b>

Note: You can add multiple additional file types by setting the exts parameter to multiple values separated by a comma string, such as: exts=psd,png,json

**Example <...agency=HHS&exts=psd">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&exts=psd"></script>
```

## YouTube Tracking

By default, the DAP Code does not automatically track YouTube video interactions. You can enable this by setting the default value of the yt parameter to “true”. Possible YouTube interactions include play, pause, and finish, as well as tracking the % of the video completed on configured milestones defaulted to every 25% of the video duration.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-6aa6ee47-7fff-34e4-ebe9-4534a0e37407">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
yt | boolean | false | Enable/Disable YouTube Tracker | YouTube videos will not be tracked.

</b>

**Example: <...agency=HHS&yt=false">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&yt=false"></script>
```

## Automatic HTML5 Media Tracking

By default, the DAP Code does automatically track HTML5 Media interactions. You can disable this by setting the default value of the htmlvideo parameter to “false”. Possible HTML5 Media interactions include play, pause, and finish, as well as tracking the % of the video/audio completed on configured milestones defaulted to every 25% of the video/audio duration.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-a24b2c78-7fff-da68-ad7c-9b0f974e606b">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
htmlvideo | boolean | true | Enable/Disable HTML5 Video/AudioTracker | HTML5 media will be tracked.

</b>

**Example: <...agency=HHS&htmlvideo=false">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&htmlvideo=false"></script>
```

## Configure YouTube video / HTML5 Media Milestones

If YouTube tracking is enabled, By default, the DAP Code will track YouTube video progress every 25% of the video duration. You can modify this setting to be every 10% or 20% instead. By setting the "ytm" parameter to the desired progression milestone from the acceptable va

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-77b2986e-7fff-2717-abaa-69706363fc83">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
ytm | Number from preselected values 10,20, or 25 | 25 | Controls the frequency of video/media  progress event firing | YouTube videos / HTML5 Media progress event will be tracked based on selected milestone

</b>

**Example: <...agency=HHS&ytm=20">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&ytm=20"></script>
```

## Parallel Google Analytics (GA4) Properties

If an agency wishes to use the DAP code to implement an additional GA4 property (such as one that the agency owns and operates), they may do so by using the pga4 parameter. The pga4 parameter would be set to the GA4 measurement ID for their GA4 property, such as pga4=G-111111

**Note:** The DAP code is preventing the use of the main measurement id as parallel measurement id to avoid any potential duplication due to improper implementation.
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4e6d82d3-7fff-8038-a812-af099d05f854">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
pga4 | Measurement ID |   | Parallel GA4 Trackers | No additional properties are tracked.

</b>

**Example: <...agency=HHS&pga4=G-111111">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&pga4=G-111111"></script>
```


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

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ccfbafe3-7fff-45b8-d6a1-f44b4a55a8bb">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
autotracker | boolean | true | Enable/Disable AutoTracker | Downloads and outbound links are automatically tracked.

</b>

**Example: <...agency=HHS&autotracker=false">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&autotracker=false"></script>
```

## Set Cookie Expiration Date

By default, Google Analytics cookies for the user expire after 24 months (2 years). This means that if a user does not return to the website for 2 full years, they will be considered a new user when they return. If an agency would like to shorten this cookie window, so that a user is considered “new” again after 1 year’s absence from the website (for example), they can set the cto parameter to the new desired expiration in months. For example, cto=12 would set the cookie expiration date to 12 months from the date of the most recent hit.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-3a1d3884-7fff-3cc7-3b2e-4e484504daf9">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
cto | Integer (of months) | 24 | Ga cookie expiration in months | GA cookie expires from user's system after 2 of not being updated.Note: For Chrome it shouldn’t be more than 400 days ~ 13 months.

</b>

**Example: <...agency=HHS&cto=12">**
```
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&cto=12"></script>
```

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

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9bfc4e2b-7fff-ef29-3a6f-84686c810ebe">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
custurl | Boolean |   | Custom Page Path | No custom path is used

</b>

```
<script type="text/javascript">
var custom_dap_data = {url : '/customURL?q=text', title : "custom --- title"};
</script>`
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&custurl=true"></script>
```

## Report a custom page title

By default, the DAP code will report the default browser page's title to GA. If an agency wishes to use the DAP code to track a custom page title, they may do so by using the custitle parameter. The custitle parameter would be set to true such as custitle=true AND set a variable containing the desired custom page title as shown below

**Note: **
* Don't change the variable the name of the variables(custom_dap_data, URL, title)
* The custom_dap_data must be added before the DAP code script tag

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-a1fd9fc2-7fff-6306-6ad0-66e8b5e881a6">
Query String Parameter | Data Type | Default Value | Description | Default Behavior
-- | -- | -- | -- | --
custitle | Boolean |   | Custom Page Title | No custom title is used

</b>

```
<script type="text/javascript">
var custom_dap_data = {url : '/customURL?q=text', title : "custom --- title"};
</script>
<script async type="text/javascript" id="_fed_an_ua_tag" src="https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js?agency=HHS&custitle=true"></script>
```

## Query-string parameters

Whitelisting allows tracking of particular query-string parameters, by cross-referencing them with both the **"default" set** (containing Google's predefined and search terms query strings) and **specific agency Query String** such as "gsa", "dhs", "doc", "hhs", "hud", "nasa", "nsf", "va", **"dod", "opm"** 

If there is a new requirement to include additional custom query-string parameters, it is necessary to reach out to the GSA DAP team. Alternatively, agencies have the option to transmit these parameters using the query string SP key.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ca339c03-7fff-e5e8-e4f2-7941a163a1da">
Agency | Query String Parameter
-- | --
default | utm_id,utm_source,utm_medium,utm_campaign,utm_term,utm_content,_gl,gclid,dclid,gclsrc, affiliate, dap-dev-env, v, q, query,nasaInclude,k,querytext, keys, qt,search_input, search,globalSearch, goog,s,gsearch,search_keywords, SearchableText,sp_q, qs,psnetsearch,v locate, lookup,search_api_views_fulltext,k eywords,r equest,_3_keywords, searchString
gsa | challenge, state
dhs | appreceiptnum
doc | station,meas, start,atlc,epac,cpac, basin,fdays, cone,tswind120,gm_track,50wind120,hwind120,mltoa34, swath, radii,wsurge,key_messages, inundation,rainqpf,ero, gage,wfo,spanish_key_messages,key_messag es, sid,lan, office, pil
hhs | s_cid,selectedFacets
hud | PostID
nasa | feature, ProductID,selectedFacets
nps | gid,mapid, site, webcam, id
nsf | meas, start,atlc,epac,cpac, basin,fdays, cone,tswind120,gm_track,50wind120,hwind120,mltoa34, swath, radii,wsurge,key_messages, inundation,rainqpf,ero, gage,wfo,spanish_key_messages, key_messages, sid
va | id
dod | p
opm | l, soc, jt, j, rmi, smin, hp, g, d, a

</b>

## Source Mapping
As of version 4.0 of the DAP code, source mapping is supported. This allows the original file to be viewed and debugged within developer tools. There is nothing that agencies need to do to enable this.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ffa7c605-b10d-407e-a8a6-f2ea473da1ce)


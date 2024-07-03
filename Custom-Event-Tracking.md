# Event Tracking

Event tracking is not controlled with a parameter, but rather with a function called gas4()
 
**All custom events must have this sturcture:**

`gas4('event','parameter');`

Here is the breakdown of these values:
* event: Required, must not be changed. 
> Specifies that this is an event. Example: 'form_start'
* parameter: Required, should be customized.
> Must be a object with key value pair.  Example: 'form_name' : 'newsletter'

# Virtual Pageviews
 
A “virtual” pageview is when you send a pageview hit to Google Analytics, even though a full page load has not actually occurred. This is common to do in scenarios where new content is presented to the user without a new page being requested and rendered by the browser. Virtual pageview tracking is not controlled with a parameter, but rather with a function called gas4(). Add the function below to track virtual page view

**Code Snippet:**

`gas4('page_view',`
`{`
`'page_location':'<page_location>',`
`'page_title':'<page_title>'}`
`);`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/7a292681-b560-4645-9806-18f5722fc0e9)

**Reporting Configuration Example**:
**Event Name:** page_view
**Event Parameter:**
* agency
* sub_agency
* site_platform
* site_topic
* script_source
* version
* protocol
* interactive_type
* event_name_dimension
* using_parallel_tracker
* page_location
* page_title

**Code Snippet Example:**
`<a href="#" onclick="gas4('page_view',{'page_location':'/cart/step1.html','page_title':'Cart - Step 1'});"><img src="nextbutton.png"></a>`

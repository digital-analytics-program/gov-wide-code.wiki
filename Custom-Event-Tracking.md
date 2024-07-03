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

<img width="362" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/7da6ef3c-5078-42a6-ae1f-363a0ed53eb2">


**Reporting Configuration Example**:

<img width="235" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/dd01c1e9-4071-4b86-8128-1e5cdad2bde5">


**Code Snippet Example:**
`<a href="#" onclick="gas4('page_view',{'page_location':'/cart/step1.html','page_title':'Cart - Step 1'});"><img src="nextbutton.png"></a>`

## Download Button Click
Add the function below to track when a user downloads a file using Download Button.

**Code Snippet:**
`gas4('file_download',`
`{`
`'link_text':'<link_text>',`
`'link_domain':'<link_domain>',`
`'link_url':'<link_url>',`
`'link_id':'<link_id>',`
`'file_name':'<file_name>',`
`'file_extension':'<file_extension>'`
`});`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="327" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/442007bd-3934-4022-8c28-014b8e4394be">

**Reporting Configuration Example**:
<img width="238" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b2c791cd-d6a6-45cb-9b8e-f80e99279000">

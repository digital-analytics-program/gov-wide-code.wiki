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

**Here is the breakdown of these values:**
* pageview: Required, must not be changed. Specifies that this is a pageview rather than an event.
* /url: Required, should be customized. 
Must be a string in quotes. Example: '/cart/step1.html'. Don't include the domain or protocol, just the page path.
* Page Title: Optional, should be customized. If not customized, will pull in the current page title. 
Must be a string in quotes. Example: 'Cart – Step 1'


**Reporting Configuration Example**:

<img width="235" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/dd01c1e9-4071-4b86-8128-1e5cdad2bde5">


**Code Snippet Example:**
`<a href="#" onclick="gas4('page_view',{'page_location':'/cart/step1.html','page_title':'Cart - Step 1'});"><img src="nextbutton.png"></a>`

# Download Button Click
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

# Form Start

Add the function below to track the first time a user interacts with a form

**Code Snippet**:
`gas4('form_start',`
`{`
`'form_name':'<form_name>',`
`'form_id':'<form_id>',`
`'form_destination':'<form_destination>',`
`'section':'<section>'`
`});`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="333" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ac3b7e79-cd3d-4958-8377-f41733da7cf7">

**Reporting Configuration Example**:

<img width="234" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/0a758deb-bef0-4ffe-9872-0550ee43a32f">

# Form Progress

Add the function below to track when a user interacts with a form (recommended for multi step form)

**Code Snippet**:
`gas4('form_progress',`
`{`
`'form_name':'<form_name>',`
`'form_step':'<form_step>',`
`'form_id':'<form_id>',`
`'form_destination':'<form_destination>',`
`'section':'<section>'`
`});`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="342" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/865a1ddc-677c-4391-9eee-c24580db1c30">

**Reporting Configuration Example**:

<img width="230" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/a11fe478-5bea-4dcc-ae97-87110d2c5710">

# Content View
Add the function below to track when a user view an important content

**Code Snippet**:
`gas4('content_view',`
`{`
`'content_id':'<content_id>',`
`'content_type':'<content_type>',`
`'content_name':'<content_name>',`
`'section':'<section>'`
`});`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="335" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/5a7518e9-c3df-4bbc-98bf-1008f6cb2131">

**Reporting Configuration Example**:

<img width="230" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/97c6fd65-b513-4142-91a7-8bf796812e1e">

# Social Share
Add the function below to track when a user shares content on social profile

**Code Snippet**:
`gas4('social_share',`
`{`
`'link_text':'<link_text>',`
`'link_domain':'<link_domain>',`
`'link_url':'<link_url>',`
`'link_id':'<link_id>',`
`'link_classes':'<link_classes>',`
`'social_network':'<social_network>',`
`'content_type':'<content_type>',`
`'section':'<section>',`
`});`

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="332" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/c9e19d25-58c8-45f9-bae3-69a51b3d5de1">

**Reporting Configuration Example**:

<img width="227" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/fd501f8f-8c94-434e-94ad-81db2964c81b">

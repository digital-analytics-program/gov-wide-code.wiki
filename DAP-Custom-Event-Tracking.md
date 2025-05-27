# Event Tracking - gas4()

Event tracking is not controlled with a parameter, but rather with a function called gas4()
 
**All custom events must have this structure:**

`gas4('event','parameter');`

Here is the breakdown of these values:
* event: Required, must not be changed. 
> Specifies that this is an event. Example: 'form_start'
* parameter: Required, should be customized.
> Must be a object with key value pair.  Example: 'form_name' : 'newsletter'

### Predefined Events
Below are the currently predefined events. Select the event below to review its implementation instructions.
* [Virtual Pageview](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#virtual-pageviews)
* [Download Button Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#download-button-click)
* [Form Start](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#form-start)
* [Form Progress](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#form-progress)
* [Form Submit](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#form-submit)
* [Content View](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#content-view)
* [Social Share](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#social-share)
* [Social Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#social-click)
* [Image Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#image-click)
* [Call To Action Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#call-to-action-cta-click)
* [Navigation Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#navigation-click)
* [Was This Page Helpful Submit](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#navigation-click)
* [FAQ Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#faq-click)
* [Accordion Click](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#accordion-click)
* [Error](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#error)
* [Search Filter](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#search-filter)
* [Search - Sort](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#search---sort)

### Custom Events
If you would like to track only when a user performed a specific event which does not belong to the list of predefined events above. Use our `dap_event` event. Review our [Custom Event section](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Custom-Event-Tracking#custom-event---dap_event) below for its implementation instructions


# Predefined Events - Implementation Instructions

### Virtual Pageviews
 
A “virtual” pageview is when you send a pageview hit to Google Analytics, even though a full page load has not actually occurred. This is common to do in scenarios where new content is presented to the user without a new page being requested and rendered by the browser. Virtual pageview tracking is not controlled with a parameter, but rather with a function called gas4(). Add the function below to track virtual page view

**Code Snippet:**

```
gas4('page_view',`
{
'page_location':'<page_location>',
'page_title':'<page_title>'}
);
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="362" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/7da6ef3c-5078-42a6-ae1f-363a0ed53eb2">


**Reporting Configuration Example**:

<img width="235" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/dd01c1e9-4071-4b86-8128-1e5cdad2bde5">


**Code Snippet Example:**

`<a href="#" onclick="gas4('page_view',{'page_location':'/cart/step1.html','page_title':'Cart - Step 1'});"><img src="nextbutton.png"></a>`

### Download Button Click
Add the function below to track when a user downloads a file using Download Button.

**Code Snippet:**
```
gas4('file_download',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'file_name':'<file_name>',
'file_extension':'<file_extension>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="327" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/442007bd-3934-4022-8c28-014b8e4394be">

**Reporting Configuration Example**:

<img width="238" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b2c791cd-d6a6-45cb-9b8e-f80e99279000">

### Form Start

Add the function below to track the first time a user interacts with a form

**Code Snippet**:
```
gas4('form_start',
{
'form_name':'<form_name>',
'form_id':'<form_id>',
'form_destination':'<form_destination>',
'section':'<section>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="333" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ac3b7e79-cd3d-4958-8377-f41733da7cf7">

**Reporting Configuration Example**:

<img width="234" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/0a758deb-bef0-4ffe-9872-0550ee43a32f">

### Form Progress

Add the function below to track when a user interacts with a form (recommended for multi step form)

**Code Snippet**:
```
gas4('form_progress',
{
'form_name':'<form_name>',
'form_step':'<form_step>',
'form_id':'<form_id>',
'form_destination':'<form_destination>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="342" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/865a1ddc-677c-4391-9eee-c24580db1c30">

**Reporting Configuration Example**:

<img width="230" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/a11fe478-5bea-4dcc-ae97-87110d2c5710">

### Form Submit

Add the function below to track when the user submits a form

**Code Snippet**:
```
gas4('form_submit',
{
'form_name':'<form_name>',
'form_step':'<form_step>',
'form_id':'<form_id>',
'form_destination':'<form_destination>',
'form_submit_text':'<form_submit_text>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="353" alt="image" src="https://github.com/user-attachments/assets/1cadf461-bf14-494e-8341-9ba38529cc15" />

**Reporting Configuration Example**:

<img width="242" alt="image" src="https://github.com/user-attachments/assets/71aebb6e-9487-40e9-8e99-aa363062b5ce" />

### Content View
Add the function below to track when a user view an important content

**Code Snippet**:
```
gas4('content_view',
{
'content_id':'<content_id>',
'content_type':'<content_type>',
'content_name':'<content_name>',
'section':'<section>'`
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="335" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/5a7518e9-c3df-4bbc-98bf-1008f6cb2131">

**Reporting Configuration Example**:

<img width="230" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/97c6fd65-b513-4142-91a7-8bf796812e1e">

### Social Share
Add the function below to track when a user shares content on social profile

**Code Snippet**:
```
gas4('social_share',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
'social_network':'<social_network>',
'content_type':'<content_type>',
'section':'<section>',
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="332" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/c9e19d25-58c8-45f9-bae3-69a51b3d5de1">

**Reporting Configuration Example**:

<img width="227" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/fd501f8f-8c94-434e-94ad-81db2964c81b">

### Social Click

Add the function below to track when a user clicks content on social profile

**Code Snippet**:
```
gas4('social_click',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
'social_network':'<social_network>',
'content_type':'<content_type>',
'section':'<section>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="336" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/7ddf5d17-a7f0-478b-b1fe-5d8ddde0003d">

**Reporting Configuration Example**:

<img width="231" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/308d218a-feb3-46c5-9235-e2470f83f125">

### Image Click 

Add the function below to track when a user clicks on a image

**Code Snippet**:
```
gas4('image_click',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
'section':'<section>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="333" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/69de1868-3d89-443b-bec4-3fc06fbbbeda">

**Reporting Configuration Example**:

<img width="228" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/7b1b415c-e884-4db5-90f1-6577dc5d20e5">

### Call to Action (CTA) Click 

Add the function below to track when a user clicks on a call to action

**Code Snippet**:
```
gas4('cta_click',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
'outbound':'<outbound>',
'section':'<section>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="336" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/54c79008-450d-4601-a061-1933f2d5a8f4">

**Reporting Configuration Example**:

<img width="231" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b2b4cba2-f33c-4ce9-a150-8f5c6ff1c55b">

### Navigation Click

Add the function below to track when a user click on a navigation menu

**Code Snippet**:
```
gas4('navigation_click',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
'outbound':'<outbound>',
'section':'<section>',
'menu_type':'<menu_type>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="333" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/e64ffeba-f326-486d-bd2f-dd7c155f3e72">

**Reporting Configuration Example**:

<img width="202" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/a312cc61-22f2-464e-bcd4-0dafccd1440c">

### Was this page helpful Submit

Add the function below to track when a user submit the form Was this page helpful

**Code Snippet**:
```
gas4('was_this_helpful_submit',
{
'choice':'<choice>',
'reason':'<reason>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="343" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/8e0966e7-b249-4a6e-91e2-ba3bf4e6116f">

**Reporting Configuration Example**:

<img width="238" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/ecced821-94eb-4949-a345-ed949662e117">

### FAQ Click
Add the function below to track when a user expands/collapse a Frequently Asked Question in a page

**Code Snippet**:
```
gas4('faq_click',
{
'selection':'<selection>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="338" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/cb50dd86-fc66-4241-b5cb-d8370ef1588f">

**Reporting Configuration Example**:

<img width="235" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/5d5af616-f8f2-44c4-b0c8-15d31d59c985">

### Accordion Click

Add the function below to track when a user click on the Accordion

**Code Snippet**:
```
gas4('accordion _click',
{
'selection':'<selection>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="338" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b93cc67b-4404-47ba-a519-45d34a1ef54c">

**Reporting Configuration Example**:

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b853d682-bb32-4ed6-bdf2-60adc49fec3b)

### Error

Add the function below to track when an error thrown for a specific action performed by the user

**Code Snippet**:
```
gas4('error',
{
'error_message':'<error_message>',
'section':'<section>'
});
```
>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="340" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b54d8e79-4833-4796-baf7-76e652986ae1">

**Reporting Configuration Example**:

![image](https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/3e6b40a0-9170-49d1-b6f4-14a8486b469b)

### Search Filter

Add the function below to track when a user selects sort option for a search term on the page

**Code Snippet**:
```
gas4('filter',
{
'selection':'<selection>',
'search_term':'<search_term>'
});

```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="353" alt="image" src="https://github.com/user-attachments/assets/cbcece65-6c6c-46b2-8e10-466779f2a1ea" />

**Reporting Configuration Example**:

<img width="229" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/8ae52c02-f8e9-49bf-ac15-d17a13b54e78">

### Search - Sort

Add the function below to track when a user selects a filter for a search term on the page

**Code Snippet**:
```
gas4('sort',
{
'selection':'<selection>',
'search_term':'<search_term>'
});
```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="352" alt="image" src="https://github.com/user-attachments/assets/36a4e08f-1e63-4adf-8a70-5a36be88d703" />

**Reporting Configuration Example**:

<img width="229" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/8ae52c02-f8e9-49bf-ac15-d17a13b54e78">

# Custom Event - Implementation Instructions

### Custom Event - dap_event

Add the function below to track only when a user performed a specific event which does not belong to the list of predefined events above.

**Code Snippet**:
```
gas4('dap_event',
{
'link_text':'<link_text>',
'link_domain':'<link_domain>',
'link_url':'<link_url>',
'link_id':'<link_id>',
'link_classes':'<link_classes>',
});

```

>  Note: Javascript properties that are in red in the image are code examples and should be replaced by DAP users with their respective values.

<img width="355" alt="image" src="https://github.com/user-attachments/assets/db3bda1f-9c29-4da3-a4f7-ac25e1be8ab1" />

**Reporting Configuration Example**:

<img width="241" alt="image" src="https://github.com/user-attachments/assets/3451b8ad-1d27-475f-8a77-89e766aa7e53" />

# Example: gas4()

<img width="762" alt="image" src="https://github.com/digital-analytics-program/gov-wide-code/assets/161525037/b2b14689-ba88-49f1-941f-37b9370f1826">


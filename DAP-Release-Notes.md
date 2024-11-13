## To learn about releases for Google Analytics, please visit [What's New in Google Analytics](https://support.google.com/analytics/answer/9164320?sjid=10904434349438998383-NA).

# DAP Latest Release: V 8.4 November 7, 2024

* Copyright message - Removing CP Copyright statement from the DAP code.

* Lowercase Parameter - Only Lowercase page_url and leave other parameters on its original casing

* Add Social Click part of gas4() function

* Query String - “product“ to DOC agency and "PostID" to HUD. site", "lat" and "lon" to DOC/NOAA


# DAP Latest Release: V 8.3 September 25, 2024

* New : HTML 5 Video/Audio Tracker: New functionality was added to track HTML5 Video/Audio. The tracker is on by default, however users can turn in off using a custom parameter "htmlvideo".

* New: : Added new parameter htmlvideo to enable and disable HTML5 media tracking.

* Update : Modified ytm parameter to set milestone value for YouTube and HTML5 media Tracker. This parameter accept 10.20, and 25, If set to any value other than the preset list (10,20,25), it'll be defaulted to 25.

* Update : The DAP code was updated to prevent its variables leak into, polluting, and potentially conflict with other variables in the global scope of whatever page the script is included in. This update also fixed the problem where the minifier didn't try to "mangle" (i.e. shorten) top-level variables, which was limiting how much the code can be minified.


# Features Now Incorporated into the DAP GA Code

1. Removed : Google Universal Analytics tracking has been removed from the DAP Code

2. Update : Lowercase enforcement of the page location parameter.

3. Update : Updated the architect and the code of PII redaction to allow additional cases were redacted in the previous versions. (Refer Slide 57)

4. Update : Added dapdev=true as a script reference parameter to enable DEV mode in addition to the current functionality, (dap-dev-env=true query string parameter) (Refer Slide 9)

5. Update: Minor update YouTube Tracker to improve data collection quality.

6. New : Added new interface function called gas4() to facilitate the  tracking of the newly introduced custom GA4 events and to replace the old gas() function, which will be deprecated in the coming version.   (Refer Slide 71 - 93)

7. New: Backward compatibility for the GAS function to allow agencies to move the new custom tracking code.

8. New : Added new custom dimension using_parallel_tracker to identify whether an agency uses parallel tracker.(pua or pga4 or none).

9. New : Allowed updating the parallel tracker custom dimension names for GA4 

10. New : Added new utility functions to support the transition including validating custom dimension and event names to align with the allowed naming convention. (alphanumeric characters or underscores only and they must start only with an alphabetic character)

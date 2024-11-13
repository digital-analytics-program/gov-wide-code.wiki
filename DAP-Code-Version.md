It is crucial to ensure the DAP code is implemented with the latest DAP code version. The easiest and most efficient way to ensure this is to [Centrally host the DAP code](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Quick-Technical-Guide#dap-centrally-hosted-url-implementation-instructions). 

## Use Site Scanning Data to Check Your DAP Code Version
[Site Scanning](https://digital.gov/guides/site-scanning/), a GSA program that discovers, scans and generates information about federal websites compliance (including detection of the DAP javascript code).

1. Download the [primary CSV dataset](https://api.gsa.gov/technology/site-scanning/data/weekly-snapshot.csv).

2. Open the data in a spreadsheet program.

3. Apply filters to view the websites (i.e., target URLs) for your agency, bureau, or domain only.

4. Review the data for DAP-specific variables in columns AJ, AK, AL(summarized in Table the below).

Variable | Column |Description
-- | -- | --
dap | AJ | A value of “TRUE” means the DAP tag was detected.
dap_parameters | AK | DAP parameters that were detected (e.g., agency, sub-agency, YouTube tracking)
dap_version | AL | The DAP code version that was detected

5. Your DAP code version is up to date if column AL contains "20240711 v8.4 - GA4" (screenshot below). If it displays an older version, then you will have to update your code to the latest version. If the field is empty, confirm that DAP has been [implemented](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Quick-Technical-Guide).

![screenshot of Site Scanning data displaying how to check the DAP code version](https://github.com/user-attachments/assets/3c065bc8-730a-49f5-86d5-d9ff111a6425)

> [!IMPORTANT]
> **As of November 7, 2024, the lastet DAP Version is 8.4**

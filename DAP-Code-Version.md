It is crucial to ensure the DAP code is implemented with the latest DAP code version. The easiest and most efficient way to ensure this is to [Centrally host the DAP code](https://github.com/digital-analytics-program/gov-wide-code/wiki/DAP-Quick-Technical-Guide#dap-centrally-hosted-url-implementation-instructions). 

## Use Site Scanning Data to Check Your DAP Code Version
[Site Scanning](https://digital.gov/guides/site-scanning/), a GSA program that discovers, scans and generates information about federal websites compliance (including detection of the DAP javascript code).

* The Site Scanning output contains three DAP-specific variables (summarized in Table the below)

Variable | Description
-- | --
dap | A value of “TRUE” means the DAP tag was detected.
dap_parameters | DAP parameters that were detected (e.g., agency, sub-agency, YouTube tracking)
dap_version | The DAP code version that was detected

> [!IMPORTANT]
> **As of November 7, 2024, the lasted DAP Version is 8.4**
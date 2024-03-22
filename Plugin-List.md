Here is a summarised view of the interactions between each plugins:
![redscan_flow vpd](https://github.com/certmichelin/Redscan/assets/1435052/b71c9522-6296-4f5d-a6f0-423fa3131e68)

For more details about each plugin, you can refer to the next sections.

# Passive recon

|**Service name**|**IN (RabbitMQ)**|**OUT (RabbitMQ)**|**Operation index**|**Tool**|**Description**|
|------|-----|------|------|------|------|
|**Alert**|ALERT|NONE|NONE|NATIVE|Send alert to channels|
|**Amass**|MASTERDOMAINS|DOMAINS|CREATE_DOMAINS|Amass|Discover subdomains|
|**Backup**|NONE|NONE|ROLLBACK|NATIVE|CRON Backup datalake|
|**Cache**|NONE|NONE|None|NATIVE|Manage the cache of all plugins|
|**CloudEnum**|MASTERDOMAINS|ALERT&VULNERABILITY|UPSERT_MASTERDOMAINS|Cloud_Enum|Discover open buckets|
|**Cname**|MASTERDOMAINS|NONE|UPSERT_MASTERDOMAINS|Dig|Gather CNAME record from DNS|
|**Subjack**|MASTERDOMAINS|ALERT&VULNERABILITY|UPSERT_MASTERDOMAINS|subjack|Find domain takeovers|
|**ExploreTld**|BRANDS|MASTERDOMAINS|CREATE_MASTERDOMAINS|NATIVE|With Mozilla TLD, find masterdomains|
|**Firebase**|BRANDS|NONE|UPSERT_BRANDS|NATIVE|Check if open firebase exist|
|**GitGrabber**|DOMAINS|ALERT|CREATE_VULNERABILITY|gitgrabber|Check for secrets leaks|
|**IP**|DOMAINS|NONE|UPSERT_DOMAINS|NATIVE|Find IP on an URL|
|**ReverseWhois**|MASTERDOMAINS|DOMAINS|CREATE_DOMAINS|Amass|Search for new masterdomains via Amass|
|**S3Scanner**|DOMAINS|NONE|UPSERT_DOMAINS|S3Scanner|Search for open S3 buckets|
|**Shodan**|DOMAINS|SERVICES|CREATE_SERVICE|ShodanAPI|Get domain info|
|**Slack**|DOMAINS|ALERT|UPSERT_DOMAINS|NATIVE|Search for open slack|
|**Subfinder**|MASTERDOMAINS|DOMAINS|CREATE_DOMAINS|Subfinder|Subdomains enumeration|
|**Urlcrazy**|MASTERDOMAINS|VULNERABILITY|CREATE_VULN|UrlCrazy|Detect cyber squatting|

<br/>

# Active scan

|**Service name**|**IN (RabbitMQ)**|**OUT (RabbitMQ)**|**Operation index**|**Tool**|**Description**|
|------|-----|------|------|------|------|
|**MassScan**|DOMAINS|SERVICE|CREATE_SERVICE|MassScan|Realize port scan|
|**NmapService**|SERVICES|EXTENDED|CREATE_X|Nmap|Determine nature of exposed services|
|**Puppeteer**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|Puppeteer|Screenshot of webpages|
|**Redirect**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|NATIVE|List JS and header redirections|
|**Securitytxt**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|NATIVE|Look for the security.txt|
|**SSLScan**|HTTP_SERVICE|ALERT&VULNERABILITY|UPSERT_HTTP_SERVICE|SSlScan|Check for SSL configuration|
|**Certinfo**|HTTP_SERVICE|ALERT|UPSERT_HTTP_SERVICE|NATIVE|Retrieve X509 certificate informations|
|**Nuclei**|HTTP_SERVICE|ALERT|UPSERT_HTTP_SERVICE|Nuclei|Vulnerability scanner based on simple YAML based DSL|

# Available Plugins

## PASSIVE

|**SERVICE NAME**|**RABBITMQ_IN**|**RABBITMQ_OUT**|**OPERATION_INDEX**|**tool**|**Description**|
|------|-----|------|------|------|------|
|**Alert**|ALERT|NONE|NONE|NATIVE|Send alert to channels|
|**Amass**|MASTERDOMAINS|DOMAINS|CREATE_DOMAINS|Amass|Discover subdomains|
|**Backup**|NONE|NONE|ROLLBACK|NATIVE|CRON Backup datalake|
|**Cache**|NONE|NONE|None|NATIVE|manage the cache of all scanners|
|**CloudEnum**|MASTERDOMAINS|ALERT&VULNERABILITY|UPSERT_MASTERDOMAINS|Cloud_Enum|Discover open buckets|
|**Cname**|MASTERDOMAINS|NONE|UPSERT_MASTERDOMAINS|Dig|Gather CNAME record from DNS|
|**Subjack**|MASTERDOMAINS|ALERT&VULNERABILITY|UPSTER_MASTERDOMAINS|subjack|Find domain takeovers|
|**ExploreTld**|BRANDS|MASTERDOMAINS|CREATE_MASTERDOMAINS|NATIVE|With Mozilla TLD, find master_domains|
|**Firebase**|BRANDS|NONE|UPSERT_BRANDS|NATIVE|Check if open firebase exist|
|**GitGrabber**|DOMAINS|ALERT|CREATE_VULNERABILITY|gitgrabber|Check for secrets leaks|
|**IP**|DOMAINS|NONE|UPSERT_DOMAINS|NATIVE|Find IP on an url|
|**ReverseWhois**|MASTERDOMAINS|DOMAINS|CREATE_DOMAINS|Amass|Search for new masterdomains via amass|
|**S3Scanner**|DOMAINS|NONE|UPSERT_DOMAINS|S3Scanner|Search for open S3 Buckets|
|**Shodan**|DOMAINS|SERVICES|CREATE_SERVICE|ShodanAPI|Get domain info with Shodan|
|**Slack**|DOMAINS|ALERT|UPSERT_DOMAINS|NATIVE|Seach for open slack|
|**Subfinder**|MASTER_DOMAINS|DOMAINS|CREATE_DOMAINS|Subfinder|Subdomains enumeration|
|**Urlcrazy**|MASTER_DOMAINS|VULNERABILITY|CREATE_VULN|UrlCrazy|Detect Cyber squatting|

## ACTIVE

|**SERVICE NAME**|**RABBITMQ_IN**|**RABBITMQ_OUT**|**UPSERTED_INDEX**|**tool**|**Description**|
|------|-----|------|------|------|------|
|**MassScan**|DOMAINS|SERVICE|CREATE_SERVICE|MassScan|Realize port scan using masscan|
|**NmapService**|SERVICES|EXTENDED|CREATE_X|Nmap|Determine nature of exposed services|
|**Puppeteer**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|Puppeteer|Screenshot of webpage|
|**Redirect**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|NATIVE|List JS and header redirection|
|**Securitytxt**|HTTP_SERVICES|NONE|UPSERT_HTTP_SERVICE|NATIVE|Look for the security.txt|
|**SSLScan**|HTTP_SERVICE|ALERT&VULNERABILITY|UPSERT_HTTP_SERVICE|SSlScan|Check for ssl configuration|
|**Certinfo**|HTTP_SERVICE|ALERT|UPSERT_HTTP_SERVICE|NATIVE|Retrieve X509 Certificate informations|
|**Nuclei**|HTTP_SERVICE|ALERT|UPSERT_HTTP_SERVICE|Nuclei|Vulnerability scanner based on simple YAML based DSL.|

# Data Display

## Kibana

Kibana is used for displaying massive data by aggregating them through dashboards. A start of the docker-compose a service name Kibana-setup is starting for configure Kibana, that will then load the saved Objects.

|Saved objects| Description|
|----------|----------|
|Brandsdashboard| Display main informations about Brand index|
|TypoSquatting Dashboard|Display main informations about Cyber squatting index|
|Vulnerabilities dashboard| Display main informations about Vulnerabilities index|
|Domain Dashboard| Display main informations about Domain index|
|DV Dashboard| A dashboard used for retrieving correlate informations|
|HttpService Dashboard| Display main informations about Http Service index|
|IndexPatterns|Index patterns are kibana formated index from elasticsearch|
|Log Dashboard| Display main informations about logs index|
|MasterDomains dashboard|  Display main informations about Master Domain index|
|Service Dashboard| Display main informations about Services index|

> Kibana used mainly filters for displaying data in accordance of what you are looking for.
> Filters can be engaged through the use of the "Add filters" Button on top left corner, or by selecting 
> Control group through several Dashboard. You can also select a filter by clicking on Kibana
> Displayed Data.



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


## Magellan

As previously said, Magellan is used in the Recon Phase mainly for scope management and asset inventory.
It also can be used as a front-end application for the second phase, aka Hunt Phase.

Magellan excels at the vulnerabilities assertion as it is providing a simple and yet efficient way to manage vulnerabilities.

A Vulnerability in Magellan has:
- **Creation Date**: When the vulnerability first appear
- **Last Seed Date**: When the vulnerability has been seen the last time (use in concordance with Fixed field)
- **ACK**: Is the vulnerability has been seen by a Human User? If yes, then the vuln is Aknowledged
- **False positive**: Is the vuln is a false positive? It has been asserted by the user if ACK
- **Fixed**: If the vuln has been fixed, asserted by useer

You could also used Magellan for exploring as it's provide a more pleasant approach and faster time response that Kibana for displaying individual datas if you use the provided search bar.
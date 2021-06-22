# Usage

## Demo Usage

Once you Redscan is started. You can connect to https://localhost/ with `demo:demo`.

Here are the services needed for a basic usage.

* Magellan : Front End Asset Management
* Kibana : Dashboarding the results

### Add scope

First of all, you need a basic knowledge of the target. It can be expressed as a BRAND (google, microsoft...) or as MASTER_DOMAINS. Go to Magellan in the brands section and click on CREATE BRAND button to display options:

Once you add a brand some workers will start automatically to try to find master domain `<brand>.<TLD>`.

Then you can go to master domain and set as inscope domains you want to recon and scan.

At this stage, several Workers will be running on the MASTER_DOMAINS and save data.


### Data visualisation

In Magellan you will find what has been identified as vulnerabilities but you can have more data if you go to Kibana.

Go to `https://localhost` and to Kibana.

You will find different Dashboard:

|Dashboard| Description|
|----------|----------|
|Brandsdashboard| Display main informations about Brand index|
|MasterDomains dashboard|  Display main informations about Master Domain index|
|Domain Dashboard| Display main informations about Domain index|
|Service Dashboard| Display main informations about Services index|
|HttpService Dashboard| Display main informations about Http Service index|
|Vulnerabilities dashboard| Display main informations about Vulnerabilities index|
|TypoSquatting Dashboard|Display main informations about Cyber squatting index|
|DV Dashboard| A dashboard used for retrieving correlate informations|





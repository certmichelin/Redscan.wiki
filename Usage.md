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
|Brands dashboard| Display main informations about Brand index|
|MasterDomains dashboard|  Display main informations about Master Domain index|
|Domain Dashboard| Display main informations about Domain index|
|Service Dashboard| Display main informations about Services index|
|HttpService Dashboard| Display main informations about Http Service index|
|Vulnerabilities dashboard| Display main informations about Vulnerabilities index|
|TypoSquatting Dashboard|Display main informations about Cyber squatting index|
|DV Dashboard| A dashboard used for retrieving correlate informations|


## Advanced Usage

### Magellan

Magellan is the main interaction service with Redscan. It manages Brands, master domains, domains, vulnerabilities as well as displaying filtering result based on the search bar and the available filters.

In addition Magellan is vastly used for scope management. Brands has only one input (is the brands is in scope or not) whereas Master domains and domains have:

- **Reviewed**: Is the master domains or the domains has been reviewed by Human User responsible for asserted the ownership of the target
- **In Scope**: Set Redscan allowance to interact with the target. Used in conjunction with Reviewed to know which targets to assert ownership.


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

### Deployment

#### Configuration
  If you want to deploy it you **MUST NOT** use demo mode and not use default configuration.

  Take example of the `demo/localhost.conf` to set your own secret and hostname information.

  Put your certificate in `./conf/redscan-rproxy/certs`
  then run redscan as follow

```
python3 red.py --init --init-variables-file='<YOUR_CONF_FILE>'
```

#### Keycloak account
  In order to create user account for Redscan, go to keycloak administration with credentials provided in your conf file.

#### Secrets
  Some workers use API keys to have more findings. You can configure them in conf subdirectory. Example `conf/redscan-subfinder/app/config.yaml`

### Monitoring
#### Log Dashboard
  Logs from worker execution are accessible in a Kibana Dashboard called `Log Dashboard`.

#### Dockprom
  If you want to monitor the Host and container infrastructure you can check data in dockprom :  `http://localhost:3000`

#### RabbitMQ
  If you want to check the queue usage you can go to rabbitMQ admin interaface from the homepage and connect with `guest:guest`


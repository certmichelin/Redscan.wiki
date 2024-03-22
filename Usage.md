# Demo Usage

Once your Redscan instance is started, you can connect to https://localhost/ with `demo:demo` credentials to access available services.

Here are the services needed for a basic usage: 
* **Magellan** : asset management service.
* **Kibana** : dashboarding and data aggregation service.


## Adding resources to scope (Magellan)

To start any scan, you need to input some basic knowledge of the target into Redscan. It can be expressed as a BRAND (google, microsoft...), as some MASTER_DOMAINS (google.com, microsoft.com...) or even as IP ranges. 

For example, to create a new brand, you can go to Magellan and in the **brands section**, click on the "Create Brand" button. After entering the informations, the entry is added and the workers will automatically start to search some related master domains ressembling `<brand>.<TLD>`.

Then, you can go to the **master domains section** and set as "In Scope" any entries you want to recon and scan. At this stage, several workers will be running on the MASTER_DOMAINS that are in the analysis' scope and start saving interesting data.


## Data visualisation (Kibana)

For data capitalization and visualization, you can then go to Kibana, available in the Redscan's home page.

You will find different dashboards (*Kibana's side menu > Analytics > Dashboard*):

|Dashboard| Description|
|----------|----------|
|Brands dashboard| Display informations about brands (scan activity, ...)|
|MasterDomains dashboard|  Display informations about master domains (reviewal and scope status, scan activity, ...)|
|Domain Dashboard| Display informations about domains found (stats on alive domains, master domains affiliation, top open ports, ...)|
|Service Dashboard| Display informations about services found (stats on open ports, products, services version, ...)|
|HttpService Dashboard| Display informations about web services found (stats on technologies, SSL activation, ...)|
|Vulnerability dashboard| Display informations about vulnerabilities found (stats on severity distribution, categories, URL repartition, ...)|
|IP dashboard| Display informations about IP addresses found (subnet affiliation, top open ports, ...)|
|Logs dashboard| Display the logs of every worker activated (proportion of failed jobs, ...)|

<br/>

# Advanced Usage

Some more advanced services are also available in Redscan's homepage, to better correspond to specific use cases. Those are: 
* **MantisBT** : vulnerability management and ticketing service.
* **Keycloak Account** : personnal authentication configuration service.
* **Keycloak Administration** : app wide authentication configuration service.
* **RabbitMQ** : messaging queues monitoring service.


## Deployment
### Configuration
If you want to deploy a more precisely tuned Redscan instance, you **MUST NOT** use the demo mode nor the default configuration.

You should copy the file `demo/localhost.conf` and set your own secrets and hostname informations to create your custom configuration file. Also, you can put your certificate in `./conf/redscan-rproxy/certs`.

Once your configuration is completed, you can run Redscan as follow:
```
python3 red.py --init --init-variables-file='<YOUR_CONF_FILE>'
```

### Keycloak account
In order to create some user accounts in the app, go to the Keycloak Administration service and connect as admin using the credentials provided in your custom configuration file.

Once connected, you have to select the "Redscan" realm and then, configure your users' informations (*Users > Add user*).


### Workers' secrets
Some workers use API keys to retrieve more informations. You can configure those in the "conf" subdirectory (cf. `conf/redscan-subfinder/app/config.yaml`).


## Monitoring
### Log Dashboard
Logs from worker's executions are accessible in a Kibana Dashboard called `Logs Dashboard`, presented above. Additionnal logs for workers can also be retrieved by accessing the docker container logs.

### Grafana
If you want to monitor the host and containers infrastructure, you can check the data presented in the Grafana instance automatically deployed on `http://localhost:3000`. The credentials in demo mode are `admin:admin`.

### RabbitMQ
In case you need to monitor queue usage or the communication between workers, you can use the RabbitMQ service. From the Redscan homepage, you can connect to the administration interface using `guest:guest` as your credentials.


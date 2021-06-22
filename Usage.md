# Usage

## Demo Usage

Once you Redscan is started. You can connect to https://localhost/ with `demo:demo`.

Here are the services needed for a basic usage.

* Magellan : Front End Asset Management
* Kibana : Dashboarding the results

### Add scope
Go to Magellan and start to add a brand.

Once you add a brand some workers will start automatically to try to find `<brand>.<TLD>`.

Then you can go to master domain and set as inscope domains you want to recon and scan.

### Data visualisation

In Magellan you will also find what has been identified as vulnerabilities but you can have more data if you go to Kibana.

Go to `https://localhost` and to Kibana.

You will find different Dashboard:





You will find the different services.


|Service Name|Service Role|Service Port|Exposed|Note|
|--------------|---------------|-----------|-----|---|
|**Keycloak**|Authentication manager|8080|Y|You need to create your realm|
|**RabbitMQ Management**|Message Broker Mngt|15672|Y|Manage your message|
|**RabbitMQ**|Message Broker|5672|N|Diffuse message|
|**Magellan**|Front End Asset Management|8888|Y|--|
|**Kibana**|Dashboarding|5601|Y|--|
|**Elasticsearch**|Datalake|9200|Y|--|
|**Dockeprom**|Container Monitoring|3000,9090,9093,9091|Y|--|
|**Rproxy**|Reverse proxy container|80,443|Y|You need to create your proxy|

Now you can either build your Access Management with Keycloack configuration (https://www.keycloak.org/docs/latest/server_installation/), or access to Magellan if you have already complete configuration.

### Best Practice for secrets and Credentials

Historically build on fly by the CI/CD and therefore, maintaining a high level of confidentiality with secrets and credentials, this should be the preferred approach.
We would recommend to create your own Repo on github (or elsewhere) and use Github Actions as a safe way to deploy and manage secrets and credentials through multiple users as well as deploying package through multiple developers.
This way you could also diffuse Redscan-Utils package via to every user in your organization.

On localhost you could use the environment files templates to provided needed credentials and secret located under ./data/environments/

### Public APIs Configuration

For the same reasons f you need to provide API keys (Censys,shodan...), it is recommended to do it by the CI/CD.
In the other case you could provide ENVIRONMENT_FILES locate in ./data/environments/, JVM will find them.

### Configure Auth/Logging

Redscan use Keycloack in combination of a reverse proxy (powered by Apache in our case) to manage authentication.

#### Keycloack

Fist of all, you need to configure a new Realm. The easiest way to do this is to run a Keycloack instance, configure a new Kingdom (you can import the example provided in Compose) and export the kingdom as a JSONFile.

#### Reverse Proxy

Apache reverse proxy for redscan. It implements HTTPS and OpenId connect authentication with Keycloak.

Here is a typical Apache reverse proxy configuration:

```conf
Listen 443

LogLevel info

#openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout rproxy.key -out rproxy.crt

Define hostname §HOSTNAME§

<VirtualHost *:443>

	RequestHeader add "X-forwarded-proto" "https"  
   
	SSLEngine on
	SSLCertificateFile /usr/local/apache2/conf/certs/rproxy.crt
	SSLCertificateKeyFile /usr/local/apache2/conf/certs/rproxy.key

	OIDCProviderMetadataURL https://${hostname}/auth/realms/Redscan/.well-known/openid-configuration
	OIDCClientID rproxy

	OIDCClientSecret §RPROXY_SECRET§
	OIDCCryptoPassphrase §CRYPTO_PASSPHRASE§
	OIDCSSLValidateServer §SSL_VALIDATE_SERVER§
	OIDCRedirectURI /protected
	OIDCRemoteUserClaim email
	OIDCScope "openid email"
   	
	ProxyPass /auth/ http://keycloak:8080/auth/
	ProxyPassReverse /auth/ http://keycloak:8080/auth/

	<Location /protected>
		AuthType openid-connect
		Require valid-user
	</Location>

	<Location /magellan>
		AuthType openid-connect
		Require valid-user

		ProxyPass http://redscan-magellan:8888/magellan/
		ProxyPassReverse http://redscan-magellan:8888/magellan/
	</Location>

	<Location /rabbitmq>
		AuthType openid-connect
		Require valid-user
		
		ProxyPass http://rabbitmq:15672/rabbitmq
		ProxyPassReverse http://rabbitmq:15672/rabbitmq
	</Location>
		

	<Location /kibana>
		AuthType openid-connect
		Require valid-user

		ProxyPass http://kibana:5601
		ProxyPassReverse http://kibana:5601
	</Location>

</VirtualHost>
```

> When deploying please change certs, OIDCSSLValidateServer, OIDCCryptoPassphrase, OIDCProviderMetadataUR
> OIDCClientSecret when deploying.

# Unleashing the Beast

Now that every services are up and running, go to https://yourserverip:443, to be welcome by Rproxy and Keycloack redirection/authentication page. You can now access to Magellan.

## Usecase

First of all, you need a basic knowledge of the target. It can be expressed as a BRAND (google, microsoft...) or as MASTER_DOMAINS.
Go to Magellan in the brands section and click on CREATE BRAND button to display options:

- Brand / Cie : generalist name of the target
- Is in scope?: If it's in scope, Redscan will perform operation on it. If no, Redscan will not interact with it

Redscan will perform horizontal recon based on his workers feeding MASTER_DOMAINS index with new Entry.

> If Brand is in scope, it doesn't imply that the MASTER_DOMAINS found are in scope.
> It need a human assertion du to the numerous finding and legal reason.

As mentioned, you can also passed directly MASTER_DOMAINS:

- Root domain name of the target: microsoft.com, google.com
- Is in scope?: Differ from the brand one, they are not bind.

Redscan will perform the Recon Phase accordingly to every MASTER_DOMAINS in SCOPE, and feed the datalake with DOMAINS, the child entity of MASTER_DOMAINS.

At this stage, several Redscan Specialized Workers keep on running on the MASTER_DOMAINS such as OSINT tools, credentials leaking, open bucket, Cyber Squatting prevention, Domain and subdomains Takeover, Open Slack, Code leakage on github, DNS Records...

Each worker will upsert(update-insert) result in the associated index. For exemple if an Open S3 Bucket (Plugin Cloud_Enum) is found on example.com, the index example.com will have his index upserted by a new field called "CloudEnum" with json formatted result.

Some of these workers will eventually trigger Alert and Vulnerability Worker. Refer to [this document below](#interact-with-the-datalake).

### Datavisualisation

in order to visualize data you could use:

- Elasticsearch direct call (Not recommanded)
- Kibana for macro-monitoring and filtering data
- Magellan for asset and scope managment. It include:
  - Brands managment
  - Master Domains managment
  - Vulnerabilities Managment (Acknowled, false positive)
  - Scope Managment
  - Timestamped Event
  - A searching toolbar
- REST API: NOT YET IMPLEMENTED

### Mintoring, logging and debugging

Redscan used mainly openjdk:8-jre as main OS for workers that's why it uses log4j2 as maven logging solution. It implies that each worker have its own log4j2.xml config file for a correct monitoring. Each worker will create independant log_file, also index in elasticsearch and kibana so you can easily monitor event  and apply filters based on log level:

- INFO
- ERROR
- WARN

All Redscan Event are monitored through this way by using timestamped event.

For monitoring container and docker status, please install dockerprom solutions as it's provided an exhaustiv set of tools for visualation

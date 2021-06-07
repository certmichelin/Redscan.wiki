# Red-Usage

## First-Use

**Prerequisite :** [deployment](#red-eployment)

```bash
python3 red.py --run
```

This will run Docker-Compose to build every container. It can take a while accordingly to the number of workers you want to implement.

When started, Redscan basic services are : 

|Service Name|Service Role|Service Port|Exposed|Note|
|--------------|---------------|-----------|-----|---|
|**Keycloack**|Authentication manager|8080|Y|You need to create your realm|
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

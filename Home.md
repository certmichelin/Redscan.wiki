# REDSCAN -- Red is (not) Dead

# Summary

- [REDSCAN -- Red is (not) Dead](#redscan----red-is-not-dead)
- [Summary](#summary)
- [Quickstart](#quickstart)
- [Disclaimer](#disclaimer)
- [Red-roduction](#red-roduction)
  - [Context](#context)
  - [Buisness Needs](#buisness-needs)
  - [Red-spiration](#red-spiration)
  - [Red-losophy](#red-losophy)
  - [Logical (Buisness) Architecture](#logical-buisness-architecture)
  - [Technical Archiecture](#technical-archiecture)
  - [Red-quirments](#red-quirments)
  - [Red-Eployment](#red-eployment)
    - [FULL RED](#full-red)
    - [SEMI RED](#semi-red)
    - [Red.py Param Description](#redpy-param-description)
  - [Red-Core](#red-core)
    - [Schedule CRON Scan](#schedule-cron-scan)
      - [Schedule CRON Backup](#schedule-cron-backup)
      - [Export](#export)
    - [Core Main Services](#core-main-services)
    - [Functionnal Main Services](#functionnal-main-services)
    - [Basic Main Services](#basic-main-services)
  - [Red-Usage](#red-usage)
    - [First-Use](#first-use)
    - [Best Practice for secrets and Credentials](#best-practice-for-secrets-and-credentials)
    - [Public APIs Configuration](#public-apis-configuration)
    - [Configure Auth/Logging](#configure-authlogging)
      - [Keycloack](#keycloack)
      - [Reverse Proxy](#reverse-proxy)
- [Unleashing the Beast](#unleashing-the-beast)
  - [Usecase](#usecase)
    - [Datavisualisation](#datavisualisation)
    - [Mintoring, logging and debugging](#mintoring-logging-and-debugging)
  - [Developpers](#developpers)
    - [Minimum build  interactions with RabbitMQ](#minimum-build--interactions-with-rabbitmq)
- [RED-o-plugin](#red-o-plugin)
  - [Redscan-Archetype](#redscan-archetype)
    - [Basic Configuration](#basic-configuration)
      - [Log4j2](#log4j2)
      - [RabbitMQ Template Customization](#rabbitmq-template-customization)
      - [ScanApplication source Code](#scanapplication-source-code)
    - [RabbitMQ](#rabbitmq)
  - [Interact with Utils](#interact-with-utils)
    - [OsCommandExecutor Class](#oscommandexecutor-class)
    - [StreamGobbler class](#streamgobbler-class)
  - [Interact with the datalake](#interact-with-the-datalake)
  - [Interact with Envrionment](#interact-with-envrionment)
  - [Interact with configuration file](#interact-with-configuration-file)
  - [DockerFile](#dockerfile)
  - [Pom.xml](#pomxml)
  - [Integration with Core](#integration-with-core)
- [Available Plugins](#available-plugins)
  - [PASSIVE](#passive)
  - [ACTIVE](#active)

# Quickstart

```bash
git clone github.com/myOranisation/Redscan-Compose.git
cd Redscan-Compose/
python3 red.py --init
python3 red.py --run
```
Then go to https://yourserverip:443 to be welcome by Keycloack authentication.




# Disclaimer

Please be aware that Redscan is provided for cyber-security intelligence, and vulnerabilties assertion. It has been created in for specific need with adequate legal autorisations. As this tool make active scan, you **HAVE TO** require an autorization if you are not targetting your own networks. That is the reason why there is a scope managment functionnality.

Redscan teams members, Michelin, and all affiliates and partners cannot be held responsible for any usage of Redscan. More information in the LICENSE.md

# Red-roduction

## Context

Redscan is built in black box perspective (meaning to say from the attacker point of view) for discovering exposed assets of a company  asserting the most used informations and building a dynamic inventory from vertical and horizontal recon tools accordingly to a user managed scope. 

*Redscan* was conceived by the two main Pentester of the Michelin Cert with the idea to automatise the recon phase and the vulnerbaility assertion as refered to the Bug Bounty Methodology. It was not built to be thought as a stand alone automated scan station. It needs human assertion to check what is in the scope, and also to cross check false positive as well as filtering for gathering datas.

## Buisness Needs

- Brand Reconaissance (vertical, horizontal)
  - Passive (DNS record, subdomaoin enum, top level domain enum, OSINT APIs, reverse whois ...)
  - Active (bucket enumeration, git grabber, subdomain takeover, nmap, massscan ....)
- Building dynamic inventory (open ports, associated service, Tech used, certificates ...)
- Keeping the inventory up-to-date (Schedule routine)
- Accessing instantanetly the information needed (datalake, dashboarding ...)
- Evaluating exposed attack area
- Evaluating Instant risk (CVE publication, new exploit ...)
- Evaluating patching progression
- Evaluating residual safety (security headers, best practices....)
- Evaluating Typosquatting threat
- Evaluate digital footprint across web (monitoring credentials, config, envrionment through code repo like git)
- Alerting System
- Metrics
- Scope friendly
- Performance
- Scalability
- Disponibility
- Ease of use
- Ease of plugin development

## Red-spiration

You can find usefull resources about similar projects on the following links:

- https://github.com/jhaddix/tbhm
- https://www.youtube.com/watch?v=jHWUkYzMf6k&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=2
- https://www.youtube.com/watch?v=q11eBk_k6DA&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=32
- https://www.youtube.com/watch?v=p4JgIu1mceI
- https://pentester.land/cheatsheets/2019/03/25/compilation-of-recon-workflows.html
- https://github.com/BountyMachine
- https://www.hahwul.com/2020/09/23/amass-go-deep-in-the-sea-with-free-apis/

## Red-losophy

- **Scalarity** : Redscan is scalable. That is to say that there is a Core orchestrating every independent worker avoiding bottleneck in process
- **Modular**: Modularity is essential. Every Worker are independant and are communicating via message Queues
- **Fast**: It is fast! It have to stay! Obtains relevant result before other actors
- **Dynamic**: it was meant to be. Add your worker and wait for the next message to come
- **Eternal**: Maintenaning his own resources (deleting, backup, export, import...) to be ensure data integrity
- **Debugging**: Nobody is perfect, that is why it log everything
- **Data Centalisation**: All workers publish in the same datalake
- **Monitoring/alerting**: Detect worker & system failure asap. Alert analysts as soon as a valuable result is found

## Logical (Buisness) Architecture

![image](./Resources/R1.png)

## Technical Archiecture

![image](./Resources/R2.png)
![image](./Resources/R3.png)

## Red-quirments

- Locally (small instance):
  - At least 16 giB RAM
  - At least I5-9x
  - Docker (with full permission (writting on disk, share repo...))
  - python3
- Remotely (Prod instance):
  - python3
  - A Big VM:
    - 64 giB RAM
    - 4 badass Core
    - You can expect 70 GiB by month for 15 "big" brands and plugins raw data on disk + size of containers
  - Or small bees VM:
    - NO YET IMPLEMENTED

## Red-Eployment

Historically build by the CI/CD solution integrated with Github (known as github actions), this is the recommanded approach from building it from scratch. This developping method excels at protecting credentials, keys, while sharing them with other Workers building them on the fly.

### FULL RED

We recommend that you:

- 1 Build a repo on github: https://github.com/myorganisation
- 2 Manage SSH Key authentication and token generation with Redscan developpers and github
- 3 Clone and deploy as package Redscan-Utils on github: https://maven.mkg.github.com/myorganisation/Redscan-Utils
- 4 Build you own github actions for CI/CD and retrieving packages and builds as well as secrets and credentials
- 5 Clone Redscan-Compose and any other plugins you want to use
- 6  Update Redscan-Compose/docker-compose.yml accordingly to the plugins you use
- 7 Every Repo are stored this way:
  - https://github.com/myorganisation/Redscan-Compose
  - https://github.com/myorganisation/Redscan-Utils
  - https://github.com/myorganisation/Redscan-Plugin


### SEMI RED

for a local instance:

- Get the repo Redscan-Compose
- Get repos of the workers you want to use
- Build the .jars of the selected workers and build their associated Dockerfile
- Update Redscan-Compose/docker-compose.yml file accordinly to your selected workers

The main entrypoint is the Redscan-Compose project.

First of all, you have to launch Redscan-Compose/red.py with at minimum the --init param.


### Red.py Param Description

| Argument  | Description|
|---------------|----------------------------------------------------|
| **init**| Initialize every nedded resources for Redscan to work. (cf: CI/CD)|
|**init-env**| Initialize only environment files (cf:CI/CD)|
|**reset-env**| Delete environment Files|
|**init-wordlists**| Retrieve dictionary and wordlists used in bruteforcing|
|**reset-wordlists**| Delete wordlists files|
|**init-backup**| Initialize the backup directory use by elastic for rollback|
|**install-dockprom**| Install dockprom solutions to monitor Redscan Stack|
|**update-dockprom**| Update dockprom solution|
|**run**| Run Redscan by launching main compose file. Main entry point.|
|**debug**| Full trace module on used for debugging|
|**stop**| Stop every container used by Redscan|
|**down**|Erase every containers used by Redscan|

You can now either run the beast with --run param or running it with compose:

```bash

  python3 red.py --run

```

```bash

  docker-compose -f docker-compose.yml up

```

It will take a while retrieving every package and workers and building it. Here's a non exhaustiv list and their associated functions.

## Red-Core

### Schedule CRON Scan

- Resource: [ENV] -- Magellan environment File

Redscan has a routine of re-injection, re-ordonnancing workers to gather fresh data with CRON. At the moment, Re-injection is scheduled at every week and for:

- **Brands**
- **Master Domains**

Causing every child to be scanned again.

#### Schedule CRON Backup

- Resource: [ENV] -- Backup environment File
- Resource: [DIR] -- Directory on host must be share and write permission for every user as Elastic user is not root

Backuping is scheduled with a daily save AND a weekly save.
Redscan use Elasticsearch rollback integrated solution for saving data:

- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshot-restore.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-register-repository.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-take-snapshot.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-restore-snapshot.html>

#### Export

NOT YET IMPLEMENTED. Natively done by Kibana.

### Core Main Services

Redscan cannot work without theses CORE Services : 

| Core Service Name in Compose | Purpose |
|-------------------------|---------|
|RabbitMQ| Message Broker that rule the pool of messages|
|Elasticsearch| Datalake Solution. Not a relationnal DB, but an index|

### Functionnal Main Services

Redscan will be under-functionnal without theses Functionnals Services:

| Functional Service | Purpose|
|------------|------------------|
|Caching| Save number of requests made by caching result|
|Vulnerability| Independant Worker for managing Vulnerability internally|
|X_Services| Module for Managing Extended Service such as HTTP_Services|
|Alert| Managing, creating and feeding alerts channel|
|Kibana| Solution for dashboarding|
|Kibana_ Setup| A configuring service used for building Kibana|
|Magellan| Front End interface for managing assets and scope|

### Basic Main Services

Redscan will not create index without theses Basic Services:

|Basic Service| Purpose| Message Comsomption/Digest|
|------------------|------------------|--------------|
|TldExtrac| Master Domain enumeration| BRANDS-->MASTER_DOMAIN|
|Subfinder| Subdomain enumeration| MASTER_DOMAIN-->DOMAINS|
|Amass| Subdomains enumeration | MASTER_DOMAIN-->DOMAINS|
|Massscan| Services Scan | DOMAINS-->SERVICE|
|Nmap|Extended Service Scan| SERVICE-->EXTENDED_SERVICE(1)|
|Shodan|SERVICE|DOMAINS-->SERVICE|

>(1) : Such as HTTP, FTP, SSH.... with are sperated java class

The full plugin list is located at the [bottow of this document.](#available-plugins)

## Red-Usage

### First-Use

**Prerequisite :** [deployment](#red-eployment)

```bash
python3 red.py --run
```

This will run Docker-Compose to build every container. It can take a while accordingly to the number of workers you want to implement.

When started, Redscan basic services are : 

|Service Name|Service Role|Service Port|Exposed|Note|
|--------------|---------------|-----------|-----|---|
|**Keycloack**|Authentication manager|8080|Y|You need to create your realm|
|**RabbitMQ Managment**|Message Broker Mngt|15672|Y|Manage your message|
|**RabbitMQ**|Message Broker|5672|N|Diffuse message|
|**Magellan**|Front End Asset Managment|8888|Y|--|
|**Kibana**|Dashboarding|5601|Y|--|
|**Elasticsearch**|Datalake|9200|Y|--|
|**Dockeprom**|Container Monitoring|3000,9090,9093,9091|Y|--|
|**Rproxy**|Reverse proxy container|80,443|Y|You need to create your proxy|

Now you can either build your Access Managment with Keycloack configuration (https://www.keycloak.org/docs/latest/server_installation/), or access to Magellan if you have already complete configuration.

### Best Practice for secrets and Credentials

Historically build on fly by the CI/CD and therefore, maintaining a high level of confidentiality with secrets and credentials, this should be the prefered approach.
We would recommand to create your own Repo on github (or elsewhere) and use Github Actions as a safe way to deploy and manage secrets and credentials through mutliple users as well as deploying package through multiple developpers.
This way you could also diffuse Redscan-Utils package via to every user in your organisation.

On Localhost you could use the environment files templates to provided needed credentials and secret located under ./data/envrionments/

### Public APIs Configuration

For the same reasons f you need to provide API keys (Censys,shodan...), it is recommanded to do it by the CI/CD.
In the other case you could provide ENVIRONMENT_FILES locate in ./data/envrionments/, JVM will find them.

### Configure Auth/Logging

Redscan use Keycloack in combination of a reverse proxy (powered by apache in our case) to manage authentication.

#### Keycloack

Fist of all, you need to configure a new Realm. The easiest way to do this is to run a Keycloack instance, configure a new Kingdom (you can import the exemple provided in Compose) and export the kingdom as a JSONFile.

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

First of all, you need a basic knwowledge of the target. It can be expressed as a BRAND (google, microsoft...) or as MASTER_DOMAINS.
Go to Magellan in the brands section and click on CREATE BRAND button to display options:

- Brand / Cie : genralistic name of the target
- Is in scope?: If it's in scope, Redscan will perform operation on it. If no, Redscan will not interact with it

Redscan will perform horizontal recon based on his workers (See the list in appendice) feeding MASTER_DOMAINS index with new Entry.

> If Brand is in scope, it doesn't imply that the MASTER_DOMAINS found are in scope.
> It need a human assertion du to the numerous finding and legal reason.

As mentionned, you can also passed directly MASTER_DOMAINS:

- Root domain name of the target: microsoft.com, google.com
- Is in scope?: Differ from the brand one, they are not bind.

Redscan will perform the Recon Phase accordingly to every MASTER_DOMAINS in SCOPE, and feed the datalake with DOMAINS, the child entity of MASTER_DOMAINS.

At this stage, several Redscan Specialized Workers keep on running on the MASTER_DOMAINS such as OSINT tools, credentials leaking, open bucket, CyberSquatting prevention, Domain and subdomains TakeOver, Open Slack, Code leakage on github, DNS Records...

Each worker will upsert(update-insert) result in the associated index. For exemple if an Open S3 Bucket (Plugin Cloud_Enum) is found on exemple.com, the index exemple.com will have his index upserted by a new field called "CloudEnum" with json formated result.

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

## Developpers

If you are using Redscan and developping new plugins (or interact with the source code ) we suggets you to create another docker-compose.yml file registering only services needed for developments needs (you can find the **CRITICAL-FUNCTION-BASIC** services tab up in this document in [Red-Eployment section](#red-eployment) ).

Some workers are in charge of creating new index:

- Magellan will create default index in BRAND and MASTERDOMAINS
- Subfinder will create default index in DOMAINS
- MASSscan will create default service in SERVICES
- Nmap will create default extended services such as HTTP_SERVICE,FTP_SERVICE
- Vulnerability will create default index for vulnerability
- ...

### Minimum build  interactions with RabbitMQ

If you are not starting every needed service,  you can still pass JSON message via RabbitMQ Managment on : https://redscan/RabbitMQ to simulate a message in the channels.

A tremondious exemple below:

```RabbitMQ Exemple message
{
  google
}
```

If you send this body in the BRANDS_QUEUE, associated workers will still consume this message and do their task.

A more explicit exemple in the HTTP_SERVICE_QUEUE (A sub-service of the SERVICE entity, such as FTP,SSH,):

```JSON
{
  "domain":"exemple.com",
  "ip":  "666.666.666.666",
  "port":"443",
  "protocol":"https"
}
```

Will trigger every workers with this data and treats it as a JSON parsed Object (REST way).

# RED-o-plugin

At this stage we expect that you have:

- Your own repository for your organisation at url: https://github.com/myorganisation/
- Packaged Redscan-Utils at url: https://maven.pkg.github.com/myorganisation/Redscan-Utils
- Packaged Redscan-Archetype at url: https://maven.pkg.github.com/myorganisation/Redscan-Arcehtype
- SSH keyt authentication to github for ease of use

## Redscan-Archetype

This is the base of every plugins and refer to the maven archetype functionnality for building ready-for-use main code.
Below the associated README : 

```md
How to use it

First, you need to update your ~/.m2/settings.xml and add the following repository, the id must not be modified.

Example to add the repository with a profile

<activeProfiles>
    <activeProfile>github</activeProfile>
</activeProfiles>
<profiles>
    <profile>
        <id>github</id>
        <repositories>
            <repository>
                <id>redscan-archetype-repo</id>
                <name>Redscan Archetype</name>
                <url>https://maven.pkg.github.com/myorganisation/Redscan-Archetype</url>
            </repository>
        </repositories>
    </profile>
</profiles>

Add the credential in server.

<servers>
    ... Other configurations ...
    <server>
        <id>redscan-archetype-repo</id>
        <username>USERNAME</username>
        <password>TOKEN</password>
    </server>
</servers>

Now you can generate the empty project using the following command, replacing appname by the name of you plugin and the XXX by the version of utils you wan tot use: 

mvn archetype:generate -DarchetypeGroupId="com.myorganisation.mygroup.redscan" -DarchetypeArtifactId="redscan-archetype" -DarchetypeVersion="2.0.1" -DgroupId="com.myorganisation.cert.redscan" -DartifactId="redscan-appname" -Dversion="2.0.1 -Dredscan-util-version="XXX"" -DinteractiveMode=false
```

It will generate the basic structure of the new workers which can interact with the compose:

- A mvn project:
  - pom.xml will retrieve and manage Redscan and you dev-needs dependencies
  - A default package containning:
    - application.properties with elastiv and rabbitmq default host
    - log4j2-spring.xml wich contains logger configuration for the plugins
  - Default Source Code / and the associated test package:
    - CacheManager Class for implementing cache storage in your plugin
    - DatalakeConfig class for:
      - Interacting with the datalake
      - Manage Datalake exception
    - RabbitMQ Default Template that need customization (1)
    - ScanApplication default Class  implementing basic function(2)
  - A Dockerfile wich will trigger OS, command or scripts, and copy jar and log4j2 at the root of the container
- A hidden target/ directory used to build jar
- preferably a .gitignore
- A hidden .github/workflows/ if you are using github CI/CD
- A Checkstyle for Maven for code clearance
- A README.md file describing plugins

### Basic Configuration

#### Log4j2

Archetype will generate a basic logger configuration file named log4j2-spring.xml wich will be copy. You must make some change in this file replacing "appname" by the name of your plugins:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
    <Appenders>
        <Console name="stdout" target="SYSTEM_OUT">
            <PatternLayout pattern="%d [%-5p] [%c] %m%n" />
        </Console>

        <RollingFile name="rolling" fileName="./logs/redscan-appname.log" filePattern="./logs/$${date:yyyy-MM}/redscan-appanme-%d{-dd-MMMM-yyyy}-%i.log.gz">
            <PatternLayout pattern="%d [%-5p] [%c] %m%n" />
            <Policies>
                <TimeBasedTriggeringPolicy />
            </Policies>
        </RollingFile>
        
        <Http name="elastic" url="http://elasticsearch:9200/logs-appname/_doc" >
            <JsonTemplateLayout eventTemplateUri="classpath:LogstashJsonEventLayoutV1.json"/>
            <Property name="Content-Type" value="application/json"/>
        </Http>
    </Appenders>

    <Loggers>
        <!-- LOG everything at INFO level -->
        <Root level="info">
            <AppenderRef ref="stdout" />
            <AppenderRef ref="rolling" />
            <AppenderRef ref="elastic" />
        </Root>
    </Loggers>

</Configuration>

```

#### RabbitMQ Template Customization

RabbitMQ are described below in this document. Here we will be only configure java class

```java
public static final String QUEUE_*QUEUENAME* = *"com.organisation.suborganisation.pluginname.queue"*;
```

Replace accordingly marked terms. This will be used for registering the plugin into RabbitMQ

Ex: If you make a plugin that will request shodan about a website:

```java
public static final String QUEUE_MASTER_DOMAINS = "com.myorganisation.suborganisation.shodan.master_domains";
```

Then you need to make modification below with following function replacing "X" with your exchange name. Refer to below documentation for full understanding of RabbitMQ and AMPQ Protocol.

```java
 @Bean
  public Declarables fanoutBindings() {
    Queue queue = new Queue(QUEUE_X, false);
    FanoutExchange fanoutExchange = new FanoutExchange(FANOUT_X_EXCHANGE_NAME, false, false);
    return new Declarables(queue, fanoutExchange, BindingBuilder.bind(queue).to(fanoutExchange));
  }
```

Ex: From the same exemple
```java
 @Bean
  public Declarables fanoutBindings() {
    Queue queue = new Queue(QUEUE_MASTER_DOMAINS, false);
    FanoutExchange fanoutExchange = new FanoutExchange(FANOUT_MASTER_DOMAINS_EXCHANGE_NAME, false, false);
    return new Declarables(queue, fanoutExchange, BindingBuilder.bind(queue).to(fanoutExchange));
  }
```

This code allow the plugin to subscribe to the specified Exchange channel.


#### ScanApplication source Code

You should first refactor ScanApplication plugin name for a more specialized name as logger will be bind to the name of your application.

This first declaration should be the datalakeconfig wich one you can interact.

```java
@Autowired
private DatalakeConfig datalakeConfig; 
```

If your plugin has the goal to feed other plugins (in our previous exemple, our plugin will subscribe to MASTER_DOMAINS and feed datalake with DOMAINS), you HAVE TO insert the following lines : 

```java
 private final RabbitTemplate rabbitTemplate;
```

This will allow plugins to send out messages.

Accordingly if you have or not include rabbitTemplate you have to update the constructor :

```java
  public SubfinderScanApplication(RabbitTemplate rabbitTemplate) {
    this.rabbitTemplate = rabbitTemplate; // remove it and the argument if you do not send RAbbitMQ message
  }
```

At last but not least, there is the main function which is responsible for managing messages from the associated queue. Always from the previous exemple :  

```java
@RabbitListener(queues = {RabbitMqConfig.QUEUE_MASTERDOMAINS})
  public void receiveDomainMessage(String masterDomain) {
  }
```

Another exemple with http_service message : 

```java
@RabbitListener(queues = {RabbitMqConfig.QUEUE_HTTP_SERVICES})
  public void receiveDomainMessage(String message) {
    HttpService httpServiceMessage = new HttpService(message); // Service Message is JSONified
```

Basic Configuration are nearly done. Next we will see how interacting with rabbitMQ

### RabbitMQ

RabbitMQ use AMQP Protocol for messaging between system. Below a basic understanding with some hellow orld examples: 

![image](./Resources/amqprouting.png).

In this exemple our plugin is the message consumer waiting for a message in Queue. This message will be acknowledged by the consumer and digest (treatment will be done with). In addition a consumer can alternatively be a Message Publisher.
Nonetheless, in this exemple we can see that the exhange system (the method selected for diffusing message) is call a direct exchange.

Redscan use the FANOUT exchange method wich will send each message to each queues that were suscribers to this fanout exchange. The update in rabbitMQConfig.java wich require to change accordingly with Fanout you will suscribe is the example.

below you can fin how the FANOUT Exchange method work:

![image](./Resources/exchange-fanout.png)

For more information about RabbitMQ, please refer to the official documentation : https://www.rabbitmq.com/tutorials.

In Redscan , the next thing is to cast (ony if needed) to message you receive to the associated Objects. at the time of writting every message from BRANDS, MASTER_DOMAINS, DOMAINS are primitive String.
SERVICES and X_SERVICES are associated java class that you need to instanciate:

```java
@RabbitListener(queues = {RabbitMqConfig.QUEUE_HTTP_SERVICES})
  public void receiveMessage(String message) {
    HttpService service = new HttpService(message);
    LogManager.getLogger(AppnameApplication.class).info(String.format("Domain name is %s", service.getDomain()));
    LogManager.getLogger(AppnameApplication.class).info(String.format("protocol and port are %s:%s", service.getProtocol(),service.GetPort())));
```

In the previous exemple you can also see how the logger is meant to be used.

## Interact with Utils

### OsCommandExecutor Class

Used for instanciate command on the OS container such as running script, use native command, CURLing...

First you need to create a defaut OsCommandExecutor Object:

```java
 OsCommandExecutor osCommandExecutor = new OsCommandExecutor();
```

The you can either run the command as a String  or specify the execution directoru additionnaly:

```java
osCommandExecutor.execute(String Command);
osCommandExecutor.execute(String Command, File ExecutionDir);
```

### StreamGobbler class

StreamGobbler is responsible for capturing standard output and error output associated with osCommandExecutor.
osCommandExecutor return is a streamGobbler object containing array of String (each iteration match one console line) for each channel Standard and Error.
This object contains in addition a method for returning the exit status of the command.

The following exemple will instanciate the ping command and illustarte how to use the streamGobbler : 

```java
OsCommandExecutor osCommandExecutor = new OsCommandExecutor();
StreamGobbler streamGobbler = osCommandExecutor.execute("ping 8.8.8.8");
if (streamGobbler !=  null) {
  LogManager.getLogger(AppnameScanApplication.class).info(String.format("Appname terminated with status : %d", streamGobbler.getExitStatus()));
  if (streamGobbler.getErrorOutputs() != null && streamGobbler.getErrorOutputs().lenght != 0){
    for (Object o: streamgobbler.getErrorOutputs()){
      LogManager.getLogger(AppnameScanApplication.class).error(String.format("Appname encoountered errors : %s", O.toString()));
    }
  if (streamGobbler.getStandardOutputs() != null && streamGobbler.getStandardOutputs().lenght != 0){
    for (Object o: streamgobbler.getStandardOutputs()){
      LogManager.getLogger(AppnameScanApplication.class).info(String.format("Appname result : %s", O.toString()));
    }
  }
}
```

> You could be in use to bypass some console character.
> For this use the following line in the for loop:
> 
> ```java
> String result = ((String) o.replaceAll("\u001B\\[[;\\d]*m", ""));
> ```


## Interact with the datalake

No matter what your plugin does, it will surely interact with the datalake.

The datalake contains 2 main class:

- The datalake class
- The datalake exception class

If you interact with the datalake you have to try-catch the exception.

The datalake class is merely a shortcut to manage elastic data, so every operation you can perform is type of :

```java

@Autowired
DatalakeConfig datalakeConfig;

datalakeConfig.[method][index]
datalakeConfig.getDomain(String Domain);
datalakeConfig.createService(String domain, String port, String parent);
datalakeConfig.deleteMasterDomain(String masterdomain);

// Exception with the Upsert Method that will be updating an already existent index
// Every index has its own method for usperting as data content will differ
JSONObject content = new JSONObject();
datalakeConfig.upsertBrandField(String brand, "Appname", content);
datalakeConfig.upsertMasterDomainField(String masterdomain, "Appname", content);
datalakeConfig.upsertHttpServiceField(String domain, String port, "Appname", content);
```

> ***Parent***: Elasticsearch will work with normalized data, meaning that there is no relation
> between separate entity. For keeping a trace between child and parent index, some child index  
> may refer to this parent by this field.

Datalake will generally take Object for upserting, before casting it to JSON, so you can passed anything related to JSON (even String of course).

About managing the exception : 

```java

@Autowired
DatalakeConfig datalakeConfig;

try {
  //interact with datalakeConfig here

} catch (DatalakeConfigStorageException err) {
  LogManager.getLogger(AppnameScanApplication.class).error(String.format("Appname encountered error with datalake : %s", err.toString()));
}

```

## Interact with Envrionment

A container envrionment depends on :

- The dockerfile you have created
- The java application at the root directory of the container : /
- A mounted directory for log located at /logs
- A mounted directory for configuring apps
- Inherited envrionment variable/config from the Docker-Compose:
  - environment variables templates located in the Redscan-Compose/data/environments/
  - Container mounted directories, config file, etc... are managed by docker-compose


In case you are not using CI/CD, you need to create an adequate envrionment file in Redscan-Compose/data/envrionments for your plugin.

## Interact with configuration file

If you have to develop a plugin that use configuration file, you should mount through the docker-compose file a path to your configuration file.
But in some case, you must have a way to interact with the system before receiving a RabbitMQ Message. To achieve this we recommend you to build a separate config class file in your maven project with @Beans annotation.

## DockerFile

Docker-Compose will orchestrate container(see [Integration with Core](#integration-with-core) below) based on their Dockerfile.

A minimal Redscan Worker Dockerfile looks like this : 

```Dockerfile
# A Debian-Kali with jvm! What else?
FROM openjdk:8-jre

# Copy your compiled application at the root location of the container
ARG JAR_FILE=target/app.jar
COPY ${JAR_FILE} app.jar

# Setup the default log4j2.conf.
ARG LOG4J2_FILE=src/main/resources/log4j2-spring.xml
COPY ${LOG4J2_FILE} /conf/log4j2.xml

# Where is the /conf? See docker-compose mounted directory ;-)
CMD ["java", "-Dlogging.config=/conf/log4j2.xml","-jar","/app.jar"]
```

From now you can customize your OS anything you like.

A more exahustive exemple with Official SSLScan Plugin Dockerfile:

```Dockerfile
FROM openjdk:8-jre

#################################################################
RUN echo 'deb-src http://deb.debian.org/debian buster main' >> /etc/apt/sources.list
RUN echo 'deb-src http://security.debian.org/debian-security buster/updates main' >> /etc/apt/sources.list
RUN echo 'deb-src http://deb.debian.org/debian buster-updates main' >> /etc/apt/sources.list
RUN apt update
RUN apt install build-essential git zlib1g-dev gcc make cmake -y
RUN apt build-dep openssl -y
RUN wget https://github.com/rbsec/sslscan/archive/refs/tags/2.0.10.tar.gz
RUN tar -xvzf 2.0.10.tar.gz
WORKDIR /sslscan-2.0.10
RUN make static
RUN make install

#NEVER FORGET TO RETURN TO THE ROOT WORKING DIRECTORY FOR APPLICATION TO LAUNCH
WORKDIR /
#################################################################

#Copy the war.
ARG JAR_FILE=target/app.jar
COPY ${JAR_FILE} app.jar

#Setup the default log4j2.conf.
 ARG LOG4J2_FILE=src/main/resources/log4j2-spring.xml
COPY ${LOG4J2_FILE} /conf/log4j2.xml

CMD ["java", "-Dlogging.config=/conf/log4j2.xml","-jar","/app.jar"]
```

## Pom.xml

As every Maven project, the pom.xml light the way. Here's the default redscan plugin pom.xml :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.myorganisation.suborganisation.redscan</groupId>
    <artifactId>Redscan-Appname</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    
        <!-- Define dependencies versions -->
        <redscan-utils.version>2.0.7</redscan-utils.version>
        <jdom2.version>2.0.6</jdom2.version>
        <json-simple.version>1.1.1</json-simple.version>
        <log4j-layout-template-json.version>2.14.0</log4j-layout-template-json.version>

        <!-- Define test dependencies versions -->
        
        <!-- Define plugins versions -->
        <checkstyle.version>2.17</checkstyle.version>
    </properties>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.4.1</version>
    </parent>
         
    <!-- Manage repository for REDSCAN UTILS -->
    <repositories>
        <repository>
            <id>redscan-utils</id>
            <name>My organisation Apache Maven Packages</name>
            <url>https://maven.pkg.github.com/myorganisation/Redscan-Utils</url>
        </repository>  
    </repositories>

    <dependencies>
        
        <!-- Springboot Project -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-amqp</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        
        <dependency>
            <groupId>com.myorganisation.suborganisation.redscan</groupId>
            <artifactId>redscan-utils</artifactId>
            <version>${redscan-utils.version}</version>
        </dependency>
        
        <!-- Dependencies for logging -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-log4j2</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-layout-template-json</artifactId>
            <version>${log4j-layout-template-json.version}</version>
        </dependency>
        
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-annotations</artifactId>
        </dependency>

        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>

        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-core</artifactId>
        </dependency>
        <!-- End of dependencies for logging -->
        
        <!-- Custom dependencies -->
        
        <!-- End of Custom dependencies -->
    </dependencies>

    <build>
        <finalName>app</finalName>
        <plugins>
            <!-- Springboot Maven plugin -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            
            <!-- Checkstyle plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-checkstyle-plugin</artifactId>
                <version>${checkstyle.version}</version>
                <configuration>
                    <configLocation>checkstyle.xml</configLocation>
                </configuration>
            </plugin>
        </plugins>
    </build>    
</project>

```

## Integration with Core

For integration in the docker-compose.yml file :

- 1) You muste have build your source code
- 2) Build a working Image with a Dockerfile
- 3) You now need to update the docker-compose.yml file accordingly:

```yml
 redscan-appname:
    image: where your image is located
    # if you are using CI/CD : docker.pkg.github.com/myorganisation/redscan-appname/redscan-appname:versiontag
    env_file:
      - data/environments/red.env # mandatory
    volumes:
      - ./logs:/logs # mandatory
      - ./conf/redscan-appname:/conf # mandatory
      - ./conf/redscan-appaname/resources:/conf/resources # if you need extra config file put them like this one
    depends_on:
        rabbitmq:
          condition: service_healthy # mandatory
        elasticsearch:
          condition: service_healthy # mandatory
```
- 5) Configure Redscan-Compose/conf/redscan-appname folder
- 6) Start the app with ```python3 red.py --run``` or ```docker-compose -f docker-compose.yml up```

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

# Deployment

Historically build by the CI/CD solution integrated with GitHub (known as git hub actions), this is the recommended approach from building it from scratch. This developing method excels at protecting credentials, keys, while sharing them with other Workers building them on the fly.

## Requirements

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

### FULL RED

We recommend that you:

- 1 Build a repo on github: https://github.com/myorganisation
- 2 Manage SSH Key authentication and token generation with Redscan developers and github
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
- Update Redscan-Compose/docker-compose.yml file accordingly to your selected workers

The main entry point is the Redscan-Compose project.

First of all, you have to launch Redscan-Compose/red.py with at minimum the --init param.


### Red.py Param Description

| Argument  | Description|
|---------------|----------------------------------------------------|
| **init**| Initialize every needed resources for Redscan to work. (cf: CI/CD)|
|**init-env**| Initialize only environment files (cf:CI/CD)|
|**reset-env**| Delete environment Files|
|**init-wordlists**| Retrieve dictionary and word-lists used in brute forcing|
|**reset-wordlists**| Delete word-lists files|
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

It will take a while retrieving every package and workers and building it. Here's a non exhaustive list and their associated functions.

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
|Elasticsearch| Datalake Solution. Not a relational DB, but an index|

### Functional Main Services

Redscan will be under-functional without theses functionals Services:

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
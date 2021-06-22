# **DISCLAIMER**
Please be aware that Redscan is provided for cyber-security intelligence, and vulnerabilities assertion. It has been created for specific need with adequate legal authorizations. As this tool make active scan, you **MUST HAVE**  an authorization. 

Use it at your own responsibility we cannot be taken responsible for the usage you are doing with this tool. More information in the LICENCE.md

# **QUICK START**

Integrate Github Package.
As Redscan project used Github Package registry, you need to login to github with docker in order to be able to pull the images.
```
docker login https://docker.pkg.github.com
```

Grab the Redscan repository and run the python application red.py:

```bash
git clone github.com/certmichelin/Redscan.git

cd Redscan/

#Not secure. Only use this for demo
python red.py --install-dockprom
python red.py --setup-demo
python red.py --run
```

Connect to https://localhost/

Demo credentials are `demo:demo`.

Go to Magellan to add a masterdomain to your scope or a brand.

# **DOCUMENTATION SUMMARY**
* [Disclaimer](https://github.com/certmichelin/Redscan/wiki/Disclaimer)
* [Quickstart](https://github.com/certmichelin/Redscan/wiki/Quickstart)
* [Introduction](https://github.com/certmichelin/Redscan/wiki/Introduction)
  * [Context](https://github.com/certmichelin/Redscan/wiki/Introduction#Context)
  * [Inspiration](https://github.com/certmichelin/Redscan/wiki/License#inspiration)
  * [Philosophy](https://github.com/certmichelin/Redscan/wiki/License#Philosophy)
  * [Buisness Architecture](https://github.com/certmichelin/Redscan/wiki/License#Logical-buisness-archiecture)
  * [Technical Architecture](https://github.com/certmichelin/Redscan/wiki/License#technical-architecture)
* [Deployement](https://github.com/certmichelin/Redscan/wiki/Deployement)
  * [Requirements](https://github.com/certmichelin/Redscan/wiki/Deployement#Requirements)
  * [Full Red Installation](https://github.com/certmichelin/Redscan/wiki/Deployement#FULL-RED)
  * [Semi Red Installation](https://github.com/certmichelin/Redscan/wiki/Deployement#SEMI-RED)
  * [Red.py arguments description](https://github.com/certmichelin/Redscan/wiki/Deployement#redpy-param-description)
  * [Red-Core](https://github.com/certmichelin/Redscan/wiki/Deployement#Red-Core)
* [Usage](https://github.com/certmichelin/Redscan/wiki/Usage)
  * [First-Use](https://github.com/certmichelin/Redscan/wiki/Usage#first-use)
    * [Best Practice for secrets and Credentials](https://github.com/certmichelin/Redscan/wiki/Usage#best-practice-for-secrets-and-credentials)
    * [Public APIs Configuration](https://github.com/certmichelin/Redscan/wiki/Usage#public-apis-configuration)
    * [Configure Auth/Logging](https://github.com/certmichelin/Redscan/wiki/Usage#configure-authlogging)
      * [Keycloack](https://github.com/certmichelin/Redscan/wiki/Usage#keycloack)
      * [Reverse Proxy](https://github.com/certmichelin/Redscan/wiki/Usage#reverse-proxy)
  * [Unleashing the Beast](https://github.com/certmichelin/Redscan/wiki/Usage#unleashing-the-beast)
  * [Usecase](https://github.com/certmichelin/Redscan/wiki/Usage#usecase)
    * [Datavisualisation](https://github.com/certmichelin/Redscan/wiki/Usage#datavisualisation)
    * [Monitoring, logging and debugging](https://github.com/certmichelin/Redscan/wiki/Usage#mintoring-logging-and-debugging)
  * [Displaying data](https://github.com/certmichelin/Redscan/wiki/Displaying-datas)
    * [Kibana](https://github.com/certmichelin/Redscan/wiki/Displaying-datas#Kibana)
    * [Magellan](https://github.com/certmichelin/Redscan/wiki/Displaying-datas#Magellan)
* [Developers](https://github.com/certmichelin/Redscan/wiki/Developers)
  * [Plugin Creation](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation)
  * [Archetype](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#archetype)
  * [Configure log4j2](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#Log4j2)
  * [Customize RabbitMq Class](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#rabbitmq-template-customization)
  * [Customize Source Code](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#scan-application-source-code)
  * [RabbitMQ](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#rabbitmq)
  * [Interact with utils](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#interact-with-utils)
  * [Interact with Datalake](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#interact-with-datalake)
  * [Interact with envrionement](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#interact-with-environment)
  * [Interact with configuration file](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#interact-with-configuration-file)
  * [DockerFile](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#Dockerfile)
  * [Pom.xml](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#pom.xml)
  * [Integration with Core](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#integration-with-core)
* [Plugin List](https://github.com/certmichelin/Redscan/wiki/Plugin-List)
  * [PASSIVE](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#passive)
  * [ACTIVE](https://github.com/certmichelin/Redscan/wiki/Plugin-Creation#active)
* [TROUBLESHOOTING](https://github.com/certmichelin/Redscan/wiki/Troubleshooting)
* [LICENSE](https://github.com/certmichelin/Redscan/wiki/License)
* [One Page Anchored Doc](https://github.com/certmichelin/Redscan/wiki/One-Page-Doc)
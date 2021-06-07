# RED-o-Plugin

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

## Interact with Environment

A container environment depends on :

- The dockerfile you have created
- The java application at the root directory of the container : /
- A mounted directory for log located at /logs
- A mounted directory for configuring apps
- Inherited environment variable/config from the Docker-Compose:
  - environment variables templates located in the Redscan-Compose/data/environments/
  - Container mounted directories, config file, etc... are managed by docker-compose


In case you are not using CI/CD, you need to create an adequate environment file in Redscan-Compose/data/envrionments for your plugin.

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

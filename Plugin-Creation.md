To develop a plugin, it is mandatory for you to have:
- Your own repository for your organisation at URL like https://github.com/myorganisation/.
- Packaged Redscan-Utils at URL like https://maven.pkg.github.com/myorganisation/Redscan-Utils.
- Packaged Redscan-Archetype at URL like https://maven.pkg.github.com/myorganisation/Redscan-Archetype.
- An SSH key authentication configured on your Github for ease of use.

# Redscan-Archetype

This is the base of every plugins. It refers to the maven archetype functionnality for building ready-for-use main code. A detailed README file is available at https://github.com/Deddobifu/Redscan-Archetype but here are summarized instructions:

1. Update your *~/.m2/settings.xml* and add the following repository (the id must not be modified).
```xml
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
```
2. Add the credentials, still in your *~/.m2/settings.xml*.
```xml
<servers>
    ... Other configurations ...
    <server>
        <id>redscan-archetype-repo</id>
        <username>USERNAME</username>
        <password>TOKEN</password>
    </server>
</servers>
```
3. Generate the empty project using the following command, replacing "appname" by the name of your plugin and the XXX by the version of Redscan-Utils you want to use:
```bash
mvn archetype:generate -DarchetypeGroupId="com.myorganisation.mygroup.redscan" -DarchetypeArtifactId="redscan-archetype" -DarchetypeVersion="2.0.1" -DgroupId="com.myorganisation.cert.redscan" -DartifactId="redscan-appname" -Dversion="2.0.1 -Dredscan-util-version="XXX"" -DinteractiveMode=false
```

It will generate the basic structure of the new worker:
- A mvn project with inside:
  - A *pom.xml* that will retrieve and manage Redscan and your dev-needs dependencies.
  - A default package containing:
    - An *application.properties* file with ElasticSearch and RabbitMQ default host address.
    - A [*log4j2-spring.xml*](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation#log4j2-file-customization) which contains logger configuration for the plugin.
  - Some default source code and the associated test package:
    - A *CacheManager* class used to implement cache storage in your plugin.
    - A *DatalakeConfig* class to:
      - Interact with the datalake.
      - Manage Datalake exceptions.
    - A RabbitMQ default template that needs [customization](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation#rabbitmq-template-customization).
    - A *ScanApplication* default class implementing basic function that also needs [customization](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation#scan-application-source-code-customization).
  - A *Dockerfile* which will trigger OS commands or scripts and copy *.jar* and *log4j2* files at the root of the container.
- A hidden *target/* directory used to build *.jar*.
- Preferably a *.gitignore*.
- A hidden *.github/workflows/* if you are using Github CI/CD.
- A Checkstyle for Maven for code clearance.
- A *README.md* file describing the plugin.


## Basic configuration

### Log4j2 file customization

Archetype will generate a basic logger configuration file named *log4j2-spring.xml*. You must make some changes in this file, like replacing "appname" by the name of your plugin. 

Below is the default content of *log4j2-spring.xml*:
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

### RabbitMQ template customization

The template customization consists in configuring the *RabbitMqConfig* Java class to allow the plugin's communication with other workers.

The following line will be used to register the plugin into RabbitMQ. You have to replace terms between '*' symbols to reflect your structure:
```java
public static final String QUEUE_*QUEUENAME* = *"com.organisation.suborganisation.pluginname.queue"*;
```

For example, if you create a plugin that will request shodan data about a website, you can customize the line as such:
```java
public static final String QUEUE_MASTER_DOMAINS = "com.myorganisation.suborganisation.shodan.master_domains";
```

You also need to modify the *fanoutBindings* method in order to allow the plugin to subscribe to the specified exchange channel. You should replace "QUEUE_X" with your custom queue name defined above, as well as change the "X" class to the Redscan-Utils model the plugin will communicate about:
```java
 @Bean
  public Declarables fanoutBindings() {
    Queue queue = new Queue(QUEUE_X, true);
    FanoutExchange fanoutExchange = new FanoutExchange((new X()).getFanoutExchangeName(), true, false);
    return new Declarables(queue, fanoutExchange, BindingBuilder.bind(queue).to(fanoutExchange));
  }
```

For example, for the shodan plugin presented before:
```java
 @Bean
  public Declarables fanoutBindings() {
    Queue queue = new Queue(QUEUE_MASTER_DOMAINS, true);
    FanoutExchange fanoutExchange = new FanoutExchange((new MasterDomain()).getFanoutExchangeName(), true, false);
    return new Declarables(queue, fanoutExchange, BindingBuilder.bind(queue).to(fanoutExchange));
  }
```

### ScanApplication source code customization

First of all, it is strongly advised to refactor the ScanApplication plugin name for a more specialized name, as the logger will be binded to the name of your application.

This first declared attribute should be the *DatalakeConfig*, with which you can interact:
```java
@Autowired
private DatalakeConfig datalakeConfig; 
```

If your plugin has the goal to feed other plugins with data, you **HAVE TO** insert the following line to send out messages: 
```java
 private final RabbitTemplate rabbitTemplate;
```

You should also, only if the *RabbitTemplate* is added, include it in the constructor:
```java
  public ScanApplication(RabbitTemplate rabbitTemplate) {
    this.rabbitTemplate = rabbitTemplate;
  }
```

Finally, you should add your [previously configured queue](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation#rabbitmq-template-customization) to the *receiveDomainMessage* method, which is responsible for managing messages in the associated queue:
```java
@RabbitListener(queues = {RabbitMqConfig.QUEUE_X})
  public void receiveDomainMessage(String message) {
    X xMessage = new X(message);
  }
```

<br/>

# Interaction with Redscan-Utils

## OsCommandExecutor class

This class can be used to execute a command on the container's OS, such as running a script, using some native command, CURLing, and so on. To use this class, you need to create a defaut *OsCommandExecutor* object:
```java
 OsCommandExecutor osCommandExecutor = new OsCommandExecutor();
```

Then, you can run the command as a string and specify, if necessary, the execution directory:
```java
osCommandExecutor.execute(String Command);
osCommandExecutor.execute(String Command, File ExecutionDir);
```

## StreamGobbler class

The *StreamGobbler* class is responsible for capturing standard and error output associated with *OsCommandExecutor*. Indeed, the *OsCommandExecutor* class returns a *StreamGobbler* object, containing an array of strings with each element matching a single console line. In addition, this object contains a method for returning the exit status of the command executed inside the *OsCommandExecutor* class.

The following example will execute the ping command and illustrate how to use the *StreamGobbler* object: 

```java
OsCommandExecutor osCommandExecutor = new OsCommandExecutor();
StreamGobbler streamGobbler = osCommandExecutor.execute("ping 8.8.8.8");
if (streamGobbler !=  null) {
  LogManager.getLogger(AppnameScanApplication.class).info(String.format("Appname terminated with status : %d", streamGobbler.getExitStatus()));
  if (streamGobbler.getErrorOutputs() != null && streamGobbler.getErrorOutputs().length != 0){
    for (Object o: streamGobbler.getErrorOutputs()){
      LogManager.getLogger(AppnameScanApplication.class).error(String.format("Appname encountered errors : %s", O.toString()));
    }
  if (streamGobbler.getStandardOutputs() != null && streamGobbler.getStandardOutputs().length != 0){
    for (Object o: streamGobbler.getStandardOutputs()){
      LogManager.getLogger(AppnameScanApplication.class).info(String.format("Appname result : %s", O.toString()));
    }
  }
}
```

If needed, it is also possible to bypass the display of some console characters with the following line that can be added in the "for" loop that logs messages:
```java
String result = ((String) o.replaceAll("\u001B\\[[;\\d]*m", ""));
```

<br/>

# Interaction with the datalake

## DatalakeConfig class

The *DatalakeConfig* class is merely a shortcut to manage ElasticSearch data, so here are some examples of operations you can do with this class:
```java
@Autowired
DatalakeConfig datalakeConfig;

datalakeConfig.getDomain(String Domain);
datalakeConfig.createService(String domain, String port, String parent);
datalakeConfig.deleteMasterDomain(String masterdomain);

// Exception with the Upsert Method that will be updating an already existent index.
// Every index has its own method for usperting as data content will differ.
JSONObject content = new JSONObject();
datalakeConfig.upsertBrandField(String brand, "Appname", content);
datalakeConfig.upsertMasterDomainField(String masterdomain, "Appname", content);
datalakeConfig.upsertHttpServiceField(String domain, String port, "Appname", content);
```

> ***Parent argument***: Elasticsearch will work with normalized data, meaning that there is no relation between separate entities. To keep a trace of child and parent index, some child index may refer to its parent by this field.

The datalake will generally take any general object for the upserting operation, before casting it to a JSON string. It means that you can pass anything related to a JSON, even a string of course.


## DatalakeStorageException

If you interact with the datalake in any way in your code, you will have to try-catch the potential exceptions triggered. To manage a *DatalakeStorageException*, you can do as such:
```java
@Autowired
DatalakeConfig datalakeConfig;

try {
  //interact with DatalakeConfig here

} catch (DatalakeStorageException err) {
  LogManager.getLogger(AppnameScanApplication.class).error(String.format("Appname encountered error with datalake : %s", err.toString()));
}
```

<br/>

# Interaction with the environment

If you are not using CI/CD, you need to create an adequate environment file in *./data/environments* for your plugin. A container environment depends on :
- The dockerfile you have created.
- The java application at the root directory of the container.
- A mounted directory for logs located at */logs*.
- A mounted directory for configuring apps.
- Inherited environment variables and/or configurations from the *docker-compose*:
  - Environment variables templates located in the *./data/environments/*.
  - Mounted directories, config files, ... that are managed by *docker-compose*.

If you have to develop a plugin that uses a configuration file, you should mount it through the *docker-compose* file using a path to your custom configuration. In some case, you must have a way to interact with the system before receiving a RabbitMQ message : to achieve this, we recommend you build a separate configuration class file in your Maven project with the @Beans annotation.


<br/>

# Essential configuration files

## DockerFile

Docker-Compose will orchestrate containers based on their respective Dockerfile (cf. [Integration with Core](#integration-with-core)).

A minimal Redscan worker Dockerfile should look like this:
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

You can then add anything you like to this file to customize the container's OS. A more complete example is the official SSLScan plugin Dockerfile:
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

As in every Maven project, the *pom.xml* file lights the way. Here's the default content of this file for any Redscan plugin:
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
        <redscan-utils.version>6.0.0</redscan-utils.version>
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
        <version>2.5.15</version>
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

<br/>

# Integration with core

To integrate the newly developed plugin inside Redscan's structure, you will have to adapt the *docker-compose* file. For this integration, you must:

1. Build your source code.
2. Build a working image with a [custom DockerFile](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation#dockerfile).
3. Update the *docker-compose.yml* file accordingly:
```yml
 redscan-appname:
    image: path/of/image # if you are using CI/CD : docker.pkg.github.com/myorganisation/redscan-appname/redscan-appname:versiontag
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
5. Configure *./conf/redscan-appname* folder.
6. Start the app with ```python3 red.py --run``` or ```docker-compose -f docker-compose.yml up```.

## Developpers

If you are using Redscan and developing new plugins (or interact with the source code ) we suggest you to create another docker-compose.yml file registering only services needed for developments needs (you can find the **CRITICAL-FUNCTION-BASIC** services tab up in this document in [Red-Eployment section](#red-eployment) ).

Some workers are in charge of creating new index:

- Magellan will create default index in BRAND and MASTERDOMAINS
- Subfinder will create default index in DOMAINS
- MASSscan will create default service in SERVICES
- Nmap will create default extended services such as HTTP_SERVICE,FTP_SERVICE
- Vulnerability will create default index for vulnerability
- ...

### Minimum build  interactions with RabbitMQ

If you are not starting every service, you can still pass JSON message via RabbitMQ Management to simulate a message in the channels. In order to do that, you can navigate to "Queues and Streams" and then click on the queue you want to send an input message to. Then, in *Publish message > Payload* you can enter a JSON message such as:
```JSON
{
  "domain":"example.com",
  "ip":  "1.1.1.1",
  "port":"443",
  "protocol":"https"
}
```

If you send the example payload in a queue linked to the FANOUT_HTTPSERVICES exchange, it will trigger every workers that can use this data.

For more detailed informations, you can consult the [Plugin Creation](https://github.com/Deddobifu/Redscan/wiki/Plugin-Creation) section.
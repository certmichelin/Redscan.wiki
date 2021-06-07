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

If you are not starting every needed service,  you can still pass JSON message via RabbitMQ Management on : https://redscan/RabbitMQ to simulate a message in the channels.

A tremendous example below:

```RabbitMQ Example message
{
  google
}
```

If you send this body in the BRANDS_QUEUE, associated workers will still consume this message and do their task.

A more explicit example in the HTTP_SERVICE_QUEUE (A sub-service of the SERVICE entity, such as FTP,SSH,):

```JSON
{
  "domain":"example.com",
  "ip":  "666.666.666.666",
  "port":"443",
  "protocol":"https"
}
```

Will trigger every workers with this data and treats it as a JSON parsed Object (REST way).
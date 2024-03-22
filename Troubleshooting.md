# Docker and Docker-Compose

If your encounter some issues with docker-compose and/or your containers, you can erase every container and its associated volumes to have a fresh start, with the following command:
```bash
docker system prune -a --volumes
```

<br/>

# Backup

The *red.py* file should have configured your backup repository correctly but if you encounter an issue, take into account that:
- The backup repository should have a mounted point.
- The backup repository must have full permission granted on the host directory (on localhost mounted point).
- The backup repository in the container must have full access for every user because it uses an Elastic user in container while the directory was created by root.

If your issue is still not resolved while all the previous points are correctly configured in your instance, please refer to the resources below:
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshot-restore.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-register-repository.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-take-snapshot.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-restore-snapshot.html>

<br/>

# ElasticSearch

If you have an ElasticSearch issue "404: body not found", you can be pretty sure that you are trying to upsert a non-existent index. It can happens when you are developping and you are not starting every needed service.

<br/>

# Log4j2

If Redscan reports an error about finding log4j2 configuration file, make sure you have correctly mounted the configuration directory in docker-compose and that the log4j2 file has been copied in the right place.

<br/>

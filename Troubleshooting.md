# **TROUBLESHOOTING GUIDE**

# Docker and Docker-Compose

> If your expect some issue with compose and your containers, you could be in used for
>
> ```bash
> 
> docker system prune -a --volumes
> 
> ```
>
> This command will erase every container and associated volumes. Use it as a fresh start.

# Backup

 The python Red.py file should have configured your repo correctly but in case of issue:

- Backup repository should have a mounted point
- Backup repository must have full permission granted on the Host directory (on localhost mounted point)
- Backup repository (in container) must have full access for every user (chMOD 777) because it used an Elastic user in container while the directory was created by root
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshot-restore.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-register-repository.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-take-snapshot.html>
- <https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshots-restore-snapshot.html>

# Elastic

> if you expect elasticsearch issue "404: body not found", you can be pretty sure that you are trying to upsert
> a non-existent index. It can happens when you are developping and you are not starting every needed service.

# Log4j2

> If Redscan report an error about finding log4j2 configuration file
> Be assure that you configure correctly mounted directory in compose and that the log4j2 file has been copied
> in the right place.


# Other

Detials applicaiton:
- magellan
- kibana

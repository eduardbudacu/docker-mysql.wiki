Welcome to the docker-mysql wiki!


```
docker run --name c9ws -d   -e 'DB_USER=dbuser' -e 'DB_PASS=dbpass' -e 'DB_NAME=dbname' -v /root/docker-mysql/workspace:/home/ubuntu/workspace -p 5050:5050  c9image:mysql
```

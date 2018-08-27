# Commands

## Docker

List docker elements
```
docker container ls -a
docker image ls -a
docker volume ls
```

Remove / delete all docker elements (be careful!)
```
docker rm $(docker ps -a -q)
docker rmi $(docker images -a -q)
docker system prune -a
```
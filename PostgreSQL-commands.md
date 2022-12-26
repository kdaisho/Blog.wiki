### Starting with a docker

```
docker pull postgres:15
```

### Run PostgreSQL container

```
docker run -e POSTGRES_PASSWORD=<your_password> --name=<your_container_name> --rm -d -p 5432:5432 postgres:15
```
**_-e_** = environment variable (i.e., `POSTGRES_PASSWORD`)\
**_-d_** = detaches (runs in the background)\
**_-p_** = exposes to port

### Start PostgreSQL session and connect to it

```
docker exec -u postgres -it <your_container_name> psql
```

### List databases

```
\l
```
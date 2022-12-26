## Starting with a docker

```bash
docker pull postgres:15
```

### Run PostgreSQL container

```bash
docker run -e POSTGRES_PASSWORD=<your_password> --name=<your_container_name> --rm -d -p 5432:5432 postgres:15
```
**_-e_** = environment variable (i.e., `POSTGRES_PASSWORD`)\
**_-d_** = detaches (runs in the background)\
**_-p_** = exposes to port
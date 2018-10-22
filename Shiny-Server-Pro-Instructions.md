These are instructions for Shiny Server Pro, not the Open Source version.

## Start & Stop

### 1. Start Floating License Server
In order for the Shiny Server Pro server to work, you need to have a running floating license server. Please see https://github.com/mapic/shiny-floating-license-server.docker for easy install.

### 2. Start Shiny Server Pros

```bash
# start server
bash start-shiny.sh
```

### 3. Show logs
```bash
# show logs
docker-compose logs -f -t
# (use ctrl-c to exit logs and keep containers running)
```

### 4. Show running Docker containers
```bash
# show running docker containers
docker ps
```

### 5. Stop server
```bash
# stop server
bash stop-shiny.sh
# (use ctrl-c to exit logs and keep containers running)
```
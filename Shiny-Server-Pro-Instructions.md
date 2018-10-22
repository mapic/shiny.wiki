These are instructions for Shiny Server Pro, not the Open Source version.

## Docker Images

| Docker Image        | Description           | Build status  |
| ------------- |-------------|:-----:|
| [`mapic/shiny-server-pro`](https://github.com/mapic/shiny-server-pro.docker)                              | Shiny Server Pro 1.5.10 running on Ubuntu 16.04       | [![Build Status](https://travis-ci.org/mapic/shiny-server-pro.docker.svg?branch=master)](https://travis-ci.org/mapic/shiny-server-pro.docker) |
| [`mapic/shiny-floating-license-server`](https://github.com/mapic/shiny-floating-license-server.docker)    | Shiny Floating License Server                         | [![Build Status](https://travis-ci.org/mapic/shiny-floating-license-server.docker.svg?branch=master)](https://travis-ci.org/mapic/shiny-floating-license-server.docker) |
| [`mapic/shiny-auth0`](https://github.com/mapic/shiny-auth0)                                               | Multi-factor authentication with Auth0                | [![Build Status](https://travis-ci.org/mapic/shiny-auth0.svg?branch=master)](https://travis-ci.org/mapic/shiny-auth0) |
| [`mapic/shiny-nginx`](https://github.com/mapic/shiny-nginx.docker)                                        | NginX Reverse-Proxy with SSL                          | [![Build Status](https://travis-ci.org/mapic/shiny-nginx.docker.svg?branch=master)](https://travis-ci.org/mapic/shiny-nginx.docker) |
| [`mapic/sftp`](https://github.com/mapic/sftp)                                                             | Secure FTP for uploading of Shiny apps                | [![Build Status](https://travis-ci.org/mapic/sftp.docker.svg?branch=master)](https://travis-ci.org/mapic/sftp.docker) |



## Versions

| Program               | Version | Release Date | Changelog | 
| -------               | ------- | ------------ | --------- |
| R                     | 3.5,1   | 2018-07-02   | _["Feather Spray"](https://stat.ethz.ch/pipermail/r-announce/2018/000626.html)_ |
| Shiny Server          | 1.5.9   | 2018-09-12   | [Pro](https://support.rstudio.com/hc/en-us/articles/215642837-Shiny-Server-Pro-Release-History) / [Open Source](https://github.com/rstudio/shiny-server/blob/master/NEWS) |
| Ubuntu                | 16.04   | 2018-08-03   | [16.04.3](https://wiki.ubuntu.com/XenialXerus/ReleaseNotes/ChangeSummary/16.04.3) |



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
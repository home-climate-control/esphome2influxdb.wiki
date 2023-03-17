Run `sudo docker build -t esphome2influxdb .`, this will create the `esphome2influxdb` Docker image with configuration found in `src/main/resources/esphome2influxdb-docker.yaml` (specifically, source host of `mqtt-esphome` and target host of `influxdb-esphome`).

To make it do something meaningful, either create DNS records for these hosts and pass them to Docker daemon when you create the container, and/or provide your own configuration and map Docker volumes (this is the preferred option since you will have to provide your tags at some point anyway, see [[Tagging]] for details). 

### Option 1 (default configuration, use this to make sure it works)

```
docker run \
    --name esphome2influxdb-defaultconf \
    --rm -it \
    --restart=unless-stopped \
    -e TZ=${your-time-zone} \
    --dns ${your-dns-server-host} \
    --dns-search ${your-search-domain} \
    esphome2influxdb

```

With this configuration, the logs will be only stored in the container - execute `docker exec -it esphome2influxdb-defaultconf /bin/bash` to connect to it and see what's going on.

### Option 2 (custom configuration, logs exposed - this is what you'll have to do in the long run)

```
docker run \
    --name esphome2influxdb \
    --restart=unless-stopped \
    -e TZ=${your-time-zone} \
    --dns ${your-dns-server-host} \
    --dns-search ${your-search-domain} \
    -v ${your-esphome2influxdb-config-directory}:/app/conf \
    -v ${your-esphome2influxdb-log-directory}:/app/logs \
    esphome2influxdb
```

Config directory must have a `esphome2influxdb.yaml` file containing the configuration (see [[Minimal Configuration]] for details).

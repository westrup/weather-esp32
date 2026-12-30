# Weather backend – Taket 2.0

Implemented on December 30, 2026.

## Architecture

ESP32 / ESPHome
  -> MQTT / Mosquitto
  -> Telegraf
  -> InfluxDB
  -> Grafana
  -> Web browser

Mosquitto runs directly on the host.
Telegraf, InfluxDB and Grafana run in Docker
containers managed by Docker Compose.

## Server

- Raspberry Pi 5 (Taket 2.0)
- 8 GB RAM
- NVMe SSD
- Ubuntu 24.04.5 LTS (ARM64)

## Components

- Mosquitto
- Docker Engine 29.1.3
- Docker Compose 2.40.3
- InfluxDB 2.7.12
- Telegraf 1.36.4
- Grafana 12.3.0

## Configuration

Create a local .env file containing:

    MQTT_PASSWORD=your_password
    INFLUX_TOKEN=your_write_token

Never commit this file to Git.

Configure InfluxDB with organization "westrup"
and bucket "weather".

Start the containers:

    sudo docker compose up -d

Configure Grafana with an InfluxDB Flux data
source and a separate read-only token.

Import weather-eko-dashboard.json and select
the appropriate data source.

## Security

Grafana and InfluxDB listen on localhost only.
MQTT requires authentication.

Access Grafana through an SSH tunnel:

    ssh -N -L 3000:127.0.0.1:3000 anders@taket-new.local

Open http://localhost:3000 in a browser.

The UFW firewall must allow Telegraf to reach
Mosquitto from the Docker network.

A persistent Docker bridge configuration
is still pending.

## Performance

Measured on December 30, 2026:

| Component | RAM | CPU |
|---|---:|---:|
| Grafana | 83.9 MiB | 0.17% |
| Telegraf | 21.0 MiB | 0.08% |
| InfluxDB | 54.5 MiB | 0.04% |
| Total | 159.4 MiB | 0.29% |

Available system memory: 7.1 GiB.
System load average: 0.00, 0.00, 0.00.

## Status

- [x] MQTT reception on Taket 2.0
- [x] Docker Compose backend
- [x] Historical data storage
- [x] Grafana dashboard
- [x] Live sensor values
- [ ] Persistent Docker firewall configuration
- [ ] Caddy reverse proxy and HTTPS
- [ ] Secure remote MQTT connectivity
- [ ] Public weather website
- [ ] Battery operation
- [ ] Installation at the jetty on Eko

Public access will be configured after
Taket 2.0 has been moved to Lund.

# PostgreSQL Host and LAN Access

## Connection details

From the Linux host running the containers:

```text
postgresql://hamqtt:<password>@localhost:5432/hamqtt_store
```

From another trusted machine on the internal network, replace `localhost` with the Linux host's LAN address:

```text
postgresql://hamqtt:<password>@192.168.1.20:5432/hamqtt_store
```

The Compose mapping is:

```yaml
${POSTGRES_BIND_IP:-0.0.0.0}:${POSTGRES_PORT:-5432}:5432
```

`0.0.0.0` publishes the port on host interfaces. `127.0.0.1` restricts access to local host processes:

```dotenv
POSTGRES_BIND_IP=127.0.0.1
```

## Firewall

Allow TCP `5432` only from the trusted internal subnet. For example, with UFW, replace the subnet with the actual LAN range:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 5432 proto tcp
```

Do not expose PostgreSQL directly to the public internet. Use a VPN or SSH tunnel for remote administration.

## Container connection

Application containers must continue to use the Compose service name:

```text
postgresql+psycopg://hamqtt:<password>@hamqtt-postgres:5432/hamqtt_store
```

Do not change the application database hostname to the host LAN address from inside the Compose network.
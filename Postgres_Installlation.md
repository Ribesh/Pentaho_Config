# Install PostGres SQL

## [Optional] Check for updates
```bash
sudo dnf update -y
```

## Download & Install Postgres
```bash
sudo dnf install https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm -y
sudo rpm -Uvh pgdg-redhat-repo-latest.noarch.rpm

```

### [Optional] 
```bash
sudo dnf -qy module disable postgresql
```

### Install Postgres SQL
```bash
sudo dnf install postgresql16-server -y
```

## Setup Database
```bash
sudo /usr/pgsql-16/bin/postgresql-16-setup initdb

sudo systemctl enable postgresql-16 
sudo systemctl start postgresql-16
sudo systemctl status postgresql-16
```

### Check Version
```bash
psql -V
```

### Change password for postgres user
```bash
sudo systemctl reload postgresql-16

su - postgres

psql -U postgres

\password postgres

\q
```

### Firewall
```bash
sudo firewall-cmd --add-service=postgresql --permanent 
sudo firewall-cmd --reload
```

### Enable Remote Connections
```bash
sudo vi /var/lib/pgsql/16/data/postgresql.conf
```

> Set listen_addresses = '*'

```bash
sudo systemctl restart postgresql-16
```

### Connection Settings
```bash
sudo vi /var/lib/pgsql/16/data/pg_hba.conf
```


![Image1](Images/Image1.png)


```bash
sudo systemctl reload postgresql-16
```

### Try Login 
```bash
psql -h 192.168.10.21 -U postgres
```

### Troubleshooting
```bash
telnet 192.168.10.21 5432
```
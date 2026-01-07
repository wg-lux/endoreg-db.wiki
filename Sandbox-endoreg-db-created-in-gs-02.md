### Connection 

* From ```GPU CLIENT e.g. gc-08```, run ```ssh gs-02``` to establish connection.
* ON gpu CLIENT, open endoreg-db, go to path ``endoreg_db/config/settings/dev.py```
* added
```python
from pathlib import Path

# If DEV_DB_PASSWORD is empty ,and DEV_DB_PASSWORD_FILE is set, Django reads the password from that file and use s it.
DB_PASSWORD_FILE = env_str("DEV_DB_PASSWORD_FILE", "")
if not DB_PASSWORD and DB_PASSWORD_FILE:
    DB_PASSWORD = Path(DB_PASSWORD_FILE).read_text(encoding="utf-8").strip()

```

### Created .env.sandbox on GPU CLIENT gc-08

```bash

DJANGO_SETTINGS_MODULE=endoreg_db.config.settings.dev
DEV_DB_ENGINE=django.db.backends.postgresql
DEV_DB_HOST=127.0.0.1
DEV_DB_PORT=15432 (important: points to tunnel port)
DEV_DB_NAME=endoreg_sandbox
DEV_DB_USER=endoreg_sandbox_user
DEV_DB_PASSWORD_FILE=/etc/secrets/vault/SCRT_local_password_maintenance_password

```
So, when we run ``` set -a; source .env.sandbox; set +a ``` , Django uses postgress via tunnel.

###  Start SSH tunnel on gc-08 (Terminal A)

```bash

ssh -N -L 15432:127.0.0.1:5432 admin@gs-02 (keep this running it looks like stucked. )

# gc-08 opens local port 15432, traffic on 127.0.0.1:15432 is forwarded to gs-02:127.0.0.1:5432, verify this with
ss -lntp | grep 15432

```

### Provision the database on gs-02 (server-side)
Access the server, and create database
``` terminal

admin in 🌐 gs-02 in ~ 
❯ sudo -u postgres psql -c "CREATE DATABASE endoreg_sandbox OWNER endoreg_sandbox_user;"

CREATE DATABASE

admin in 🌐 gs-02 in ~ 
❯ sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname='endoreg_sandbox';"

endoreg_sandbox

admin in 🌐 gs-02 in ~ 
❯ sudo -u postgres psql

```

### Test connection from gc-08

```
python manage.py shell -c "from django.db import connection; connection.ensure_connection(); print('OK connected')"

```

### On gc-08, Run migrations from gc-08 to create tables on gs-02
```bash
set -a; source .env.sandbox; set +a
python manage.py migrate

```

### Verify on gs-02 the DB is really there
on gs-02 run 
```bash
sudo -u postgres psql
\c endoreg_sandbox
\dt

´´´


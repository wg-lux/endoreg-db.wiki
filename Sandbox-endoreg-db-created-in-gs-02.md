# Sandbox PostgreSQL on gs-02 (access from gc-08 via SSH tunnel)

Purpose
- Run Django locally on gc-08 while PostgreSQL and DB files live on gs-02.
- Keep passwords in secret files (no hardcoding).
- Opt-in: only users who create/use `.env.sandbox` use this flow.

Quick code note (already present)
- File: endoreg_db/config/settings/dev.py
- Logic reads DEV_DB_PASSWORD_FILE only if DEV_DB_PASSWORD is empty:
```python
from pathlib import Path
DB_PASSWORD = env_str("DEV_DB_PASSWORD", "")
DB_PASSWORD_FILE = env_str("DEV_DB_PASSWORD_FILE", "")
if not DB_PASSWORD and DB_PASSWORD_FILE:
    DB_PASSWORD = Path(DB_PASSWORD_FILE).read_text(encoding="utf-8").strip()
```

.env.sandbox (create on gc-08; opt-in)
```env
DJANGO_SETTINGS_MODULE=endoreg_db.config.settings.dev

DEV_DB_ENGINE=django.db.backends.postgresql
DEV_DB_HOST=127.0.0.1
DEV_DB_PORT=15432        # SSH tunnel local port
DEV_DB_NAME=endoreg_sandbox
DEV_DB_USER=endoreg_sandbox_user

DEV_DB_PASSWORD=
DEV_DB_PASSWORD_FILE=/etc/secrets/vault/SCRT_local_password_maintenance_password
```
- Leave DEV_DB_PASSWORD blank; the secret file must contain the password and be readable by your user.

Server (gs-02) — minimal steps
1. ssh gs-02
2. sudo -u postgres psql
3. Create role and set password (follow prompts):
   - CREATE ROLE endoreg_sandbox_user LOGIN; But this will fail one re run so:

```
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = 'endoreg_sandbox_user'
  ) THEN
    CREATE ROLE endoreg_sandbox_user LOGIN;
  END IF;
END $$;


``` 
   - \password endoreg_sandbox_user
4. Create DB:
   - sudo -u postgres psql -c "CREATE DATABASE endoreg_sandbox OWNER endoreg_sandbox_user;"

Start SSH tunnel (gc-08)
```bash
ssh -N -L 15432:127.0.0.1:5432 admin@gs-02
# keep this terminal open
```

Verify & migrate (gc-08)
```bash
# load env
set -a; source .env.sandbox; set +a

# verify connection (use repo tooling)
uv run python manage.py shell -c "from django.db import connection; connection.ensure_connection(); print('OK connected')"

# run migrations (creates tables on gs-02)
uv run python manage.py migrate
```

Verify DB on gs-02
```bash
ssh gs-02
sudo -u postgres psql -d endoreg_sandbox -c "\dt"
```

Notes
- Opt-in only: no global settings changed; local SQLite or other workflows unaffected.
- Use secure file paths for DEV_DB_PASSWORD_FILE (e.g. /etc/secrets/...).
- Use project tooling: run commands via `uv run ...` inside the devenv shell.
- This README is safe to commit; it documents the sandbox workflow and required environment bits.

If you want, I can add:
- a helper script to start the tunnel + source env, or
- a small management command to sanity-check the sandbox connection.
```# filepath: /home/admin/dev/endoreg-db/endoreg_db/README_SANDBOX.MD

# Sandbox PostgreSQL on gs-02 (access from gc-08 via SSH tunnel)

Purpose
- Run Django locally on gc-08 while PostgreSQL and DB files live on gs-02.
- Keep passwords in secret files (no hardcoding).
- Opt-in: only users who create/use `.env.sandbox` use this flow.

Quick code note (already present)
- File: endoreg_db/config/settings/dev.py
- Logic reads DEV_DB_PASSWORD_FILE only if DEV_DB_PASSWORD is empty:
```python
from pathlib import Path
DB_PASSWORD = env_str("DEV_DB_PASSWORD", "")
DB_PASSWORD_FILE = env_str("DEV_DB_PASSWORD_FILE", "")
if not DB_PASSWORD and DB_PASSWORD_FILE:
    DB_PASSWORD = Path(DB_PASSWORD_FILE).read_text(encoding="utf-8").strip()
```

.env.sandbox (create on gc-08; opt-in)
```env
DJANGO_SETTINGS_MODULE=endoreg_db.config.settings.dev

DEV_DB_ENGINE=django.db.backends.postgresql
DEV_DB_HOST=127.0.0.1
DEV_DB_PORT=15432        # SSH tunnel local port
DEV_DB_NAME=endoreg_sandbox
DEV_DB_USER=endoreg_sandbox_user

DEV_DB_PASSWORD=
DEV_DB_PASSWORD_FILE=/etc/secrets/vault/SCRT_local_password_maintenance_password
```
- Leave DEV_DB_PASSWORD blank; the secret file must contain the password and be readable by your user.

Server (gs-02) — minimal steps
1. ssh gs-02
2. sudo -u postgres psql
3. Create role and set password (follow prompts):
   - CREATE ROLE endoreg_sandbox_user LOGIN;
   - \password endoreg_sandbox_user
4. Create DB:
   - sudo -u postgres psql -c "CREATE DATABASE endoreg_sandbox OWNER endoreg_sandbox_user;"

Start SSH tunnel (gc-08)
```bash
ssh -N -L 15432:127.0.0.1:5432 admin@gs-02
# keep this terminal open
```

Verify & migrate (gc-08)
```bash
# load env
set -a; source .env.sandbox; set +a
unset DEV_DB_PASSWORD

# verify connection (use repo tooling)
python manage.py shell -c "from django.db import connection; connection.ensure_connection(); print('OK connected')"

# run migrations (creates tables on gs-02)
python manage.py migrate
```

Verify DB on gs-02
```bash
ssh gs-02
sudo -u postgres psql -d endoreg_sandbox -c "\dt"
```

Notes
- Opt-in only: no global settings changed; local SQLite or other workflows unaffected.
- Use secure file paths for DEV_DB_PASSWORD_FILE (e.g. /etc/secrets/...).
- Use project tooling: run commands via `uv run ...` inside the devenv shell.
- This README is safe to commit; it documents the sandbox workflow and required environment bits.

If you want, I can add:
- a helper script to start the tunnel + source env, or
- a small management command to sanity-check the sandbox connection.
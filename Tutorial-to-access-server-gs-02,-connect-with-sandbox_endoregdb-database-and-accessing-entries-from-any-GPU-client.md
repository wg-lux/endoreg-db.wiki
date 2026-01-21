# How to Access the gs-02 Sandbox Database from Any Machine

This document describes a single, end-to-end procedure to:

1. Access gs-02
2. Connect securely to the server PostgreSQL database
3. Inspect `VideoFile` entries
4. Optionally use PostgreSQL CLI (`psql`) or Django ORM

---

## Preconditions (must be true)

From your local machine:

- You have SSH access to `gs-02` (e.g. `admin@gs-02`).
- You have the database password (the content of `/etc/secrets/vault/SCRT_local_password_maintenance_password`).
- You have either:
  - `psql` installed, or
  - the Django project checked out locally.

---

## Architecture reminder

```
Local Machine
│
│  SSH tunnel
│  127.0.0.1:15432 → gs-02:127.0.0.1:5432
│
▼
gs-02 (PostgreSQL: endoreg_sandbox)
```

Postgres is never exposed externally — the SSH tunnel is mandatory.

---

## STEP 1 — Create an SSH tunnel (local machine)

Run locally:

```bash
ssh -N -L 15432:127.0.0.1:5432 admin@gs-02
```

- Keeps a terminal “stuck” (expected). Keep it open while working.
- Verify (optional):

```bash
ss -lntp | grep 15432
# Expect: LISTEN 127.0.0.1:15432 ssh
```

---

## STEP 2 — Option A: Use psql (quick inspections)

In a new terminal on your machine:

```bash
psql "host=127.0.0.1 port=15432 dbname=endoreg_sandbox user=endoreg_sandbox_user"
# Enter the password when prompted (the secret text from the file)
```

List VideoFile rows:

```sql
SELECT id, original_file_name, frame_dir, uploaded_at
FROM endoreg_db_videofile
ORDER BY id;
```

Count rows:

```sql
SELECT COUNT(*) FROM endoreg_db_videofile;
```

Exit:

```sql
\q
```

---

## STEP 3 — Option B: Use Django ORM (recommended for developers)

1. Clone or copy the repo locally:

```bash
git clone <repo-url>
cd endoreg-db
```

2. Create `.env.sandbox` (local path to secret file):

```env
DJANGO_SETTINGS_MODULE=endoreg_db.config.settings.dev

DEV_DB_ENGINE=django.db.backends.postgresql
DEV_DB_HOST=127.0.0.1
DEV_DB_PORT=15432
DEV_DB_NAME=endoreg_sandbox
DEV_DB_USER=endoreg_sandbox_user

DEV_DB_PASSWORD=
DEV_DB_PASSWORD_FILE=/path/to/local/password_file.txt
```

- The password file must contain only the password and be readable by your user.
- Leave `DEV_DB_PASSWORD` empty so DEV reads the file.

3. Load environment:

```bash
set -a; source .env.sandbox; set +a
unset DEV_DB_PASSWORD


# alternatively

# clean any wrong leftovers
unset DJANGO_SETTINGS_MODULE
unset DEV_DB_ENGINE DEV_DB_HOST DEV_DB_PORT DEV_DB_NAME DEV_DB_USER DEV_DB_PASSWORD DEV_DB_PASSWORD_FILE

# load sandbox env
set -a
source .env.sandbox
set +a

# safety: ensure file-based password is used
unset DEV_DB_PASSWORD


```

4. Verify connection points to the sandbox DB:

```bash
python manage.py shell -c "from django.db import connection; print(connection.settings_dict)"
```

Expected fragments:

```
'ENGINE': 'django.db.backends.postgresql'
'PORT': '15432'
'NAME': 'endoreg_sandbox'
```

If you see `sqlite3`, stop and fix `.env.sandbox`.

5. Open Django shell:

```bash
python manage.py shell
```

6. Inspect `VideoFile` entries:

```python
from endoreg_db.models import VideoFile
from pprint import pprint

pprint(list(VideoFile.objects.values(
    "id", "original_file_name", "frame_dir", "uploaded_at"
)))
print("Count:", VideoFile.objects.count())
# Example: fetch specific record
# vf = VideoFile.objects.get(id=1)
# print(vf)
```

---

## STEP 4 — Safety rules (read before writing)

Golden rule: Anything done while connected to port `15432` affects the server DB (creates, updates, deletes, migrations).

Always verify before making changes:

```bash
python manage.py shell -c \
"from django.db import connection; print(connection.settings_dict['ENGINE'], connection.settings_dict['NAME'], connection.settings_dict['PORT'])"
```

Proceed only if output is:

```
postgresql endoreg_sandbox 15432
```

---

## Quick checklist

- [ ] SSH tunnel is running and open.
- [ ] `.env.sandbox` uses `DEV_DB_PASSWORD_FILE` pointing to the secret file.
- [ ] Verified connection settings point to the sandbox DB.
- [ ] Avoid write operations unless intended.

---

## Notes

- This workflow is opt-in and non-invasive for other developers.
- Use secure permissions for local secret files.
- If you need, create a helper script to start the tunnel and source `.env.sandbox` (ask your admin/devops).

# Example

- ssh gs-02
- sudo -u postgres psql
- \c endoreg_sandbox
- Database size
  ```sql
  SELECT
    pg_size_pretty(pg_database_size('endoreg_sandbox')) AS database_size;

  ```

- See size of EACH table
  ```sql
  SELECT
    relname AS table_name,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size
  FROM pg_catalog.pg_statio_user_tables
  ORDER BY pg_total_relation_size(relid) DESC;
  ```

- VideoFile - first 10 rows
   endoreg_sandbox        | endoreg_sandbox_user | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |            |           | 
 endoreg_sandbox_backup | postgres             | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |            |           | 

```
  SELECT id, video_id, frame_number, relative_path, old_examination_id
  FROM endoreg_db_frame
  ORDER BY frame_number
  LIMIT 10;
  ```

- ImageClassificationAnnotation - first 10 rows

  ```
  SELECT id, frame_id, label_id, value, annotator
  FROM endoreg_db_imageclassificationannotation
  ORDER BY id
  LIMIT 10;
  ```

- AIDataSet - first 10 rows
  
  ```
  SELECT id, name, dataset_type, ai_model_type, is_active
  FROM endoreg_db_aidataset;
  ```

- Big Query
  - This query lists every frame file with its exact disk path that has a positive annotation (value = true) for any label belonging to labelset version 2, grouped by label and ordered by video and frame number.  
```sql
SELECT
    l.id    AS label_id,
    l.name  AS label_name,
    f.id    AS frame_id,
    v.id    AS video_id,
    v.frame_dir || '/' || f.relative_path AS full_frame_path,
    f.frame_number
FROM endoreg_db_frame f
JOIN endoreg_db_videofile v
    ON v.id = f.video_id
JOIN endoreg_db_imageclassificationannotation a
    ON a.frame_id = f.id
JOIN endoreg_db_label l
    ON l.id = a.label_id
JOIN endoreg_db_labelset_labels lsl
    ON lsl.label_id = l.id
JOIN endoreg_db_labelset ls
    ON ls.id = lsl.labelset_id
WHERE ls.version = 2
  AND a.value = true
ORDER BY l.id, v.id, f.frame_number;

```
- Check the PostgreSQL data directory : access gs-02

 ```sql
sudo -u postgres psql -c "SHOW data_directory;"

 ```

- Each databse has unique OId, connect to databse
  
```sql
SELECT datname, oid
FROM pg_database
WHERE datname = 'endoreg_sandbox';


```

- See who is connected to the databse

```sql

SELECT pid, usename, application_name, client_addr, state
FROM pg_stat_activity
WHERE datname = 'endoreg_sandbox';

output:
   pid   | usename  | application_name | client_addr | state 
---------+----------+------------------+-------------+-------
 2363479 | postgres | psql             |             | idle
 2080108 | postgres | psql             |             | idle
 2505526 | postgres | psql             |             | idle
 1219037 | postgres | psql             |             | idle
 1221611 | postgres | psql             |             | idle
 1224519 | postgres | psql             |             | idle
 1246878 | postgres | psql             |             | idle

```

- Terminate ALL connections to the sandbox DB

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'endoreg_sandbox'
  AND pid <> pg_backend_pid();

```

- Make a copy of databse

```sql
CREATE DATABASE endoreg_sandbox_backup
WITH TEMPLATE endoreg_sandbox;

```

- keep the data only for the current database connection, it write sin memory so it too fast

```sql
after connecting with database run
SET synchronous_commit = OFF;

It is a session variable

PostgreSQL just updates an in-memory flag

No disk I/O

No reload

No restart

```
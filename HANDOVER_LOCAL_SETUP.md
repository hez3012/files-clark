# Local Replication Runbook — FRRS + SyllabiHub (exact copy)

**Send this file together with the archives listed in §1.**
It is written so a classmate (or an AI agent on their PC) can rebuild the exact same two-app local setup: same databases, same data, same files, same ports, same sessions/cookies.

---

## 0. The one rule

Both projects must run **at the same time**, on the **same host name**, on these ports:

| App | URL | Folder | Port |
|---|---|---|---|
| FRRS (identity + official records) | `http://localhost:8000` | `FRRS/` | **8000** |
| SyllabiHub (faculty workspace) | `http://localhost:8001` | `SyllabiHub/` | **8001** |

- Always use **`localhost`**, never `127.0.0.1`, in the browser and in the `.env` files.
- The login handoff goes SyllabiHub → FRRS → back to SyllabiHub, so if either app is stopped, login will fail.

---

## 1. Files you received (manifest)

| File | What it is | Where it goes |
|---|---|---|
| `frrs_staging_copy.sql` | Full FRRS database dump (49 tables, ~20,484 rows, ~7.2 MB) | imported into MySQL |
| `syllabihub_fresh.sql` | Full SyllabiHub database dump (24 tables, ~446 rows, ~0.8 MB) | imported into MySQL |
| `FRRS.env` | Renamed copy of `FRRS/.env` (local secrets, exact `APP_KEY`) | rename to `FRRS/.env` |
| `SyllabiHub.env` | Renamed copy of `SyllabiHub/.env` (local secrets, exact `APP_KEY`) | rename to `SyllabiHub/.env` |
| `frrs-storage.zip` | `FRRS/storage/app` (includes `public/syllabi/*.docx`) | extract into `FRRS/storage/` |
| `syllabihub-storage.zip` | `SyllabiHub/storage/app` (private: `syllabus-published/`, `syllabus-submissions/`, `templates/`, ~7.1 MB) | extract into `SyllabiHub/storage/` |
| `syllabihub-poc.zip` | `SyllabiHub/public/poc` (the built Umo editor, ~3.8 MB) — **not on GitHub** | extract into `SyllabiHub/public/` |
| `frrs-public-build.zip` *(optional)* | `FRRS/public/build` (compiled frontend) | extract into `FRRS/public/` |
| `syllabihub-public-build.zip` *(optional)* | `SyllabiHub/public/build` (compiled CSS/JS) | extract into `SyllabiHub/public/` |
| `HANDOVER_LOCAL_SETUP.md` | This runbook | — |
| `frrs-source.zip` | FRRS working code (branch `syllabihub-integration`), without `vendor/`, `node_modules/`, `.env`, storage, build | extract into the parent folder so `FRRS/` appears |
| `syllabihub-source.zip` | SyllabiHub working code (branch `fresh-rebuild`), without `vendor/`, `node_modules/`, `.env`, storage, builds, reference docs | extract into the parent folder so `SyllabiHub/` appears |
| `php.ini.reference` *(optional)* | Copy of the source machine's `C:\PHP\php.ini`, for comparison only | do **not** replace their `php.ini`; copy the lines in §2.1 |

The two zips marked *optional* are only needed if the classmate cannot build the frontend. Otherwise `npm run build` recreates them.

Repos:

- FRRS: `https://github.com/hez3012/FRRS.git` — branch **`syllabihub-integration`**
- SyllabiHub: `https://github.com/hez3012/SyllabiHub.git` — branch **`fresh-rebuild`**

> **If cloning fails:** the FRRS GitHub repository is a **private fork** owned by the FRRS owner, so it may not be cloneable from another account. The same may apply to the SyllabiHub repo. In that case use the provided **`frrs-source.zip`** and **`syllabihub-source.zip`** instead of `git clone` (see §4 and §5). They contain the exact working code, minus `vendor/`, `node_modules/`, `.env`, runtime storage and builds — all of which are provided separately or recreated by `composer install` / `npm ci`.

---

## 2. Prerequisites

| Tool | Version | Notes |
|---|---|---|
| PHP | **8.3 or newer** (source machine runs **8.5.12**) | needed by SyllabiHub (Laravel 13); FRRS also runs on it. Must be on `PATH` (`php -v`) |
| Composer | 2.x | `composer -V` |
| Node.js | **22 LTS** (or 20.19+) | Vite 7 requires it. `node -v`, `npm -v` |
| MySQL | 8.x standalone | must be running before anything else |
| Git | any recent | to clone both repos |

### 2.1 PHP configuration (`php.ini`)

The source machine uses a **standalone PHP 8.5.12** with `C:\PHP\php.ini` (the classmate's path will differ — find it with `php --ini`).

Required `php.ini` lines (uncomment/add, then restart every `php artisan serve` terminal):

```ini
extension_dir = "C:\PHP\ext"      ; must point at the real ext folder

extension=curl
extension=fileinfo
extension=gd
extension=intl
extension=mbstring
extension=openssl
extension=pdo_mysql
extension=zip
```

Tuned values used on the source machine:

```ini
memory_limit          = 256M
upload_max_filesize   = 100M
post_max_size         = 105M
max_input_time        = 60
max_execution_time    = 30
error_reporting       = E_ALL
display_errors        = On
variables_order       = "GPCS"
file_uploads          = On
allow_url_fopen       = On
default_socket_timeout = 60
date.timezone         = Asia/Manila
```

Notes:

- `pdo_sqlite` is **intentionally not enabled**. It is only needed by the FRRS automated test suite; both applications run without it.
- OPcache is enabled for the web server, disabled for CLI (`opcache.enable_cli=0`). This is optional.
- After editing `php.ini`, close and restart both `php artisan serve` terminals.
- Verify:

```bat
php -v
php -m
php -r "echo ini_get('upload_max_filesize').' / '.ini_get('post_max_size').' / '.ini_get('date.timezone');"
```

Expected modules include: `curl`, `fileinfo`, `gd`, `intl`, `mbstring`, `openssl`, `pdo_mysql`, `zip`.
`bcmath`, `dom`, `xml`, `tokenizer`, `json` and `ctype` are built into the standard Windows PHP build; if your build lacks any of them, enable them in `php.ini` too.

> Windows note: if `php`, `composer`, `mysql` are not on `PATH`, use their full paths (e.g. `C:\php\php.exe`) in every command below.

---

## 3. MySQL: databases, users, data

Start MySQL, then open a MySQL console as root:

```sql
CREATE DATABASE frrs_staging_copy CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE syllabihub_fresh CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Create **one dedicated account per app** (use the exact passwords found in the two `.env` files — `DB_PASSWORD`). Create the user for **both** host forms so TCP and socket connections both work:

```sql
CREATE USER 'frrs_local_user'@'127.0.0.1' IDENTIFIED BY '<FRRS DB_PASSWORD from FRRS.env>';
CREATE USER 'frrs_local_user'@'localhost' IDENTIFIED BY '<FRRS DB_PASSWORD from FRRS.env>';
GRANT ALL PRIVILEGES ON frrs_staging_copy.* TO 'frrs_local_user'@'127.0.0.1';
GRANT ALL PRIVILEGES ON frrs_staging_copy.* TO 'frrs_local_user'@'localhost';

CREATE USER 'syllabihub_fresh'@'127.0.0.1' IDENTIFIED BY '<SyllabiHub DB_PASSWORD from SyllabiHub.env>';
CREATE USER 'syllabihub_fresh'@'localhost' IDENTIFIED BY '<SyllabiHub DB_PASSWORD from SyllabiHub.env>';
GRANT ALL PRIVILEGES ON syllabihub_fresh.* TO 'syllabihub_fresh'@'127.0.0.1';
GRANT ALL PRIVILEGES ON syllabihub_fresh.* TO 'syllabihub_fresh'@'localhost';

FLUSH PRIVILEGES;
```

Import the dumps (from the folder that contains the `.sql` files):

```bat
mysql -u root -p frrs_staging_copy < frrs_staging_copy.sql
mysql -u root -p syllabihub_fresh < syllabihub_fresh.sql
```

Verify:

```sql
USE frrs_staging_copy;  SELECT COUNT(*) AS tables_count FROM information_schema.tables WHERE table_schema = 'frrs_staging_copy';
USE syllabihub_fresh;   SELECT COUNT(*) AS tables_count FROM information_schema.tables WHERE table_schema = 'syllabihub_fresh';
```

Expected: **49** tables for FRRS, **24** tables for SyllabiHub.

Optional clean-up of stale sessions imported from the other machine:

```sql
USE frrs_staging_copy;  TRUNCATE TABLE sessions;
USE syllabihub_fresh;   TRUNCATE TABLE sessions;
```

---

## 4. FRRS setup

```bat
git clone https://github.com/hez3012/FRRS.git
cd FRRS
git checkout syllabihub-integration
```

**If the repository is not accessible** (private fork), restore the code instead:

```bat
:: from the folder that contains frrs-source.zip
tar -xf frrs-source.zip
cd FRRS
```

Then, in both cases:

```bat
composer install
```

1. Put `FRRS.env` in place as `.env` (rename it). **Do not run `php artisan key:generate`** — the supplied `APP_KEY` must stay, because the database contains encrypted values tied to it.
2. Extract `frrs-storage.zip` so that `FRRS/storage/app/public/syllabi/…` exists.
3. Link storage:

```bat
php artisan storage:link
php artisan optimize:clear
```

4. Build the frontend (or extract `frrs-public-build.zip` into `public/`):

```bat
npm ci
npm run build
```

5. Confirm the database matches the code **without changing data**:

```bat
php artisan migrate:status
```

Every migration must show **Ran**. If any shows *Pending*, **stop** — do not run `migrate`, `migrate:fresh`, `db:seed`, or `db:wipe`; the imported dump is the source of truth.

6. Serve on port 8000 (terminal 1):

```bat
php artisan serve --host=localhost --port=8000
```

---

## 5. SyllabiHub setup

```bat
git clone https://github.com/hez3012/SyllabiHub.git
cd SyllabiHub
git checkout fresh-rebuild
```

**If the repository is not accessible**, restore the code instead:

```bat
:: from the folder that contains syllabihub-source.zip
tar -xf syllabihub-source.zip
cd SyllabiHub
```

Then, in both cases:

```bat
composer install
```

1. Put `SyllabiHub.env` in place as `.env` (rename it). Again, **keep the supplied `APP_KEY`**.
2. Extract `syllabihub-storage.zip` so these exist:
   - `storage/app/private/syllabus-submissions/…`
   - `storage/app/private/syllabus-published/…`
   - `storage/app/private/templates/…`
3. Extract `syllabihub-poc.zip` so that `public/poc/umo-app/index.html` exists. This folder is **not on GitHub**; without it the workspace editor shows a blank frame.
4. Link storage and clear caches:

```bat
php artisan storage:link
php artisan optimize:clear
```

5. Build (or extract `syllabihub-public-build.zip` into `public/`):

```bat
npm ci
npm run build
npm run build:editor
```

> `build:editor` runs `npm ci` inside `poc/umo` and needs internet the first time. If it fails, restoring `syllabihub-poc.zip` is enough.

6. Confirm migrations:

```bat
php artisan migrate:status
```

All must show **Ran**. Do not run seeders or fresh migrations.

7. Serve on port 8001 (terminal 2, keep FRRS running):

```bat
php artisan serve --host=localhost --port=8001
```

---

## 6. Run both projects (required)

Open **two terminals** and leave both running:

| Terminal | Command | URL |
|---|---|---|
| 1 | `cd FRRS && php artisan serve --host=localhost --port=8000` | http://localhost:8000 |
| 2 | `cd SyllabiHub && php artisan serve --host=localhost --port=8001` | http://localhost:8001 |

If one is stopped: login handoff fails, the FRRS sidebar button does not work, and SyllabiHub rejects the session.

---

## 7. Sessions and cookies (important)

| Setting | FRRS | SyllabiHub |
|---|---|---|
| `APP_NAME` | `FRRS` | `SyllabiHub` |
| Session driver | `database` | `database` |
| Cookie name | `frrs-session` (derived from `APP_NAME`) | `SYLLABIHUB_SESSION` |
| `SESSION_DOMAIN` | `null` | `null` |
| `SESSION_PATH` | `/` | `/` |
| `SESSION_ENCRYPT` | `false` | `false` |

Rules:

- Both apps share the same browser host (`localhost`), so **the two cookie names must stay different**. They are — do not rename them.
- Keep `APP_NAME` exactly `FRRS`; changing it changes the FRRS cookie name.
- Never mix `localhost` and `127.0.0.1` between the browser and the `.env` files. A mismatch creates two different cookie jars and the handoff will loop or return 419.
- `APP_KEY` must be identical to the one in the supplied `.env`. A regenerated key breaks encrypted session payloads and the handoff tokens.
- If the browser was used for an older copy of these apps, clear cookies for `localhost` (or use a fresh browser profile) before the first test.

---

## 8. Integration secrets that must match across the two `.env` files

| SyllabiHub `.env` | FRRS `.env` | Meaning |
|---|---|---|
| `FRRS_BASE_URL` = `http://localhost:8000` | `APP_URL` = `http://localhost:8000` | FRRS address |
| `FRRS_ISSUER` = `http://localhost:8000` | `SYLLABIHUB_ISSUER` / FRRS issuer config | token issuer |
| `FRRS_CLIENT_ID` = `syllabihub-local` | `SYLLABIHUB_CLIENT_ID` = `syllabihub-local` | OAuth client id |
| `FRRS_CLIENT_SECRET` | `SYLLABIHUB_CLIENT_SECRET` | must be the same value |
| `FRRS_REVOCATION_SECRET` | `SYLLABIHUB_REVOCATION_SECRET` | must be the same value |
| `FRRS_REDIRECT` = `http://localhost:8001/auth/frrs/callback` | allowed redirect on FRRS | callback URL |
| `FRRS_INTEGRATION_ENABLED=true` | `SYLLABIHUB_ENABLED=true` | enables the handoff |

If any pair differs, login fails with a redirect loop or "could not verify the FRRS session".

`OPENAI_API_KEY` and `FLSS_*` are not needed for local testing; they can stay as supplied or be blanked. Keep `MAIL_MAILER=log`.

---

## 9. Acceptance checklist

Run through this after both servers are up:

- [ ] `http://localhost:8001` loads the SyllabiHub home page with the logo.
- [ ] `Login Locally via FRRS` → FRRS login page on port 8000 (same tab).
- [ ] Log in with an account that exists in `frrs_staging_copy`, choose a role, and you return to SyllabiHub on port 8001.
- [ ] `Switch role` changes the sidebar; Faculty/Director/Admin/Super Admin each see their own modules.
- [ ] Workspace editor opens with the Umo ribbon (not a blank frame).
- [ ] Revisions list shows the same revisions as the source machine.
- [ ] Director can approve/return; after approval the syllabus appears in `/public`.
- [ ] `/public` → **Read** shows the PDF preview, **PDF** downloads/opens, DOCX works.
- [ ] Audit Trail shows the same events (search + date filters work).
- [ ] Uploaded/official files load (no 404 under `/storage/...`).
- [ ] Database spot-check: `syllabihub_fresh.syllabus_workspaces` and `syllabus_workspace_revisions` counts equal the source machine; FRRS `users` and course tables equal the source.

Exact reference counts from the source machine:

| Database | Tables | Approx. rows | Size |
|---|---|---|---|
| `frrs_staging_copy` | 49 | ~20,484 | 7.2 MB |
| `syllabihub_fresh` | 24 | ~446 | 0.8 MB |

---

## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `419 Page Expired` on login/callback | Host mismatch (`localhost` vs `127.0.0.1`), stale cookies, or `APP_KEY` changed. Clear cookies, check both `.env`, run `php artisan optimize:clear`. |
| Login bounces back to the home page | `FRRS_CLIENT_SECRET` ≠ `SYLLABIHUB_CLIENT_SECRET`, or revocation secrets differ. |
| FRRS button in SyllabiHub does nothing | FRRS not running on 8000, or `SYLLABIHUB_ENABLED=false`. |
| Editor frame is blank | `public/poc` missing (gitignored). Restore `syllabihub-poc.zip` or run `npm run build:editor`. |
| Pages unstyled | `public/build` missing. Run `npm run build`. |
| PDF/DOCX 404 in public catalogue | `php artisan storage:link` not run, or `storage/app/private/syllabus-published/` not restored. |
| `SQLSTATE[HY000] [2054]` auth plugin error | MySQL 8 default auth. Run `ALTER USER 'frrs_local_user'@'127.0.0.1' IDENTIFIED WITH caching_sha2_password BY '<password>';` (or `mysql_native_password` for older clients). |
| `could not find driver` / missing `ext-*` | A PHP extension is off. `php -m`, enable it in `php.ini` (§2.1), then restart both `php artisan serve` terminals. |
| Large upload rejected (`The file failed to upload`) | Raise `upload_max_filesize` / `post_max_size` in `php.ini` and restart PHP. |
| `Target class […] does not exist` | `composer dump-autoload`. |
| Port already in use | `netstat -ano | findstr :8000` (or `:8001`), stop the conflicting process. Do not change the ports — the integration is hard-wired to 8000/8001. |
| Wrong times in activity logs | SyllabiHub: `APP_TIMEZONE=Asia/Manila`. |
| `php`/`composer` not recognised | Add the standalone PHP folder to `PATH`, reopen the terminal. |

---

## 11. Security rules for the handover

- The two `.env` files and the two `.sql` dumps contain local credentials and personal test data. Send them privately (private archive / direct transfer), never through a public repo or group chat.
- Never commit `.env`, `*.sql`, `storage/app/private/*`, `public/poc`, `public/build`, `vendor`, or `node_modules`.
- These are **local staging** credentials only. If the same values were ever used elsewhere, rotate them.
- The FRRS source code belongs to the FRRS owner. The `frrs-source.zip` is shared only for this approved academic handover — do not publish it or push it to a new public repository.
- After the setup works, the classmate can change the local DB passwords and update only `DB_PASSWORD` in both `.env` files.

---

## 12. Copy-paste prompt for an AI agent on the classmate's PC

> You are setting up two Laravel applications on this Windows machine from a provided handover folder: **FRRS** (port 8000) and **SyllabiHub** (port 8001). Standalone PHP, Composer, Node.js, npm, MySQL and Git are already installed; they may not be on `PATH`.
>
> Steps:
> 0. Confirm `php -v` is 8.3 or newer and `php -m` lists `curl`, `fileinfo`, `gd`, `intl`, `mbstring`, `openssl`, `pdo_mysql`, `zip`. Enable any missing one in `php.ini`, and set `upload_max_filesize=100M`, `post_max_size=105M`, `max_input_time=60`, `date.timezone=Asia/Manila` (full block in §2.1). Restart PHP after edits.
> 1. Start MySQL. Create databases `frrs_staging_copy` and `syllabihub_fresh` with `utf8mb4_unicode_ci`.
> 2. Create MySQL users `frrs_local_user` and `syllabihub_fresh` at hosts `127.0.0.1` and `localhost`, using the exact passwords in `FRRS.env` and `SyllabiHub.env`, granting each user access only to its own database.
> 3. Import `frrs_staging_copy.sql` and `syllabihub_fresh.sql`.
> 4. Get the code: clone `https://github.com/hez3012/FRRS.git` (branch `syllabihub-integration`) and `https://github.com/hez3012/SyllabiHub.git` (branch `fresh-rebuild`). If a repository is not accessible, extract `frrs-source.zip` / `syllabihub-source.zip` instead (each archive contains the `FRRS/` or `SyllabiHub/` folder). Run `composer install` in both.
> 5. Place `FRRS.env` as `FRRS/.env` and `SyllabiHub.env` as `SyllabiHub/.env`. Do **not** regenerate `APP_KEY`. Never run `migrate:fresh`, `db:wipe` or seeders.
> 6. Extract `frrs-storage.zip` into `FRRS/storage/`, `syllabihub-storage.zip` into `SyllabiHub/storage/`, and `syllabihub-poc.zip` into `SyllabiHub/public/`.
> 7. In both projects run `php artisan storage:link`, `php artisan optimize:clear`, `php artisan migrate:status` (everything must be Ran).
> 8. Build frontends: FRRS `npm ci && npm run build`; SyllabiHub `npm ci && npm run build` and `npm run build:editor` (or restore the optional build zips).
> 9. Run both servers at the same time: `php artisan serve --host=localhost --port=8000` for FRRS and `php artisan serve --host=localhost --port=8001` for SyllabiHub.
> 10. Verify: SyllabiHub home loads; `Login Locally via FRRS` returns to SyllabiHub; role switch works; workspace editor shows the Umo ribbon; `/public` PDF and DOCX open; audit trail lists events; database table counts match (FRRS 49 tables, SyllabiHub 24 tables).
>
> Use only `localhost` (never `127.0.0.1`) in the browser and in both `.env` files. Keep cookie names distinct (`frrs-session` and `SYLLABIHUB_SESSION`) and keep both `APP_KEY`s exactly as supplied. Report any step that fails instead of deleting or re-seeding data.

---

## 13. How to produce the archives (sender side, PowerShell)

```powershell
# 1. Database dumps (adjust the mysqldump path if needed)
mysqldump -u root -p --single-transaction --routines --triggers --default-character-set=utf8mb4 frrs_staging_copy > frrs_staging_copy.sql
mysqldump -u root -p --single-transaction --routines --triggers --default-character-set=utf8mb4 syllabihub_fresh  > syllabihub_fresh.sql

# 2. Environment files (rename so they survive email/zip filters)
Copy-Item FRRS\.env        FRRS.env
Copy-Item SyllabiHub\.env  SyllabiHub.env

# 3. Storage + editor build
Compress-Archive -Path FRRS\storage\app            -DestinationPath frrs-storage.zip -Force
Compress-Archive -Path SyllabiHub\storage\app      -DestinationPath syllabihub-storage.zip -Force
Compress-Archive -Path SyllabiHub\public\poc         -DestinationPath syllabihub-poc.zip -Force

# 4. Optional compiled frontends
Compress-Archive -Path FRRS\public\build             -DestinationPath frrs-public-build.zip -Force
Compress-Archive -Path SyllabiHub\public\build       -DestinationPath syllabihub-public-build.zip -Force

# 5. PHP configuration reference (compare only — do not replace their file)
Copy-Item C:\PHP\php.ini php.ini.reference
```

Do **not** include `vendor`, `node_modules`, `storage/logs`, `storage/framework`, or any `.sql` inside the Git repositories.

---

*End of runbook.*

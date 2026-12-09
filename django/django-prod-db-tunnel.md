---
created: 2026-12-09
tags:
  - django
  - postgres
  - ssh-tunnel
  - environment
  - docker
  - dev-workflow
type: resource
status: active
source: templates://django/django-prod-db-tunnel.md
version: 2026-12-09+755edf9
---

# Prod Database from Local (SSH Tunnel)

How a local Django checkout reaches the **real production database** without
publishing a single port, and how the same `manage.py` command switches between
prod and dev by editing one line of `.env`.

This guide assumes the Coolify DB tunnel skill
(`~/.agents/skills/coolify-db-tunnel/scripts/db-connect`) is installed, plus
[Local Development & Subdomain Setup](./django-local-subdomain-setup.md) for
portless/`dev.sh` and [Project Setup](./django-project-setup.md) for the
`.env` conventions.

Also needed on the machine: `tmux`, `portless` with its proxy running and CA
trusted, and ssh access to the VPS tailnet host.

---

## 1. The model: two independent layers

Almost every failure in this area comes from mixing these up.

| Layer | Question | Mechanism |
|-------|----------|-----------|
| **1. Which values Django gets** | `ENV=prod` → `.env.prod` | `python-dotenv` chain in `settings.py`, plus a gitignored machine-local file |
| **2. How the packet reaches Postgres** | `127.0.0.1:90xx` | SSH tunnel opened by `db-connect` (or by the `dev.sh` runner) |

`ENV=prod` alone configures **layer 1 only**. If the DB port is not published,
the connection then blocks until the TCP timeout — the classic "Django hangs on
migrate" symptom. Both layers are one small file/script; neither is magic.

---

## 2. Why the public database ports no longer work

Older `.env.prod` files point at `<vps-public-ip>:90xx`. Those ports stopped
being valid when the VPS database ports were hardened:

- the 90xx database ports were **unpublished** (Coolify `ports_mappings=null`,
  `is_public=false`) on **2026-10-25**;
- the Hetzner firewall rule covering `9000–9099` was **removed** on **2026-11-06**.

From the laptop the packet is now dropped, so pg/psycopg2 waits for the kernel
timeout. Three distinct symptoms, three distinct causes:

| Symptom | Cause |
|---------|-------|
| `connection to server at "<vps-public-ip>" failed: Connection timed out` | wrong host: the public port is closed. Nothing listens. |
| `connection to server at "127.0.0.1" … failed: Connection refused` | right host, **tunnel is down** |
| `FATAL: password authentication failed` | tunnel fine, credentials drifted from the container |
| `FATAL: database "postgres" does not exist` / wrong data | `--db` not specified on a multi-database container |

`Ctrl+C` looks dead during the timeout because libpq's connect is a blocking C
call: the signal is delivered but the Python handler only runs when the call
returns. `kill -9` is the only way out.

---

## 3. Layer 1 — the environment chain

### 3.1 `.env` is a pure selector

```env
ENV=prod
```

Nothing else. `.env.{ENV}` holds the values, `.env.{ENV}.local` overrides them
on this machine.

### 3.2 The three files

| File | Tracked | Purpose |
|------|---------|---------|
| `.env` | no | selector only (`ENV=prod` / `ENV=dev`) |
| `.env.prod` | no | deploy defaults; safe placeholders for the container (`DB_HOST=db.example.com`) |
| `.env.dev` | no * | local defaults (`DB_HOST=localhost`, sqlite or local Postgres) |
| `.env.prod.local` | no | **machine-local**: loopback DB host/port + tunnel container + portless host |
| `.env.dev.local` | no | optional same idea for dev |

\* Some repos track `.env.dev`; this guide keeps it ignored and ships
`.env.dev.example` instead. Either way, `.local` files are **never** committed
(`.gitignore` → `.env*`, with `!*.example` exceptions).

### 3.3 Settings: the last line is the whole trick

```python
load_dotenv()                                                        # .env
ENV = os.getenv("ENV", "dev")
load_dotenv(os.path.join(BASE_DIR, f".env.{ENV}"))                   # .env.prod / .env.dev
load_dotenv(os.path.join(BASE_DIR, f".env.{ENV}.local"), override=True)  # machine-local, wins
```

Two `python-dotenv` facts make this exact shape necessary:

1. `load_dotenv()` defaults to **`override=False`**: an existing variable in
   `os.environ` is never replaced.
2. With several calls, **the first writer wins**. A later `load_dotenv(...)`
   without `override=True` is silently ignored — that is why appending
   `.env.prod.local` with the default silently does nothing.

Resulting precedence:

```text
.env.{ENV}.local          (override=True, always wins)   ← tunnel + local host
shell / container env     (beats the non-local files)
.env.{ENV}                (.env.prod / .env.dev)
.env                      (selector only)
```

Consequences worth internalizing:

- **Any** `manage.py` command gets the prod tunnel endpoint, with no wrapper.
- In the container the file is absent — `.env*` is untracked in a git build and
  excluded by `.dockerignore` — so Coolify's runtime `DB_*` still beat
  `.env.prod` (that load uses `override=False`) and production is untouched.
- Exported shell variables cannot override the local file. The file is the
  source of truth; do not mix the two mental models.

### 3.4 The machine-local file

`.env.prod.local` (gitignored):

```env
DB_HOST=127.0.0.1
DB_PORT=9001
DB_TUNNEL_CONTAINER=<coolify-container-id-or-name>
DB_TUNNEL_DB=<database-name>

# optional: only when the app is served through portless
HOST=https://<project>.localhost
ALLOWED_HOSTS=<project>.localhost,127.0.0.1,localhost
CSRF_TRUSTED_ORIGINS=https://<project>.localhost
USE_X_FORWARDED_HOST=true
```

Only the host/port (and the portless block) are overridden here; `DB_NAME`,
`DB_USER` and the password still come from `.env.prod`.

`DB_TUNNEL_*` are read only by the runner (section 5); Django ignores them.
Keeping the container and database here means the tracked `dev.sh` stays
generic.

Create it once per machine, per project. Losing it must be loud, never a silent
fallback to the dead public host — the runner checks for it.

### 3.5 Portless: the host settings that make it work

portless terminates TLS on `:443` and proxies to the local `runserver` port. It
rewrites `Host` to `127.0.0.1:<upstream>` and forwards the real domain in
`X-Forwarded-Host`. Django must therefore:

```python
HOST = (os.getenv("PORTLESS_URL", "") or os.getenv("HOST", "")).rstrip("/")
ALLOWED_HOSTS = [h.strip() for h in os.getenv("ALLOWED_HOSTS", "").split(",") if h.strip()]
USE_X_FORWARDED_HOST = os.getenv("USE_X_FORWARDED_HOST", "").strip().lower() == "true"
```

and the CSRF/CORS origins must include that host:

```python
_csrf = (os.getenv("CSRF_TRUSTED_ORIGINS") or "").strip()
CSRF_TRUSTED_ORIGINS = [o.strip().rstrip("/") for o in _csrf.split(",") if o.strip() and _csrf != "None"]

if DEBUG and HOST:
    if HOST not in CSRF_TRUSTED_ORIGINS:
        CSRF_TRUSTED_ORIGINS.append(HOST)
```

Details that save an afternoon:

- `ALLOWED_HOSTS` must be stripped and empty entries dropped: a stray space
  raises `DisallowedHost`, an empty entry is a wildcard trap.
- Without `USE_X_FORWARDED_HOST` and the CSRF origin, every POST (admin login
  included) returns 403 — even though GETs work.
- `PORTLESS_URL` only arrives inside the process portless spawns; the `HOST`
  fallback keeps plain `runserver` working.

### 3.6 Fail fast instead of hanging

```python
elif "postgresql" in (os.environ.get("DB_ENGINE") or ""):
    options = {"connect_timeout": 5}
```

A stale tunnel now fails in seconds with `Connection refused`/timeout instead of
freezing the terminal for minutes. Costs nothing in production.

Two more knobs matter once a tunnel is involved:

- `CONN_MAX_AGE` must stay `0` (or a few seconds). Pooled connections outlive a
  sleeping tunnel; every request then fails until the process restarts.
- `sslmode`: libpq's default `prefer` works through the tunnel (the handshake
  attempt falls back). The tunnel skill suggests `disable` for local use — never
  force it globally if the managed database requires TLS.

---

## 4. Layer 2 — the tunnel

### 4.1 What `db-connect` does

```bash
db-connect up <container> [--db <database>]
```

1. resolves the container in the Coolify Docker inventory;
2. reads the container's own Postgres variables (`POSTGRES_USER`, its password,
   `POSTGRES_DB`) — never Coolify's encrypted store;
3. picks a loopback port in `9000–9099` (`9000` and `9090` skipped by convention);
4. runs `ssh -N -L 127.0.0.1:<port>:<container-ip>:5432 <vps-tailnet-host>`;
5. asserts the listener is loopback-only and kills it otherwise;
6. runs a real query and prints `DATABASE_URL` + credentials.

Nothing is published on the VPS, the tailnet or the internet. The only listener
is `127.0.0.1` on the laptop, and the tunnel dies with the ssh process.

### 4.2 Port selection order

1. `--port N`
2. the `:port` in `DATABASE_URL` / `DB_URL`, or `DB_PORT` / `POSTGRES_PORT` /
   `PGPORT` / `DATABASE_PORT`, read from `.env`, `.env.local`, `.env.dev`,
   `.env.development`
3. the host side of the db `ports:` mapping in `docker-compose*.yml`
4. `DATABASES['default']['PORT']` in `settings*.py`

**Blind spot:** it never reads `.env.prod`. So the port the project expects has
to be pinned in `.env.prod.local` (and in the runner, section 5), not discovered
by the skill. If the expected port is busy the skill walks upward and prints a
`WARN`; then `DB_PORT` must match, or Django dials the wrong port.

### 4.3 One container, several databases

When a container holds more than one database the skill defaults to `postgres`;
pass `--db` explicitly. Verify inside the container if unsure:

```bash
docker exec <container> psql -U "$POSTGRES_USER" -Atc \
  "select datname from pg_database where not datistemplate"
```

### 4.4 Lifecycle

- Re-running `up` for the same container **reattaches** the existing tunnel.
- Laptop sleep/reboot kills it: `status` shows nothing, rerun `up` (or `dev`).
- `down <port|container|project|--all>` closes it.
- Each tunnel is its own ssh process, so closing one never affects another.

Exit codes: `2` no match · `3` ambiguous name · `4` ssh/preflight failed ·
`5` tunnel up but DB/auth failed · `6` port tunneled to another DB · `7`
container stopped / unsupported engine · `8` no free port.

### 4.5 Alternatives, and why not

| Option | Verdict |
|--------|---------|
| **On-demand SSH tunnel** | recommended: loopback-only, ephemeral, no server change |
| `systemd --user` unit keeping the tunnel up | permanent prod listener on the laptop; container IP/credential churn; defeats the safety model |
| `tailscale serve --tcp 9001` on the VPS | no laptop process, but the DB becomes reachable by every tailnet member unless the ACL is restricted, and the container IP changes on redeploy. Server-side change, not part of this pattern |

"Tunnel by tailnet" in practice means the ssh target is the **tailnet** host of
the VPS (with its public IP only as fallback). The DB itself never listens on
the tailnet.

---

## 5. The runner

### 5.1 Contract

```bash
./dev.sh                 # tunnel (if ENV=prod) + portless + tmux + runserver
./dev.sh migrate         # tunnel + `manage.py migrate`, foreground, target printed
./dev.sh shell -c "..."  # any manage.py subcommand
ENV=dev ./dev.sh         # local env (e.g. sqlite), no tunnel
PORT=8001 ./dev.sh       # start the port scan at 8001
```

Rules it enforces:

- reads `ENV` from the shell first, then `.env` (so switching never requires
  editing a file);
- `ENV=prod` → validates `.venv`, `.env.prod.local`, `DB_TUNNEL_*`, then opens
  or reattaches the tunnel;
- **prints the target before starting the server or running any `manage.py`
  command** (`prod DB 127.0.0.1:9001/services via tunnel`) so nobody migrates
  prod by accident;
- arguments → foreground `manage.py`, no tmux/proxy;
- no arguments → server under tmux + portless, dynamic port, attach or
  reattach by session name `<project>_dev`.

### 5.2 Template

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "${BASH_SOURCE[0]}")"

PROJECT=$(basename "$PWD")
SESSION="${PROJECT}_dev"
DB_TUNNEL=~/.agents/skills/coolify-db-tunnel/scripts/db-connect

env_get() { sed -n "s/^[[:space:]]*$2[[:space:]]*=[[:space:]]*//p" "$1" 2>/dev/null | tail -1 | tr -d '\r'; }

ENV_NAME="${ENV:-$(env_get .env ENV)}"
[ -n "$ENV_NAME" ] || { echo "dev.sh: no ENV in .env and none exported" >&2; exit 1; }

PY=.venv/bin/python
[ -x "$PY" ] || PY=venv/bin/python
[ -x "$PY" ] || { echo "dev.sh: no .venv or venv python" >&2; exit 1; }

if [ "$ENV_NAME" = "prod" ]; then
    if [ ! -f .env.prod.local ]; then
        echo "dev.sh: .env.prod.local missing; it must point DB_* at the tunnel:" >&2
        printf '  DB_HOST=127.0.0.1\n  DB_PORT=<port>\n  DB_TUNNEL_CONTAINER=<container>\n  DB_TUNNEL_DB=<database>\n' >&2
        exit 1
    fi
    container=$(env_get .env.prod.local DB_TUNNEL_CONTAINER)
    db_name=$(env_get .env.prod.local DB_TUNNEL_DB)
    db_name=${db_name:-$(env_get .env.prod DB_NAME)}
    db_host=$(env_get .env.prod.local DB_HOST)
    db_port=$(env_get .env.prod.local DB_PORT)
    if [ -z "$container" ] || [ -z "$db_name" ]; then
        echo "dev.sh: DB_TUNNEL_CONTAINER / DB_TUNNEL_DB missing in .env.prod.local" >&2
        exit 1
    fi
    if ! out=$("$DB_TUNNEL" up "$container" --db "$db_name" 2>&1); then
        printf '%s\n' "$out" >&2; echo "dev.sh: could not open the tunnel" >&2; exit 1
    fi
    TARGET="prod DB ${db_host:-127.0.0.1}:${db_port:-9001}/${db_name} via tunnel"
else
    TARGET="${ENV_NAME} DB $(env_get ".env.$ENV_NAME" DB_NAME)"
fi
echo "dev.sh: $TARGET"

[ "$#" -gt 0 ] && exec "$PY" manage.py "$@"

PORT=${PORT:-8000}
while ss -tuln | grep -q ":$PORT "; do PORT=$((PORT + 1)); done

if tmux has-session -t "$SESSION" 2>/dev/null; then exec tmux attach -t "$SESSION"; fi

PORTLESS=$(command -v portless || true)
if [ -n "$PORTLESS" ]; then
    "$PORTLESS" proxy start >/dev/null 2>&1 || true
    if ! ss -tln | grep -q ':443 '; then
        echo "dev.sh: portless is not on :443, URLs will carry a port. One-time:"
        echo '  portless proxy stop && sudo env "PATH=$PATH" portless proxy start && sudo env "PATH=$PATH" portless trust'
    fi
fi

SERVE="$PY manage.py runserver $PORT"
[ -n "$PORTLESS" ] && SERVE="$PORTLESS $PROJECT --app-port $PORT -- $SERVE"

tmux new-session -d -s "$SESSION" -n 'django' -c "$PWD" \
    "printf '%s\n' '$TARGET'; $SERVE; exec bash"
tmux select-window -t "$SESSION:0"
exec tmux attach -t "$SESSION"
```

This mirrors the working script: the `DB_TUNNEL_DB` fallback, the loud
`.env.prod.local` validation and the `:443` warning are all part of it, not
optional extras.

### 5.3 Global shim (optional)

`~/.local/bin/dev` walks up to the nearest `manage.py` and execs its `dev.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
dir=$PWD
while [ "$dir" != "/" ] && [ ! -f "$dir/manage.py" ]; do dir=$(dirname "$dir"); done
[ -f "$dir/manage.py" ] || { echo "dev: no manage.py above $PWD" >&2; exit 1; }
exec "$dir/dev.sh" "$@"
```

Then `dev`, `dev migrate`, `dev shell -c "..."` work from any subdirectory.

---

## 6. File inventory

| File | Tracked | Holds |
|------|---------|-------|
| `project/settings.py` | yes | env chain, host/CSRF, `connect_timeout` |
| `dev.sh` | yes | runner |
| `.dockerignore` | yes | **`.env*`** — mandatory, see section 11 |
| `.env.dev.example`, `.env.prod.example` | yes | key parity, placeholders only |
| `.env`, `.env.prod`, `.env.dev`, `.env.*.local` | no | values, secrets, tunnel endpoint |
| `~/.local/bin/dev` | no | global shim |

---

## 7. Daily workflow

| Moment | Command |
|--------|---------|
| first command of the session | `dev` (opens/reuses the tunnel and serves) |
| server | `dev` (reattaches) |
| Django command | `dev <cmd>`; bare `python manage.py <cmd>` also works while the tunnel is up |
| local data | `ENV=dev dev` |
| stop server | `Ctrl+C` in the pane |
| detach / reattach | `Ctrl+b d` / `dev` |
| kill the session | `tmux kill-session -t <project>_dev` |
| close the tunnel | `db-connect down <port>` (optional; dies on reboot) |

### Bare `manage.py` vs `dev.sh`

| | bare `python manage.py` | `dev.sh <cmd>` |
|---|---|---|
| values correct (layer 1) | yes, thanks to `.env.{ENV}.local` | yes |
| opens the tunnel | **no** | yes |
| prints the DB target | no | yes |
| picks the port / tmux / portless | no | yes |

Bare commands are fine once the tunnel is up; the runner is the safe default.

---

## 8. Replication checklist

1. **Settings** — add the third `load_dotenv(..., override=True)` line, the
   `PORTLESS_URL` host, `USE_X_FORWARDED_HOST`, stripped `ALLOWED_HOSTS`/CSRF and
   `connect_timeout`.
2. **Find the database container** — `db-connect list`; confirm which database
   name it holds; note whether it has more than one.
3. **Choose the port** — the old published port if free, else the next 90xx;
   write it in `.env.prod.local`.
4. **Create `.env.prod.local`** — `DB_*` loopback + `DB_TUNNEL_*` + host/CSRF.
5. **Copy `dev.sh`** — no project values inside; everything comes from the local
   file.
6. **Add `.dockerignore` with `.env*`** — required, not optional (section 11).
7. **Update both `.example` files** — the repo rule is parity: every
   `os.getenv` key exists in `.env.dev.example` and `.env.prod.example`
   ([Project Setup](./django-project-setup.md) §5).
8. **Verify** with section 9 before declaring it done.

---

## 9. Verification checklist

| Check | Expected |
|-------|----------|
| `python manage.py check` | no issues; `HOST` is the portless URL when the local file sets it |
| `python manage.py migrate --check` | connects in ~1 s; exit 1 only if migrations are pending |
| `python manage.py shell -c "...settings_dict..."` | `HOST=127.0.0.1`, `PORT=<tunnel>`, `OPTIONS={'connect_timeout': 5}` |
| tunnel down → same command | `Connection refused` in < 5 s |
| `dev.sh` with tunnel down | reopens it, prints the target, serves |
| `https://<project>.localhost` | 200 (or `:1355` until portless owns 443) |
| admin login POST | works (CSRF + `X-Forwarded-Host`) |
| `ENV=dev` | no tunnel, local DB, same command set |
| `git status` | only tracked files; `git check-ignore .env.prod.local` succeeds |
| `docker build` | no `.env*` inside the image |

---

## 10. Failure matrix

| Symptom | Cause | Fix |
|---------|-------|-----|
| 2-minute timeout | public host, no tunnel | `dev` / `db-connect up`; check `DB_HOST=127.0.0.1` |
| instant `Connection refused` | tunnel down | rerun the runner |
| auth failed | credentials drifted | `db-connect up … --dry-run` shows the live ones |
| wrong/empty data | connected to `postgres` instead of the app DB | pass `--db` |
| port 90xx busy | another project's tunnel | `down <port>` or `--port` + matching `DB_PORT` |
| URL 400/403 | missing `ALLOWED_HOSTS` / CSRF / `USE_X_FORWARDED_HOST` | section 3.5 |
| URL with `:1355` | portless not on 443 | the sudo one-time step |
| stale behavior after sleep | tunnel died, autoreload did not notice | rerun the runner |
| image points at `127.0.0.1` | `.dockerignore` missing | section 11 |

---

## 11. Security rules

1. **No port is ever published** — not on the VPS, not on the tailnet. The
   tunnel binds `127.0.0.1` only.
2. **No credentials in git.** `.env.{ENV}.local`, `.env.prod` and `.env.dev` are
   ignored; only `.example` files with placeholders are committed.
3. **`.dockerignore` must exclude `.env*`.** With an empty `.dockerignore`,
   `COPY . /app/` bakes `.env.prod.local` into the image; the image would then
   point at `127.0.0.1` and the portless host. Coolify builds from git (where
   `.env*` is untracked), so deploys are safe — local `docker build` is not.
4. **`ENV=prod` writes to production.** The runner prints the target for that
   reason. `migrate` through a tunnel is a production change; do it on purpose.
5. Secrets are printed only by `db-connect` (stdout) or by the runner when the
   tunnel fails; never paste them into tickets, notes or commits.

---

## 12. References

- [Project Setup](./django-project-setup.md) — `.env` conventions, `.dockerignore`,
  `override=True` rationale, example-file parity.
- [Local Development & Subdomain Setup](./django-local-subdomain-setup.md) —
  portless + `dev.sh` template, host/CSRF requirements.
- `coolify-db-tunnel` skill — `SKILL.md` (commands, port selection, exit codes,
  safety model) and `scripts/db-connect`.
- Operations log for the DB-port hardening (unpublished `9000–9046`, firewall
  rule removal) lives in the vault, not here.

---

## 13. Worked example — `services`

| Item | Value |
|------|-------|
| Project | `services` (`https://services.localhost`) |
| Container | `<coolify-container>` (id omitted here; project-private) — holds `services` + a test database |
| `--db` | `services` |
| Tunnel port | `9001` |
| Local file | `.env.prod.local` (loopback + `DB_TUNNEL_*` + portless host) |
| Runner | `dev` (no args) / `dev migrate` (foreground) |
| Dev mode | `ENV=dev dev` → sqlite, no tunnel |

Nothing in `dev.sh` or `settings.py` is project-specific, so copying the pattern
to another project is mechanical; the real container and database values live in
that project's `.env.prod.local` and runbook.

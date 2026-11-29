# Publishing ANI

ANI is a Flask app that also serves its own frontend, so it needs a host that can run Python **and keep a database**.
Pick one of the two paths below. Whichever you choose, set these environment variables:

| Variable | Value |
|---|---|
| `ANI_ENV` | `production` |
| `SECRET_KEY` | a long random string: `python -c "import secrets;print(secrets.token_hex(32))"` |
| `COOKIE_SECURE` | `1` (the site must be on HTTPS, which both hosts below give you) |
| `DATABASE_URL` | SQLite file on a persistent disk, or MySQL (see below) |
| `ANTHROPIC_API_KEY` | optional: leave empty and Annie runs in basic mode |

ANI refuses to start in production with the default `SECRET_KEY`, on purpose.

## Path A: PythonAnywhere (free, keeps your SQLite file)

1. Create a free account at pythonanywhere.com, open **Consoles → Bash**.
2. Upload and unzip `ani.zip` (Files tab → Upload), then:
   ```
   cd ~/ani            # the folder that contains manage.py
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   python manage.py init-db
   python manage.py create-admin you@example.com   # asks for a password; skip seed-demo on a real site
   ```
3. **Web tab → Add a new web app → Manual configuration** (pick the same Python version as your venv).
4. On the Web tab set **Virtualenv** to `/home/<you>/ani/.venv`, then open the **WSGI configuration file** and replace its contents with:
   ```python
   import os, sys
   path = "/home/<you>/ani"
   if path not in sys.path: sys.path.insert(0, path)
   os.environ["ANI_ENV"] = "production"
   os.environ["SECRET_KEY"] = "PASTE-YOUR-LONG-RANDOM-KEY"
   os.environ["COOKIE_SECURE"] = "1"
   from run import app as application
   ```
5. Press **Reload**. Your site is at `https://<you>.pythonanywhere.com`.

Free accounts sleep if you do not renew them every few months, and the free tier limits outbound internet (Annie's AI mode needs a paid plan; basic mode works).

## Path B: Render

1. Put the project in a GitHub repository (do not commit `.env` or `ani.db`).
2. On render.com choose **New → Blueprint** and select the repo. `render.yaml` is already included.
3. The blueprint needs a **paid** instance because a persistent disk is required, otherwise SQLite data is wiped on every restart. To stay on a free instance, create a MySQL database elsewhere and set `DATABASE_URL=mysql+pymysql://user:password@host:3306/ani?charset=utf8mb4`, then run `python manage.py init-db` once from the Render shell.
4. After the first deploy, open the Render **Shell** and run `python manage.py create-admin you@example.com`.

## After publishing

- Sign in as the administrator, approve accounts under **Accounts**.
- Do **not** run `seed-demo` on a public site: it creates accounts with a known password.
- Back up the database regularly (the `.db` file for SQLite, `mysqldump` for MySQL).
- Known limits: password-reset links are written to the server log (no email sending yet); the rate limiter is in memory, so it resets on restart and is per worker; MySQL has not been tested live.

# Shree NeRoG

Django project for the Shree NeRoG Physiotherapy Centre website (Sallaghari, Bhaktapur): the AI triage scanner, programmes, treatments, services and booking page.

The page itself (`website/templates/website/index.html`) is the original static design, served as-is through a single Django view.

## Running locally

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/.

## Settings

These are read from environment variables (see `config/settings.py`); sensible dev defaults are used when they're not set:

| Variable | Purpose | Example in production |
|---|---|---|
| `SECRET_KEY` | Django's cryptographic key | a long random string — generate with `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` |
| `DEBUG` | Shows detailed error pages when `True` | `False` |
| `ALLOWED_HOSTS` | Comma-separated domains the site may answer as | `shreenerog.com,www.shreenerog.com` |
| `CSRF_TRUSTED_ORIGINS` | Comma-separated, with `https://` | `https://shreenerog.com,https://www.shreenerog.com` |
| `SECURE_SSL` | Turn on HTTPS-only cookies and redirect | `True` — only once the domain's SSL certificate is confirmed working |

## Deploying to cPanel (shared hosting)

This assumes the host offers cPanel's **Setup Python App** (built on Phusion Passenger), which almost all shared-hosting cPanel providers do. Needs Python 3.10 or newer (check under Setup Python App before creating the app).

1. **Get the code onto the server.** Either use cPanel's Git Version Control to clone `https://github.com/Prazzoldhau/shree-nerog.git` directly, or upload/extract a zip of the repo via File Manager, into a folder such as `shree-nerog` (not directly inside `public_html`).
2. **cPanel → Setup Python App → Create Application:**
   - Python version: the highest 3.x available
   - Application root: the folder from step 1 (e.g. `shree-nerog`)
   - Application URL: the domain or subdomain this should serve
   - Application startup file: `passenger_wsgi.py`
   - Application Entry point: `application`
   - Save — cPanel creates a virtual environment and gives you an "Enter to the virtual environment" command to run over SSH/Terminal.
3. **Install dependencies.** In that virtualenv shell: `pip install -r requirements.txt`.
4. **Set the environment variables** from the table above in the Setup Python App page for this application (at minimum `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS`). Leave `SECURE_SSL` unset until step 7.
5. **Run migrations and collect static files**, still inside that virtualenv shell:
   ```
   python manage.py migrate
   python manage.py collectstatic --noinput
   ```
6. **Restart the app** from the Setup Python App page, then open the domain — the site should load.
7. **Once AutoSSL/the certificate is confirmed working on the domain**, set `SECURE_SSL=True` and restart the app again, so cookies and redirects are HTTPS-only.

Static files (CSS/JS/images) are served by the app itself via **whitenoise** — cPanel's Passenger setup doesn't need any separate static-file configuration for this to work.

## Editing the page

Everything — copy, the AI triage questions, the WhatsApp number, the accent colour — lives in `website/templates/website/index.html` (inline `<style>` and `<script>`, same as the original design file).

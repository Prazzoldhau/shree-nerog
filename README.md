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

`SECRET_KEY`, `DEBUG` and `ALLOWED_HOSTS` can be set as environment variables; see `config/settings.py`. Before deploying, set `DEBUG=False`, a real `SECRET_KEY`, and `ALLOWED_HOSTS` to the site's domain.

## Editing the page

Everything — copy, the AI triage questions, the WhatsApp number, the accent colour — lives in `website/templates/website/index.html` (inline `<style>` and `<script>`, same as the original design file).

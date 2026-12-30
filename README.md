# LEAFS Exotic Vegetables

A Django website for **LEAFS Exotic Vegetables**, a wholesale and retail supplier of Chinese and exotic produce based in Kottakkal, Kerala. Visitors browse the product catalog and read about the business. Staff manage products, banners, homepage copy and contact details from site-branded management pages, with no code changes needed.

> The earlier pre-order, cart and invoice flow has been removed (migrations `0003`, `0004`). The site is now a catalog and brand site. Customers reach the business through WhatsApp, phone and email.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+ / Django 5.1 |
| Database | PostgreSQL (`DATABASE_URL` or discrete `DB_*` variables) |
| Rich text | django-ckeditor-5 |
| Static files | WhiteNoise (compressed, manifest storage) |
| Image handling | Pillow |
| Config | python-decouple, dj-database-url |
| Server | gunicorn |

---

## Quick Start

### Prerequisites
- Python 3.11+
- PostgreSQL 15+

### 1. Clone and install

```bash
git clone <repository-url>
cd Leaf
bash setup.sh        # creates venv, installs requirements, copies .env.example -> .env
```

### 2. Configure environment

Edit `.env` (never commit it):

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Django secret key (**required**) | none |
| `DEBUG` | `True` for local development | `False` |
| `ALLOWED_HOSTS` | Comma-separated hostnames | `127.0.0.1,localhost` |
| `DATABASE_URL` | Full DB URL; takes precedence over `DB_*` when set | empty |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Discrete PostgreSQL settings | `leafs_vegetables`, `postgres`, empty, `127.0.0.1`, `5432` |

With `DATABASE_URL`, SSL is required whenever `DEBUG` is off.

### 3. Create the database and migrate

```bash
createdb leafs_vegetables
source venv/bin/activate
python manage.py migrate
python manage.py createsuperuser
```

### 4. Run

```bash
python manage.py runserver 127.0.0.1:8000
```

- Site: http://127.0.0.1:8000/
- Staff login: http://127.0.0.1:8000/login/
- Django admin: http://127.0.0.1:8000/admin/

### Restoring sample data (optional)

`leafs_vegetables_backup.sql` and `leafs_vegetables_backup.dump` are PostgreSQL backups of the catalog data. For example:

```bash
pg_restore --no-owner -d leafs_vegetables leafs_vegetables_backup.dump
# or
psql leafs_vegetables < leafs_vegetables_backup.sql
```

---

## Features

### Public site
- **Homepage** (`/`) with hero banner carousel, product catalog, Vision / Mission / About sections and a Contact section with a Google Map embed
- **Product catalog** showing available vegetables with image, SKU and category
- **Vegetable detail pages** with health benefits, nutrients, vitamins, culinary uses, origin, rich-text details and related products from the same category
- **Contact options**: WhatsApp link, phone, email, store hours and location (shown in the footer too)
- **SEO helpers**: `robots.txt`, `sitemap.xml`, favicons and touch icons

### Staff management (superusers only)
Staff sign in at `/login/`. Admin-only pages live under `/manage/`:

- **Banners**: add, edit, delete, activate or deactivate, and set display order, overlay darkness, tag label and heading
- **Vegetables**: add, edit, delete, and toggle stock status. Fields include title, SKU, category, image, description, health info and rich-text details
- **Site content**: edit the Vision, Mission and About sections (label, title, body, image, pillar items)
- **Contact info**: edit the location, WhatsApp number, phone, email, hours and map embed URL

The Django admin at `/admin/` also exposes Vegetable, Site Content and Contact Info. Its login redirects to the site login page.

### Vegetable categories
Leafy Greens, Cabbages, Herbs, Root Vegetables, Gourds & Melons, Shoots & Stems, Other.

---

## URL Reference

| URL | Purpose |
|---|---|
| `/` | Homepage and product catalog |
| `/vegetables/<id>/` | Vegetable detail page |
| `/robots.txt`, `/sitemap.xml` | SEO files |
| `/healthz/` | Lightweight keep-alive endpoint (no DB hit) for uptime pings |
| `/login/`, `/logout/` | Site login and logout |
| `/admin/` | Django admin |
| `/manage/banners/` (`add/`, `<id>/edit/`, `<id>/delete/`, `<id>/toggle/`) | Banner management |
| `/manage/vegetables/` (`add/`, `<id>/edit/`, `<id>/delete/`, `<id>/toggle/`) | Vegetable management |
| `/manage/content/<vision\|mission\|about>/edit/` | Edit a homepage section |
| `/manage/contact/edit/` | Edit contact details |
| `/ckeditor5/` | CKEditor 5 upload endpoints (staff only) |

---

## Project Structure

```
Leaf/
├── leafs/                    # Django project config (settings, urls, wsgi)
├── catalog/                  # Main app
│   ├── models.py             # Vegetable, Banner, SiteContent, ContactInfo
│   ├── views.py              # Public pages + staff management views
│   ├── forms.py              # Banner, Vegetable, SiteContent, ContactInfo forms
│   ├── admin.py              # Django admin configuration
│   ├── context_processors.py # Footer contact info for all templates
│   └── migrations/
├── templates/
│   ├── base.html
│   ├── registration/login.html
│   └── catalog/              # catalog, vegetables/, banners/, section & contact editors,
│                             # robots.txt, sitemap.xml
├── static/                   # css/, js/, logos, favicons
├── media/                    # Uploaded images (banners/, sections/, vegetables/)
├── build.sh                  # Production build script (see Deployment)
├── setup.sh                  # Local setup script
├── requirements.txt
├── .env.example
└── manage.py
```

---

## Deployment

`build.sh` is meant for a PaaS build step (for example Render). It:

1. installs `requirements.txt`
2. runs `collectstatic`
3. runs `migrate`
4. creates a superuser if `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_PASSWORD` and `DJANGO_SUPERUSER_EMAIL` are set

Start command: `gunicorn leafs.wsgi`

Production checklist:
- Set `DEBUG=False`, a strong `SECRET_KEY`, `ALLOWED_HOSTS` and `DATABASE_URL`.
- With `DEBUG=False`, the app enables SSL redirect, HSTS, secure cookies, `nosniff` and `X-Frame-Options: DENY`.
- Static files are served by WhiteNoise. Uploaded media is served from `/media/` and is committed to the repo, so uploads made on an ephemeral filesystem are lost on redeploy. Use persistent storage if staff upload images in production.

---

## Security Notes

- Secrets come from environment variables via `python-decouple`; `.env` is gitignored.
- Management views require an active superuser and write actions are POST-only.
- Parameterised ORM queries only; no raw SQL.
- Structured JSON logging with no sensitive data.
- Uploaded CKEditor files are restricted to staff.

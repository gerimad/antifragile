# FastAPI + HTMX + SQLite Starter

Dead simple SaaS starter. No build tools, no JS frameworks.

## Stack
- **FastAPI** - backend
- **SQLite** - database (upgrade to Postgres later)
- **HTMX** - dynamic UI without JavaScript
- **Tailwind CDN** - styling

## Local Setup

```bash
# Install deps
pip install -r requirements.txt

# Run
python main.py
```

Visit `http://localhost:8000`

## Deploy to Railway

1. Push to GitHub
2. Go to railway.app
3. New Project → Import repo
4. Done

Railway auto-detects Python and runs it.

## Deploy to Render/Fly

Same process - connect repo, auto-deploy.

## File Structure

```
.
├── main.py              # FastAPI app + routes
├── templates/
│   ├── index.html       # Main page
│   └── task_row.html    # HTMX partial
├── requirements.txt
└── app.db              # SQLite (auto-created)
```

## Customize

- Add models in `main.py`
- Add routes in `main.py`
- Add templates in `templates/`
- Use HTMX attributes for dynamic updates

## Upgrade Path

- SQLite → Postgres: Change connection string
- Add auth: Use FastAPI Users or roll your own
- Add payments: Stripe integration
- Scale: Railway handles it automatically

## HTMX Cheatsheet

- `hx-get/post/delete` - make requests
- `hx-target` - where to put response
- `hx-swap` - how to swap (innerHTML, outerHTML, etc)
- `hx-trigger` - when to fire (click, change, etc)

No build step. No npm. Just code and ship.

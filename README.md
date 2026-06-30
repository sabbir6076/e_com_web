# E-Commerce Web Application

This is a Django-based e-commerce web application project built in `d:\\assignment3\\e_com_web`.

## Project Overview

- Django project name: `config`
- Main apps:
  - `store` — storefront and product browsing
  - `accounts` — user account management
  - `cart` — shopping cart support
  - `orders` — order processing and checkout
- Uses SQLite database: `db.sqlite3`
- Static file directory: `static/`
- Media uploads directory: `media/`
- Templates directory: `templates/`

## Key Features

- Root site served by `store`
- User account URLs under `/accounts/`
- Cart functionality under `/cart/`
- Orders functionality under `/orders/`
- Django admin available at `/admin/`
- Environment-based settings using `python-decouple`
- Stripe integration keys configured via environment variables

## Requirements

- Python 3.11+ (or compatible Python 3.x)
- Django 6.x
- python-decouple
- Optional: `stripe` if Stripe payment integration is implemented elsewhere in the project

## Setup

1. Open a terminal in the project root:
   ```powershell
   cd d:\assignment3\e_com_web
   ```

2. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. Install dependencies:
   ```powershell
   pip install django python-decouple
   ```

   If Stripe support is needed:
   ```powershell
   pip install stripe
   ```

4. Create or update the `.env` file in the project root with the following values:
   ```env
   SECRET_KEY=your_django_secret_key
   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
   ```

5. Apply database migrations:
   ```powershell
   python manage.py migrate
   ```

6. Run the development server:
   ```powershell
   python manage.py runserver
   ```

7. Open the site in a browser at `http://127.0.0.1:8000/`

## Project Structure

- `config/` — Django project configuration and settings
- `accounts/` — account and authentication app
- `store/` — product listing and storefront app
- `cart/` — shopping cart app
- `orders/` — order and checkout app
- `static/` — static assets
- `media/` — media upload storage
- `templates/` — shared HTML templates

## Environment Variables

The project uses `python-decouple` to load secrets from `.env`.

Required values:
- `SECRET_KEY`
- `STRIPE_SECRET_KEY`
- `STRIPE_PUBLISHABLE_KEY`

## Notes

- The database and media directories are excluded from version control via `.gitignore`.
- If you add additional dependencies, consider creating a `requirements.txt` file:
  ```powershell
  pip freeze > requirements.txt
  ```

## Admin

Create a superuser to access Django admin:
```powershell
python manage.py createsuperuser
```

Then visit `http://127.0.0.1:8000/admin/`.

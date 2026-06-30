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



## Project Structure

- `config/` — Django project configuration and settings
- `accounts/` — account and authentication app
- `store/` — product listing and storefront app
- `cart/` — shopping cart app
- `orders/` — order and checkout app
- `static/` — static assets
- `media/` — media upload storage
- `templates/` — shared HTML templates




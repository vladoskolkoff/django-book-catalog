# Django Book Catalog

A Django web application for browsing a catalog of books, authors, and genres (`bookcatalog`).

## Features

- **Models (`bookcatalog/models.py`)**: `Genre` (name, unique slug), `Author` (name, birth year, bio), and `Book` (title, author, genres, description, publication year, page count, price, rating, and availability status: `available`, `reserved`, `out_of_stock`).
- **Views (`bookcatalog/views.py`)**:
  - Book catalog list with optional genre filtering (`?genre=<slug>`).
  - Book detail page.
  - Authors directory annotated with book counts.
- **Custom Template Tags (`bookcatalog/templatetags/book_tags.py`)**: Reusable template helpers for rendering catalog data.
- **Management & Admin**: Custom Django management commands and Django Admin registration for managing genres, authors, and books.

## Tech Stack

- Python
- Django
- SQLite

## Getting Started

```bash
python manage.py migrate
python manage.py runserver
```

# Symfony authors project

A Symfony 6.4 learning project that lists authors stored in a database.

## Tech stack

- PHP 8.1+
- Symfony 6.4
- Doctrine ORM and migrations
- Twig

## What it does

- `Author` entity with a name and number of books
- List all authors (`/list`)
- Show one author by id (`/listAuthor/{id}`)

## Getting started

```bash
composer install
# set DATABASE_URL in .env.local
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php -S localhost:8000 -t public
```

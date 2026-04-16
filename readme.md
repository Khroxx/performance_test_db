# performance_test_db

Shared PostgreSQL 17 database for all benchmark backends.

## Purpose

This repo owns the shared schema and seed users used by:

- Go backend (`backend_tag = 'go'`)
- Spring Boot backend (`backend_tag = 'spring'`)
- Django Ninja backend (`backend_tag = 'django_ninja'`)

Each backend reads only its own users by filtering on `backend_tag`.

## Files

- `docker-compose.yml` starts PostgreSQL 17
- `init.sql` creates `benchmark_users` and inserts shared seed users
- `.env.example` shows required database settings

## Local setup

1. Copy `.env.example` to `.env`
2. Start database:

```bash
docker compose up -d
```

3. Point each backend to:

- host: `localhost`
- port: `5432`
- database: `testdb`
- user: `testuser`
- password: `testpassword`

## Notes

- First start runs `init.sql` automatically.
- If you need to rerun seed from scratch, remove `pgdata/` and start again.
- Angular should not own or run the database.

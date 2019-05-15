```
version: '2'

services:
  nginx:
    build: https://github.com/accent-starlette/starlette-nginx-proxy.git
    depends_on:
    - app
    ports:
    - "80:80"
  app:
    build:
      context: .
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/appdb
    volumes:
    - ./src:/app
    depends_on:
    - db
  db:
    image: postgres:9.6
    environment:
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=password
    - POSTGRES_DB=appdb
    - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
    - ./.postgres:/var/lib/postgresql/data/pgdata
```
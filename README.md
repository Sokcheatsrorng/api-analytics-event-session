# Build an Analytics API using FastAPI + Time-series Postgres

Own your data pipeline! 

Start by building an Analytics API service with Python, FastAPI, and Time-series Postgres with TimescaleDB



## Docker
POSTGRES_USER=time-user
POSTGRES_PASSWORD=time-pw
POSTGRES_DB=timescaledb
- `docker build -t analytics-api -f Dockerfile.web .`
- `docker run analytics-api `

becomes

- `docker compose up --watch`
- `docker compose down` or `docker compose down -v` (to remove volumes)
- `docker compose run app /bin/bash` or `docker compose run app python` 
# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

The API, a PostgreSQL database and the web page (nginx), each in its own container.

1. Copy the settings and choose your own password in `.env` (it is never committed):

        cp .env.example .env

2. Start everything:

        docker compose up --build

3. Load the transactions of `data/transactions.csv` into PostgreSQL, with the password of `.env`:

        DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

- The page: http://localhost:8080
- The API: http://localhost:8000/api/accounts (documentation at http://localhost:8000/docs)

`docker compose down` stops it and keeps the data in the volume `pgdata`; `docker compose down -v` deletes the data too.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

emileholemans
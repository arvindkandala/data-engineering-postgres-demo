# PostgreSQL Restaurant Database

## Summary
Built a small relational database demonstration using PostgreSQL and Python to store, query, insert, update, and delete restaurant records.

## Implementation
The database schema includes restaurant names, addresses, distance, ratings, cuisine, cost, and personal rankings. The Python client uses psycopg2 and environment-based configuration to connect to PostgreSQL, retrieve ranked restaurants, insert a record, update a rating, and delete the lowest-rated record.

## Repository structure
- `init.sql`: schema and seed data
- `scripts/query.py`: Python database client
- `scripts/Querying.pgsql`: SQL queries
- `.devcontainer/`: containerized development configuration
- `requirements.txt`: dependencies

## Usage
Configure a local development database using the included container configuration, initialize the schema, and run `python scripts/query.py`. The script modifies the database, so use disposable demonstration data.

## Technologies
PostgreSQL, SQL, Python, psycopg2, Docker.

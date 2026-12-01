## Next.js App Router Course - Starter

This is the starter template for the Next.js App Router Course. It contains the starting code for the dashboard application.

For more information, see the [course curriculum](https://nextjs.org/learn) on the Next.js Website.

## Getting Started

### PostgreSQL

```bash
# Start up PostgreSQL container
docker compose up -d

# Check PostgreSQL container status
docker ps

# Check PostgreSQL container being normal
docker exec -it nextjs-postgres pg_isready -U postgres
# if output
# /var/run/postgresql:5432 - accepting connections
# then correct

# Check all of the volumes
docker volume ls

# Check the volume details for the database
docker volume inspect nextjs-dashboard_postgres_data

# Shut down PostgreSQL container
docker compose down
```

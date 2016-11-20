# HOW TO
## DB
Use docker container. For database migration, [sql-migrate](https://github.com/rubenv/sql-migrate)

```bash
# do it first
make migrate/init

# run migrate/up after adding ddl in migrations dir.
make migrate/up
```
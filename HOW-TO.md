# HOW TO
## DB
Use docker container. For database migration, [sql-migrate](https://github.com/rubenv/sql-migrate)

```bash
# do it first
make migrate/init

# run migrate/up after adding ddl in migrations dir.
make migrate/up
```

# GCP dev_appserver.py

- [doc1](https://cloud.google.com/appengine/docs/python/tools/using-local-server)
- [doc2](https://cloud.google.com/appengine/docs/go/tools/local-devserver-command)

```
dev_appserver.py --storage_path=./app/dbconfig.conf --port=8001 ./app
```
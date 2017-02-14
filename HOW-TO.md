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
school
dev_appserver.py --port=8001 ./app
```

# TIPS
[Google Coud Storage はローカルの開発サーバでエミュレートできない](http://pospome.hatenablog.com/entry/20160810/1470818674)
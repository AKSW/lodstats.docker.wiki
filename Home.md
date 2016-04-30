Welcome to the lodstats.docker wiki!

For DB backup:
```
docker exec -u postgres lodstatsdocker_db_1 pg_dump -Fc -d lodstats > lodstats.dump
```
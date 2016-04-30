Welcome to the lodstats.docker wiki!

For DB backup (this one produces corrupt dump):
```
docker exec -t lodstatsdocker_db_1 pg_dump -U postgres -Fc -d lodstats > 30-04-2016.dump
```
Trying plain format:
```
docker exec -t lodstatsdocker_db_1 pg_dump -U postgres -d lodstats > 30-04-2016.sql
```
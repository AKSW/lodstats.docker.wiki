Welcome to the lodstats.docker wiki!

For DB backup:
```
docker exec -t lodstatsdocker_db_1 pg_dump -U postgres -Fc -d lodstats > 30-04-2016.dump
```
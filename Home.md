Welcome to the lodstats.docker wiki!

For DB backup:
```
docker exec -t lodstatsdocker_db_1 pg_dump -U postgres -Fc -v -d lodstats > lodstats_30042016.dump
```
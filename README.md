# Partitioning and Replication

Advanced Databases coursework comparing how PostgreSQL, Cassandra and CouchDB split and copy data, and what each gives up when a node fails.

| Database | Setup | What it shows |
| --- | --- | --- |
| PostgreSQL 17 | One node | Range, list and hash partitioning of a sales fact table |
| Cassandra 5 | Three-node cluster | Replication factors 1 and 3, and consistency levels with a node down |
| CouchDB 3.4 | Two separate servers | One-time, continuous and two-way replication, conflicts and partitioned queries |

The results are in the [report](C22466756%20Report.pdf) and in the screenshots in each database's folder, so you can review the work without running it.

## Run

Requires Docker with Compose. From the repository root:

```sh
cp .env.example .env
./scripts/validate.sh
docker compose --env-file .env -f Setup/docker-compose.yml up -d
```

| Service | Default port |
| --- | --- |
| PostgreSQL | 5432 |
| Cassandra nodes 1 to 3 | 9042, 9043, 9044 |
| CouchDB servers 1 and 2 | 5984, 5985 |

Change ports and passwords in `.env`. The defaults are for local use only.

## Repeat the experiments

**PostgreSQL.** The ETL needs the `rel_src` schema from an earlier phase of the module, which is not in this repository. With it in place, run these files from `PostgreSQL/Scripts` in order:

1. `dw_schema_C22466756.sql`
2. `dw_etl_C22466756.sql`
3. `Partitioning_C22466756.sql`
4. `Partitioning_Queries_C22466756.sql`

**Cassandra.** Open a shell with `docker exec -it cassandra1_C22466756 cqlsh`, then work through `Cassandra/Scripts/cassandra_C22466756.cql`. It drops and recreates its own keyspaces.

**CouchDB.** Follow the two `.txt` files in `CouchDB/Scripts & JSON`. The `.json` files there are exports of the finished state.

[Security](SECURITY.md) · [MIT licence](LICENSE)

liquibasetest
=============

This is a simple tutorial for learning how to use liquibase

It manages a PostgreSQL database with Liquibase changelogs (`src/main/resources/db-master.xml` and `db-master-data.xml`). Each run drops and recreates a `contact` table and sequence, grants privileges, and loads sample contacts from CSV. Most changesets are marked `runAlways`, so every update rebuilds the tutorial data from scratch.

## Running

Requires Java 27, Maven and Docker.

```
docker compose up -d        # PostgreSQL 17 (container liquibasetest, port 5432)
mvn liquibase:update        # apply the changelogs
mvn liquibase:status        # runAlways changesets are always listed as pending
```

Built with the Liquibase Maven plugin 4.33 and the PostgreSQL JDBC driver 42.7.

> The database credentials in `pom.xml` and `compose.yaml` are for the local Docker database only.

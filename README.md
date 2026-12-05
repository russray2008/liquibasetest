liquibasetest
=============

This is a simple tutorial for learning how to use liquibase

It manages a PostgreSQL database with Liquibase changelogs (`src/main/resources/db-master.xml` and `db-master-data.xml`). Each run drops and recreates a `contact` table and sequence, grants privileges, and loads sample contacts from CSV. Most changesets are marked `runAlways`, so every update rebuilds the tutorial data from scratch.

## Running

Requires Java 27, Maven and Docker.

```
docker compose up -d        # PostgreSQL 17 (container liquibasetest, port 5432)
./mvnw liquibase:update        # apply the changelogs
./mvnw liquibase:status        # runAlways changesets are always listed as pending
```

Built with the Liquibase Maven plugin 4.33 (staying on 4.x, which is Apache-licensed) and the PostgreSQL JDBC driver 42.7.15.

## Checks

There is no Java code, so there are no unit tests or code coverage. Instead, GitHub Actions starts PostgreSQL from `compose.yaml` on every push and pull request, then:

1. validates the changelogs
2. applies them twice, since most changesets run on every update
3. checks that 5 contacts were loaded and 8 changesets recorded

> The database credentials in `pom.xml` and `compose.yaml` are for the local Docker database only.

# Node.js Microservices and Docker Compose Reference

**Node.js · Express · MySQL · Redis · Docker Compose**

## Purpose

A restored historical multi-service application exercise containing admin, client and streaming services backed by MySQL and Redis. Useful for studying multi-container topology, service discovery, configuration injection and dependent-service health checks.

## Repository guide

| Path | Purpose |
| --- | --- |
| [admin](admin) | Administrative service |
| [client-steaming](client-steaming) | Streaming service |
| [clientlient](clientlient) | Client service |
| [mysql](mysql) | Local MySQL container recipe |
| [redis](redis) | Local Redis container recipe |
| [docker-compose.yml](docker-compose.yml) | Local topology and service configuration |
| [.env.example](.env.example) | Root Compose configuration template |

## Local evaluation

The historical app has external-service integrations; never use old environment settings. Create new, isolated test credentials and dummy test accounts.

```bash
cp .env.example .env
for service in admin client-steaming clientlient; do
  cp "$service/.env.example" "$service/.env"
done
# Fill the local files; set new passwords, secrets, and test service settings.
docker compose config --quiet
```

Review each application configuration, database schema, authentication, and external-service integrations before considering `docker compose up --build`. The root local `.env` is used for Compose configuration; the per-service environment files contain additional integration settings. The internal Redis URL must use the local service hostname and new local credentials. Only the app ports are exposed to localhost; database and cache services stay on the Compose network.

## Limitations and security

A historical application exercise, not a verified production deployment. The Compose configuration has been statically checked only; builds, authentication, database migrations and runtime integration are not verified. Avoid public exposure. The current checkout uses environment templates and local environment injection. Credential rotation is required for any real historic settings that were exposed; current-file cleanup does not purge history.

## Attribution

Restored fork of [the historical repository](https://github.com/shivarajkonnur45/resolute-solutions-microservices-task); original contributors and history are preserved. This is reference material, not a claim of sole authorship.

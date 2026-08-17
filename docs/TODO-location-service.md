# TODO — Location Service follow-ups

Working notes captured from a brain-dump session. Not part of this repo's
codebase (this repo is the `last-war-ano-2193` rankings app) — tracked here
just to have a durable, shareable checklist for the location-service work.

## 1. Run the location service locally

- [ ] Start it from IntelliJ using an env-var run configuration (list the
      required env vars and their expected values/sources).
- [ ] Start it from a Docker container, also driven by env vars — confirm
      which property file the container reads and where it lives inside the
      image (`/config`? bundled in the jar? mounted volume?).
- [ ] Figure out a way to validate the data once the service is up (what
      "correct" looks like — a health endpoint, a sample query, a DB check).

## 2. Startup diagnostics (version + env dump)

- [ ] Add a startup hook (e.g. `ApplicationReadyEvent` listener) that logs:
  - the application version (from `build-info`/manifest or Maven property)
  - all environment variables
- [ ] Gate it so it only runs when the `local` Spring profile is active.
- [ ] Log it at `DEBUG` level.
- [ ] Test it: run with `-Dspring.profiles.active=local` and confirm the
      dump appears (and confirm it does *not* appear on other profiles).

## 3. API tooling discovery (Postman / Swagger)

Small investigation subtask — check what already exists before building
anything new:

- [ ] Is Postman installed locally? If not, install it.
- [ ] Does a Postman collection already exist for this service (repo, wiki,
      shared team workspace)?
- [ ] Is springdoc/Swagger UI enabled on the service? Check for the
      `springdoc-openapi` (or springfox) dependency and hit `/swagger-ui.html`
      or `/v3/api-docs`.
- [ ] If Swagger/OpenAPI is available, import the OpenAPI spec directly into
      Postman (Import → Link/File) instead of hand-building a collection.
- [ ] If nothing exists, generate a collection from the OpenAPI spec and
      commit/share it so it doesn't need to be redone.

## 4. Point the logging service at the new location-service version

- [ ] Identify where the logging service pins/references the location
      service's version (Docker Compose image tag, config file, service
      registry entry, etc.).
- [ ] Update that reference to the version just built.
- [ ] Test that the new version starts correctly as a Docker container
      dependency of the logging service (`docker compose up` with the
      logging service and the new location-service image).

## 5. Docker Compose dependency versions

- [ ] Audit local `docker-compose*.yml` files — noticed all dependent
      containers are pinned to `latest`.
- [ ] Since everything tracks `latest`, bumping the location-service version
      locally should "just work" — verify this by bumping and re-running the
      stack.
- [ ] Use the startup env-var/version dump from item 2 to confirm which
      version actually came up.

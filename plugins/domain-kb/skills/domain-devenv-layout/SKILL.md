---
name: domain-devenv-layout
description: "Define the domain dev environment: devenv.yaml manifest, naming contract, Compose services, live and solo overlays, infra, proxy, bin/dev."
metadata:
  category: domain
  tags: [domain, devenv, docker-compose, manifest, multi-service, local-development, contract]
user-invocable: false
---

# Domain Dev Environment Layout

The single source of truth for the local environment that runs a domain's services together: where its files live, the manifest that drives them, the names every service is reached by, and the templates rendering fills. `task-domain-devenv` writes it; `domain-devenv-discovery` fills the manifest's evidence; `domain-devenv-stack-profiles` supplies every per-stack slot (the consuming workflow loads it; this skill names its slots in `<profile ...>`).

## When to Use

- `task-domain-devenv` writing the manifest (`init`, `update`, `decide`) or rendering it (`render`, `update`, `decide`)
- Invoked standalone: verify an existing `devenv/` against this contract, write nothing, and emit the Output Format block

## Rules

- **Ownership.** `devenv/` sits in the knowledge-base root, beside `repos/`. Its writers are `task-domain-devenv` (`devenv.yaml`, the `regenerate` and `seed` files, and on `decide` the `local/patches/` files), `bin/dev` at run time (`.env`, `.cache/`, `wt/`, `infra/tls/`, and the developer's `sources.env`: copied from the example once, rewritten by `wt`), and a person (`devenv.yaml`, `compose.local.yaml`, `local/`, stub bodies, e2e specs, `sources.env`). A person extends a generated file through `local/`, which the render includes (a merged realm, Caddy imports, task scripts), never by replacing the file from `compose.local.yaml`, which loses regeneration. Under `repos/` only `bin/dev wt` writes, and only worktree metadata and the branch it checks out, as `domain-kb-layout` records; no service repository file is modified, and nothing is committed.
- **The manifest is the only input to rendering.** `devenv/devenv.yaml` is proposed by discovery, reviewed and edited by a person, and read whole by rendering together with the stack profiles; rendering never reads a service repository. The host rule and the TLS default below apply when the manifest is written (`init`, `update`, `decide`); rendering uses every host, origin, and env value as the manifest states it. A field rendering reads whose value starts `unknown`, or that a profile needs and the manifest lacks, keeps its service out of the render (an infra entry: every service using it), and the console names it.
- **Sources are per developer.** `sources.env` maps each service to a source directory (`<SVC>_SRC`, any clone or worktree, any branch, pushed or not) and a mode (`<SVC>_MODE`, `pinned` or `live`); an unmapped service runs `pinned` from `../repos/<svc>`. `pinned` builds the committed `HEAD` of its source from a `git archive` snapshot (submodule contents and `export-ignore` paths excluded); `live` bind-mounts the working tree with the profile's reload and debugger, and is refused for a source under `repos/`, whose checkout sync moves and records.
- **One name per thing, in every mode.** A service is reached at `http://<svc>:<port>`, infra at the fixed names below, a browser-facing host at its origin, the same URL in a browser and in a container; standalone (`solo`) answers the same names with mocks, so no setting differs between modes. Every connection setting a service reads is set by its own config key in the manifest; nothing is passed to a service any other way.
- **Images are pinned.** Every pulled `image` is an exact tag; an engine's tag is the production version the evidence names, a tool's (`wiremock`, `proxy`, `mailpit`, `playwright`, `curl`) the one `task-domain-devenv` confirmed in the registry or a person sets. `latest` is never written.
- **Floors.** Docker Compose 2.24+, Keycloak 26+ (`KC_BOOTSTRAP_ADMIN_*`, `KC_HOSTNAME` as a URL, health on port 9000); an older Keycloak production tag is `unknown - Keycloak below 26`. The kafka block assumes the `apache/kafka` image; another image is `unknown - kafka image <image>`.
- **Slots.** In the templates below, `<slot>` is filled from the manifest (`<svc>` the service key, lowercase; `<SVC>` the key upper-cased with `-` and `/` as `_`; `<user>` the key with `-` as `_`) or from the profile (`<profile ...>`, by the slot name of the profiles' Output Format; `<profile trust prestart>` and the Trust env are the `prestart:` and `env:` parts of its `Trust` value, split on `; `, the env part holding one or more `KEY=value` joined with `, `; `uses.<engine>.create` is `false` when its `Database create` reads `false`, `<profile web>` is its `Web` unless `processes.web` is not `default`, which replaces it, `<profile live process command>` is the `live:` half of a `Processes` entry; with TLS off `<profile trust prestart>` and the Trust env are dropped and the `&&` chain shortens); `${VAR}` is Compose or shell interpolation, emitted verbatim; every other character is literal file syntax. Every env value from the manifest or a profile is a double-quoted YAML string (the infra blocks' literals and `${VAR:-}` secrets are written as shown, a filled `<slot>` there quoted); in a command, a healthcheck `test`, or an env value every `$` is written `$$` (or Compose reads it as interpolation) and every `\` as `\\`, and `"` never appears (profile commands use single quotes). Every `regenerate` file starts (after a shebang, when it has one) with the header `generated by task-domain-devenv from devenv.yaml - edit devenv.yaml or compose.local.yaml` as its format's comment: `#` (YAML, shell, Dockerfile, env files, `.gitignore`, Caddyfile), `--` (SQL), `//` (devcontainer.json), `<!-- -->` (README.md); `sources.env.example` instead says `per developer: bin/dev copies this to sources.env, which is never committed`; the realm JSON carries none (JSON has no comments), and `seed` files carry none.

## Patterns

### Folder and write modes

```
devenv/devenv.yaml                    manifest     services, infra, flows; discovery proposes, a person edits
devenv/README.md                      regenerate   modes, commands, source mapping, ports, secrets, unknowns
devenv/compose.yaml                   regenerate   infra + every service in pinned mode, proxy, e2e
devenv/overlays/<svc>.live.yaml       regenerate   live mode for one service and its processes
devenv/overlays/<svc>.solo.yaml       regenerate   peer mocks under the peers' names, for bin/dev solo (one per service, `services: {}` when it has no peers)
devenv/services/<svc>/Dockerfile      regenerate   deps and app stages from the stack profile
devenv/infra/<name>/...               regenerate   mysql or postgres provision.sql, keycloak realm JSON, caddy Caddyfile, rabbitmq provision.sh
devenv/infra/flows.env                regenerate   FLOW_<NAME>="<svc> <svc>" per manifest flow
devenv/bin/dev                        regenerate   the runner
devenv/.devcontainer/<svc>/devcontainer.json   regenerate   IDE inside one service's live container
devenv/sources.env.example            regenerate   one commented SRC and MODE pair, and each secret, per service, then each build secret
devenv/.gitignore                     regenerate   .env, sources.env, .cache/, wt/, infra/tls/, e2e/node_modules/, e2e/test-results/, e2e/playwright-report/
devenv/stubs/peers/<peer>/*.json      seed         WireMock mappings for solo mode; a person fills the bodies
devenv/stubs/external/<name>/*.json   seed         WireMock mappings for dependencies outside the domain
devenv/e2e/                           seed         Playwright project (only when a frontend exists)
devenv/compose.local.yaml             seed         a person's additions, loaded last; created as `services: {}`
devenv/local/                         person       extension points the render includes: keycloak-realm.json, caddy/*.caddy, caddy/sites/<host>.caddy, tasks/
devenv/local/patches/<svc>-<slug>.patch   decide   a repo change a person accepted; applied by a person in a worktree, never by the workflow
devenv/local/{caddy/sites,tasks}/.gitkeep   seed   so the proxy and task mounts exist before a person adds a file
devenv/sources.env                    bin/dev      per developer; copied from the example once, rewritten by bin/dev wt
devenv/.env  .cache/  wt/             bin/dev      resolved Compose env, pinned snapshots, worktrees
devenv/infra/tls/                     bin/dev      cert.pem, key.pem, ca.pem from bin/dev certs; per machine, only with TLS on
```

`seed` creates a file only when absent, and the render never touches it again; a person edits it, and `task-domain-devenv stubs` rewrites only a stub file, filling the mappings that still carry `metadata.todo`. `regenerate` rewrites the whole file on every render; a person's change to one is lost, which the header says.

### Manifest

```yaml
# proposed by task-domain-devenv init; a person edits this file
domain: checkout                        # Compose project and image prefix, kebab-case
proxy_port: 8000                        # the proxy's HTTP port, used only with TLS off
tls:
  issuer: mkcert                        # none: TLS off, plain HTTP on *.localhost, for machines that cannot install a local CA
  port: 443                             # 8443 where Docker cannot bind 443 (rootless Linux); ignored with TLS off
infra:                                  # the engines some service uses, plus the tool images the render needs
  mysql:
    image: mysql:8.0.43
    host_port: 3306
    evidence: repos/orders/.github/workflows/ci.yml:31
  redis:
    image: redis:7.4.5
    host_port: 6379
    evidence: repos/orders/.github/workflows/ci.yml:38
  rabbitmq:
    image: rabbitmq:4.1.4-management
    host_port: 5672
    vhost: checkout
    topology: apps                      # apps: the applications declare exchanges and queues at boot | provisioned: provision.sh declares them
    declarations: []                    # provisioned only, from discovery: "exchange <name> <type>", "queue <name>", "binding <exchange> -> <queue> <routing key>"
    evidence: repos/orders/config/initializers/bunny.rb:3
  keycloak:
    image: quay.io/keycloak/keycloak:26.4.0
    realm: checkout
    host: keycloak.checkout.test
    # host_aliases: [sso.checkout.test]  more proxied hosts for Keycloak (each other one a repo hardcodes or names); each answers with its own issuer
    users:
      - username: buyer
        roles: [buyer]
        # password: password             default: the username; a username may be an email
    evidence: repos/orders/config/initializers/oidc.rb:5
  mailpit:
    image: axllent/mailpit:v1.27.0      # tool images: wiremock, proxy, mailpit, playwright (with a frontend), curl (with topology provisioned)
  wiremock:
    image: wiremock/wiremock:3.13.1
  proxy:
    image: caddy:2.10.2
  playwright:
    image: mcr.microsoft.com/playwright:v1.56.0-noble
external:
  partner-api:
    port: 8080
    calls: [POST /v1/quotes]            # from discovery; seeds the stubs
    # routes: [{host: partner.checkout.test, path: /}]   browser-facing: proxied to its mock; (browser) keys take this origin
    # tls: true                         a person's: reached as https://partner-api.mock through the proxy (a client that forces TLS)
    # hijack: [api.partner.example]     a person's: hardcoded real hosts the proxy answers, inside containers only
services:
  # checkout-web (kind: frontend, route shop.checkout.test /, host_port 3001, no debug_port): same shape, omitted
  orders:                               # the service key is its directory name under repos/
    profile: rails                      # domain-devenv-stack-profiles id
    kind: backend                       # backend | frontend | worker (no port, no route, no health probe)
    runtime: "3.4.6"
    port: 3000
    host_port: 3002
    debug_port: 12341                   # host side; the profile's debug port is the container side
    packages: [imagemagick]             # added to the profile's always-installed packages
    processes:
      web: default                      # default = the profile's command; web never renders as a process
      worker: exec bundle exec sidekiq  # <cmd> | {run: <cmd>, live: <cmd>} when live mode needs another command
      # assets: {live: exec bin/assets-dev, port: 3036}   a listening process: its port, reached by a route's process
      css:                              # live-only process: added by the live overlay, absent from compose.yaml
        live: exec bin/rails tailwindcss:watch[always]   # block form: [ ] inside a {live: ...} flow mapping is not valid YAML
    migrate: default
    health: /up                         # a path, or tcp
    build:                              # the repo facts the profile's Dockerfile and commands need, from discovery
      tool: bundler                     # bundler | gradle | maven | npm | pnpm | yarn | yarn1 | uv | poetry | pip | go
      debugger: rdbg                    # rails: rdbg | none
      steps: [bin/rails tailwindcss:build]           # commands the app stage runs after the copy
      # manifests: [.]                  extra files or directories deps copies, beyond the profile's (. = the whole source)
      # entry: src/main.ts              node: the entry file; python: <module>:<app>, or <module> for Flask
      # framework: nest                node: nest | tsx | node; python: fastapi | django | flask; web: next | vite
      # bundler: webpack-flag          web with next, from discovery: webpack-flag (the dev script's --webpack) | webpack (Next.js below 16) | turbopack; turbopack when absent
      # generate: prisma                node, web: prisma | none
      # native: true                    node, web: the lockfile marks an install script (a native addon build); false when it carries no marker, unknown when its format records none (pnpm 9+, yarn, npm lockfileVersion 1)
      # install: <command>              a person's: replaces the profile's install command
      # secrets: [PKG_REGISTRY_TOKEN]   env names install steps read as build secrets, from the developer's shell or sources.env
      # ssh: true                       install fetches over SSH through the developer's agent; go: [<prefix>, ...], the GOPRIVATE prefixes as written
      # node: "22.11.0"                 rails: the Node pin asset builds use
      # js_tool: npm                    rails with a js or css line and a package.json: npm | pnpm | yarn | yarn1, by lockfile
      # framework_version: "7.2.2"      rails: selects the profile's version-dependent values; absent reads as 7.1 or later
    # profile fields, only when the profile names them:
    # module: billing-app               spring - the boot module of a multi-module build
    # main: ./cmd/api                   go - the main package, always (./cmd/<svc>, the only ./cmd/*, or .)
    # tools: {air: v1.62.0}             go - pinned versions of the CLIs deps installs (air, goose, migrate)
    # base, web                         profile custom (a person's choice): base image, web command; its install command is build.install
    uses:
      mysql:
        database: orders_development
        # databases: [orders_analytics]  more databases, created and granted like database
        # create: false                  provision grants only; the service's own migrate creates (and seeds) the database
        # grants: [SET_USER_ID, SYSTEM_USER]   global privileges, for schemas that set a DEFINER
        env:
          DATABASE_URL: mysql2://orders:orders@mysql:3306/orders_development
      redis:
        db: 1
        env:
          REDIS_URL: redis://redis:6379/1
      rabbitmq:
        env:
          AMQP_URL: amqp://dev:dev@rabbitmq:5672/checkout
      mailpit:                          # the service sends mail; its SMTP env names the host and the port
        env:
          SMTP_HOST: mailpit
          SMTP_PORT: "1025"
      keycloak:
        client: orders
        roles: [ops, finance]           # the realm roles discovery found in this repo
        # protocol: saml                 oidc (default) | saml
        # entity_id: https://orders.checkout.test/saml/metadata   saml: the SP entity id, from the app's SAML config
        # acs: https://orders.checkout.test/saml/acs               saml: the assertion consumer URL
        # service_roles: [realm-management/manage-users]          a person's: <client>/<role> granted to the client's service account
        env:
          OIDC_ISSUER: https://keycloak.checkout.test/realms/checkout
          OIDC_CLIENT_ID: orders
          OIDC_CLIENT_SECRET: orders-secret
    peers:
      payments:
        calls: ["POST /payments/refunds", "GET /payments/refunds/{id}"]   # from discovery; seeds the stubs; quoted, since { } in a flow sequence is not valid YAML
        env:
          PAYMENTS_URL: http://payments:3000
    external:
      partner-api:
        env:
          PARTNER_API_URL: http://partner-api.mock:8080
    env:
      RAILS_ENV: development
    secrets: [RAILS_MASTER_KEY]
    routes:
      - host: shop.checkout.test        # the frontend's host when its API base is a relative path, else orders' cited dev host, else orders.localhost
        path: /api                      # the path the frontend's API base config names; / on its own host otherwise
        # process: assets                route to <svc>-<process> at its port instead of the service
        # headers: {X-User-Id: uid}      header set from that cookie, removed when the cookie is absent
    # tasks: {seed-clients: exec bin/rails runner /devenv/tasks/clients.rb}   opt-in one-shots: bin/dev task orders seed-clients
    evidence: {peers.payments: repos/orders/app/clients/payments_client.rb:8}   # slot (a field path such as peers.<peer>) -> repos/<repo>/file:line, from discovery
    unknowns: []                        # discovery's Unknowns lines, verbatim
  # payments: same shape, omitted
flows:
  all: [checkout-web, orders, payments]
  checkout/place-order: [checkout-web, orders, payments]
decisions:                              # a person's choices; update never proposes changing a field listed here
  infra.redis.image: "2026-10-12 - pinned the 7.4 line at 7.4.5; production is managed"
  infra.kafka: "2026-10-12 - removed: only out-of-scope code uses it"
```

`host_port` values, debug ports, `proxy_port`, and `tls.port` are unique (services from 3001, debug ports from 12341, in manifest order; kafka takes no `host_port`, its advertised listener being `kafka:9092`); `routes` is empty for a service no browser calls; `flows` always has `all`. A secret's value never enters the manifest: it is read from `sources.env` as `<SVC>_<KEY>`; a build secret is read by its own name, from the developer's shell or `sources.env`. The workflow writes the manifest with every string scalar double-quoted with JSON escaping, which is always valid YAML (a person's edits may use any YAML; the example above omits the quotes for readability), and starts it with the header comment above. `decisions` maps a field path (`services.<svc>.<field>`, `infra.<name>` or `infra.<name>.<field>`, `external.<name>` or `external.<name>.<field>`, `tls.<field>`, `proxy_port`) to `<date> - <reason>`; it records a value a person chose over, or without, the evidence, and an entry naming a removed entry keeps it removed. An `unknowns` line reads `<slot>: <why> - <what>`, `<slot>` a field path relative to the service, an `infra.<name>.<field>` path (written once, in the `unknowns` of the first service using that infra in manifest order), or a short label; a line whose field path now holds a value not starting `unknown` is resolved. Every field added after the first manifest version is optional with the default its comment states, so an older manifest stays valid. A credential the naming contract fixes (a database password, a Keycloak client secret) is a `uses.*.env` value, never a secret.

### Naming contract

| Thing                 | Name and port                                       | Credentials                                       | Unit per service                       |
| --------------------- | --------------------------------------------------- | ------------------------------------------------- | -------------------------------------- |
| Service               | `<svc>:<port>`                                       | -                                                 | -                                      |
| MySQL                 | `mysql:3306`                                         | `<user>` / `<user>`; root `root`                  | its database plus every `<user>_%` one |
| PostgreSQL            | `postgres:5432`                                      | `<user>` / `<user>`, `CREATEDB`; superuser `postgres` | its database, owned by `<user>`     |
| Redis                 | `redis:6379`                                         | none                                              | its `db` number (0-15)                 |
| RabbitMQ              | `rabbitmq:5672`                                      | `dev` / `dev`                                     | the domain vhost, shared               |
| Kafka                 | `kafka:9092`                                         | none                                              | its topics, auto-created               |
| Keycloak              | the origin of `infra.keycloak.host`, in every container too | admin `admin` / `admin`; client secret `<svc>-secret`; user password its `password`, else the username | its client                 |
| Mailpit               | SMTP `mailpit:1025`; UI the origin of `mail.localhost` | none                                            | -                                      |
| External dependency   | `<name>.mock:<port>`                                 | as the stub expects                               | its stub folder                        |
| Browser entry         | the origin of each route `host`                      | -                                                 | its `routes`                           |

A proxied host is every route host (an external's `routes` included), the Keycloak host and its `host_aliases`, and `mail.localhost` and `rabbitmq.localhost` when those engines run; each is a network alias of the proxy, so a container resolves it to the proxy (a libcurl 7.85+ client on a `*.localhost` host excepted: curl answers those names with loopback without a lookup). A container-only host is `<name>.mock` of an external with `tls: true` and every `hijack` host: also a proxy alias and in the certificate, never printed by `bin/dev hosts` nor put in a hosts file, so only containers reach it, on port 443; both need TLS on at `tls.port` 443, and with `issuer: none` or another `tls.port` the external counts as `unknown` for the render. Mailpit runs, and `mail.localhost` is proxied, when any service has `uses.mailpit`. TLS is on by default (`tls.issuer: mkcert`) and off only when a person sets `issuer: none`. A host's origin is `https://<host>` with TLS on at port 443, `https://<host>:<port>` at any other `tls.port`, and `http://<host>:<proxy_port>` with TLS off; the proxy listens on the same port it publishes, so the origin is one URL in a browser and in a container. A route whose `path` is a frontend's relative API base takes that frontend's host, in every TLS mode; any other route host is the repo's dev host when discovery cites one, else `<svc>.localhost`; the Keycloak host is the first one a repo hardcodes, else the first one a repo's dev config names, in manifest order (each other hardcoded or named one goes to `host_aliases`), else `keycloak.` plus the suffix every route host shares when it is not `localhost`, else `keycloak.localhost`. A `*.localhost` host resolves in a browser by itself and is a secure context even over HTTP; any other host needs one hosts-file line per machine, which `bin/dev hosts` prints. With TLS off, every route host is `<svc>.localhost`, an external's `<name>.localhost` (a route sharing another service's host takes the host of that host's `/` route owner, so a frontend and its `/api` backend stay one origin) and the Keycloak host `keycloak.localhost` with no `host_aliases`, whatever the repos name, since a browser treats any other host as insecure over HTTP, which breaks OIDC PKCE and `Secure` cookies; `update` rewrites the hosts and every env value carrying a proxied host or origin (a bare host included) when a person changes `tls.issuer`, `tls.port`, or `proxy_port`. A browser-facing URL a service is configured with is its origin, never `localhost:<port>`.

With TLS on, one certificate from the developer's local mkcert CA covers every proxied host, issued by `bin/dev certs` into `infra/tls/` (`cert.pem`, `key.pem`, and the CA as `ca.pem`); a repository's own certificate or key is never used. The proxy terminates TLS; service-to-service calls stay plain HTTP on `<svc>:<port>`, except a peer the code calls by an `https://` URL, whose routes are host-constrained, or that forces HTTPS, which takes the peer's origin (the constrained host the caller's dev value names) and so goes through the proxy.

### Compose: services

`compose.yaml` holds, in order: `name: <domain>`, the infra services, the proxy, the external mocks, every service, its processes, then its `<svc>-task-<name>` entries, `e2e`, then `volumes:` (each engine's data volume from the infra table and each live named volume), then `secrets:` (each `build.secrets` name as `<KEY>: {environment: <KEY>}`). Every service and process has `profiles: [<svc>]`; every infra entry, the proxy, and the external mocks have the union of the profiles of the services using them (the proxy: every service), so selecting services starts exactly the infra they need. A service's `depends_on` names each infra it uses with `condition: service_healthy`, `<engine>-provision` with `condition: service_completed_successfully`, and, when it uses keycloak, `proxy` with `condition: service_started` (OIDC discovery at boot goes through the proxy).

```yaml
  <svc>:
    profiles: [<svc>]
    image: <domain>/<svc>:${<SVC>_TAG:-unresolved}
    build:
      context: ./services/<svc>
      target: app
      additional_contexts:
        src: ${<SVC>_SNAPSHOT:-./services/<svc>}
    command: ["bash", "-c", "<profile trust prestart> && <profile prestart> && <profile migrate> && <profile web>"]
    environment:
      <KEY>: <value>
      <SECRET>: ${<SVC>_<SECRET>:-}
    depends_on:
      <engine>:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "bash", "-c", "<profile health probe>"]
      interval: 5s
      timeout: 3s
      retries: 60
      start_period: 20s
    volumes:
      - ./infra/tls/ca.pem:/devenv/ca.pem:ro      {TLS on}
    ports:
      - 127.0.0.1:<host_port>:<port>
    mem_limit: <profile memory, web>
  <svc>-<process>:
    profiles: [<svc>]
    image: <domain>/<svc>:${<SVC>_TAG:-unresolved}
    pull_policy: never
    command: ["bash", "-c", "<profile trust prestart> && <process command>"]
    environment:
      <KEY>: <value>
    volumes:
      - ./infra/tls/ca.pem:/devenv/ca.pem:ro      {TLS on}
    depends_on:
      <svc>:
        condition: service_healthy
    mem_limit: <profile memory, worker>
```

`command` is the `&&` chain of the slots that are not `none` (a profile's web and live commands carry their own `exec`; `<profile migrate>` is the manifest's `migrate` when it is not `default`). `environment` is the ordered union of the profile's `Env`, with TLS on its `Trust` env and its `Scheme` value when that is a `KEY=value`, then every `uses.*.env`, `peers.*.env`, `external.*.env`, `env`, then each secret; a key set twice keeps the later value at the first occurrence's position, so the manifest beats the profile. A process shares the web image and the service's `environment`, never migrates, and takes the profile's worker memory, else its web memory; `<process command>` is the entry's value or its `run:` half; in live mode it runs the entry's `live:` command when the manifest gives one, else the profile's live process command when the profile names one, else keeps its command (`bin/dev restart <svc>-<process>` picks up a change). A `kind: worker` service has no `ports`, `healthcheck`, or routes; its processes depend on it with `service_started`. A process with a `port` publishes nothing; routes reach it as `<svc>-<process>:<port>`. With `build.secrets` the service's `build` adds `secrets: [<KEY>, ...]`, with `build.ssh` `ssh: [default]` (the developer's agent). Each `tasks.<name>` is a `<svc>-task-<name>` entry shaped like a process (the web image, the service's environment, `<profile trust prestart> && <task command>`) with `profiles: [tasks]`, no `ports` or `healthcheck`, `depends_on` the service (`service_healthy`, a worker `service_started`), and `./local/tasks:/devenv/tasks:ro` mounted; `up` never starts it, `bin/dev task <svc> <name>` runs it once, and the live overlay switches it like a process, so it runs the same code as the service in either mode. A `profile: custom` service renders `FROM <base> AS deps`, the `apt-get` line when `packages` is set, `WORKDIR /app`, `COPY --from=src . .`, `RUN <build.install>` (with the secret and ssh mounts every install `RUN` takes), `FROM deps AS app`, then, when `build.steps` is set, one `RUN` of its entries joined with `&&`; its web and live commands are `<web>` as written (it carries its own `exec`), its health `tcp`, and it has no debug port.

`overlays/<svc>.live.yaml` switches one service and its processes to the working tree:

```yaml
services:
  <svc>:
    image: <domain>/<svc>:live
    build:
      target: deps
      additional_contexts:
        src: ${<SVC>_LIVE_SRC:-./services/<svc>}
    command: ["bash", "-c", "<profile trust prestart> && <profile prestart> && <profile migrate> && <profile live>"]
    volumes:
      - ${<SVC>_LIVE_SRC:-./services/<svc>}:/app
      - <profile live volume>      {one line per entry}
    environment:                   {only when the profile's Live env is not none}
      <KEY>: <profile live env>
    ports:
      - 127.0.0.1:<debug_port>:<profile debug port>
  <svc>-<process>:
    image: <domain>/<svc>:live
    command: ["bash", "-c", "<profile trust prestart> && <live command>"]      {only when the manifest's `live:` or the profile names one}
    volumes:
      - ${<SVC>_LIVE_SRC:-./services/<svc>}:/app
      - <profile live volume>      {one line per entry}
```

`<live command>` is the entry's `live:` command when the manifest gives one, else the profile's live process command. The `ports` entry exists only when the profile has a debug port; each `<svc>-task-<name>` gets the same image and volumes as a process. A live-only process (`processes.<name>: {live: <command>}`) is absent from `compose.yaml` and added here, with `stdin_open: true` and `tty: true` (a watcher exits when stdin closes), as a full `<svc>-<process>` entry (`profiles: [<svc>]`, the live image with `pull_policy: never`, that command, the service's environment, the live volumes, the CA mount with TLS on, `depends_on` the service as a process does, the profile's worker memory, else its web memory), its live named volumes declared in `compose.yaml` like every other. `overlays/<svc>.solo.yaml` exists for every service and adds one mock per distinct peer port, answering under the names of the peers on that port (`services: {}` when the service has no peers):

```yaml
services:
  peers-<port>:
    image: <wiremock image>
    profiles: [<svc>]
    command: ["--port", "<port>", "--global-response-templating"]
    healthcheck:
      test: ["CMD", "curl", "-fs", "http://localhost:<port>/__admin/health"]
      interval: 3s
      retries: 60
    volumes:
      - ./stubs/peers:/home/wiremock/mappings:ro
    networks:
      default:
        aliases: [<peer>, ...]
```

A seeded peer stub (`stubs/peers/<peer>/<peer>.json`, one file per peer, its calls as one mapping each under a top-level `"mappings": [ ... ]` array, since WireMock reads one object per file) matches the `Host` header against the peer's name and each of its route hosts (dots escaped; the name alone when it has no routes), so two peers on one mock never collide and a peer called by its `https://` origin through the proxy still matches, and carries the calls discovery found (a path with a `{param}` uses `urlPathPattern` with `[^/]+` in its place instead of `urlPath`; `metadata.evidence` is the calling service's `evidence` value under `peers.<peer>` (with several callers, the first in manifest order that has one), omitted when none has one):

```json
{ "mappings": [ {
  "request": { "method": "POST", "urlPath": "/payments/refunds", "headers": { "Host": { "matches": "(payments|payments\\.checkout\\.test)(:\\d+)?" } } },
  "response": { "status": 200, "jsonBody": {} },
  "metadata": { "todo": "fill the body from the payments response", "evidence": "repos/orders/app/clients/payments_client.rb:8" }
} ] }
```

### Compose: infra

Each block below sits under `services:` with its profiles; mysql and postgres get a provision service with the engine's profiles, rabbitmq one with `topology: provisioned`. Every infra healthcheck the render writes is `test: ["CMD", <the Health command's words>]` (keycloak's `["CMD", "bash", "-c", "<probe>"]`) at `interval: 3s`, `retries: 60` (mailpit keeps the image's). An infra row with a `host_port` publishes `127.0.0.1:<host_port>:<port>`. Every engine with data keeps it in a named volume (table below), so `--renew-anon-volumes` never drops data; only `bin/dev down -v` does. Keycloak keeps none: `--import-realm` imports the realm when the container is created and skips an existing one, so `bin/dev up` removes the keycloak container first (`docker compose rm -sf keycloak`) and a regenerated realm takes effect at the next `up`.

```yaml
  mysql:
    image: <image>
    command: ["--performance-schema=OFF", "--innodb-buffer-pool-size=256M", "--skip-log-bin"]
    environment:
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - mysql-data:/var/lib/mysql
    ports:
      - 127.0.0.1:<host_port>:3306
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-proot"]
      interval: 3s
      retries: 60
  mysql-provision:
    image: <image>
    depends_on:
      mysql:
        condition: service_healthy
    volumes:
      - ./infra/mysql/provision.sql:/provision.sql:ro
    entrypoint: ["sh", "-c", "mysql -h mysql -uroot -proot < /provision.sql"]
```

`infra/mysql/provision.sql`, per service using mysql (idempotent, so a service added later needs no volume reset; in the `LIKE` grant every `_` of `<user>` is escaped too; the `CREATE DATABASE` and database `GRANT` lines repeat per `databases` entry, the `CREATE DATABASE` lines are absent with `create: false`, and `grants` adds `GRANT <grants> ON *.* TO '<user>'@'%';`):

```sql
CREATE DATABASE IF NOT EXISTS `<database>`;
CREATE USER IF NOT EXISTS '<user>'@'%' IDENTIFIED BY '<user>';
GRANT ALL PRIVILEGES ON `<database>`.* TO '<user>'@'%';
GRANT ALL PRIVILEGES ON `<user>\_%`.* TO '<user>'@'%';
```

PostgreSQL takes the same shape: `postgres` with `POSTGRES_PASSWORD: postgres`, `command: ["postgres", "-c", "fsync=off", "-c", "synchronous_commit=off", "-c", "full_page_writes=off"]`, `postgres-data:/var/lib/postgresql/data` (`postgres-data:/var/lib/postgresql` from PostgreSQL 18), health `pg_isready -h 127.0.0.1 -U postgres`; `postgres-provision` runs `psql -v ON_ERROR_STOP=1 -h postgres -U postgres -f /provision.sql` with `PGPASSWORD: postgres` over:

```sql
SELECT format('CREATE ROLE %I LOGIN CREATEDB PASSWORD %L', '<user>', '<user>') WHERE NOT EXISTS (SELECT FROM pg_roles WHERE rolname = '<user>')\gexec
SELECT format('CREATE DATABASE %I OWNER %I', '<database>', '<user>') WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname = '<database>')\gexec
```

The database line repeats per `databases` entry and is absent with `create: false` (the role has `CREATEDB`).

| Engine   | Image settings and data volume                                                                                                                                                            | Health                                                              |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| redis    | `redis-data:/data`                                                                                                                                                                        | `redis-cli ping`                                                    |
| rabbitmq | `hostname: rabbitmq` (the data directory is named after it), `RABBITMQ_DEFAULT_USER: dev`, `RABBITMQ_DEFAULT_PASS: dev`, `RABBITMQ_DEFAULT_VHOST: <vhost>`; a `-management` tag, its UI proxied as `rabbitmq.localhost` to port 15672; `rabbitmq-data:/var/lib/rabbitmq` | `rabbitmq-diagnostics -q ping`                            |
| kafka    | `KAFKA_NODE_ID: 1`, `KAFKA_PROCESS_ROLES: broker,controller`, `KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093`, `KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092`, `KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER`, `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT`, `KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093`, `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1`, `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1`, `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1`, `KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"`, `KAFKA_LOG_DIRS: /var/lib/kafka/data`; `kafka-data:/var/lib/kafka/data` | `/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092` |
| keycloak | `command: ["start-dev", "--import-realm"]`, `KC_BOOTSTRAP_ADMIN_USERNAME: admin`, `KC_BOOTSTRAP_ADMIN_PASSWORD: admin`, `KC_HEALTH_ENABLED: "true"`, `KC_HOSTNAME: <keycloak origin>`, `KC_PROXY_HEADERS: xforwarded`, `./infra/keycloak:/opt/keycloak/data/import:ro`, no data volume, `mem_limit: 768m` | the bash probe below the table |
| mailpit  | none (the image ships its own `HEALTHCHECK`)                                                                                                                                              | the image's                                                         |

Keycloak's health is this bash probe (the image has bash, no curl):

```
exec 3<>/dev/tcp/127.0.0.1/9000 && printf 'GET /health/ready HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' >&3 && head -1 <&3 | grep -q ' 200 '
```

RabbitMQ with `topology: provisioned` adds `rabbitmq-provision` (`infra.curl` image, `depends_on` rabbitmq healthy, `./infra/rabbitmq/provision.sh:/provision.sh:ro`, `entrypoint: ["sh", "/provision.sh"]`) running `infra/rabbitmq/provision.sh` (`#!/bin/sh`, then `set -e`), which waits for the management API (`until curl -fsS -u dev:dev http://rabbitmq:15672/api/overview >/dev/null; do sleep 1; done`), then issues one `curl -fsS -u dev:dev -H 'content-type: application/json'` per `infra.rabbitmq.declarations` entry: `-X PUT http://rabbitmq:15672/api/exchanges/<vhost>/<exchange> -d '{"type":"<type>","durable":true}'`, `-X PUT .../api/queues/<vhost>/<queue> -d '{"durable":true}'`, `-X POST .../api/bindings/<vhost>/e/<exchange>/q/<queue> -d '{"routing_key":"<key>"}'`; services using rabbitmq then depend on it completing. The external mocks are one `external-mocks-<port>` service per distinct external port on the wiremock image with `--port <port>`, the peers template's `healthcheck` on that port (the image's own probes 8080 only), `./stubs/external:/home/wiremock/mappings:ro`, the `profiles` of the services with an external on that port, no `depends_on`, and the aliases `<name>.mock` of the externals on that port without `tls: true` (the proxy holds those); a seeded external stub (`stubs/external/<name>/<name>.json`, one file per external, its calls as one mapping each under a top-level `"mappings": [ ... ]` array) matches `Host` against `<name>\.mock(:\d+)?` and carries one mapping per `external.<name>.calls` entry, shaped as a peer's (`metadata.todo`, and `metadata.evidence` from the calling service's `evidence` under `external.<name>`).

`infra/keycloak/<realm>-realm.json` holds, in Keycloak's export shape (`clients[]`, `roles.realm[]` each `{name}`, `users[]`): `realm`, `enabled: true`; per service using keycloak one client with `clientId` `<client>` (`kind: backend` or `worker`: `secret` `<svc>-secret`, `publicClient: false`, `serviceAccountsEnabled: true`, `standardFlowEnabled` `true` with `redirectUris` `<origin>/*` per route host when it has routes, else `false`; `kind: frontend`: `publicClient: true`, `standardFlowEnabled: true`, `redirectUris` `<origin>/*` per route host and `webOrigins` `+`); the union of every `uses.keycloak.roles` and every user's `roles` as realm roles; and every `users` entry with a fixed `id` (the UUID v5 of the username in the DNS namespace, so the token `sub` is stable for seed data), `username`, `firstName` and `lastName` both the username, `email` `<username>@example.test` (the username itself when it contains `@`), `emailVerified: true`, `enabled: true`, `credentials` one `password` (its `password`, else the username), not temporary, and its `realmRoles`. A `protocol: saml` client has `clientId` its `entity_id`, `protocol` `saml`, `redirectUris` `[<acs>]`, and `attributes` `saml_assertion_consumer_url_post` `<acs>` and `saml.client.signature` `"false"`. `service_roles` adds a user `service-account-<client>` with `serviceAccountClientId` `<client>`, `enabled: true` (an import without it disables the account and the client-credentials grant fails), and, per `<owner>/<role>` entry, `clientRoles` `{<owner>: [<role>]}` (`realm-management/manage-users` gives `{realm-management: [manage-users]}`). With `host_aliases`, keycloak drops `KC_HOSTNAME` (start-dev then derives each URL from the forwarded host, so every alias answers with its own issuer) and the Caddyfile proxies each alias like the Keycloak host. `local/keycloak-realm.json`, when present, is merged into the generated realm before it is written: objects key by key, arrays of objects by `clientId`, `username`, `name`, or `alias` (the local entry replaces the generated one), other arrays appended. A fixed IdP signing key (apps that pin the IdP certificate fingerprint) lives there as a key-provider component, a person's decision; the README then states the SHA-256 of the certificate's DER bytes (the base64 value decoded) for comparing with the pinned value.

### Proxy and e2e

```yaml
  proxy:
    image: <proxy image>
    profiles: [<every svc>]
    volumes:
      - ./infra/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - ./local/caddy:/etc/caddy/local:ro
      - ./infra/tls:/certs:ro
    ports:
      - 127.0.0.1:<listen port>:<listen port>
    networks:
      default:
        aliases: [<every proxied host and container-only host>]
```

`<listen port>` is `tls.port` with TLS on, else `proxy_port`; the `/certs` mount exists only with TLS on. `infra/caddy/Caddyfile` holds, after the header, the global block, then one site block per proxied host, then per container-only host, addressed by its origin, in this order: route hosts in manifest order, the Keycloak host and its aliases, `mail.localhost`, `rabbitmq.localhost`, the container-only hosts; with one `handle` per route of that host (most specific path first; a path other than `/` is matched by a named matcher `@<name> path <path> <path>/*` on the line before its `handle @<name>`, `<name>` the path without its leading `/` with every `/` and `-` as `_` (`/api/v2` -> `@api_v2`), suffixed `_<n>`, the route's position among the host's routes, when two of them map to one name, since an inline matcher is a single token) and `reverse_proxy <svc>:<port>`; the Keycloak host proxies `keycloak:8080`, `rabbitmq.localhost` `rabbitmq:15672`, `mail.localhost` `mailpit:8025`, each a bare `reverse_proxy` line, the site having no routes. A route with `process` proxies `<svc>-<process>:<port>`; an external route proxies `external-mocks-<port>:<port>` with `header_up Host <name>.mock` inside its `reverse_proxy` block, so its stubs match, as does each container-only host's site. A route's `headers` entry `<Header>: <cookie>` adds, inside that route's `handle` (`<id>` the `<Header>` lower-cased with `-` as `_`; matcher names are scoped to their `handle`), `@<id>_set header_regexp Cookie (^|;\s*)<cookie>=[^;]+`, `@<id>_unset not header_regexp Cookie (^|;\s*)<cookie>=[^;]+` (regex characters in `<cookie>` escaped), `request_header @<id>_set <Header> {http.request.cookie.<cookie>}`, and `request_header @<id>_unset -<Header>`: each branch has its own matcher, so a client-sent header is always replaced or removed whatever order Caddy sorts the two into (an absent cookie is null, which `== ""` never matches, so the placeholder would otherwise reach the backend as a literal). Every site block ends with `import /etc/caddy/local/sites/<host>.caddy*` and the file ends with `import /etc/caddy/local/*.caddy` (globs, so an absent file is no error): a person adds header mappings or routes in `local/caddy/` without forking the file. Caddy keeps the `Host` header and adds `X-Forwarded-*`. With TLS off the `tls` line is absent and the origin is `http://`.

```
# generated by task-domain-devenv from devenv.yaml - edit devenv.yaml or compose.local.yaml
{
  auto_https off
}
https://shop.checkout.test {
  tls /certs/cert.pem /certs/key.pem
  @api path /api /api/*
  handle @api {
    reverse_proxy orders:3000
  }
  handle {
    reverse_proxy checkout-web:3000
  }
  import /etc/caddy/local/sites/shop.checkout.test.caddy*
}
import /etc/caddy/local/*.caddy
```

`e2e` exists only when a service is `kind: frontend`:

```yaml
  e2e:
    image: <playwright image>
    profiles: [e2e]
    network_mode: service:proxy
    working_dir: /e2e
    volumes:
      - ./e2e:/e2e
    environment:
      BASE_URL: <first frontend origin>
    command: ["sh", "-c", "npm install --no-audit --no-fund && npx playwright test"]
```

Sharing the proxy's network makes every proxied host land on the proxy: a `*.localhost` host through Chromium's built-in loopback, any other through the proxy's aliases. The seeded `e2e/` holds `package.json` pinning `@playwright/test` to the image's version, `playwright.config.ts` reading `BASE_URL` (with `ignoreHTTPSErrors: true` unless TLS is off at seeding), and one `tests/<flow>.spec.ts` per flow other than `all` whose members include a frontend, each opening the base URL and marked `test.fixme` for a person to write.

### bin/dev

```bash
#!/usr/bin/env bash
# generated by task-domain-devenv from devenv.yaml - edit devenv.yaml or compose.local.yaml
# bin/dev up [flow|service...]   start (default: all)      bin/dev solo <svc>    one service, peers mocked
# bin/dev wt <svc> <branch>      worktree + live mode       bin/dev status        sources, modes, containers
# bin/dev e2e [flow|service...]  start, then Playwright     bin/dev down [-v]     stop (-v: drop data)
# bin/dev certs                  TLS certificate (mkcert)   bin/dev hosts         hosts-file lines to add
# bin/dev task <svc> <name>      one-shot from devenv.yaml tasks
# anything else is passed to docker compose (logs -f <svc>, ps, restart <svc>, exec <svc> bash)
set -euo pipefail
cd "$(dirname "$0")/.."
DOMAIN=<domain>
SERVICES="<svc> <svc>"
TLS=<mkcert or none>
HOSTS="<every proxied host>"
CERT_HOSTS="<every container-only host>"
REPOS="$(cd ../repos && pwd)"
[ -f sources.env ] || cp sources.env.example sources.env
set -a; . ./sources.env; . infra/flows.env; set +a

key() { printf '%s' "$1" | tr 'a-z/-' 'A-Z__'; }

profiles() {
  list=""
  for a in "$@"; do f="FLOW_$(key "$a")"; list="$list ${!f:-$a}"; done
  echo $list | tr ' ' ','
}

resolve() {  # $1 profiles, $2 an overlay appended before compose.local.yaml (solo)
  local s k v m src mode abs sha snap files out
  [ "$TLS" = none ] || [ -f infra/tls/cert.pem ] || { echo "no certificate - run bin/dev certs" >&2; exit 1; }
  files=compose.yaml; out=""
  for s in $SERVICES; do
    k=$(key "$s"); v="${k}_SRC"; m="${k}_MODE"
    src=${!v:-../repos/$s}; mode=${!m:-pinned}
    [ -d "$src" ] || { echo "$s: source $src not found" >&2; exit 1; }
    abs=$(cd "$src" && pwd)
    if [ "$mode" = live ]; then
      case "$abs/" in "$REPOS"/*) echo "$s: live never mounts repos/ - run bin/dev wt $s <branch>" >&2; exit 1;; esac
      files="$files:overlays/$s.live.yaml"
      out="$out${k}_LIVE_SRC=$(cd "$src" && { pwd -W 2>/dev/null || pwd; })\n"
    else
      sha=$(git -C "$src" rev-parse --short=12 HEAD); snap=.cache/src/$s-$sha
      [ -d "$snap" ] || { rm -rf "$snap.tmp"; mkdir -p "$snap.tmp"; git -C "$src" archive HEAD | tar -x -C "$snap.tmp"; mv "$snap.tmp" "$snap"; }
      [ -z "$(git -C "$src" --no-optional-locks status --porcelain)" ] || echo "note: $s pinned at $sha - uncommitted changes are not included" >&2
      out="$out${k}_SNAPSHOT=./$snap\n${k}_TAG=$sha\n"
    fi
  done
  [ -z "${2:-}" ] || files="$files:$2"
  [ -f compose.local.yaml ] && files="$files:compose.local.yaml"
  { printf 'COMPOSE_FILE=%s\nCOMPOSE_PATH_SEPARATOR=:\nCOMPOSE_PROFILES=%s\n' "$files" "$1"
    grep -E '^[A-Z0-9_]+=' sources.env || true
    printf '%b' "$out"; } > .env
}

cmd=${1:-help}; [ $# -gt 0 ] && shift
case "$cmd" in
  up)   resolve "$(profiles "${@:-all}")"; docker compose rm -sf keycloak >/dev/null 2>&1 || true
        docker compose up -d --build --wait --renew-anon-volumes --remove-orphans ;;
  solo) s=${1:?service}; resolve "$s" "overlays/$s.solo.yaml"; docker compose --profile '*' stop
        docker compose up -d --build --wait --renew-anon-volumes --remove-orphans ;;
  wt)   s=${1:?service}; b=${2:?branch}; d="wt/$s/${b//\//-}"; k=$(key "$s")
        [ "$(git -C "../repos/$s" rev-parse --abbrev-ref HEAD)" != "$b" ] || { echo "$s: $b is checked out in repos/$s - name another branch" >&2; exit 1; }
        git -C "../repos/$s" worktree add "$(pwd)/$d" "$b"
        { grep -Ev "^(${k}_SRC|${k}_MODE)=" sources.env || true; printf '%s_SRC=./%s\n%s_MODE=live\n' "$k" "$d" "$k"; } > sources.env.tmp
        mv sources.env.tmp sources.env ;;
  status) for s in $SERVICES; do
            k=$(key "$s"); v="${k}_SRC"; m="${k}_MODE"; src=${!v:-../repos/$s}
            dirty=$([ -n "$(git -C "$src" --no-optional-locks status --porcelain 2>/dev/null)" ] && echo dirty || true)
            printf '%-24s %-7s %-44s %s %s %s\n' "$s" "${!m:-pinned}" "$src" \
              "$(git -C "$src" rev-parse --abbrev-ref HEAD 2>/dev/null)" "$(git -C "$src" rev-parse --short HEAD 2>/dev/null)" "$dirty"
          done
          [ -f .env ] && docker compose ps || true ;;
  e2e)  resolve "$(profiles "${@:-all}")"; docker compose up -d --build --wait --renew-anon-volumes --remove-orphans
        docker compose run --rm e2e ;;
  task) s=${1:?service}; t=${2:?task}; [ -f .env ] || resolve "$(profiles "$s")"; docker compose --profile "$s" run --rm "$s-task-$t" ;;
  down) docker compose --profile '*' down ${1+"$@"} ;;
  certs) command -v mkcert >/dev/null || { echo "install mkcert, then run mkcert -install where the browser runs" >&2; exit 1; }
         mkdir -p infra/tls && mkcert -cert-file infra/tls/cert.pem -key-file infra/tls/key.pem $HOSTS $CERT_HOSTS
         cp "$(mkcert -CAROOT)/rootCA.pem" infra/tls/ca.pem ;;
  hosts) for h in $HOSTS; do case "$h" in *.localhost) ;; *) echo "127.0.0.1 $h" ;; esac; done ;;
  help) sed -n '3,8p' bin/dev ;;
  *)    docker compose "$cmd" ${1+"$@"} ;;
esac
```

`resolve` resolves every service, selected or not, so the Compose model has every image tag; `solo` goes through it with the solo overlay, under the same project, so `down`, `logs`, and `ps` reach a solo stack like any other. `docker compose run --rm e2e` enables the `e2e` profile for that run on top of `COMPOSE_PROFILES`. `infra/flows.env` holds one `FLOW_<NAME>="<svc> <svc>"` line per manifest flow, `<NAME>` the flow key upper-cased with `-` and `/` as `_`. `sources.env.example` holds, per service, `# <SVC>_SRC=../repos/<svc>`, `# <SVC>_MODE=pinned`, and `# <SVC>_<SECRET>=` per secret, then `# <KEY>=` per distinct build secret: every line commented, because `bin/dev` sources the file and an empty assignment would override a value the developer's shell exports. `solo` stops every running service first (`docker compose --profile '*' stop`), so the mocks alone answer the peers' names; the next `up` restarts the stack.

### Dev Container and README

`.devcontainer/<svc>/devcontainer.json` for every service:

```jsonc
// generated by task-domain-devenv from devenv.yaml - edit devenv.yaml or compose.local.yaml
{
  "name": "<svc> (<domain>, live)",
  "dockerComposeFile": ["../../compose.yaml", "../../overlays/<svc>.live.yaml", "../../compose.local.yaml"],
  "service": "<svc>",
  "runServices": ["<svc>"],
  "workspaceFolder": "/app",
  "overrideCommand": false,
  "shutdownAction": "none",
  "customizations": { "vscode": { "extensions": [<profile extensions, each a JSON string>] } }
}
```

It joins the running stack: `bin/dev up` writes the `<SVC>_LIVE_SRC` and `COMPOSE_PROFILES` it reads into `.env`, so the service is set to `live` and started before the container is opened. `README.md` holds, in order: what the folder is (one paragraph); the commands (the `bin/dev` header lines); modes and source mapping (`sources.env`, `bin/dev wt`, pinned is committed `HEAD`, live is the working tree and never `repos/`); with TLS on, the one-time setup (`mkcert -install` where the browser runs, on Windows the Windows side, with WSL pointing `CAROOT` at the same CA; then `bin/dev certs`, again whenever a proxied host is added) and the `bin/dev hosts` lines; the browser URLs (one origin per route host); a table of services (`| Service | Profile | Kind | Port | Host port | Debug port | Uses | Peers |`); the secrets each service needs in `sources.env`, and the build secrets with where they are read from; the container-only hosts, with the warning never to add them to a hosts file; the realm's IdP certificate fingerprint when it carries one; the `decisions`; and the open unknowns, one line each: the manifest's `unknowns`, then each profile block's `Unknowns` entries.

## Output Format

Rendering writes the files above exactly, and they are its whole deliverable (the consuming workflow reports them). Invoked standalone, the verification block:

```
## Devenv layout check

- **Root:** {path}/devenv
- **Manifest:** {valid | invalid - <first violation>}
- **Files:** {n} expected, {n} present, {n} missing: {paths | none}
- **Header:** {present on every present regenerate file but the realm JSON and `sources.env.example` | missing in: <paths>}
- **Unique ports:** {yes | collision: <port> - <owners>}
- **Pinned images:** {yes | unpinned: <manifest field, or file: compose service> - <image>}
- **TLS:** {off - issuer none | mkcert on port <n>, certificate covers every proxied and container-only host | mkcert on port <n>, missing for: <hosts> - run bin/dev certs | mkcert on port <n>, certificate not checked - <reason>}
- **Unknowns open:** {n}: {the manifest's `unknowns` lines, then the profile `Unknowns` lines `README.md` lists | none}
```

`Unknowns open` lists the manifest's `unknowns` lines, then the profile `Unknowns` lines `README.md` lists, the manifest's alone with no `README.md`. `Manifest` checks the fields, enums, flow members (each a service key), the profile fields the Manifest section names (spring `module` for a multi-module build, go `main` and `tools`, custom `base` and `web`), and the hosts (a route host or the Keycloak host other than `*.localhost`, or any `host_aliases` entry, while `tls.issuer` is `none` is a violation); ports and images have their own lines. `Files` expected is every `regenerate` file the manifest implies plus every `seed` path it implies, for the services the render includes (one an `unknown` keeps out implies none), each stub folder, `e2e/`, and each `.gitkeep` one path, the manifest itself never, checked for presence only; `Header` checks the `regenerate` files present (`sources.env.example` carries its own first line); `Pinned images` checks every `image` in the manifest and every pulled `image` in `compose.yaml` and `overlays/*.solo.yaml` (infra, proxy, external and peer mocks, `e2e`; a service's own `<domain>/<svc>:...` image excluded), a floating tag or a rendered tag differing from the manifest's unpinned whatever `decisions` says; `TLS` reads the certificate's subject alternative names (`openssl x509 -in infra/tls/cert.pem -noout -ext subjectAltName`) against the proxied and container-only hosts; with no `infra/tls/cert.pem` it reads `missing for:` every one of them, and `certificate not checked - <reason>` when `openssl` is unavailable or the file does not parse.

## Avoid

- Mounting a repository's own TLS certificate or key, or a second CA next to the mkcert one (a committed development IdP signing key goes only into `local/keycloak-realm.json`, by a person's decision)
- Leaving an infra service without a profile one of its dependents has, which makes Compose refuse that selected service
- Bind-mounting anything under `repos/`

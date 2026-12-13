# Sovereign Federated Catalogue: API server

[![Docker Pulls](https://img.shields.io/docker/pulls/wamarobert/federated-catalogue-server?logo=docker&label=pulls)](https://hub.docker.com/r/wamarobert/federated-catalogue-server)
[![Image Size](https://img.shields.io/docker/image-size/wamarobert/federated-catalogue-server/latest?logo=docker&label=size)](https://hub.docker.com/r/wamarobert/federated-catalogue-server/tags)
[![Version](https://img.shields.io/docker/v/wamarobert/federated-catalogue-server?sort=date&label=tag)](https://hub.docker.com/r/wamarobert/federated-catalogue-server/tags)
![Platforms](https://img.shields.io/badge/platforms-amd64%20%7C%20arm64-2496ED?logo=docker)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/LICENSE)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![W3C VC 2.0](https://img.shields.io/badge/W3C-Verifiable%20Credentials%202.0-005A9C)
[![GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github)](https://github.com/data-lab01/sovereign-federated-catalogue)

The **Sovereign Federated Catalogue** lets organisations publish and discover **verifiable
descriptions** of themselves, their services and their data, while keeping control of their own
data, in line with European data-space principles (Gaia-X, IDSA, the EU Data Strategy).

This image is the **catalogue API server**. It:

- accepts W3C Verifiable Credentials (VC 1.1, VC 2.0, Gaia-X Loire, JWT-VC);
- checks their structure, signatures and schemas, and stores them;
- indexes every claim in a graph that can be searched with SPARQL (RDF 1.2), so a record can be
  traced back to the credential that asserted it;
- protects every operation with role-based access through Keycloak.

It is based on the [Eclipse XFSC Federated Catalogue](https://github.com/eclipse-xfsc/federated-catalogue)
and adds security and indexing fixes, among them a privilege-escalation fix, blank-node and
named-graph indexing, rejection of malformed JSON, and clear `400` answers for invalid queries.

## The image family

| Image | Role |
|---|---|
| **`wamarobert/federated-catalogue-server`** | Catalogue API (this image) |
| [`wamarobert/federated-catalogue-portal`](https://hub.docker.com/r/wamarobert/federated-catalogue-portal) | Web portal with organisation branding |
| [`wamarobert/federated-catalogue-fuseki`](https://hub.docker.com/r/wamarobert/federated-catalogue-fuseki) | Graph store (Apache Jena Fuseki, RDF 1.2) |

The server also needs **PostgreSQL** and **Keycloak** (26), and optionally **NATS** for change events.

## Quick start

The complete system, with Keycloak, the database, the graph store, the portal and a full
university reference model, starts with one command:

```bash
git clone https://github.com/data-lab01/sovereign-federated-catalogue.git
cd sovereign-federated-catalogue
echo "127.0.0.1 key-server" | sudo tee -a /etc/hosts
examples/umu/start-local.sh
```

Then open http://localhost:8000. The
[setup guide](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/setup-guide.md)
takes a system administrator through every step, in order.

To run this image on its own against existing services:

```bash
docker run -d --name fc-server -p 8087:8081 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://db.example.org:5432/fed_cat \
  -e SPRING_DATASOURCE_USERNAME=fc \
  -e SPRING_DATASOURCE_PASSWORD='<database password>' \
  -e KEYCLOAK_AUTH_SERVER_URL=https://login.example.org \
  -e KEYCLOAK_REALM=federated-catalogue-realm \
  -e KEYCLOAK_CREDENTIALS_SECRET='<client secret>' \
  -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=https://login.example.org/realms/federated-catalogue-realm \
  -e GRAPHSTORE_IMPL=fuseki \
  -e GRAPHSTORE_FUSEKI_URI=http://fuseki.example.org:3030/ds \
  wamarobert/federated-catalogue-server:d1bc9ac
```

Check it: `curl http://localhost:8087/actuator/health` returns `{"status":"UP"}`. The API reference is
at http://localhost:8087/api/docs.

## Configuration

Spring Boot settings, given as environment variables:

| Variable | Purpose | Example |
|---|---|---|
| `SPRING_DATASOURCE_URL`, `_USERNAME`, `_PASSWORD` | PostgreSQL database | `jdbc:postgresql://postgres:5432/fed_cat` |
| `KEYCLOAK_AUTH_SERVER_URL` | Keycloak base address | `http://key-server:8090` |
| `KEYCLOAK_REALM` | Realm name | `federated-catalogue-realm` |
| `KEYCLOAK_CREDENTIALS_SECRET` | Secret of client `federated-catalogue` | from Keycloak |
| `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI` | Token issuer the API trusts | `<keycloak>/realms/<realm>` |
| `GRAPHSTORE_IMPL` | Graph store: `fuseki` or `neo4j` | `fuseki` |
| `GRAPHSTORE_FUSEKI_URI` | Fuseki dataset | `http://fuseki:3030/ds` |
| `GRAPHSTORE_NEO4J_URI`, `GRAPHSTORE_USER`, `GRAPHSTORE_PASSWORD` | Neo4j, when used | `bolt://neo4j:7687` |
| `PUBLISHER_IMPL`, `PUBLISHER_URL` | Change events: `nats` or `none` | `nats://nats:4222` |
| `FEDERATED_CATALOGUE_VERIFICATION_VC_SIGNATURE` / `_VP_SIGNATURE` | Require signed credentials | `true` in production |
| `FEDERATED_CATALOGUE_ENABLED_TRUST_FRAMEWORKS` | Trust frameworks to enforce | `gaia-x` |
| `DATASTORE_FILE_PATH` | Where uploaded files are stored; mount a volume | `/app/datastore` |
| `JAVA_TOOL_OPTIONS` | JVM options (memory, trust store) | `-Xmx2g` |

## Ports and health

| Port | Use |
|---|---|
| `8081` | REST API, `/api/docs`, `/actuator/health` |

## Tags

| Tag | Meaning |
|---|---|
| `d1bc9ac` (short commit) | Immutable build of that commit on GitHub. **Use this in production.** |
| `latest` | Most recent build. For trials only. |

Each image carries OCI labels (`org.opencontainers.image.source`, `.revision`) linking it to its
exact source commit.

## Security

- Runs as a **non-root** user (UID 1000).
- Contains **no secrets**: pass them at run time, preferably from a secret store.
- In production, turn on signature checks and enforce a trust framework.
- Report vulnerabilities privately; see
  [SECURITY.md](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/SECURITY.md).

## Documentation

- [Setup guide for system administrators](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/setup-guide.md)
- [Administration: roles and sign-in accounts](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/administration.md)
- [Docker guide](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docker/README.md)
- [Kubernetes deployment model](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/examples/umu/deployment/DEPLOYMENT.md)
- [Changelog](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/CHANGELOG.md)

## License

Apache License 2.0. Based on the Eclipse XFSC Federated Catalogue; see `LICENSE` and `NOTICE` in
the source repository. Maintained by **Robert Bakyayita**.

# Sovereign Federated Catalogue: graph store (Fuseki)

[![Docker Pulls](https://img.shields.io/docker/pulls/wamarobert/federated-catalogue-fuseki?logo=docker&label=pulls)](https://hub.docker.com/r/wamarobert/federated-catalogue-fuseki)
[![Image Size](https://img.shields.io/docker/image-size/wamarobert/federated-catalogue-fuseki/latest?logo=docker&label=size)](https://hub.docker.com/r/wamarobert/federated-catalogue-fuseki/tags)
[![Version](https://img.shields.io/docker/v/wamarobert/federated-catalogue-fuseki?sort=date&label=tag)](https://hub.docker.com/r/wamarobert/federated-catalogue-fuseki/tags)
![Platforms](https://img.shields.io/badge/platforms-amd64%20%7C%20arm64-2496ED?logo=docker)
![Apache Jena](https://img.shields.io/badge/Apache%20Jena%20Fuseki-6.2.0-D22128?logo=apache)
![RDF 1.2](https://img.shields.io/badge/RDF-1.2%20%7C%20SPARQL%201.2-0B6E99)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/LICENSE)
[![GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github)](https://github.com/data-lab01/sovereign-federated-catalogue)

The graph store of the **Sovereign Federated Catalogue**: **Apache Jena Fuseki 6.2.0** with
**RDF 1.2** (triple terms), so every claim the catalogue indexes stays linked to the credential that
asserted it, and can be searched with SPARQL.

The image is small and runs without root:

- a minimal Java runtime built with `jlink`, on Alpine Linux;
- runs as user `fuseki` (UID 1000);
- the Fuseki release is verified by checksum when the image is built.

## The image family

| Image | Role |
|---|---|
| [`wamarobert/federated-catalogue-server`](https://hub.docker.com/r/wamarobert/federated-catalogue-server) | Catalogue API |
| [`wamarobert/federated-catalogue-portal`](https://hub.docker.com/r/wamarobert/federated-catalogue-portal) | Web portal |
| **`wamarobert/federated-catalogue-fuseki`** | Graph store (this image) |

## Quick start

```bash
docker volume create fc-graph
docker run -d --name fuseki -p 3030:3030 \
  -v fc-graph:/fuseki/databases \
  -e JAVA_OPTIONS="-Xmx1g" \
  wamarobert/federated-catalogue-fuseki:42ce7d4 \
  --tdb2 --loc=/fuseki/databases/ds --update /ds
```

Check it: `curl -s http://localhost:3030/ds` answers. Point the API server at it with
`GRAPHSTORE_IMPL=fuseki` and `GRAPHSTORE_FUSEKI_URI=http://fuseki:3030/ds`.

## Configuration

| Setting | Purpose | Default |
|---|---|---|
| `JAVA_OPTIONS` | JVM memory | `-Xmx2048m -Xms2048m` |
| Arguments | Fuseki command line: storage, dataset, update permission | none; give them as above |
| `/fuseki/databases` | Data; **mount a volume** to keep it | |
| `/fuseki/logs` | Logs | |

## Ports

| Port | Use |
|---|---|
| `3030` | SPARQL query and update endpoints for dataset `/ds` |

## Security

- **Do not expose port 3030 publicly.** With `--update` it accepts writes; only the catalogue API
  should reach it, on a private network.
- The graph can always be rebuilt from the catalogue database (`POST /admin/graph/rebuild` on the
  API), so losing it costs time, not data.

## Tags

| Tag | Meaning |
|---|---|
| `42ce7d4` (short commit) | Immutable build. **Use this in production.** |
| `latest` | Most recent build. For trials only. |

## License

Apache License 2.0 (this image and Apache Jena). Part of the
[Sovereign Federated Catalogue](https://github.com/data-lab01/sovereign-federated-catalogue).
Maintained by **Robert Bakyayita**.

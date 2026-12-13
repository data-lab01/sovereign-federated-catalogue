# Sovereign Federated Catalogue: portal

[![Docker Pulls](https://img.shields.io/docker/pulls/wamarobert/federated-catalogue-portal?logo=docker&label=pulls)](https://hub.docker.com/r/wamarobert/federated-catalogue-portal)
[![Image Size](https://img.shields.io/docker/image-size/wamarobert/federated-catalogue-portal/latest?logo=docker&label=size)](https://hub.docker.com/r/wamarobert/federated-catalogue-portal/tags)
[![Version](https://img.shields.io/docker/v/wamarobert/federated-catalogue-portal?sort=date&label=tag)](https://hub.docker.com/r/wamarobert/federated-catalogue-portal/tags)
![Platforms](https://img.shields.io/badge/platforms-amd64%20%7C%20arm64-2496ED?logo=docker)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/LICENSE)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Keycloak](https://img.shields.io/badge/sign--in-Keycloak%20OIDC-4D4D4D?logo=keycloak)
[![GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github)](https://github.com/data-lab01/sovereign-federated-catalogue)

The web portal of the **Sovereign Federated Catalogue**: the place where an organisation's people
sign in, and where its administrators manage participants, users and roles. Catalogue
administrators also get dashboards, trust frameworks, schema modules and graph maintenance.

It is a **brandable** portal. Name, organisation, colours, logo, help link, footer and credit are
set at deploy time, without rebuilding, and are checked when the portal starts. A ready-made
profile, `umu`, brands it for **Uganda Martyrs University**, the project's reference organisation.

## The image family

| Image | Role |
|---|---|
| [`wamarobert/federated-catalogue-server`](https://hub.docker.com/r/wamarobert/federated-catalogue-server) | Catalogue API |
| **`wamarobert/federated-catalogue-portal`** | Web portal (this image) |
| [`wamarobert/federated-catalogue-fuseki`](https://hub.docker.com/r/wamarobert/federated-catalogue-fuseki) | Graph store (Apache Jena Fuseki, RDF 1.2) |

## Quick start

The whole system, including this portal, starts with one command from the
[source repository](https://github.com/data-lab01/sovereign-federated-catalogue#quick-start).
See the [setup guide](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/setup-guide.md).

To run the portal on its own against an existing API server and Keycloak:

```bash
docker run -d --name fc-portal -p 8000:8088 \
  -e FEDERATED_CATALOGUE_BASE_URI=http://fc-server:8081 \
  -e KEYCLOAK_REALM=federated-catalogue-realm \
  -e SPRING_SECURITY_OAUTH2_CLIENT_PROVIDER_KEYCLOAK_ISSUER_URI=https://login.example.org/realms/federated-catalogue-realm \
  -e SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_FC_CLIENT_OIDC_CLIENT_SECRET='<client secret>' \
  -e PORTAL_BRANDING_NAME="Example Federated Catalogue" \
  -e PORTAL_BRANDING_ORGANISATION="Example University" \
  -e PORTAL_BRANDING_PRIMARY_COLOUR="#1F3A5F" \
  wamarobert/federated-catalogue-portal:d1bc9ac
```

Open http://localhost:8000. Add `http://localhost:8000/*` to the *Valid redirect URIs* of client
`federated-catalogue` in Keycloak, or sign-in is refused.

## Configuration

### Connection

| Variable | Purpose |
|---|---|
| `FEDERATED_CATALOGUE_BASE_URI` | Address of the API server, as seen from the portal |
| `KEYCLOAK_REALM` | Realm name (default `federated-catalogue-realm`) |
| `SPRING_SECURITY_OAUTH2_CLIENT_PROVIDER_KEYCLOAK_ISSUER_URI` | `<keycloak>/realms/<realm>` |
| `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_FC_CLIENT_OIDC_CLIENT_SECRET` | Secret of client `federated-catalogue` |

### Branding

| Variable | Shown as | Default |
|---|---|---|
| `PORTAL_BRANDING_NAME` | Header, browser tab, welcome card | `Federated Catalogue` |
| `PORTAL_BRANDING_ORGANISATION` | Organisation line | empty |
| `PORTAL_BRANDING_TAGLINE` | Sign-in page text | generic sign-in text |
| `PORTAL_BRANDING_PRIMARY_COLOUR`, `PORTAL_BRANDING_ACCENT_COLOUR` | Colours, `#RRGGBB` | `#000094` |
| `PORTAL_BRANDING_LOGO_URL` | Logo | none |
| `PORTAL_BRANDING_SUPPORT_URL` | Help link | none |
| `PORTAL_BRANDING_FOOTER_TEXT` | Footer | empty |
| `PORTAL_BRANDING_CREDIT` | Credit line | empty (hidden) |
| `SPRING_PROFILES_ACTIVE=umu` | All of the above for Uganda Martyrs University | |

An invalid value, such as a colour that is not `#RRGGBB` or a link that is neither `http(s)` nor a site path, stops the
portal at startup with a clear message. The active branding can be read at `/branding`.

## Ports

| Port | Use |
|---|---|
| `8088` | Web portal, `/branding` |

## Tags

| Tag | Meaning |
|---|---|
| `d1bc9ac` (short commit) | Immutable build of that commit. **Use this in production.** |
| `latest` | Most recent build. For trials only. |

## Security

- Runs as a **non-root** user (UID 1000); contains **no secrets**.
- Sign-in uses OpenID Connect with Keycloak; what each person sees and does follows their roles.
- Serve it over HTTPS in production, and list only the real portal address in Keycloak.
- Report vulnerabilities privately; see
  [SECURITY.md](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/SECURITY.md).

## Documentation

- [Setup guide for system administrators](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/setup-guide.md)
- [Administration: roles and sign-in accounts](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/administration.md)
- [Adapting the portal and model to another organisation](https://github.com/data-lab01/sovereign-federated-catalogue/blob/main/docs/adapting-to-another-organisation.md)

## License

Apache License 2.0. Based on the Eclipse XFSC Federated Catalogue. Maintained by **Robert Bakyayita**.

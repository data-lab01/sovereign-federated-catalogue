# Sovereign Federated Catalogue: system administrator setup guide

This guide takes a system administrator from an empty machine to a working Federated Catalogue,
in the order the work has to be done. Each step says **who** does it, **what** to run, and **how
to know it is done** before moving on.

Built by Robert Bakyayita.

| If you want to… | Follow |
|---|---|
| Install on one machine for evaluation, training or development | **Part A** (about 30 minutes) |
| Install for real users on Kubernetes | **Part B** (about one day, plus DNS and certificates) |
| Bring an organisation and its people on board, after either install | **Part C** |
| Check readiness before announcing the service | **Part D** |
| Keep it running | **Part E** |

Detailed references: [administration guide](administration.md) (roles and everyday tasks),
[Docker guide](../docker/README.md), [production deployment model](../examples/umu/deployment/DEPLOYMENT.md),
[adapting to another organisation](adapting-to-another-organisation.md).

---

## The order at a glance

```
 1. Prepare the machine          ──►  2. Get the software       ──►  3. Configure
 4. Start the platform           ──►  5. Secure Keycloak        ──►  6. Create your own administrator
 7. Verify the installation      ──►  8. Register the organisation  (Part C)
 9. Create the organisation's administrators  ──►  10. They create their users
11. Publishers add records       ──►  12. Go-live checklist (Part D)  ──►  13. Operations (Part E)
```

Do not skip ahead: each step depends on the one before it. Identity (Keycloak) must be secured
before any real person gets an account, and the organisation must be registered before its users
can be created, because every user belongs to an organisation.

---

# Part A: Install on one machine (Docker Compose)

### Step A1. Prepare the machine

**Who:** system administrator. **Needs:** administrator rights on the machine.

| Requirement | Version / size | Check |
|---|---|---|
| Docker Desktop or Docker Engine with Compose v2 | 24+; at least **8 GB RAM** and **15 GB disk** for Docker | `docker compose version` |
| Java (JDK) | 21 | `java -version` |
| Maven | 3.9+ | `mvn -v` |
| Git with Git LFS, curl, jq | any recent | `git lfs version; jq --version` |
| Hurl (for the test suite) | 4+ | `hurl --version` |

Free these ports, or change them later in `docker/local.env`: 8000 (portal), 8087 (API),
8090/8091 (Keycloak), 5433 (Postgres), 3330 (Fuseki), 7474/7687 (Neo4j), 4222/8222 (NATS), 8089.

Make the sign-in server name resolve to this machine:

```bash
echo "127.0.0.1 key-server" | sudo tee -a /etc/hosts
```

**Done when** all checks print a version and `ping -c1 key-server` answers from 127.0.0.1.

### Step A2. Get the software

```bash
git clone https://github.com/data-lab01/sovereign-federated-catalogue.git
cd sovereign-federated-catalogue
```

**Done when** `ls` shows `docker/`, `examples/` and `docs/`.

### Step A3. Configure

Settings live in two files in `docker/`:

- `dev.env`: shared defaults, in git. **Do not edit.**
- `local.env`: this machine's values and secrets. Git ignores it.

For a first installation you need nothing in `local.env`: the start script creates it. Add values
only when you have to change something:

```bash
# examples, only if needed
echo "POSTGRES_HOST_PORT=5434" >> docker/local.env           # port 5433 already taken
echo "PORTAL_PROFILE=umu"      >> docker/local.env           # portal branding profile
chmod 600 docker/local.env
```

The full list of settings is in [Docker guide §4](../docker/README.md#4-configuration).

**Done when** you have decided on ports and branding. The defaults suit most machines.

### Step A4. Start the platform

```bash
examples/umu/start-local.sh
```

The script runs, in order:

1. Builds the API and portal (first run only, 3 to 5 minutes).
2. Starts Keycloak and reads the client secret Keycloak generated into `docker/local.env`
   (first run only).
3. Starts all containers.
4. Waits until Keycloak, the API and the portal are healthy.
5. Loads the Uganda Martyrs University reference data: participant, records and sample accounts.

Use `--no-seed` to start without the reference data; then do Part C yourself.

**Done when** the script ends with *UMU Federated Catalogue is running locally.*

### Step A5. Secure Keycloak

**Who:** system administrator. Open http://localhost:8090/admin and sign in as `admin` / `admin`
(the development bootstrap account).

1. **Change the `admin` password** (top right → *Manage account* → *Signing in*), and put the new
   value in `docker/local.env` as `KEYCLOAK_ADMIN_PASSWORD=…`.
2. Switch to realm **`federated-catalogue-realm`** (realm list, top left).
3. **Sign-in addresses.** *Clients* → `federated-catalogue` → *Settings*. Add every address people
   will use to open the portal to *Valid redirect URIs* (`http://<address>:8000/*`) and *Web origins*.
4. **Password rules.** *Authentication* → *Policies* → *Password policy*. Add at least *Minimum length
   12*, *Not username* and *Password history 5*.
5. **Lockout.** *Realm settings* → *Security defenses* → *Brute force detection*: mode *Lockout
   temporarily*, *Max login failures* 5.
6. **Token lifetime.** *Realm settings* → *Tokens* → *Access token lifespan*: 5 minutes. The development
   realm is set to 30 days.
7. **Test accounts.** In *Users*, disable `fc-restricted-test` and `fc-asset-creator-test` unless you
   need them. Change the password of `fc-ca-test` (development value `CHANGE_ME_dev_only1`), or disable
   it after Step A6.

**Done when** the `admin` password is changed and a wrong password typed five times locks an account.

### Step A6. Create your own administrator

Named accounts are traceable; shared accounts are not. In realm `federated-catalogue-realm`:

1. *Users* → *Add user*: user name (for example `robert`), email, first and last name → *Create*.
2. *Credentials* → *Set password*, with *Temporary* **on**. You choose your own at first sign-in.
3. *Role mapping* → *Assign role* → *Filter by clients* → select **`Ro-MU-CA`** (catalogue
   administrator) and **`ADMIN_ALL`** (Administration pages) → *Assign*.
4. Optional, recommended: *Required user actions* → *Configure OTP* for two-factor sign-in.

**Done when** you can sign in to the portal at http://localhost:8000 with this account and see the
**Administration** section in the menu.

### Step A7. Verify the installation

```bash
curl -s http://localhost:8087/actuator/health | jq -r .status      # UP
curl -s http://localhost:8000/branding | jq -r .name                 # UMU Federated Catalogue
examples/umu/tests/run.sh                                            # 50 requests, 0 failures
```

In the portal, as your administrator: *Administration → Dashboard* shows the participant and record
counts.

**Done when** all three commands give the expected result. Continue with **Part C**.

---

# Part B: Install for production (Kubernetes)

The complete model, with the reasons for each decision, is in
[`examples/umu/deployment/DEPLOYMENT.md`](../examples/umu/deployment/DEPLOYMENT.md).
This part gives the order.

### Step B1. Arrange what you need from others (do first, it takes longest)

| Item | From | Example |
|---|---|---|
| Kubernetes cluster 1.29+ with NetworkPolicy support (Calico or Cilium) | Infrastructure team or cloud provider | |
| Three DNS names pointing at the cluster's ingress | DNS administrator | `catalogue.<domain>`, `api.catalogue.<domain>`, `login.catalogue.<domain>` |
| TLS certificates (cert-manager with Let's Encrypt, or your CA) | Infrastructure team | |
| Storage class that keeps volumes when released (`Retain`) | Infrastructure team | `umu-retain` |
| Container registry the cluster can pull from | Infrastructure team | your registry, or Docker Hub |
| Backup location for nightly database dumps | Infrastructure team | |
| Mail server (SMTP) for password-reset emails | Mail administrator | optional |

On your workstation: `kubectl`, `helm`, `jq`, `openssl`, `git`.

**Done when** `kubectl get nodes` works, and `nslookup` resolves all three names.

### Step B2. Prepare the organisation's configuration

If the catalogue is for an organisation other than UMU, generate its model first:

```bash
examples/new-organisation.sh --slug <org> --short <SHORT> --name "<Legal name>" --domain <domain>
```

See [adapting to another organisation](adapting-to-another-organisation.md). Then, in
`examples/<org>/deployment/values-<org>.yaml`, set the host names, storage class and image locations.

**Done when** the values file names your hosts, and `helm lint deployment/helm/fc-service -f <values file>` passes.

### Step B3. Provide the images

Choose one option:

- **Use the published images.** `wamarobert/federated-catalogue-server`, `-portal` and `-fuseki` on
  Docker Hub, pinned to a commit tag such as `42ce7d4`. Never deploy `latest`.
- **Build your own (recommended for production).** Copy or build them into your own registry, then
  scan them, as described in [DEPLOYMENT.md §5](../examples/umu/deployment/DEPLOYMENT.md#5-build-the-images).

Set `image.repository`, `portal.image.repository`, `fuseki.image.repository` and the tags in the
values file.

**Done when** the cluster can pull the images. Test this with
`kubectl run pull-test --image=<server image> --restart=Never -- true`, then delete the pod.

### Step B4. Generate the sign-in realm

```bash
cd examples/<org>/deployment
./build-realm.sh catalogue.<domain>
```

This creates the production realm. It contains no users and no secrets, and sets a 12-character
password policy, lockout and 5-minute tokens.

**Done when** `<org>-realm.json` exists and names your portal host.

### Step B5. Install

```bash
./install.sh
```

It runs, in order:

1. Creates the namespace and random secrets (database, Keycloak bootstrap administrator, client
   secret), only if they are missing. It never prints them.
2. Installs the Helm chart.
3. Copies the client secret Keycloak generated into the cluster secret.
4. Applies the network policies.

It is safe to run again; later runs upgrade.

**Done when** `kubectl -n <namespace> get pods` shows every pod `Running` and ready.

### Step B6. Secure Keycloak

1. Read the bootstrap administrator:
   `kubectl -n <namespace> get secret <org>-keycloak-admin -o jsonpath='{.data.password}' | base64 -d`.
2. Sign in at `https://login.catalogue.<domain>/auth/admin`.
3. In realm **`master`**, create a **named** administrator for yourself with two-factor sign-in.
   Sign in as that account, then **disable the bootstrap administrator**.
4. In the organisation's realm, set up mail (*Realm settings → Email*) so users can reset their
   own passwords.

**Done when** the bootstrap account is disabled and you are signed in with your named account.

### Step B7. Create the catalogue operators

In the organisation's realm, follow Step A6 for each member of the platform team: role `Ro-MU-CA`,
plus `ADMIN_ALL` only for those who need the Administration pages. Require *Configure OTP*.

**Done when** each operator has signed in once and set up two-factor sign-in.

### Step B8. Verify

```bash
curl -s https://api.catalogue.<domain>/actuator/health      # {"status":"UP"}
```

Open `https://catalogue.<domain>`: the organisation's branding appears, and an operator can sign in.

**Done when** both checks pass. Continue with **Part C**.

---

# Part C: Bring an organisation on board

This is the same for Parts A and B. Locally, `start-local.sh` has already done C1 to C4 for UMU.
To do them for a real organisation in production, use real accounts, not the sample personas.

### Step C1. Register the organisation

**Who:** catalogue operator (`Ro-MU-CA`). Portal → **Participants** → **Add**. Paste the
organisation's participant credential (for example `examples/umu/credentials/01-participant-umu.json`)
and select **Submit**.

**Done when** the organisation appears under Participants with its DID (`did:web:<domain>`).

### Step C2. Create the organisation's administrators

**Who:** catalogue operator. Portal → **Users** → **Add**, and enter the person in the *Details*
field as JSON:

```json
{
  "participantId": "did:web:umu.ac.ug",
  "firstName": "Grace",
  "lastName": "Nakimuli",
  "email": "ict.director@umu.ac.ug",
  "roleIds": ["Ro-MU-A", "ASSET_READ"]
}
```

| Person | `roleIds` |
|---|---|
| Head of ICT (participant administrator) | `["Ro-MU-A", "ASSET_READ"]` |
| Identity and access officer (user administrator) | `["Ro-PA-A", "ASSET_READ"]` |

The email address becomes the user name.

Then, in Keycloak, give each person a temporary password, or send a reset email
(*Users → the user → Credentials*).

**Done when** both have signed in and changed their password.

### Step C3. The organisation creates its users

**Who:** the organisation's participant or user administrator. Portal → **Users** → **Add** (same
JSON as Step C2), one account per person, with only the roles their job needs:

| Job | Roles |
|---|---|
| Publishes and updates records (registrar, librarian, research office) | `ASSET_CREATE`, `ASSET_READ`, `ASSET_UPDATE` |
| Searches and reports (quality assurance, analysts) | `ASSET_READ`, `QUERY_EXECUTE` |
| Reads only (staff, students, partners) | `ASSET_READ` |

They can only create users in their own organisation, and only grant roles they hold themselves.

**Done when** each person can sign in, and a reader cannot publish.

### Step C4. Publishers add records

**Who:** publishers. They describe services, resources and data products as credentials and submit
them through the API (`POST /assets`, documented at `/api/docs` on the API host). `examples/umu/seed.sh`
shows the calls.

**Done when** the records appear in *Administration → Dashboard* counts, and a `/query` search finds them.

---

# Part D: Go-live checklist

Tick every line before announcing the service.

- [ ] The Keycloak bootstrap / `admin` password is changed or disabled; administrators use named accounts with two-factor sign-in
- [ ] Development test accounts (`fc-ca-test`, `fc-restricted-test`, `fc-asset-creator-test`) are disabled or absent
- [ ] Password policy, lockout and 5-minute tokens are on (Step A5 or B4)
- [ ] The client secret differs from every value ever stored in git
- [ ] Redirect URIs list only the real portal addresses
- [ ] HTTPS everywhere (production); certificates renew automatically
- [ ] Images are pinned to a commit tag and were scanned
- [ ] The nightly database backup ran, and **a restore has been tested** (Part E)
- [ ] The access-control suite passes against staging (`examples/<org>/tests/run.sh <staging env file>`)
- [ ] Portal colours, logo and support link are the organisation's official ones
- [ ] Support contacts and an incident procedure are written down ([`SECURITY.md`](../SECURITY.md))

---

# Part E: Operations

| When | Task | How |
|---|---|---|
| **Daily** | Check health | `…/actuator/health` returns `UP`; portal sign-in works |
| **Daily** | Back up the database | `pg_dump` of the catalogue and Keycloak databases ([DEPLOYMENT.md §8](../examples/umu/deployment/DEPLOYMENT.md#8-operations)) |
| **Weekly** | Review accounts | Remove leavers: portal *Users*, then Keycloak *Sessions → Sign out* |
| **Monthly** | Apply updates | New images from a tagged commit; scan; deploy to staging, run the test suite, then production |
| **Quarterly** | Test a restore | Restore the latest backup into staging, then rebuild the graph (*Administration → Graph Database*, or `POST /admin/graph/rebuild`) |
| **Yearly** | Rotate secrets | Client secret (Keycloak *Clients → Credentials → Regenerate*, then update the secret and restart API and portal); database passwords |

**After a restore or an unexpected restart:** if searches return nothing, rebuild the graph
(see above). Records are kept in the database; the graph index can always be rebuilt from them.

**Stop and start (Part A):** `examples/umu/start-local.sh --stop`, then `examples/umu/start-local.sh`.
Data is kept. To start from empty, see [Docker guide §7](../docker/README.md#7-data-and-persistence).

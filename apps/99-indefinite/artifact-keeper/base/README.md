# Artifact Keeper

[Artifact Keeper](https://artifactkeeper.com) deployed from the upstream
`artifact-keeper` Helm chart (1.9.55, appVersion 1.13.0) at
<https://artifact-keeper.github.io/artifact-keeper-iac/>, inflated by Kustomize.

Reachable at <https://artifacts.apps.hub.ocplab.com>, with sign-in through
Keycloak at <https://sso.ocplab.com/realms/ocplab>.

## Before the first sync

Four secrets have to exist in Doppler for the `cluster` ClusterSecretStore to
serve; without them the ExternalSecret stays `SecretSyncedError` and every
workload sits in `CreateContainerConfigError`:

| Doppler key                           | Used as                                   |
| ------------------------------------- | ----------------------------------------- |
| `ARTIFACT_KEEPER_JWT_SECRET`          | `JWT_SECRET` — the backend's own token signing key. `openssl rand -base64 48`; the backend rejects anything under 32 chars or judged low-entropy |
| `ARTIFACT_KEEPER_POSTGRES_PASSWORD`   | `POSTGRES_PASSWORD`, and the password inside the assembled `DATABASE_URL` |
| `ARTIFACT_KEEPER_SSO_ENCRYPTION_KEY`  | `SSO_ENCRYPTION_KEY` — encrypts stored SSO provider secrets at rest. `openssl rand -hex 32` |
| `ARTIFACT_KEEPER_OIDC_CLIENT_SECRET`  | `OIDC_CLIENT_SECRET` — the Keycloak client secret |

Keep the Postgres password free of characters that need percent-encoding
(`@ : / ? # [ ] %`): `external-secret.yaml` interpolates it straight into the
`DATABASE_URL`.

`SSO_ENCRYPTION_KEY` must be set **at first install**. Left unset the backend
falls back to `JWT_SECRET`, and introducing or rotating it later re-keys:
anything stored under the previous key can no longer be decrypted.

## Keycloak

The backend's `bootstrap_oidc_from_env` step turns the `OIDC_*` vars in
`values.yaml` into an enabled provider row on first boot, and keeps those
fields in sync on every restart afterwards. Nothing has to be clicked in the
Artifact Keeper admin UI. What the realm needs:

* A confidential client `artifact-keeper` (Client authentication **On**,
  Standard flow enabled). Its secret goes in
  `ARTIFACT_KEEPER_OIDC_CLIENT_SECRET`.
* Valid redirect URI
  `https://artifacts.apps.hub.ocplab.com/api/v1/auth/sso/oidc/callback`, which
  is what `OIDC_REDIRECT_URI` pins.
* Client scopes `openid`, `profile` and `email` — all default — plus the
  realm's `groups` scope (a **Group Membership** mapper with token claim name
  `groups`, on the ID token and userinfo), assigned to this client.
* A group named `artifact-keeper-admins`, matching `OIDC_ADMIN_GROUP`.
  This realm's Group Membership mapper has **"Full group path" off**, so the
  claim carries bare group names and `OIDC_ADMIN_GROUP` is set without a
  leading slash. If that toggle is ever turned on, the value has to gain a `/`
  or nobody resolves as admin — the mismatch fails silently.

`OIDC_ADMIN_GROUP` is definitive rather than additive — clearing it and
redeploying is how group-based admin is revoked. The same holds for every key
the env bootstrap writes: it replaces the provider's `attribute_mapping`
wholesale on each boot, so unsetting a variable clears the stored value.

### Who can sign in, and what they can reach

`OIDC_AUTO_CREATE_USERS: "true"` means **any** user who can authenticate to the
`ocplab` realm gets an Artifact Keeper account on first sign-in. There is no
group gating login — the `groups` claim is read only for authorization, never
for admission. If that needs restricting, it has to happen on the Keycloak side
by limiting who can use the `artifact-keeper` client; the only Artifact Keeper
lever is `OIDC_AUTO_CREATE_USERS: "false"`, which refuses unknown principals
and requires accounts to be pre-provisioned as federated users.

Repository access is granted through the `permissions` table, whose principal
is polymorphic:

| column                          | values                                        |
| ------------------------------- | --------------------------------------------- |
| `principal_type`/`principal_id` | `user`, `service_account` or `group`          |
| `target_type`/`target_id`       | `repository`, or `project` (cascades to all its repositories) |
| `actions`                       | `read`, `write`, `delete`, `admin`            |

`OIDC_MAP_GROUPS_TO_GROUPS: "true"` is what makes the `group` principal usable:
each value in the Keycloak `groups` claim becomes an Artifact Keeper group
(auto-created on first sight, tagged `external_source = 'oidc'`), and
`user_group_members` is reconciled on every login. So the workflow is: create
the group in Keycloak, let someone sign in once to materialise it, then grant
it permissions on a project or repository. After that, access is managed purely
by Keycloak group membership.

#### Rule: only ever grant permissions to `artifact-keeper-*` groups

Keycloak's Group Membership mapper emits **every** group a user belongs to, not
just the ones meant for this app, and Artifact Keeper materialises all of them.
A first sign-in here already created `cluster-admins` and `lldap_admin`
alongside `artifact-keeper-admins`.

That is harmless on its own — a group with no entry in `permissions` grants
nothing, and these are deliberately left in place. It matters because groups
are found-or-created **by name**: if someone later creates a group called
`cluster-admins` inside Artifact Keeper and grants it access, every Keycloak
`cluster-admins` member silently joins it at their next login.

So: grant permissions only to groups named `artifact-keeper-*`, and never
create a local group whose name could also exist in the realm. Deleting the
stray groups does not help — the claim recreates them on the next login.

The alternative, if the realm's group list grows enough to make that
uncomfortable, is to filter the claim in Keycloak so only `artifact-keeper-*`
is emitted. The stock Group Membership mapper has no filter, so that needs a
different mapper type.

The older `roles` / `role_assignments` tables are still present and seeded
(`admin`, `developer`, `reader`, `repository-owner`, `user`). That is the
legacy, user-only path the chart falls back to when `map_groups_to_groups` is
off; the `permissions` table is the current model.

### SSO-only admin, and how to get back in

`SKIP_ADMIN_PROVISIONING: "true"` stops the backend creating its built-in local
`admin` account, so admin rights come only from `OIDC_ADMIN_GROUP`. This is
required here because the Keycloak admin user's `preferred_username` is also
`admin`: with the local account present, that user's first sign-in fails with
`409 Conflict: Username already exists` and the two identities cannot be
merged.

**There is no break-glass account.** With an SSO provider enabled, local logins
are refused for everyone except the built-in admin, and there is none. If
Keycloak is unreachable, the client secret is wrong, or the `groups` claim
stops resolving, nobody can administer Artifact Keeper. To recover:

1. Set `backend.env.SKIP_ADMIN_PROVISIONING: "false"` and restore the
   `ADMIN_PASSWORD` wiring (a `backend.environmentSecrets` entry plus the key
   in `external-secret.yaml`, both removed in the commit that introduced this
   section).
2. Let Argo CD sync and the backend restart; it recreates the local `admin`.
3. Sign in locally, fix the provider under Administration → SSO, then revert.

Note the backend only applies `ADMIN_PASSWORD` when it *creates* the account,
so the recovery password must be set before that restart, not after.

## What the chart needed for OpenShift

Most of this mirrors the chart's own `values-openshift.yaml`, inlined into
`values.yaml` because the Kustomize helm inflator can only read values files
next to the kustomization:

* **Routes, not Ingress.** `route.enabled` renders one named Route per path
  prefix (41 of them) sharing `route.host`, all edge-terminated with the
  router's default certificate — the Let's Encrypt wildcard from
  `apps/10-config/cluster-certs`. This replaces the earlier reliance on the
  ingress-to-route shim, which generated Routes with random name suffixes.
* **Arbitrary UIDs, for the stateless tier.** The backend, web, Trivy and the
  scanner-adapter have their pinned `runAsUser`/`fsGroup` nulled so
  `restricted-v2` assigns them; those images are built for it (the backend's
  baked-in Grype DB is group-readable under GID 0, the primary group OpenShift
  gives an arbitrary UID). **Postgres and OpenSearch are not** — see
  `scc-rolebinding.yaml`. Upstream's `values-openshift.yaml` nulls OpenSearch
  too, which is wrong for `opensearchproject/opensearch:2.19.1`: it cannot even
  exec its entrypoint under a foreign UID.
* **NetworkPolicy.** `ingressPeers` admits the router by the
  `network.openshift.io/policy-group: ingress` namespace label (both the old
  and new label forms, either of which matches on this cluster), and
  `dnsPorts` adds 5353 because `dns-default` listens on that pod port behind
  service port 53. Neither knob existed in chart 1.9.7, where the policies had
  to be disabled outright.
* **`nonroot-v2` for Postgres and OpenSearch** (`scc-rolebinding.yaml`). Both
  keep the chart's pinned UIDs because their images reject a foreign one, so
  they need an SCC that permits an explicit UID. See the file for why this does
  not drag the other `default`-ServiceAccount workloads off `restricted-v2`.
* **OpenSearch `fixOwnership` off.** That init container runs as root with
  CHOWN/FOWNER, which neither SCC allows; `fsGroup` 1000 covers the data
  volume. (`vm.max_map_count` is already 262144 on the node, so the
  `sysctl-check` init container passes.)
* **SSRF allowlist for Keycloak.** `sso.ocplab.com` resolves to a private
  address (192.168.1.2) and the backend's SSRF guard fails closed on those, so
  it exits at startup rather than running with SSO broken.
  `AK_SSRF_ALLOW_PRIVATE_CIDRS` names that one host.

## Deliberately off

* **Dependency-Track.** 4Gi requested / 6Gi limit, and it duplicates the SBOM
  analysis RHTPA already does on this cluster. Re-enabling it needs
  `DEPENDENCY_TRACK_ADMIN_PASSWORD` added to `external-secret.yaml`, a
  `podSecurityContext` null pair, and it brings a third PVC.
* **imageBuilder.** New in this chart; rootless BuildKit, which pins a UID and
  wants an Unconfined seccomp profile that `restricted-v2` forbids.
* **Edge replication.** The `artifact-keeper-edge` image is still unpublished.
* **ServiceMonitor.** Would need `backend.metricsListener.enabled: true` as
  well, since the authenticated `/api/v1/admin/metrics` endpoint is the only
  other option. Note `networkPolicy.monitoringNamespace` would also have to
  move off its `monitoring` default to `openshift-user-workload-monitoring`.

## Storage

All five PVCs take the cluster default StorageClass (`lvms-vg1`): backend
storage 10Gi, scan workspace 2Gi, Postgres 20Gi, OpenSearch 5Gi, Trivy cache
5Gi. They are all ReadWriteOnce, which is why the backend, Trivy and OpenSearch
use the `Recreate` update strategy — expect a short outage on every image bump.

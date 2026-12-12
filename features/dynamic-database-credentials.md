# Dynamic Database Credentials

A **dynamic secret** is a credential that is created on demand. Each requester gets their own username and password. The credential has a short lease, and the database removes it when the lease ends. Nobody keeps a long-lived password.

This is different from [fetching secrets at runtime](/features/dynamic-secrets), where a stored value is read when your application asks for it.

## How Bella does it

Bella uses a provider of type `VaultDatabase`. It calls the **Database secrets engine** of OpenBao (or Vault) and asks it for a new user on a role you configured there. Bella never stores the username or the password. It returns them once to the caller.

Setting it up:

1. Configure the Database secrets engine and at least one role in OpenBao.
2. Create a `VaultDatabase` provider in Bella. See [VaultDatabase configuration](/features/providers#vaultdatabase-dynamic-credentials-configuration).
3. Assign the provider to the environment.

## Request credentials

```http
POST /api/v1/projects/{projectRef}/environments/{envSlug}/providers/{providerSlug}/credentials/generate
Authorization: Bearer <token>
Content-Type: application/json

{
  "role": "app-readwrite",
  "ttlSeconds": 900
}
```

Leave `role` out to use the provider's `default_role`. Leave `ttlSeconds` out to get the role's default lifetime. The response:

```json
{
  "username": "v-approle-app-readwri-XXXXXX",
  "password": "A1B2-C3D4-E5F6",
  "expiresAt": "2026-03-17T17:00:00Z",
  "leaseDurationSeconds": 900,
  "leaseId": "database/creds/app-readwrite/XXXX",
  "connectionUrl": "postgres://v-approle-app-readwri-XXXXXX:A1B2-C3D4-E5F6@db:5432/myapp"
}
```

- `connectionUrl` is present only when the provider has a `connection_url_template`.
- Every call creates a new database user.
- `leaseDurationSeconds` and `expiresAt` are the lifetime actually granted, which can be shorter than the one you asked for (see below).
- The caller needs read access to the environment. A caller whose device policy requires a registered device must use one. A scope-limited token is refused: it never issues credentials.
- If the provider is not assigned to the environment, the answer is `404`. A provider that is not a `VaultDatabase` provider is refused with `400`.

To list the roles that OpenBao has configured on the provider's mount:

```http
GET /api/v1/projects/{projectRef}/environments/{envSlug}/providers/{providerSlug}/credentials/roles
```

## The lease

Without `ttlSeconds`, the lease lasts the role's `default_ttl` in OpenBao.

With `ttlSeconds`, Bella applies the lifetime you asked for. OpenBao does not take a lifetime when it creates the user, so Bella creates it and then renews its lease to that length. The response states the lifetime granted:

- `ttlSeconds` must be between 1 and 2764800 (768 hours). Anything else is refused with `400` and nothing is created.
- A lifetime above the role's `max_ttl` is cut to `max_ttl`. The response says so through `leaseDurationSeconds`; it is not an error.
- If the lifetime cannot be set after the user was created, Bella revokes the lease and returns no credential. If that revocation fails too, Bella keeps retrying it every 5 minutes until it succeeds or the lease ends. If OpenBao answers a lease id Bella cannot use, Bella does not call OpenBao with it, and the lease ends at the role's default lifetime.

When the lease ends, OpenBao revokes the credential. The response carries the `leaseId` so you can end a lease earlier in OpenBao yourself.

Bella does not track these leases. It has no operation to renew or revoke one, and they do not appear in the environment's **Leases** tab. That tab lists [secret leases](/features/secret-leases), which are records of who fetched an environment's secrets, and workload leases.

## The provider's token

A request without `ttlSeconds` needs only read access to the role. A request with `ttlSeconds` also needs the token to renew and revoke the leases of the database mount; Bella checks this before it creates anything.

This policy covers both. Replace `<mount>` with the provider's `mount_path` and `<role>` with the role:

```hcl
path "<mount>/creds/<role>"               { capabilities = ["read"] }
path "<mount>/roles"                      { capabilities = ["list"] }
path "sys/capabilities-self"              { capabilities = ["update"] }
path "sys/leases/renew/<mount>/creds/*"   { capabilities = ["update"] }
path "sys/leases/revoke/<mount>/creds/*"  { capabilities = ["update"] }
```

Create the provider's AppRole or token without OpenBao's built-in `default` policy (`token_no_default_policy=true`). That policy lets a token renew and look up any lease in its namespace whose id it knows, not only the leases of this database mount; without it, the provider's token can act only on this mount's leases. Other tokens in the namespace that keep `default` can still renew a lease whose id they know, so keep the `leaseId` as private as the credential. A token that still has `default` keeps working with Bella.

## Errors

Every error is a problem response (`application/problem+json`). When one of these is returned, no credential was handed out.

| Status | `title` | When |
|---|---|---|
| `400` | | `ttlSeconds` is outside 1 to 2764800. |
| `409` | `dynamic-credentials-lifetime-not-permitted` | `ttlSeconds` was sent and the provider's token may not apply it. Nothing was created. The `reason` field says what is missing: `renew-not-permitted`, `revoke-not-permitted`, `renew-and-revoke-not-permitted`, or `capabilities-unreadable` (the token cannot read its own capabilities, or is no longer valid). |
| `502` | `dynamic-credentials-failed` | OpenBao did not create the user. Check that the role exists and that OpenBao is reachable. |
| `502` | `dynamic-credentials-lifetime-failed` | The user was created, but its lifetime could not be set. It was revoked, or its revocation is being retried; if OpenBao answered a lease id Bella cannot use, the lease ends at the role's default lifetime. Try again. |
| `503` | `dynamic-credentials-revocations-pending` | 20 earlier leases of this provider are still waiting to be revoked, or Bella cannot read how many are. Try again later, or send no `ttlSeconds`. A request without `ttlSeconds` is not affected. |

## Audit

Each generation writes an access-log entry with the action `generate-credentials` and the key `dynamic-creds/<role>`. The entry names who asked. It never holds the username or the password. See [audit](/audit/). The entry's detail records the lifetime granted, and the lifetime requested when `ttlSeconds` was sent.

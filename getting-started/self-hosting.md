# Self-Hosting

Run your own Bella Baxter instance on your infrastructure. Address it however
your network works — a DNS name with your own certificate, or (fully
supported, no prerequisites) a raw IP / `/etc/hosts` name with no public DNS
and no outbound internet after the initial image pull.

## The self-hosted bundle (recommended)

Self-hosting is available on request: [contact us](mailto:enterprise@cosmic-chimps.io)
and we will set it up with you. There is no public download yet.

The bundle contains a generated `docker-compose.yaml`, an `.env.template`, and a
single `bella.sh` script. It is produced directly from the platform's Aspire
application model, so it can never drift from the real topology.

### Requirements

- A Linux host with Docker Engine + the `docker compose` plugin
- Credentials for the Bella Baxter container registry (we provide them when we set up your instance)
- [`cosign`](https://docs.sigstore.dev) version 3. The bundle verifies the signature of every image before it starts anything, and it refuses to start an image it could not verify
- The registry is GitHub Container Registry (`ghcr.io`): `./bella.sh login` asks for the username and the read-only token we give you
- Three host ports: `443` (application), `8444` (admin plane), `9443` (setup)

### Install

Once you have the bundle:

```sh
tar -xzf bella-selfhosted-<version>.tar.gz
cd bella-selfhosted-<version>
./bella.sh up
```

Before it starts anything, `up` verifies the signature of every image and
refuses to start if one does not verify. It then starts the infrastructure plane
(PostgreSQL, Redis, two OpenBao vaults, Keycloak and its egress proxy) and the
**setup wizard**, then prints the wizard URL and the setup token:

```
Setup wizard:  https://<your-ip>:9443
Setup token:   ****************
```

The setup token unlocks the wizard page. It keeps working after setup, until you rotate it,
because the same page unseals the vault after every reboot. Treat it as a secret with the
same care as the recovery kits. Make the wizard page reachable only from the host's admin
network or an admin VPN, never from the public internet. If it must be published, put it
behind your own access control.

The wizard walks you through everything that used to be a manual runbook:

1. **TLS** — bring your own certificate (drop `server.crt`/`server.key` into
   `bella-config/pki/`; the wizard verifies and uses it as-is), or let the
   wizard mint an internal CA and a server certificate with your IP/hostname
   in the SAN — you then install `ca.crt` on client machines once.
2. **Vault initialization** — initializes the seal vault (Shamir, 2 of 3 unseal keys) and
   the main vault (transit auto-unseal), showing each recovery kit **exactly
   once**. See [Storing the recovery kits](#recovery-kits).
3. **Provisioning** — policies, AppRoles, and service credentials, verified by
   live login before the wizard proceeds.
4. **Identity** — the Keycloak realm, clients, roles, TOTP enforcement, and
   your initial operator account.

When the wizard finishes:

```sh
./bella.sh apply     # starts the application plane
```

and open `https://<your-ip>`.

### Storing the recovery kits {#recovery-kits}

A recovery kit is the set of keys and the root token of one vault. The wizard shows two
kits, one for each vault, on a screen titled **Recovery kit**. The kit of the seal vault
holds the three unseal keys, and you need two of them after every host reboot.

Whoever holds a recovery kit can take full control of that vault. The seal vault's kit
holds all three unseal keys and the root token in one file, so a single copy of it is
enough. Two of the three unseal keys open the vault, so you can split the custody:

- give each unseal key to a different person, or keep each in a different place, so that
  no single person or place holds two of them;
- keep the root token apart from the unseal keys, and protect it at least as well: the root
  token alone gives full control of the vault, however well the keys are split.

Do not split it so far that you cannot bring two keys together after a reboot. With three
keys and two needed, you can lose one and still unseal.

On each **Recovery kit** screen:

1. Choose **Download recovery kit**. The file is named `bella-baxter-recovery-kit.json`.
2. Store the file offline, away from this host. If you split the custody, do it now, before
   you continue.
3. Tick **I stored this kit somewhere safe and offline**.
4. Choose **Continue**. The button stays disabled until the box is ticked.

The wizard does not show a kit again after you continue.

### Air-gapped installation

A host with no route to a registry installs from files. Each release carries its images as
one signed archive per platform: `bella-selfhosted-<version>-images-amd64.tar` for an x86-64
host and `bella-selfhosted-<version>-images-arm64.tar` for an ARM64 host. Carry these across
to the host: the bundle (`bella-selfhosted-<version>.tar.gz` and its `.sigstore.json`), the
images archive for the host's platform, its `.sha256` and the two `.sigstore.json` files
beside them, and Bella's public key (`cosign.pub`). Then, from the unpacked bundle folder
(`<platform>` is `amd64` or `arm64`):

```sh
./bella.sh load-images ../bella-selfhosted-<version>-images-<platform>.tar
./bella.sh up
```

`load-images` checks the archive's signature, then every image inside it, with no network. It
loads the images into Docker and points `.env` at them by content digest. To upgrade,
load the next release's archive the same way.

Things to know: Bella runs on linux/amd64 and linux/arm64, and `load-images` refuses an
archive that does not hold your machine's platform; each archive is about 1.7 GB; the ARM64
bundle has not yet been installed end to end on an ARM64 server, so treat a first ARM64
install as a pilot; mirroring the images into your own registry is not supported yet, because
the signatures do not travel with `cosign load`; and Docker's containerd image store is
untested. The exact commands and checks are in the bundle's `INSTALL.md`, section
"Air-gapped install".

The setup wizard's page needs no internet connection either. The host serves the page with
its fonts, and the page loads nothing from anywhere else.

### After a reboot

The seal vault re-seals on every host reboot by design, so a person has to unseal it.
Until then, **System health** on the wizard page shows `seal-openbao` as
`sealed — unseal below`.

1. Open the wizard URL.
2. Paste the setup token under **Setup token** and choose **Unlock**.
3. Under **Unseal after reboot**, paste 2 of your 3 unseal keys and choose **Unseal**.
   The page empties both key fields when you choose **Unseal**, whatever the answer. If it
   answers `still sealed (1/2 shares)`, the vault has accepted one key: paste only one more,
   different key. If it answers `unseal failed — could not reach the setup service`, paste
   the keys again and retry.

The main vault then auto-unseals via transit and the platform recovers on its own.

If you have lost track of the address or the token, the script prints both. It calls the
token the ops token:

```sh
./bella.sh unseal
```

The setup token and the ops token are the same token.

### Topology

One HTTPS origin fronts everything: the web app, the API family (including
certificate management and discovery), and Keycloak (under `/auth`). The
admin/back-office plane runs on its own port with the same certificate. All
service-to-service traffic stays on the private compose network; secret
material lives only in OpenBao — never in Bella's own database.

### Email verification on an air-gapped install

The bundle sends no email: there is no mail server for Keycloak or Bella to
use. That matters for one thing. An organisation invitation is accepted only
by an account whose email address Keycloak holds as **verified** and that
matches the address invited, so that a leaked invitation link cannot be used by
someone else. On a hosted plane people verify their address through a link
Keycloak mails them. Here nobody can, so the console tells an invitee that the
**platform operator** (you, not the organisation's administrator, who cannot do
this) has to confirm the address.

You have three ways to do that:

1. **Create the account yourself.** An account created through the operator API
   (`POST /api/v1/admin/users`) is created with its address already verified.
2. **Mark an existing account's address as verified.** In the operator console,
   open **Users**, find the account, and choose **Mark email as verified**. You
   see the address you are vouching for, give a reason, and confirm. Do this
   only after confirming outside Bella that the account's owner controls that
   address: the account can then accept invitations to that address in every
   organisation. The change is recorded in the audit log with your reason (never
   the address). If the person changed their address in the meantime, the
   request is refused and you search again.
3. **Use an identity provider you operate.** Connect your own directory to the
   Keycloak realm as the platform operator. Addresses it asserts are trusted.
   Single sign-on connections that an organisation adds for itself in the
   console are not: they vouch only inside that organisation.

If someone later changes their address themselves, Keycloak marks it unverified
again and it has to be confirmed again.

Because there is no mail server, the bundle does **not** require people to verify
their address at sign-up: that would lock everyone out, since the verification
mail could never arrive. If your install has a working mail relay for Keycloak,
set `KEYCLOAK_VERIFY_EMAIL=true` in the bundle's `.env` before the setup wizard
runs its Keycloak step, and the customer realm will then require a verified
address at sign-up. Leave it unset otherwise. The default is `false`, and any
value other than `true` or `false` stops the wizard at start.

## Option 2: .NET Aspire (for development/integration)

Consume the published `AddBellaBaxter` Aspire resource to embed a Bella
Baxter stack in your own AppHost. See the SDK samples
(`apps/sdk/dotnet/samples/05-aspire-selfhosted`).

## Option 3: Kubernetes

A Helm chart is planned. Talk to us if Kubernetes is a hard requirement.

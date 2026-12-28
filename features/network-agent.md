# Install a network agent

::: info Coming soon
Network agents are not available yet on any Bella Baxter installation. This page describes how they will work when they are switched on.
:::

A network agent is a program you run on a machine inside your network. It asks Bella Baxter for jobs for the environments it serves, runs them from where it sits, and sends the results back. This page explains what the host needs, how to install and start a network agent, and what to do if it does not start. You add and activate network agents in the console; see [Manage network agents](/features/network-agents-manage).

Every route of the network agent refuses a suspended or archived organisation: the network agent of such an organisation receives no jobs and cannot enrol. While the organisation is suspended, the network agent waits and tries again, and carries on by itself when the organisation is reactivated. If the organisation is archived, it stops.

## What it does

- **It only calls out.** The network agent opens connections to Bella Baxter and opens no port of its own. You need no inbound firewall rule and no tunnel.
- **It asks for jobs and holds the request open.** The network agent asks Bella for a job and waits on that request until a job is ready or the wait ends, then asks again. The wait is set by Bella: at least 20 seconds and at most 45 seconds.
- **It calls only Bella.** It calls one address, the API address of your installation, over HTTPS. It calls no identity provider and no other host of Bella. It holds no credential for any other part of Bella.
- **It signs every request.** Bella keeps no shared secret for the network agent and issues it no token. Each request carries a proof signed with the network agent's own private key, which never leaves the host.
- **It reports its health with the same request.** Last seen, version and local limit travel on the request for jobs; there is no separate health call.

## Before you start

You need:

- **A host inside your network** that can run the network agent as a container.
- **A network agent added in the console**, with its enrolment token and its start command. See [Add a network agent](/features/network-agents-manage#add).
- **An Owner or Admin** of the organisation to activate it afterwards.

### Network

The network agent needs outbound HTTPS to one address: the API address of your installation. The **Enrolment token** window gives that address, so you can write an exact firewall or proxy rule. Nothing else needs to be open.

Bella must serve its whole certificate chain. The network agent checks the chain and the name of Bella's certificate. It downloads no missing intermediate certificate, and it asks no revocation service, so it does not notice that a certificate of Bella was revoked. If you run Bella yourself, give it a short-lived certificate.

If the network agent goes out through a forward proxy:

- **Keep idle connections open.** The proxy must keep an idle connection open for at least the number of seconds the **Enrolment token** window states. The figure depends on your installation and is always above the wait Bella sets. If the proxy cuts the connection sooner, every request ends early, the network agent backs off, and it does not work through that proxy. The network agent's output and the console say why. Raise the proxy's idle cutoff to the figure the window gives, or exempt the API address of your installation from it.
- **Name the proxy.** Pass the proxy to the network agent with the option `--proxy`, an `http://` address. The network agent does not accept proxy credentials.
- **If the proxy inspects TLS with its own authority.** Give the network agent the file of that authority, in PEM format, with the option `--added-authority-file`. The console shows that the network agent runs with an added authority. The network agent does not offer a way to turn off the check of Bella's certificate or name.

If the network agent cannot reach Bella, it says why on start-up with one of these reasons: `proxy-refused`, `tls-validation-failed`, `name-resolution-failed`, `connect-failed`. The console never shows it as **Online**.

## Declare the local limit

The network agent does not start until its host declares one of two things, in writing: a local limit, or "no local limit". There is no default.

The host owns this declaration. Bella can neither set, change nor read it. The network agent reports only which of the two applies and when the declaration last changed, never what it says.

- **A local limit** lists the addresses, ranges and ports the network agent may reach. A target outside the list is refused, and the network agent opens no connection to it. Only with a local limit does the host keep Bella from pointing the network agent at other places.
- **No local limit** does not restrict where Bella can point the network agent: it can be any address the host can reach. Choose it only if that is what you want.

The declaration is a YAML file on the host. The two forms:

```yaml
version: 1
mode: no-local-limit
```

```yaml
version: 1
mode: limit
allow:
  - range: 10.20.0.0/16
    ports: [443, 8443]
  - address: 192.168.4.10
    ports: ["8000-8099"]
```

- `version` is `1`.
- `mode` is `limit` or `no-local-limit`, written out.
- With `limit`, `allow` is required and cannot be empty. With `no-local-limit`, leave `allow` out.
- Each `allow` entry has exactly one of `address` (an IPv4 or IPv6 address) or `range` (a CIDR range), and `ports`, which cannot be empty. Each port is a number or a `"low-high"` range, from 1 to 65535.

An unknown member, a repeated member, a missing file or a file the network agent cannot read stops the network agent, and its output says what to declare. A change to the file applies at the next start.

## Verify and start the network agent

1. **Verify the image.** When the first version is published, this page will give the image reference and how to check its signature before you start it.
2. **Save the enrolment token** to a file on the host, or keep it ready to paste if you use standard input. See [The enrolment token](/features/network-agents-manage#enrolment-token). Never pass it as an argument or an environment variable: the network agent stops if it finds the token in either.
3. **Write the local-limit file** from the previous section.
4. **Run the start command** as the console shows it. Add only the options this page describes, after `run`: `--proxy`, `--added-authority-file` and `--host-label`. The console fills in your installation's address and the network agent's id. The command never contains the token.

The start command gives the network agent three things from the host:

| What | How the network agent reads it |
| --- | --- |
| The enrolment token | From a file you mounted read-only, or from one line on standard input. Only the first start needs it. Later starts take the identity from the data volume and ignore the token, so you can delete the file. |
| The local-limit file | From a file you mounted read-only. It is required at every start. |
| A data volume | A volume the network agent writes to. It keeps the network agent's identity and key between restarts. |

The network agent runs as a user without privileges and opens no port. The start command also limits what the container can do:

- `--read-only`: nothing can be written to the container's own file system. The network agent writes only to its data volume.
- `--cap-drop=ALL`: the container has no Linux capability. The network agent needs none.
- `--security-opt=no-new-privileges`: no process in the container can gain more privileges than it started with.

The container and its data volume have a name of their own: `bella-agent-<first 8 characters of the agent id>-<time the token was issued, in UTC>`. Each enrolment token you issue comes with a command that has a new name, because an old volume holds an old key and the network agent never replaces a key.

To choose the name the network agent reports for its host, add `--host-label <name>` after `run` before you start it for the first time. The name has 1 to 63 characters: letters, digits, dots, underscores and hyphens. It is text for people: Bella never uses it as an identity or as a permission, and it need not be unique. It is recommended when the network agent runs in a container. Without it, a network agent in a container reports `unnamed-container`.

The image has a health check. It runs as the network agent's own user, reads a status file in the data volume and opens no connection. The container counts as healthy while the network agent is waiting for activation or active and the file is less than 120 seconds old. In any other state it does not count as healthy.

## Read the key fingerprint and activate

At start-up the network agent prints one line for each fact, and never a secret. One of them is its key fingerprint:

```text
bella-network-agent: key fingerprint <fingerprint>
```

The network agent prints it every time it starts, before its first call to Bella. Copy the full fingerprint and paste it into the activation step in the console. Bella compares it with the key it received, and activates the network agent only if they match. The steps are in [Activate a network agent](/features/network-agents-manage#activate).

After that the network agent prints one line for each change of state, not one for each request.

If the host's clock is wrong, Bella refuses the enrolment. The network agent prints its own clock beside Bella's, and stops. Fix the clock, remove the container but keep its data volume, and run the same command again. The token is still unused, and the volume holds the key the new start needs. Running the command without removing the container first fails, because the container's name is taken.

## Keep the key safe {#key-custody}

By default the network agent keeps its private key in a file on its data volume. That volume is a credential:

- **Whoever holds a copy of the volume can act as this network agent.** A copy is a second network agent.
- **Keep the volume out of backups, snapshots and image commits.**
- The network agent refuses to start if the key file or its folder gives any permission to group or others, or belongs to another user. Do not loosen them.
- If two requests for jobs arrive under one network agent's identity, Bella refuses the second one and alerts the administrators of the organisation.

The network agent tells Bella where it keeps the key, and the console shows that. Bella Baxter does not verify it. See [Key custody](/features/network-agents-manage#key-custody).

If you lose the volume, the enrolment token is already used. Revoke the network agent in the console and add a new one.

## The local record of calls {#call-record}

The data volume may also hold a local record of calls: the folder `/var/lib/bella-network-agent/calls` inside the container. It is for you, on the host. The network agent never sends it to Bella.

- **One file for each UTC day**, named `<yyyy-MM-dd>.jsonl`, with one line for each call or refusal. The network agent keeps the last 30 files.
- **Each line** says when the network agent called or refused the target, which job and kind it was, the target (address, port and server name) when there was one, whether it was `called` or `refused`, and the reason code or the outcome.
- **No line contains** certificate content, a payload or a result body.
- **It is not proof either way.** If the network agent cannot write a line, it says so once and carries on. Do not read a missing or empty record as a sign that nothing happened, or that all is well.

The record names your jobs, so keep any copy private. It sits in the same volume as the key: to keep the record before you remove the volume, copy only the `calls` folder, as [Manage network agents](/features/network-agents-manage#revoke) explains.

## If it does not start

The network agent prints the reason before it stops. It stops with one of these exit codes:

| Exit code | Meaning | What to do |
| --- | --- | --- |
| `2` | The command is wrong: an unknown option, a missing `--plane` or `--agent-id` on the first start, or the enrolment token given as an argument or an environment variable. | Copy the start command again from the console. Give the token in a file or on standard input. |
| `3` | The local-limit file is missing or invalid. | Declare a local limit or "no local limit" as described above. |
| `4` | Bella refused the enrolment, or the fingerprint in its answer differs from the network agent's own. | If the output shows two clocks, fix the host's clock, remove the container but keep its data volume, and run the same command again. Otherwise revoke the network agent and add a new one. |
| `5` | Bella refused the network agent for good: it was revoked, it expired, or its organisation was archived. | If it expired, issue a new enrolment token for it in the console and start it with the new command: it needs a new, empty data volume. If it was revoked, add a new network agent. If its organisation was archived, add one in an organisation that is active. |
| `6` | The data volume cannot be used: it is not writable, the key cannot be read, the permissions or owner are wrong, or the key or the id do not match the volume. | Fix the volume. Do not copy a volume from another network agent. |
| `7` | The TLS setup is invalid: the added certificate authority file cannot be read or holds anything but certificates, the system's certificate bundle is missing or unusable, or `SSL_CERT_FILE` or `SSL_CERT_DIR` is set. | Give a PEM file with certificates only. Leave `SSL_CERT_FILE` and `SSL_CERT_DIR` unset. Outside the image, on Linux, the network agent needs the system bundle at `/etc/ssl/certs/ca-certificates.crt`; the image has it. |

Temporary refusals do not stop the network agent. It waits, with longer pauses each time, and tries again.

Next: [Manage network agents](/features/network-agents-manage)

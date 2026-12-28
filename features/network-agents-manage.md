# Manage network agents

::: info Coming soon
Network agents are not available yet on any Bella Baxter installation. This page describes how they will work when they are switched on.
:::

A network agent is a program you run on a machine inside your private network. Bella Baxter hands it jobs for the environments it serves. This page explains the console pages where you add a network agent, activate it, and look after it.

## Before you start

- **The installation must offer network agents.** Once they are switched on, an installation that offers them shows a **Network agents** entry in the console menu; without that entry, the installation does not offer them. On a self-hosted installation, the operator switches them on with the setting `NetworkAgent:Offered`.
- **Owners and Admins make every change.** Only an Owner or Admin of the organisation can add, activate, rename, change the environments of, or revoke a network agent, and only they can issue an enrolment token.
- **Other members can look.** A member who is not an Owner or Admin sees a network agent only when they can see every environment it serves. They do not see the source address Bella observed, and they cannot change anything.
- **The pages are for people.** An API key cannot read or change network agents.

## Find the network agents

In the console menu, choose **Network agents**. The entry sits after **Providers**.

The list shows, for each network agent:

| Column | What it shows |
| --- | --- |
| **Name** | The name you gave it. |
| **State** | Where it is in its life. See [States](#states). |
| **Last seen** | When it last contacted Bella, or **Never**. |
| **Version** | The version it reported. |
| **Environments** | The first two environments it serves, as `project / environment`, then `+N` for the rest. Point at `+N` to see them all. |
| **Local limit** | What its host declared: **Local limit set** or **No local limit**. |

Revoked and expired network agents are hidden. Turn on **Show revoked and expired** to see them too.

Choose a row to open that network agent's page.

## Add a network agent {#add}

1. On the list, choose **Add network agent**.
2. Enter a **Name**. Use something you will recognise in the list, such as the machine's name. A name has at most 64 characters, and no other network agent in the organisation that is not revoked or expired can have the same name.
3. In **Environments it serves**, choose the environments. Each one reads `project / environment`. The network agent receives jobs only for these environments. Choose at least one and at most 50.
4. Choose **Add network agent**.

If the environments of a project cannot be read, the picker shows that project with a warning, and you cannot choose from it. It never shows it as a project without environments.

Bella then shows the enrolment token. When you close that window, the new network agent's page opens.

## The enrolment token {#enrolment-token}

An enrolment token is a one-time secret the network agent uses to introduce itself to Bella the first time it starts. The **Enrolment token** window shows it once.

- **Copy the token now.** Bella keeps only a hash of the token and cannot show it again. If you lose it, issue a new one from the network agent's page.
- **It works once, and it expires.** The window shows when it expires. An enrolment token lasts at most one hour.
- **The start command.** Two tabs give the command that starts the network agent on its host:
  - **Token in a file**: save the token to a file on the host, and the command reads it from there.
  - **Token on standard input**: the network agent asks for the token, and you paste it.

  Copy the command exactly as Bella shows it. The command does not contain the token. Do not pass the token as an argument or an environment variable.
- **A local limit is required.** The network agent does not start until its host declares a local limit or "no local limit". The [installation guide for the network agent](/features/network-agent) explains how to install it and declare the local limit.
- **Network.** The window lists the only address the network agent calls, for your firewall rule. If the network agent goes out through a proxy, the proxy must keep idle connections open for at least the number of seconds the window states.
- **The key fingerprint.** When the network agent starts, it prints its key fingerprint. A key fingerprint is a short text that identifies the network agent's key. You need it to activate the network agent.

Choose **I have copied the token** to close the window.

## Activate a network agent {#activate}

A new network agent cannot receive jobs until an Owner or Admin activates it. Activation checks that the key Bella received is the key of the network agent you started.

1. Start the network agent on its host with the start command.
2. In the network agent's output, find the line `key fingerprint` and copy the full fingerprint.
3. Open the network agent's page. While the network agent is pending, the page refreshes by itself every 15 seconds. When its state is **Waiting for activation**, the **Activation** card appears at the top.
4. Read the card. It says how the enrolled key's fingerprint ends, and shows the key custody, the host details, the source address Bella observed and the environments the network agent serves.
5. Paste the full fingerprint into **Key fingerprint** and choose **Activate network agent**.

The page shows only how the fingerprint ends. Pasting the full value is the check: Bella compares it with the enrolled key on its servers, and activates the network agent only if they match. If they differ, the field says the fingerprints differ and nothing was activated. The field keeps what you pasted, so you can compare it with the output on the host.

If the fingerprint your network agent printed does not end the way the card says, or you do not recognise the host or the source address, do not activate it. Revoke it.

The card says until when the network agent can be activated. By default that is 24 hours after the network agent first used its enrolment token; the operator of the installation can set it to up to 7 days. After that, the network agent expires.

A member who is not an Owner or Admin sees the card without the field. The card tells them that only an owner or administrator of the organisation can activate it.

**If the network agent cannot use its enrolment.** If the network agent stopped saying its enrolment was refused, or you lost its data volume, its enrolment token is already used and will not work again. Revoke the network agent and add a new one.

## The network agent's page {#page}

The page shows the name and the state at the top, with **Rename** and **Revoke network agent** when you can use them. Below are these sections:

- **State**: the state, **Last seen**, **Version** and **Local limit**, with the date the local limit was declared. If the host runs the network agent with an added certificate authority, a sentence says so.
- **Identity**:
  - **Key fingerprint**. Once the network agent is activated, the whole fingerprint, with a copy button. Before that, only how it ends.
  - **Key custody**: where the host keeps the network agent's private key, as the network agent declared it. See [Key custody](#key-custody).
  - **Registered keys**: the network agent's keys, with their `kid`, `alg` and `use`.
  - **Host details**: the host's name, operating system and architecture. The network agent declares them, and Bella does not verify them.
  - **Source address Bella Baxter observed**: the network address Bella saw the network agent connect from. Only an Owner or Admin sees it.
- **Environments it serves**, with **Change environments**.
- **Notices**: shown only when someone presented one of this network agent's enrolment tokens after it could no longer be used: already used, expired, replaced by a newer token, or presented after the network agent was revoked. Bella refused it. Treat it as a sign that the token may have got out of where it should be. The section lists when it happened and links to the audit log.
- **History**: who created the network agent and when, and who activated or revoked it and when.
- **What stays on the host**: shown for a revoked or expired network agent, and for one that is not active yet when an earlier enrolment token was issued for it. See [What stays on the host](#left-on-host).

While the **Activation** card is shown, it holds the fingerprint, the key custody, the host details and the environments. The **Identity** section then keeps only **Registered keys**, and **Environments it serves** is hidden.

### Key custody {#key-custody}

| Label | Meaning |
| --- | --- |
| **File on the data volume** | The private key is in a file on the network agent's data volume. |
| **Operating-system key store** | The host's operating system keeps the key. |
| **Hardware key store** | A hardware key store keeps the key. |
| **Module named by the host** | A module the host named keeps the key. |

For **File on the data volume**, the page adds a warning: anyone with a copy of that volume can act as this network agent. Keep the volume out of backups, snapshots and image commits. The page does not show this warning for a network agent that is **Revoked** or **Expired**, or that is waiting for a new enrolment token (**Waiting for the network agent** or **Enrolment token expired**).

Whatever the value, the page notes under it that the network agent declared it and that Bella Baxter does not verify it.

If the network agent declares a value that is not on this list, the page shows it as received, after **Value declared by the network agent:**.

## States {#states}

| State | Meaning | What you can do |
| --- | --- | --- |
| **Waiting for the network agent** | The network agent was added, and its enrolment token has not been used yet. | Start the network agent. You can issue a new enrolment token; that ends the previous one. |
| **Waiting for activation** | The network agent used its enrolment token and holds a key. | Activate it, or revoke it. |
| **Enrolment token expired** | The enrolment token expired before it was used. | Issue a new enrolment token. |
| **Online** | The network agent is active and in contact with Bella. | Rename it, change its environments, revoke it. |
| **Offline** | The network agent is active but not in contact with Bella. | Rename it, change its environments, revoke it. |
| **Expired** | It was not activated in time. | Issue a new enrolment token, or revoke it. |
| **Revoked** | It was revoked. | Nothing. To replace it, add a new network agent. |

If the console receives a state it does not know, the chip reads **Unknown state**.

## Issue a new enrolment token {#new-token}

On the network agent's page, choose **New enrolment token**. The **Enrolment token** window opens, as when you added the network agent.

- **Waiting for the network agent**: issuing a new token ends the previous one.
- **Enrolment token expired**: the new token replaces the expired one.
- **Expired**: with a new token, the network agent gets a new key and a new fingerprint.

You cannot issue a new token while the network agent is **Waiting for activation**, because it already holds a key. Activate it, or revoke it and add a new one.

An organisation can hold only a limited number of enrolment tokens that are issued and not yet used, and can add only a limited number of network agents in an hour. By default each limit is 10. When you reach one, the console says so and states the number.

## Rename a network agent or change its environments {#edit}

You can rename a network agent or change its environments only while it is active: **Online** or **Offline**.

- **Rename**: enter the new **Name** and choose **Save**. The same rules apply as when you add a network agent.
- **Change environments**: in **Environments it serves**, choose the environments and choose **Save**. Choose at least one and at most 50. The change applies at the next hand-out of jobs.

## Revoke a network agent {#revoke}

You can revoke a network agent in any state except **Revoked**.

1. On the network agent's page, choose **Revoke network agent**.
2. Confirm with **Revoke**.

From its next request, the network agent gets no job and Bella accepts no result from it. Jobs it held are recorded as not completed, and its enrolment tokens stop working. Revoking cannot be undone. To replace a revoked network agent, add a new one.

### What stays on the host {#left-on-host}

Revoking removes nothing on the network agent's host. If it was started there, its container and its data volume are still there, and the volume still holds its key, which no longer works.

Once the network agent is revoked, its page shows a section, **What stays on the host**. It gives the start of the names of the container and the volume, `bella-agent-<first 8 characters of the agent id>-`, and two steps for a shell on the host, each with its own copy button. Each step works pasted alone:

1. **List what will be removed.** This step removes nothing. If no container or volume on that host has a name that starts that way, the command says so in one line, and step 2 is not needed.
2. **Remove the containers and the volumes.** If the list is what you expect, run this step. It removes the containers first, because Docker refuses to remove a volume that is in use.

If Docker cannot be read, a step stops with an exit code other than 0 and removes nothing. A removal that fails also exits with a code other than 0. If you started the network agent with `sudo`, run the steps with `sudo` too, before every `docker`. Bella cannot see the host: if you do not manage it, send these steps to whoever does.

For an **expired** network agent, the section says what to remove but gives no commands. For one that is **not active yet**, it tells you to remove what an earlier start command left, and names what the current command uses, which you must not remove.

**The record of calls goes with the volume.** The data volume may also hold the network agent's [local record of calls](/features/network-agent#call-record), and removing the volume removes it. To keep it, copy only the folder `/var/lib/bella-network-agent/calls` before step 2: the rest of the volume holds the key, which nobody should copy, even when it no longer works. The record names your jobs, so keep the copy private.

The console shows this note at step 2 only for a revoked network agent that was activated, because only an activated network agent is handed jobs. It says that the volume may hold the record, because an activated network agent may never have been handed a job.

## When Bella cannot confirm a change {#unconfirmed}

Sometimes Bella cannot confirm whether a change was saved. The page then says that the change may or may not have been saved, and reads the network agent again. Check its state before you repeat the action.

If this happens when you add a network agent, look at the list. If the network agent is there, open it and issue a new enrolment token. If it is not, add it again.

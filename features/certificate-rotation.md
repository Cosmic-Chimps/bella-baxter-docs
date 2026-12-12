# Certificate rotation

Certificate rotation puts a new certificate on the hosts that serve it. This page explains how to read the result of a rotation for each host in the console.

The **Certificates** section of an environment appears only when certificate rotation is available to your organisation. See [Features by plan](/open-source/enterprise-features) for where it is available.

## Terms

- **Certificate target:** a certificate that Bella rotates, together with the hosts that receive it.
- **Host:** one server or appliance of a target.
- **Pre-flight:** the check that Bella runs on every host of a target before it obtains the new certificate. A host that fails pre-flight is skipped: the rotation goes on for the other hosts, and the skipped host keeps its current certificate.

A bulk appliance target has no host list, so it has no host table.

## Where to see the result for each host

Open the environment and select **Certificates**.

- **The host table of a target.** On the **Registry** tab, open the actions menu of the target and select **View hosts**. The **State** column shows the state of each host, and the reason for a failure below it.
- **The rotation history.** On the **Rotations** tab, choose the target in **Select a target** and open a rotation. Each host has a row with a **Status** and a **Detail** column.

## Host states

The state of a host is shown as a word in the language of the console.

| State | Meaning | Shown as |
|-------|---------|----------|
| **Pending** | The host has no result yet | Information |
| **Pre-flight passed** | The host passed pre-flight | Information |
| **Skipped** | The host failed pre-flight, and the rotation left it out | Warning |
| **Deployed** | The host received the new certificate | Success |
| **Verified** | Bella confirmed that the host serves the new certificate | Success |
| **Failed** | The deployment to the host failed, or the check after it failed | Error |
| **Rolled back** | A rollback put the previous certificate back on the host | Warning |
| **Rollback failed** | The rollback of the host failed | Error |

A state that the console does not know is shown as the API sent it, and the page marks it as English.

A host's reason has the colour of its state. The reason of a host skipped at pre-flight is shown as a warning. The reason of a failed host is shown as an error.

## A host refused for its provider's settings {#provider-settings-refused}

A Gigamon appliance host takes its connection settings from a Gigamon FM provider. At pre-flight, Bella checks those settings without calling the appliance. Bella refuses them in these cases:

- the TLS trust mode is missing or not recognised;
- the CA bundle or the pinned fingerprint is not valid;
- the target names no provider, or one of the provider's credentials is missing;
- the TLS trust mode is **Accept any certificate (development only)** and the installation is not in development mode.

Today this is the only reason for a host that the console words in your language.

The host is then **Skipped**, and its row shows one sentence in the language of the console:

> Bella refused the settings of the Gigamon FM provider. In Providers, check its TLS trust and its credentials.

The word **Providers** in that sentence is a link to the **Providers** page.

The deployment step checks the same settings again, also without calling the appliance. A host refused there is **Failed** and shows the same sentence.

To fix it:

1. Open **Providers** and open the Gigamon FM provider that the target uses.
2. Correct its TLS trust settings and its credentials. See [Providers](/features/providers).
3. Start a new rotation of the target with **Rotate now**.

## What the console shows for a failure

- The console chooses the sentence from a reason code that the API sends with the host. The only code today is `provider-settings-refused`.
- The console never shows the reason code itself.
- The console words a reason code only when the code is on the closed list that the API declares in its OpenAPI document. The API sends only codes of that list.
- A failure with no reason code, or with a code that is not on that list, shows the text that the server recorded. That text is not translated: it is the same in every console language, and the page marks it as English.

## When the whole rotation was refused

A rotation carries the reason itself when every host that failed was refused for its provider's settings:

- **At pre-flight.** No host passed, and every host was refused for its provider's settings. The rotation fails before Bella contacts the certificate authority, so no certificate is issued or stored.
- **At deployment.** No host succeeded, and every host that failed the deployment was refused for its provider's settings.

The rotation history then shows a longer sentence above the host rows, in the language of the console:

> Bella refused the settings of the Gigamon FM provider before connecting. In Providers, check its TLS trust and its credentials. "Accept any certificate" is refused outside development mode: pin the appliance certificate or use a custom CA bundle.

When the hosts failed for different causes, the rotation carries no reason code. The history then shows the text that the server recorded, which is not translated.

## In the API

The same reason code is in two answers. Both fields are optional: they are absent when the failure has no reason code.

| Route | Field | Where |
|-------|-------|-------|
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{targetId}` | `lastErrorReason` | On each host, beside `lastError` |
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{id}/rotations` | `errorReason` | On each host of a rotation, beside `error`, and on the rotation itself |

`lastError` and `error` keep the text that the server recorded.

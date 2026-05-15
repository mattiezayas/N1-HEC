# Sending NinjaOne Activity Logs to Huntress

This guide walks through configuring NinjaOne's **Activity Webhook** to forward endpoint and platform events to the **Huntress HTTP Event Collector (HEC)** for log ingestion.

---


## Repository Structure

```
ninjaone-hec-integration/
├── README.md
├── config/
│   ├── webhook-recommended.json           # Recommended starting config
│   └── webhook-security-extended.json     # Optional expanded security config
├── reference/
│   └── activity-type-codes.json           # Full reference of all NinjaOne activity categories & codes
└── templates/
    └── webhook-all-activities.json        # Broad template — all activity categories enabled
```

---

## How It Works

NinjaOne can send activity events (device alerts, patch results, AV detections, remote sessions, etc.) to any HTTP Event Collector endpoint via its built-in webhook feature. Huntress exposes a Splunk-compatible HEC endpoint that accepts these events directly.

```
NinjaOne Activity Webhook ──► Huntress HEC ──► Log Ingestion
```

The JSON configs in this repo are the **exact payloads** you paste into NinjaOne's webhook configuration UI. No middleware or custom code is required.

> **Note:** Huntress's HEC endpoint uses the Splunk HEC token format (`Splunk <token>`). This is expected — Huntress intentionally implements the Splunk HEC API spec, so the `Splunk` prefix in the Authorization header is correct even though you're sending to Huntress.

---

## Prerequisites

- NinjaOne administrator access
- Your **Huntress HEC token** — available in your Huntress portal under your HEC configuration

---

## Setup

1. **Get your Huntress HEC token**

   In your Huntress portal, locate your HEC token. You'll use it in the following format in all configs:

   ```
   Splunk <YOUR_HEC_TOKEN>
   ```

2. **Choose a configuration**

   | Config | When to use |
   |--------|-------------|
   | `config/webhook-recommended.json` | **Start here.** Scoped to security-relevant activity categories. |
   | `config/webhook-security-extended.json` | Adds additional security categories on top of the recommended config. |
   | `templates/webhook-all-activities.json` | Captures all NinjaOne activity types. Useful for full visibility or initial testing. |

3. **Configure the webhook in NinjaOne**

   a. In NinjaOne, go to **Administration → Webhooks**
   b. Click **Add Webhook** and select **Activity Webhook**
   c. Paste the contents of your chosen JSON config into the payload body
   d. Replace `<YOUR_HEC_TOKEN>` with your actual Huntress HEC token
   e. Save and send a test event to confirm delivery

---

## Configuration Files

### `config/webhook-recommended.json` — Recommended Starting Point

Scoped to the activity categories most relevant for security operations. This is the recommended config for most Huntress customers.

| Category | What It Captures |
|----------|-----------------|
| `SYSTEM` | Hardware inventory changes, user logins/logouts, OS services, processes, software installs/removals, disk and volume changes, encryption status (BitLocker, FileVault), and TPM events |
| `SECURITY` | Credential vault access grants and denials, and suspicious file attachment detection |
| `PATCH_MANAGEMENT` | OS patch scan cycles, patch installs, failures, approvals, rejections, and rollbacks |
| `SOFTWARE_PATCH_MANAGEMENT` | Third-party software patch scan cycles, installs, failures, approvals, and rejections |
| `ANTIVIRUS` | Events from NinjaOne-integrated antivirus products including installation, threat detection, scanning, and quarantine actions (e.g. Bitdefender, Webroot) |
| `RDP` | Remote Desktop connection initiation, establishment, termination, and auto-provisioning |
| `NINJA_BACKUP` | Scoped to failures, restore operations, and NAS access failures — excludes routine job lifecycle events to reduce noise |
| `SPLASHTOP` | Splashtop remote session initiation, establishment, and termination |
| `TEAMVIEWER` | TeamViewer installation, session lifecycle, password changes, and configuration events |

**The `expand` field** tells NinjaOne to enrich each event before sending it — resolving IDs into full objects. This is not a filter; it controls how much context is included in each log event sent to Huntress.

| Expand Value | What It Adds to Each Event |
|---|---|
| `device` | Device name, OS, serial number, identifiers |
| `organization` | Organization name and ID |
| `location` | NinjaOne location assignment |
| `policy` | Applied policy name and details |

> **Note:** The webhook configuration also supports an optional `organizationIds` field (array of integers) to filter events to specific organizations by ID. This is useful in multi-tenant environments where you want to scope a webhook to particular clients.

---

### `templates/webhook-all-activities.json` — Full Coverage

Enables all NinjaOne activity categories using `"*"`. Use this if you want to ingest everything NinjaOne can emit, or if you're evaluating event volume before narrowing scope.

> ⚠️ This will generate significantly more log volume than the recommended config. Review with your team before enabling in production.

This template also includes additional `expand` fields: `userId`, `statusCode`, `status`, `activityResult`, `message`, and `type`.

---

## Additional Security Categories

The `config/webhook-security-extended.json` config includes everything from the recommended config plus the following additional categories for deeper security visibility:

| Category | What It Adds | Event Codes |
|----------|-------------|-------------|
| `SCRIPTING` | Script library changes — creation, modification, and deletion of scripts in NinjaOne | `SCRIPT_CREATED`, `SCRIPT_UPDATED`, `SCRIPT_DELETED` |
| `DYNAMIC_POLICY` | Policy and node role lifecycle — creation, updates, and deletion of dynamic policies and role assignments | All (`*`) |
| `NINJA_QUICK_CONNECT` | NinjaOne Quick Connect remote session and invitation events | All (`*`) |

> These categories are intentionally excluded from the default recommended config to keep initial deployments focused and low-noise. Review event volume in your environment before enabling in production.

---

## Customizing Activity Filters

The `activities` field accepts either a wildcard (`"*"`) or a list of specific event codes. For example, to only forward BitDefender and Webroot events rather than all antivirus activity:

```json
"ANTIVIRUS": [
  "BITDEFENDER_*",
  "WEBROOT_*"
]
```

See `reference/activity-type-codes.json` for the full list of available categories and their known event code patterns.

---

## Reference

### `reference/activity-type-codes.json`

A reference of every NinjaOne activity category reflecting **NinjaOne Public API v2.0.9**, including:

- Description of what each category captures
- Complete status/event codes per category sourced from the API spec
- Common lifecycle statuses (`STARTED`, `COMPLETED`, `CANCELLED`, etc.)
- Identity and access management event codes (app users, end users, node lifecycle, roles, OAuth2)

> **Always verify against official NinjaOne documentation.** The API evolves with product updates and new integrations. Refer to the [NinjaOne API Reference](https://app.ninjarmm.com/apidocs-beta/core-resources) for the most current and authoritative definitions.

---

## Security Reminder

Never commit your Huntress HEC token to source control. Use environment variables, a secrets manager, or distribute configs through a secure channel.

---

## Credits

Original configuration by [@mattiezayas](https://github.com/mattiezayas/NinjaOne-HEC-JSON).

<p align="center">
  <img src="custom_components/syphere_parcelbox/brand/logo.png" width="160" alt="Syphere Parcelbox integration logo">
</p>

# Syphere Parcelbox for Home Assistant

**Release: v0.2.3 — Verified Delivery Open**

Unofficial Home Assistant custom integration for the Syphere Parcelbox cloud service.

> [!IMPORTANT]
> This project is community-developed and is **not affiliated with, endorsed by, or supported by Synomics/Syphere**. It uses an undocumented API observed from legitimate use of the official app. The API can change without notice.

## What v0.2.3 changes

- **Open delivery compartment verified** against a real Syphere installation: `POST /api/delivery/open` with an empty JSON body opens the compartment via the cloud, also when `bt_reachability` is `false`.
- The open and cancel actions no longer report an error if the backend answers a successful request with a non-JSON body.
- Example automation for an actionable push notification that opens the compartment (see below).
- Delivery PIN field confirmed live: during an active delivery, `/api/user/homepage` returns `delivery.delivery_pin`.
- New [troubleshooting](#troubleshooting-the-compartment-does-not-open) section for the open action.

### Background of the fix

A report that the compartment "does not open" turned out **not** to be an API problem:

1. Home Assistant never received the open command: no `button.press` and no `mobile_app_notification_action` event was recorded, and the open button state was still `unknown` (never pressed).
2. Cause: two automations sent a parcel notification with the **same** notification `tag`. One included the "open" action, the other did not, so the notification without the action could replace the actionable one.
3. Sending the integration's exact request (`POST /api/delivery/open`, body `{}`) directly returned HTTP 200 with an empty body, and the compartment opened.

The integration itself was hardened anyway: a successful open/cancel no longer fails if the backend returns an unexpected non-JSON body.

## What v0.2.2 adds

- Delivery PIN sensor if the existing API returns `delivery_pin` or `pickup_pin`.
- Optional return PIN sensor if Syphere provides an active return PIN.
- Personal PIN sensor (disabled by default because it may be a persistent credential).
- API field-name discovery (only field names, never unknown values).
- PIN values are redacted from downloadable integration diagnostics.

**Note:** `delivery.delivery_pin` has been confirmed against a live Syphere account (v0.2.3). Return and personal PIN fields are not yet verified. Missing PINs show as `unknown`; no PIN is generated locally. PIN entities can enter Home Assistant history unless excluded from Recorder.

## What v0.2.1 fixes

The initial Syphere login now reproduces the wire format observed from the official iOS app:

- `POST /api/oauth/token`
- `Content-Type: application/x-www-form-urlencoded`
- compact JSON sent as the **raw request body**
- fields: `username`, `password`, `grant_type=password`, `client_id`

The official app's OAuth Client ID is used internally, so normal Home Assistant setup only asks for **email and password** (plus the API base URL if you want to override it). OAuth client IDs are application identifiers, not client secrets.

The password is used only for the initial token exchange and **is never persisted** in the Home Assistant config entry. After login, Home Assistant stores the access token, refresh token and resolved client ID and automatically rotates tokens when required.

## Features

- Direct Syphere email/password setup
- Automatic OAuth token refresh
- Cloud status polling from `GET /api/user/homepage`
- Delivery-present and fixed-lockbox binary sensors
- Deposition state and active size sensors
- Deposition-enabled and Bluetooth-reachability binary sensors
- Dynamic compartment-size discovery from `GET /api/deposition/size`
  - no hard-coded assumption that only S/M/L exist
  - new size labels are discovered automatically
- Reserve the selected available compartment size
- Cancel the current deposition
- Open the delivery compartment
- Privacy-minimized diagnostics

## Privacy and security

The Syphere API can return personal data and PINs. Personal names and Bluetooth identifiers are discarded. Explicit PIN sensors may expose PINs within Home Assistant; all PIN values are redacted from exported diagnostics. The personal PIN sensor is disabled by default.

The account email, OAuth access token, refresh token and Client ID are redacted from Home Assistant diagnostics. The Syphere password is never saved by the integration.

**Never paste tokens, PINs, packet captures or full proxy exports into public GitHub issues.**

See [Security and privacy](docs/SECURITY_AND_PRIVACY.md).

## Installation

### HACS custom repository

Publish this folder as a GitHub repository, add it to HACS as a custom repository of type **Integration**, install **Syphere Parcelbox**, then restart Home Assistant.

### Manual

Copy:

```text
custom_components/syphere_parcelbox/
```

into:

```text
/config/custom_components/syphere_parcelbox/
```

and restart Home Assistant.

## Configuration

Go to:

**Settings → Devices & services → Add integration → Syphere Parcelbox**

Enter:

- **Email** — your Syphere account email
- **Password** — used only for the login exchange; not stored
- **API base URL** — normally leave the default `https://pbb.syphere.net:9997`

After successful login the integration validates the session against `/api/user/homepage`, derives a one-way device fingerprint for duplicate detection, and stores only the token/session data required for future API access.

## Entities

Typical entities include:

- `binary_sensor.*_delivery_present`
- `binary_sensor.*_fixed_lockbox`
- `binary_sensor.*_deposition_enabled`
- `binary_sensor.*_bluetooth_reachable`
- `sensor.*_deposition_state`
- `sensor.*_deposition_size`
- `sensor.*_available_compartment_sizes`
- `sensor.*_delivery_pin` (when a delivery PIN is returned)
- `sensor.*_return_pin` (when a return PIN is returned)
- `sensor.*_personal_pin` (disabled by default)
- one availability binary sensor for every size returned by Syphere
- `select.*_deposition_size`
- `button.*_reserve_deposition`
- `button.*_cancel_deposition`
- `button.*_open_delivery_compartment`

Entity IDs are generated by Home Assistant and can vary with language/naming.

## Reservation flow

The integration does **not** store backend lockbox IDs. On every reservation it:

1. fetches the current size list,
2. finds the selected size that is currently available,
3. uses the current backend ID returned by Syphere,
4. creates the reservation,
5. refreshes Home Assistant state.

This avoids stale or installation-specific compartment IDs.

## Example: open the compartment from a push notification

The open button is only available while `binary_sensor.*_delivery_present` is `on`. A minimal automation with an actionable notification (Home Assistant Companion App) looks like this:

```yaml
alias: Parcelbox – delivery and open
mode: queued
triggers:
  - trigger: state
    entity_id: binary_sensor.syphere_parcelbox_delivery_present
    to: "on"
    for: "00:00:05"
    id: delivered
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: PARCELBOX_OPEN_DELIVERY
    id: open
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: delivered
        sequence:
          - action: notify.mobile_app_your_phone
            data:
              title: "📦 New delivery"
              message: "A parcel is waiting in the parcelbox."
              data:
                tag: parcelbox
                actions:
                  - action: PARCELBOX_OPEN_DELIVERY
                    title: "🔓 Open compartment"
                    authenticationRequired: true
      - conditions:
          - condition: trigger
            id: open
          - condition: state
            entity_id: binary_sensor.syphere_parcelbox_delivery_present
            state: "on"
        sequence:
          - action: button.press
            target:
              entity_id: button.syphere_parcelbox_open_delivery_compartment
```

Entity IDs depend on your language; check them under **Settings → Devices & services**.

> [!TIP]
> Notifications with the same `tag` replace each other. If a second automation sends a parcel notification **without** the action using the same tag, it can silently replace the actionable one, and the open button disappears from the notification. Use only one automation per tag.

## Troubleshooting: the compartment does not open

1. **Is the button available?** `button.*_open_delivery_compartment` is only available while `binary_sensor.*_delivery_present` is `on`. Without an active delivery there is nothing to open.
2. **Was it actually pressed?** A button entity's state is the timestamp of its last press. Home Assistant sets it *before* calling the API, so `unknown` means the press never reached Home Assistant (e.g. a notification action was not delivered or the wrong notification was tapped).
3. **Notification actions:** check **Developer tools → Events** and listen for `mobile_app_notification_action` while tapping the action. If nothing arrives, check for other automations that send a notification with the same `tag` but without the action; they silently replace the actionable notification.
4. **API errors:** if the press reached Home Assistant but failed, the error is shown in the UI and logged as `Syphere API returned HTTP …`. HTTP 502 errors seen during polling come from the Syphere backend and are usually temporary.
5. **Bluetooth is not required:** opening works via the cloud even if `binary_sensor.*_bluetooth_reachable` is `off`.

## Known API calls

See [API notes](docs/API.md). Examples use synthetic IDs only.

## Status

Experimental release **v0.2.3 — Verified Delivery Open**. The initial password login, token refresh, status, reservation, cancellation and delivery-open request shapes are based on observed traffic from the official Syphere Parcelbox app. Opening the delivery compartment has been verified end-to-end against a real installation.

## License

MIT

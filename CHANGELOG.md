# Changelog

## v0.2.3 — Verified Delivery Open

- Verify `POST /api/delivery/open` (empty JSON body) end-to-end against a real installation; it works via the cloud without Bluetooth.
- Treat any 2xx response of the open and cancel actions as success, even with a non-JSON body.
- Add tests for the open request shape and error handling.
- Document an actionable-notification example and the notification tag pitfall.
- Document the root cause of the "compartment does not open" report and add a troubleshooting section.
- Confirm the `delivery.delivery_pin` field against a live account.

## v0.2.2 — PIN Sensors

- Add one-time delivery PIN sensor, optionally using PIN values returned by the existing homepage API.
- Add optional return PIN and disabled-by-default personal PIN sensors.
- Discover homepage API field names without revealing unknown values.
- Redact PIN values from diagnostics and update tests, documentation and versions.

## v0.2.1 — Credential Login Fix

- Match the official iOS app login wire format exactly.
- Send compact raw JSON while declaring `application/x-www-form-urlencoded`.
- Include the official app OAuth Client ID automatically.
- Remove the Client ID field from normal Home Assistant setup.
- Keep passwords out of persisted config entries.
- Update tests to verify the observed request shape.

## v0.2.0 — Credential Login

- Add direct Syphere email/password login through `/api/oauth/token`.
- Do not persist the Syphere password after the initial token exchange.
- Automatically derive `client_id` from the returned access-token JWT when possible.
- Keep an optional Client ID setup field for Syphere deployments that require it during the initial login request.
- Keep automatic access/refresh-token rotation.
- Keep dynamic parcel-compartment size discovery and all v0.1 control/status features.
- Redact the configured account email from Home Assistant diagnostics.

## v0.1.0 — API Foundation

- Initial reverse-engineered API client.
- Status polling, dynamic compartment sizes, deposition reservation/cancel and delivery open.
- Token refresh and privacy-minimized diagnostics.

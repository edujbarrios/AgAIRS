# Reusable utilities registry

Check this registry before writing any new helper.

| Name | Module | Signature (short) | Purpose | Inputs/outputs & side effects | Validation status | Used by |
|---|---|---|---|---|---|---|
| `select_device` | `src/utils/device.py` | `(profile) -> DeviceConfig` | apply training profile settings | sets backend flags (logged) | <checked on … with …> | <notebooks> |

## Conventions
- Explicit inputs/outputs; no hidden globals.
- Result-affecting parameters come from config and are logged.
- Changes are backward compatible or all consumers are updated.

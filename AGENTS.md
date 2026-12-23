# AGENTS.md — ha-dashboard-system-info

## Scope

- Applies only to `ha-dashboard-system-info/` and all subdirectories beneath it.
- Complements the [root AGENTS.md](/AGENTS.md). The stricter rule wins.

## Ownership

- This project owns:
  - `dashboard/system_info.yaml` (thin loader with view-level `!include` entries)
  - `dashboard/system_info_system.yaml` (System view, STG-4.114)
  - `dashboard/system_info_zirkulation.yaml` (Zirkulation view, STG-4.114)
  - `dashboard/system_info_status.yaml` (Status view, STG-4.114)
  - `dashboard/system_info_legacy.yaml`
  - `packages/sensors_system_info.yaml`
  - `packages/ha_dashboard_system_info.yaml`
  - `custom_components/api_health/` and `custom_components/rpi_power/`
- The consolidated System dashboard (STG-4.102) renders — but does not own —
  entities of `ha-circulation-pump`, `ha-dashboard-zs7status`,
  `ha-pv-config`/`ha-alphaess-package` and `ha-dashboard-energy`. New foreign
  entity references must be registered in `deploy/runtime_dependencies.json`.
- Old registrations in `/config/configuration.yaml` are legacy state only and must
  not be re-established as target state.

## Runtime Contract

- Functional deploy root: `ha-dashboard-system-info-package`.
- Stable dashboard key / file combination:
  - Key: `system-info`
  - Dashboard file: `/config/dashboards/system_info.yaml`
- Sensor entities must remain consistent with `project.yaml` and the runtime
  dependency register.

## Architecture Decisions

- `api_health` staleness semantics (STG-8.57): reports older than
  `DEFAULT_MAX_REPORT_AGE` (6 h, `custom_components/api_health/helpers.py`)
  are downgraded to `unknown` when `sensor.api_health_overall` recomputes, so
  a source that stopped reporting cannot pin the overall state at `failed`
  forever. The sensor re-evaluates staleness every 30 min via
  `async_track_time_interval` without requiring new reports.

## Deployment

- Activation workflow:
  1. `ha core check`
  2. YAML / config reload
  3. Only if sidebar activation is still missing: `ha core restart`
- The project now includes the `api_health` custom component
  (`custom_components/api_health/`). Changes to the component or to the
  `sensor: - platform: api_health` activation require an `ha core restart` to
  load the service and create `sensor.api_health_overall`. Dashboard and package
  YAML changes still only need a config reload after the component is loaded.

## Validation

- No project-specific validations — root checks apply.

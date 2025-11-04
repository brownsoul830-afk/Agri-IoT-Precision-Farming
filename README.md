# Agri IoT Precision Farming

Sensor-driven precision agriculture with variable-rate prescriptions. This repo contains two self-contained Clarity contracts: one for soil sensor ingestion and calibration, and another for generating prescriptions from summarized field data. No traits or cross-contract calls.

## Overview

- soil-sensor-integration: Register sensors, manage calibration, ingest raw readings, and persist calibrated values with audit revision.
- prescription-generator: Admin-configurable rules to compute seeding and fertilization prescriptions per grid cell with bounds and audit.

## Structure

- contracts/: Clarity contracts
- settings/: Clarinet network configs
- tests/: Generated scaffolds
- Clarinet.toml, package.json: Tooling configs

## Branching model

- main: Initialization and docs only
- development: Contracts and ongoing changes

## Commands

- clarinet check: Validate contracts
- clarinet console: Local dev console

## Data model

### soil-sensor-integration

- admin principal and revision
- sensors map: sensor-id -> calibration tuple (scale and offset) and type
- readings map: key (sensor-id, epoch) -> raw and calibrated values, with author and revision

### prescription-generator

- admin principal and revision
- config: thresholds and min/max rates
- prescriptions map: key (field-id, cell-id, epoch) -> seeding-rate and fertilizer-rate

## Security

- Admin-only configuration updates
- Input bounds and length checks
- No external calls or traits

## License

MIT

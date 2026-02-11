# HiveMQ Migration Assistant

An AI skill for planning and executing migrations from other MQTT brokers to [HiveMQ](https://www.hivemq.com/) Platform or Cloud — with source-specific guides for Mosquitto, EMQX, VerneMQ, AWS IoT Core, and Azure IoT Hub.

## What This Skill Does

When installed, this skill turns your AI agent into a broker migration expert that can:

- **Assess migration readiness** — inventory current broker features, scale, integrations, downtime tolerance, and client update capabilities
- **Recommend migration strategies** — bridge-and-migrate (parallel operation), DNS/load balancer cutover, or Mosquitto migration tool approaches
- **Map configurations** — detailed config mapping tables from Mosquitto, EMQX, VerneMQ, and cloud IoT services to HiveMQ equivalents
- **Identify behavioral differences** — threading models, message ordering, plugin/extension ecosystems, monitoring, and clustering differences between brokers
- **Plan phased migrations** — wave-based client migration with validation gates and rollback procedures
- **Avoid common pitfalls** — topic case sensitivity, authentication model mismatches, QoS 2 session state, retained message migration, and Client ID conflicts
- **Provide migration checklists** — planning, setup, validation, migration, and completion phases with concrete action items

## Supported Migration Sources

| Source Broker | Coverage |
|---|---|
| **Mosquitto** | Full config mapping table, `mosquitto2hivemq` tool, behavioral differences |
| **EMQX** | Config mapping, Rule Engine alternatives, auth backend migration |
| **VerneMQ** | Clustering differences, Lua scripting migration, plugin ecosystem |
| **AWS IoT Core** | Certificate auth mapping, topic redesign, rule engine replacement |
| **Azure IoT Hub** | Device twin migration, topic conventions, SDK changes |

## Installation

### Via Smithery CLI

```bash
smithery skills install hivemq-migration-assistant
```

### Manual Installation

Copy the `hivemq-migration-assistant/` directory into your agent's skills folder.

## Use Cases

- "We've outgrown Mosquitto and need to migrate to HiveMQ" → bridge-and-migrate strategy with Mosquitto config mapping
- "How do we move from EMQX to HiveMQ?" → config mapping, Rule Engine alternatives, phased migration plan
- "We want to leave AWS IoT Core for on-prem HiveMQ" → certificate migration, topic redesign, SDK changes
- "What's the safest way to migrate 100K connected devices?" → parallel operation with wave-based client migration
- "What could go wrong during the migration?" → common pitfalls and how to avoid them

## Skill Structure

```
hivemq-migration-assistant/
├── SKILL.md          # Core migration knowledge, strategies, and source-specific guides
└── references/       # (extensible) Additional reference material
```

## Who Is This For

- **Technical Account Managers / CSMs** guiding customers through broker migrations
- **Solutions Engineers** planning migration architectures for enterprise deals
- **DevOps / Platform Engineers** executing broker migrations in production
- **IoT Teams** consolidating or upgrading their MQTT infrastructure

## Contributing

Contributions are welcome! If you've migrated from a broker not covered here, or have additional migration patterns to share, feel free to open a PR.

## License

MIT

# 10 — Quality requirements

## Quality tree

```text
OpenDiving
├── Usability
│   ├── understandable, accessible workflows
│   ├── appropriate experience on each device
│   └── low-friction capture, import and review of dives
├── Ownership
│   ├── retained original files and exportable data
│   ├── independently operable instances
│   └── recoverable database and files
├── Reliability
│   ├── correct, durable and recoverable changes
│   ├── safe behavior through connection and device failures
│   └── server-side validation and authorization
├── Interoperability
│   ├── dive-computer and client integration
│   ├── selective sharing of dives and trips
│   ├── useful links between people and their records
└── Maintainability
    ├── explicit component boundaries
    ├── discoverable decisions
    └── small, reviewable cross-repository changes
```

## Quality scenarios

| Priority | Scenario | Expected response |
| --- | --- | --- |
| High | A diver wants to record, import or inspect a dive on their chosen device. | The workflow is understandable and accessible; device or framework constraints do not become the user's problem. |
| High | An instance operator needs to leave or restore an installation. | Database and uploaded files can be exported, backed up and restored using documented procedures. |
| High | A connection, client device or service fails during a change. | The system avoids silent data loss and provides a recoverable path to a correct result. |
| High | An API or file-format change affects an integration. | The boundary is explicit, compatibility is assessed, and affected clients or tools can evolve safely. |

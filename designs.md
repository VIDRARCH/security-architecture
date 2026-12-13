# Reference designs

## Telemetry delivery

```mermaid
flowchart TD
 A[Lab endpoint] --> B[Collector]
 B -->|Authenticated delivery| C[Analytics]
 B -->|Rejected records| D[Quarantine]
 C --> E[Event count comparison]
 D --> E
```

Preserve rejected records separately. Reconcile sent, accepted, duplicated and rejected event counts for one fixed interval. Restore the previous delivery route if unexplained loss remains.

## Certificate renewal

```mermaid
flowchart TD
 A[Inventory] --> B[Service owner]
 B --> C[Stage replacement]
 C --> D{Trust and binding verified?}
 D -->|Yes| E[Monitor renewal]
 D -->|No| F[Restore valid prior binding]
 F --> B
```

Only restore a prior certificate if still trusted, valid and uncompromised. Escalate to the issuer otherwise.

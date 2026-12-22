# Investigation Workflow

```mermaid
flowchart TD
    A[Incident Report] --> B[Evidence Collection]
    B --> C[Elastic SIEM]
    B --> D[Windows Endpoint]
    B --> E[Active Directory]
    B --> F[pfSense]
    C --> G[Evidence Analysis]
    D --> G
    E --> G
    F --> G
    G --> H[Containment and Remediation]
    H --> I[Validation]
    I --> J[Residual Risk Assessment]
```

Conceptual representation of the investigation workflow.
No actual network topology or infrastructure details are included.

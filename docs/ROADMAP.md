# Project roadmap

## Next major milestone: Bulk MikroTik account lifecycle

**Status:** Planned. Architecture discovery and lab validation are required before implementation.

**Goal:** Make employee onboarding and offboarding faster and auditable by creating, disabling, re-enabling, deleting, and assigning access levels to MikroTik accounts across selected devices from GLPI. Routine changes should not require staff to open each router and repeat the same steps one device at a time.

### Architecture decision

Evaluate two approaches before choosing an implementation:

1. Manage RouterOS local management accounts in batches through the RouterOS REST API over verified HTTPS.
2. Use centralized RADIUS authentication where the customer's MikroTik fleet and identity infrastructure support it, with a documented local break-glass account and recovery process.

RouterOS supports local or RADIUS authentication for management users. Its user groups carry RouterOS policy sets, and user management is a privileged operation. The chosen approach must be verified against the RouterOS versions and services the plugin supports. References: [RouterOS User documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/8978504/User) and [RouterOS REST API documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/47579162/REST+API).

### Planned capabilities

- Select one or more network devices and preview account changes before applying them.
- Create, disable, re-enable, or delete an employee's account; assign a predefined RouterOS group/access level.
- Support repeatable, idempotent operations and report each device's result independently. A multi-router operation cannot be assumed to be atomic: some routers may be offline or fail partway through the batch.
- Keep a protected break-glass administrator. Prevent deleting or disabling the only full-access account and prefer disabling an account before permanent deletion.
- Record who initiated the operation, which employee/device/group was affected, the time, and the per-device result. Never put passwords, keys, or generated secrets in logs.
- Restrict account management to an explicit GLPI permission, separate from ordinary WinBox/SSH launch rights. Use a dedicated management identity and verified HTTPS; do not reuse a broadly privileged shared account without a deliberate security review.

### Delivery and acceptance

1. Define the identity source, username mapping, approved group templates, and whether RADIUS or per-router local accounts are the supported first path.
2. Prototype against an isolated lab router only; confirm the minimum RouterOS permissions, API behavior, and version limitations.
3. Implement preview/dry-run, explicit confirmation, per-device execution results, safe retry, and audit events.
4. Validate onboarding, role change, offboarding, duplicate accounts, offline routers, partial failures, and recovery of the break-glass account before considering production use.

No router-side changes are part of this roadmap entry. Any live-router testing or configuration change requires separate authorization.

### Compliance context

This capability is intended to support an organization's identity and access-control process. NIS2 Article 21(2)(i) names human-resources security, access-control policies, and asset management among cybersecurity risk-management measures. ISO/IEC 27001 also concerns risk-based security and access control. These frameworks do not require this specific feature to exist inside a GLPI plugin or mandate bulk automation as the implementation. Applicability and compliance depend on the organization, its scope, risk assessment, and applicable national law. References: [NIS2 Directive, Article 21](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) and [ISO information on access control](https://committee.iso.org/information-security/access-control).

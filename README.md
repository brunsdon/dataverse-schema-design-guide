# Dataverse Schema Design Guide

Practical guidance for designing **Dataverse schemas** used by **Dynamics 365** and **Microsoft Power Platform** solutions.

Good schema design is critical for maintainable, secure, and scalable systems. Poor design decisions can lead to difficult integrations, performance issues, and complex security models.

This guide focuses on practical considerations based on real-world solution delivery.

---

## Contents

- [Schema Design Principles](./schema-design-principles.md)
  - Core thinking for designing schemas that stay clear, stable, and adaptable over time.
- [Table Design](./table-design.md)
  - Guidance for modelling tables, choosing columns, and structuring data around business meaning.
- [Relationship Design](./relationship-design.md)
  - Practical advice for one-to-many, many-to-many, and parent-child relationships in Dataverse.
- [Naming Conventions](./naming-conventions.md)
  - Consistent naming patterns for tables, columns, relationships, and solution components.
- [Security Model](./security-model.md)
  - How schema decisions affect ownership, access control, business units, and data protection.
- [Integration Considerations](./integration-considerations.md)
  - Design choices that make integrations, migrations, and external data exchange simpler and safer.
- [Performance Considerations](./performance-considerations.md)
  - Common schema-level decisions that influence scale, responsiveness, and long-term maintainability.
- [Anti-Patterns](./anti-patterns.md)
  - Common mistakes to avoid when designing Dataverse schemas for enterprise solutions.

---

## Recommended Reading Order

If you're new to the guide, this is a good path through the material:

1. Start with [Schema Design Principles](./schema-design-principles.md) to understand the core design mindset.
2. Move to [Table Design](./table-design.md) and [Relationship Design](./relationship-design.md) to shape the data model itself.
3. Read [Naming Conventions](./naming-conventions.md) early so consistency is built in from the start.
4. Review [Security Model](./security-model.md) before finalising ownership and access-sensitive tables.
5. Use [Integration Considerations](./integration-considerations.md) and [Performance Considerations](./performance-considerations.md) to pressure-test the design for real-world delivery.
6. Finish with [Anti-Patterns](./anti-patterns.md) as a final sense-check before implementation.

---

## Why Schema Design Matters

Dataverse is not just a database. It is an **application platform** that enforces:

- security
- business logic
- relationships
- workflows
- integrations

A well-designed schema makes it easier to:

- build maintainable solutions
- enforce business rules
- integrate external systems
- secure sensitive data
- support future changes

---

## Who This Guide Is For

- Dynamics 365 developers
- Power Platform developers
- solution architects
- integration developers
- teams designing enterprise CRM systems

---

## Key Design Goals

A good Dataverse schema should aim to be:

- clear
- consistent
- secure
- scalable
- integration-friendly
- maintainable

---

## Scope

This guide focuses on:

- table design
- relationships
- naming
- security modelling
- integration impacts
- performance considerations

---

## Author

Maintained by Matthew Brunsdon.
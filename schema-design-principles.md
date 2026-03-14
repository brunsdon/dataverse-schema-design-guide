# Schema Design Principles

Good schema design begins with clear principles.

## Design for Clarity

Tables should represent clear business concepts.

Avoid ambiguous or overly generic tables.

## Avoid Unnecessary Complexity

Complex schemas often arise from trying to anticipate every future requirement.

Prefer simpler models that can evolve over time.

## Model the Business Domain

Tables should reflect real business entities.

Examples might include:

- Case
- Application
- Provider
- Customer
- Asset

## Consider Ownership Early

Important questions include:

- who owns the record?
- who should see the record?
- how is the record shared?

These questions influence both relationships and security.

## Design for Change

Systems evolve. Schema design should allow:

- new relationships
- new attributes
- integration with other systems

Avoid structures that make change difficult.

## Think About Integration

External systems will often interact with Dataverse.

Schema design should consider:

- identifiers
- data ownership
- lifecycle management
- integration boundaries
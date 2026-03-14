# Relationship Design

Relationships define how tables interact.

They strongly influence security, integration, and reporting.

## Types of Relationships

Common relationship types include:

- one-to-many
- many-to-one
- many-to-many

Choose relationships that reflect real business relationships.

## Ownership Implications

Relationships affect:

- data ownership
- record visibility
- cascading operations

Be deliberate when choosing cascade rules.

## Avoid Overuse of Many-to-Many

Many-to-many relationships can complicate:

- reporting
- security
- integration

Use them only when appropriate.

## Parent Child Structures

Parent-child structures can help model:

- organisational hierarchy
- ownership structures
- grouped records

However, they should be designed carefully to avoid complex dependency chains.
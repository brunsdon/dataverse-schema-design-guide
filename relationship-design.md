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

## Example Relationship Matrix

Use an explicit matrix when discussing relationships with the team:

```text
ims_provider 1 ---- * ims_providerapplication
ims_provider 1 ---- * ims_providerlocation
ims_providerapplication * ---- * ims_document
ims_providerlocation 1 ---- * ims_asset
```

## Example Model

```mermaid
erDiagram
		ims_provider ||--o{ ims_providerapplication : submits
		ims_provider ||--o{ ims_providerlocation : operates
		ims_providerlocation ||--o{ ims_asset : contains
		ims_providerapplication }o--o{ ims_document : references
```

## When To Replace Many-to-Many

If the link needs attributes such as status, dates, or approvals, model it as its own table instead of using a native many-to-many relationship.

```yaml
join_table: ims_applicationdocument
needed_when:
	- document_type is required
	- received_on is required
	- verification_status is required
```
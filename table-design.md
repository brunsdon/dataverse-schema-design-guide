# Table Design

Tables represent business entities.

Good table design simplifies application logic and integration.

## Table Purpose

Each table should have a clear purpose.

Avoid tables that combine unrelated concepts.

## Column Design

Consider:

- correct data types
- required fields
- validation rules
- lookup relationships

Avoid creating unnecessary fields.

## Avoid Duplicate Data

Duplicate information across tables creates:

- consistency problems
- integration complexity
- reporting confusion

Prefer referencing related records.

## Logical Grouping

Group related attributes logically.

Avoid extremely wide tables unless justified.

## Status and Lifecycle

Think about record lifecycle.

Typical patterns include:

- status
- state
- lifecycle stage
- effective dates

These fields help manage business processes.

## Example Table Shape

The following pseudo-definition shows the level of clarity worth aiming for:

```yaml
table: ims_providerapplication
description: Provider application submitted for approval
columns:
	- ims_name: Primary name
	- ims_applicationnumber: External reference, required
	- ims_provider: Lookup to provider, required
	- ims_submittedon: Date only
	- ims_decisionstatus: Choice
	- ims_effectivefrom: Date only
	- ims_notes: Multiline text
avoid:
	- provider_name_text_copy
	- provider_email_text_copy
```

## Table Composition Pattern

```mermaid
flowchart TD
		A[Clear Business Table] --> B[Core Identifiers]
		A --> C[Operational Attributes]
		A --> D[Lifecycle Fields]
		A --> E[Lookup References]
		E --> F[Related Master Data]
```
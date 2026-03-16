# Naming Conventions

Clear naming conventions make systems easier to understand and maintain.

## Table Names

Table names should be:

- descriptive
- consistent
- aligned with business terminology

Avoid cryptic abbreviations.

## Column Names

Column names should:

- clearly describe the data
- avoid redundancy
- remain consistent across tables

## Schema Prefixes

Use a consistent publisher prefix for custom components.

This helps distinguish custom elements from platform components.

## Consistency Matters

Consistent naming helps:

- developers understand the model quickly
- integration developers map data
- support teams troubleshoot issues

## Example Naming Pattern

```text
Publisher prefix: ims
Table: ims_providerapplication
Primary name column: ims_name
Lookup column: ims_providerid
Choice column: ims_decisionstatus
Relationship schema name: ims_provider_ims_providerapplication
Form name: Provider Application Main
View name: Active Provider Applications
```

## Naming Breakdown

```mermaid
flowchart LR
		A[ims_providerapplication] --> B[ims]
		A --> C[provider]
		A --> D[application]
		B --> E[Publisher Prefix]
		C --> F[Stable Business Noun]
		D --> G[Specific Business Context]
```

## Quick Validation Rules

```yaml
good_names:
	- ims_providerapplication
	- ims_reviewduedate
	- ims_primaryproviderid
avoid_names:
	- new_tbl1
	- ims_data
	- ims_provider_lookup_final
```
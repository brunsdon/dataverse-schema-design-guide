# Anti-Patterns

Common schema mistakes include:

## Overloaded Tables

Using a single table for many unrelated purposes.

## Duplicate Entities

Creating multiple tables that represent the same concept.

## Poor Naming

Using abbreviations or unclear naming.

## Overly Complex Relationships

Chains of relationships that make data difficult to understand.

## Ignoring Integration Needs

Designing schemas without considering external system integration.

## Excessive Customisation

Customising areas where standard Dynamics functionality already exists.

## Example Smells

```yaml
bad_examples:
	- table: ims_data
		issue: Generic name hides multiple business concepts
	- table: ims_case
		issue: Stores complaints, inspections, invoices, and approvals together
	- relationship: ims_case -> ims_case -> ims_case
		issue: Recursive hierarchy used instead of separate business tables
	- column: ims_providername
		issue: Text copy of data already held on related provider record
```

## Anti-Pattern Comparison

```mermaid
flowchart LR
		A[Single Generic Table] --> B[More Columns]
		B --> C[More Nulls]
		C --> D[More Conditional Logic]
		D --> E[Harder Security and Integration]

		F[Focused Business Tables] --> G[Cleaner Relationships]
		G --> H[Simpler Rules]
		H --> I[Clearer Reporting and Ownership]
```

## Better Alternative Sketch

```text
Instead of:
	ims_case

Prefer:
	ims_providerapplication
	ims_compliancecase
	ims_inspection
```
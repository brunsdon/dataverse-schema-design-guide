# Integration Considerations

Schema design strongly affects integration complexity.

## Use Stable Identifiers

External systems should reference records using stable identifiers.

Avoid designs that require complex lookup chains.

## Consider Data Ownership

Determine which system owns the data.

Avoid situations where multiple systems compete to update the same records.

## Plan for Synchronisation

Integration often requires:

- change detection
- event publishing
- scheduled reconciliation

Schema design should support these patterns.

## Avoid Tight Coupling

External systems should interact with Dataverse through:

- APIs
- integration services
- messaging patterns

## Example Integration Payload

Keep external contracts stable and based on business identifiers rather than internal lookup chains:

```json
{
	"applicationNumber": "APP-2026-00142",
	"providerNumber": "PRV-00981",
	"decisionStatus": "Approved",
	"effectiveFrom": "2026-03-01",
	"lastChangedOn": "2026-03-17T09:30:00Z"
}
```

## Boundary Pattern

```mermaid
flowchart LR
		A[External System] --> B[Integration Layer]
		B --> C[Dataverse API]
		C --> D[Business Table]
		D --> E[Plugin or Power Automate Logic]
```

## Example Synchronisation Notes

```yaml
source_of_truth:
	application_status: dataverse
	payment_status: erp
change_detection:
	- modifiedon watermark
	- Dataverse events for high-value changes
reconciliation:
	frequency: nightly
	key: ims_applicationnumber
```
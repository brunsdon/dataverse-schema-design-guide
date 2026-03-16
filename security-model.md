# Security Model

Dataverse security is powerful but can become complex if not designed carefully.

## Security Layers

Security typically includes:

- business units
- security roles
- team ownership
- record ownership
- field security

## Design Security Early

Security should be considered during schema design, not added later.

## Ownership Model

Decide whether records should be:

- user owned
- team owned
- organisation owned

Ownership influences visibility and workflow behaviour.

## Field Security

Sensitive information should be protected using field-level security where appropriate.

## External Access

If portals or integrations will expose data externally, schema design must consider:

- minimal exposure
- secure access patterns
- audit requirements

## Example Ownership Decision

```yaml
table: ims_compliancecase
ownership: team-owned
reason:
	- Multiple reviewers work the same case
	- Visibility should follow specialist teams rather than individual users
field_security:
	- ims_nationalid
	- ims_bankaccountnumber
external_access:
	portal_exposed: false
	integration_exposed_fields:
		- ims_casenumber
		- statuscode
		- modifiedon
```

## Security Design View

```mermaid
flowchart TD
		A[Business Unit] --> B[Security Role]
		B --> C[Team or User Ownership]
		C --> D[Record Access]
		D --> E[Field Security Profile]
		D --> F[Integration Exposure Rules]
```
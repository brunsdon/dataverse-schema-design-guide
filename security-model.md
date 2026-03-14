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
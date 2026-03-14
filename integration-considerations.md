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
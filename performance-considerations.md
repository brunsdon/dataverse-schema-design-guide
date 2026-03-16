# Performance Considerations

Schema design can affect system performance.

## Table Size

Large tables may require careful indexing and query design.

## Relationships

Complex relationship chains can slow queries.

## Filtering and Views

Design views and filters to support common access patterns.

## Avoid Excessive Complexity

Highly complex schemas may cause:

- slow queries
- difficult reporting
- heavy plugin processing

## Example Query Shape

Design for the queries the system will actually run:

```http
GET /api/data/v9.2/ims_providerapplications?
	$select=ims_name,statuscode,modifiedon&
	$filter=statuscode eq 1 and modifiedon ge 2026-03-01T00:00:00Z&
	$expand=ims_provider($select=ims_name)
```

## Performance Pressure Points

```mermaid
flowchart TD
		A[Wide Table] --> E[Slower Forms and Views]
		B[Deep Relationship Chain] --> F[Expensive Queries]
		C[Large Volume History] --> G[Slow Reporting]
		D[Heavy Synchronous Logic] --> H[Poor Save Performance]
```

## Lightweight Review Checklist

```yaml
checklist:
	- Are the most-used filters backed by sensible schema design?
	- Can common views avoid expanding through multiple tables?
	- Are audit or history columns being stored on the transactional table unnecessarily?
	- Is plugin logic attached only where it is needed?
```
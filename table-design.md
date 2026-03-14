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
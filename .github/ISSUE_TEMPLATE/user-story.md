---
name: User Story
about: Create a user story for the product backlog
title: "Create a product in the catalog "
labels: "technical_dept"
assignees: "Marcus"
---

## User Story

**As a** catalog manager
**I need** to create a product
**So that** new products can be added to the store

## Acceptance Criteria (Gherkin)

```gherkin
Given I have valid product data (name, price, sku)
When I send a create request
Then a new product is stored and returned with a unique id
And the response status is success
```

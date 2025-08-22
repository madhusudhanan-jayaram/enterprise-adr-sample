# ADR 002: Database Choice

**Date:** 2025-08-21  
**Status:** Accepted  

## Context
We need a reliable, scalable, and cost-efficient database for transactional workloads.

## Decision
We selected **PostgreSQL** as the primary database.

## Alternatives
- Oracle → robust but expensive licensing  
- MySQL → good but weaker JSON & analytical features  

## Consequences
✅ Cost-effective, open-source  
✅ Strong support for JSON and complex queries  
⚠️ Requires tuning for very high throughput workloads

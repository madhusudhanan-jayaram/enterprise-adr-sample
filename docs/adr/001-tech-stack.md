# ADR 001: Technology Stack Choice

**Date:** 2025-08-21  
**Status:** Accepted  

## Context
We need a scalable, modular tech stack for enterprise-grade apps that supports micro frontends and microservices.

## Decision
We chose **Angular (v17)** for frontend and **Spring Boot (v3)** for backend.

## Alternatives
- React + Node.js → flexible but more setup for large apps  
- Vue + Quarkus → lightweight but less adoption in our org  

## Consequences
✅ Faster onboarding since teams already know Angular/Spring  
✅ Strong ecosystem for testing & CI/CD  
⚠️ Steeper learning curve for new hires unfamiliar with Angular

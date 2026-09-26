## Overview
This document captures key architectural decisions made for the project.
Each decision is documented as an Architecture Decision Record (ADR), including its context, rationale, and consequences.

## Goals
- Provide transparency into architectural choices
- Ensure decisions are documented and traceable
- Enable future evaluation and evolution of decisions

---

## Backend Framework Decision
We chose **Ktor** as the backend framework.

### Reasons:
- **Kotlin ecosystem**: Uses the same language, tooling, and ecosystem as our Kotlin Multiplatform client application
- **Shared models and serialization**: Kotlin Serialization allows consistent data models and serialization between client and backend
- **Coroutines**: Provides native support for asynchronous and concurrent request handling
- **Lightweight**: Has significantly less framework overhead than larger solutions as Spring Boot
- **Modular**: Allows us to include only the functionality we need, such as routing, authentication, and content negotiation
- **Personal experience**: Neither of us has worked with Ktor before. Choosing it gives us the opportunity to gain practical experience with a modern Kotlin backend framework

### Alternatives Considered
#### Spring Boot
Spring Boot was considered because it is a mature and widely adopted JVM backend framework with a large ecosystem and extensive production features.

-> **Decision**: Rejected due to unnecessary complexity and framework overhead

#### Javalin
Javalin was another lightweight JVM alternative. It provides a simple API for building HTTP services and is well suited for small REST services.

-> **Decision**: Rejected because its simplicity does not provide a significant advantage for our project, while Ktor offers deeper integration with Kotlin features such as coroutines and Kotlin Serialization


### Conclusion
Ktor provides the best balance between low framework overhead and a complete Kotlin-native backend foundation. It offers deeper integration with Kotlin's coroutines and serialization ecosystem while remaining lightweight and flexible.

---

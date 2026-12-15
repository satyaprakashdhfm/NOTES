# MicroServices

## Index

- [1. MICROSERVICES FUNDAMENTALS](#1-microservices-fundamentals)
  - [1.1 Core Architecture Principles](#11-core-architecture-principles)
- [2. SERVICE-TO-SERVICE COMMUNICATION](#2-service-to-service-communication)
  - [2.1 Synchronous Communication (Direct Call)](#21-synchronous-communication-direct-call)
  - [2.2 Asynchronous Communication (Event-Driven)](#22-asynchronous-communication-event-driven)
- [3. ORCHESTRATION VS CHOREOGRAPHY](#3-orchestration-vs-choreography)
  - [3.1 Orchestration (Traditional SOA)](#31-orchestration-traditional-soa)
  - [3.2 Choreography (Microservices Approach)](#32-choreography-microservices-approach)
  - [3.3 Smart Endpoints and Dumb Pipes](#33-smart-endpoints-and-dumb-pipes)
- [4. MICROSERVICES DEPLOYMENT PATTERNS](#4-microservices-deployment-patterns)
  - [4.1 Multiple Services per Host](#41-multiple-services-per-host)
  - [4.2 Single Service per Host](#42-single-service-per-host)
- [5. MICROSERVICES PACKAGING STRATEGIES](#5-microservices-packaging-strategies)
  - [5.1 Container-less Packaging](#51-container-less-packaging)
  - [5.2 Self-contained Packaging](#52-self-contained-packaging)
  - [5.3 In-container Packaging (RECOMMENDED)](#53-in-container-packaging-recommended)
- [6. MIGRATING FROM MONOLITH TO MICROSERVICES](#6-migrating-from-monolith-to-microservices)
  - [6.1 Migration Steps](#61-migration-steps)
- [7. MODERNIZING LEGACY SYSTEMS](#7-modernizing-legacy-systems)
  - [7.1 API Wrapper Approach](#71-api-wrapper-approach)
- [8. MONOLITHIC VS MICROSERVICES ARCHITECTURE](#8-monolithic-vs-microservices-architecture)
  - [8.1 Monolithic Architecture](#81-monolithic-architecture)
  - [8.2 Microservices Architecture](#82-microservices-architecture)
  - [8.3 Key Differences](#83-key-differences)
- [9. SOA AND ESB IN MICROSERVICES CONTEXT](#9-soa-and-esb-in-microservices-context)
  - [9.1 Coexistence of Architectures](#91-coexistence-of-architectures)
- [10. THE 12-FACTOR APP MODEL](#10-the-12-factor-app-model)
  - [10.1 Complete 12 Factors](#101-complete-12-factors)
- [11. API FUNDAMENTALS & EVOLUTION](#11-api-fundamentals-evolution)
  - [11.1 Dashboard APIs (Modern REST)](#111-dashboard-apis-modern-rest)
  - [11.2 SOAP (Traditional)](#112-soap-traditional)
  - [11.3 OpenAPI Concept](#113-openapi-concept)
  - [11.4 Public APIs (Cloud APIs)](#114-public-apis-cloud-apis)
  - [11.5 Open Banking APIs](#115-open-banking-apis)
- [12. API DESIGN APPROACHES](#12-api-design-approaches)
  - [12.1 API Contract Concept](#121-api-contract-concept)
  - [12.2 Traditional Way (Code-First)](#122-traditional-way-code-first)
  - [12.3 Modern Way (Contract-First / Design-First)](#123-modern-way-contract-first-design-first)
  - [12.4 API Design Languages](#124-api-design-languages)
  - [12.5 API Design Tools](#125-api-design-tools)
- [13. API RESPONSE STRUCTURE](#13-api-response-structure)
  - [13.1 Response Data Formats](#131-response-data-formats)
  - [13.2 API Response Modeling Best Practices](#132-api-response-modeling-best-practices)
  - [13.3 Response Techniques](#133-response-techniques)
  - [13.4 Complete Response Structure Example](#134-complete-response-structure-example)
- [14. HTTP STATUS CODES (COMPLETE TABLE)](#14-http-status-codes-complete-table)
  - [14.1 1xx - Informational](#141-1xx-informational)
  - [14.2 2xx - Success](#142-2xx-success)
  - [14.3 3xx - Redirection](#143-3xx-redirection)
  - [14.4 4xx - Client Errors](#144-4xx-client-errors)
  - [14.5 5xx - Server Errors](#145-5xx-server-errors)
  - [14.6 Error Response Format](#146-error-response-format)
- [15. API SECURITY](#15-api-security)
  - [15.1 Security Schemes](#151-security-schemes)
  - [15.2 Authentication vs Authorization](#152-authentication-vs-authorization)
- [16. API VERSIONING](#16-api-versioning)
  - [16.1 Why Versioning Matters](#161-why-versioning-matters)
  - [16.2 Versioning Strategies](#162-versioning-strategies)
- [17. RICHARDSON MATURITY MODEL](#17-richardson-maturity-model)
  - [17.1 Overview](#171-overview)
  - [17.2 Level 0 - The Swamp of POX (Plain Old XML)](#172-level-0-the-swamp-of-pox-plain-old-xml)
  - [17.3 Level 1 - Resources](#173-level-1-resources)
  - [17.4 Level 2 - HTTP Verbs](#174-level-2-http-verbs)
  - [17.5 Level 3 - Hypermedia Controls (HATEOAS)](#175-level-3-hypermedia-controls-hateoas)
- [18. API NAMING CONVENTIONS](#18-api-naming-conventions)
  - [18.1 Resource Naming (RESTful)](#181-resource-naming-restful)
  - [18.2 HTTP Methods (RESTful Verbs)](#182-http-methods-restful-verbs)
- [19. HATEOAS (Hypermedia)](#19-hateoas-hypermedia)
  - [19.1 Full Form](#191-full-form)
  - [19.2 Concept](#192-concept)
  - [19.3 HATEOAS Response Example](#193-hateoas-response-example)
  - [19.4 Benefits](#194-benefits)
  - [19.5 Reality](#195-reality)
- [20. API MANAGEMENT TOOLS](#20-api-management-tools)
  - [20.1 Popular Tools](#201-popular-tools)
  - [20.2 Key Features of API Management Tools](#202-key-features-of-api-management-tools)
- [21. API DESIGN PATTERNS AND STANDARDS](#12-api-design-patterns-and-standards)
  - [21.1 Architectural Patterns](#211-architectural-patterns)
  - [21.2 Data Formats](#212-data-formats)
  - [21.3 Communication Patterns](#213-communication-patterns)
- [22. THREE-TIER WEB APPLICATION ARCHITECTURE](#15-three-tier-web-application-architecture)
  - [22.1 Presentation Tier](#221-presentation-tier)
  - [22.2 Application/Service Tier](#222-applicationservice-tier)
  - [22.3 Persistence Tier](#223-persistence-tier)
- [23. WEB FRAMEWORKS COMPARISON](#16-web-frameworks-comparison)
  - [23.1 Full Stack Framework](#231-full-stack-framework)
  - [23.2 Lightweight/Micro Framework](#232-lightweightmicro-framework)
  - [23.3 Modern API Framework](#233-modern-api-framework)
  - [23.4 Why FastAPI for Modern Development](#234-why-fastapi-for-modern-development)
- [24. REAL-WORLD CONSIDERATIONS](#real-world-considerations)
  - [24.1 Monitoring and Observability](#241-monitoring-and-observability)
  - [24.2 Data Management](#242-data-management)
  - [24.3 Security Considerations](#243-security-considerations)
  - [24.4 Testing Strategies](#244-testing-strategies)
  - [24.5 DevOps Practices](#245-devops-practices)

---

<a id="microservices-architecture-complete-study-notes"></a>

# MICROSERVICES ARCHITECTURE - COMPLETE STUDY NOTES

<a id="1-microservices-fundamentals"></a>

# 1. **MICROSERVICES FUNDAMENTALS**

<a id="11-core-architecture-principles"></a>

## 1.1 **Core Architecture Principles**

<a id="111-loose-coupling-vs-tight-coupling"></a>

### 1.1.1 **Loose Coupling vs Tight Coupling**
- **Loose Coupling**: 
  - Services are independent and autonomous
  - Changes in one service don't break others
  - Easier to scale and maintain
  - Services communicate through well-defined interfaces
  - Promotes flexibility and resilience

- **Tight Coupling**: 
  - Services are interdependent
  - Changes ripple across the entire system
  - Harder to modify and maintain
  - Common in monolithic architectures
  - Increases deployment complexity

<a id="112-high-cohesion"></a>

### 1.1.2 **High Cohesion**
- Each service focuses on a single business capability
- All related functionalities grouped together within one service
- Makes services easier to understand and maintain
- Reduces the need for cross-service communication
- Aligns with single responsibility principle

---

<a id="2-service-to-service-communication"></a>

# 2. **SERVICE-TO-SERVICE COMMUNICATION**

<a id="21-synchronous-communication-direct-call"></a>

## 2.1 **Synchronous Communication (Direct Call)**

<a id="211-rest-apis"></a>

### 2.1.1 **REST APIs**
- HTTP-based request-response pattern
- Uses standard HTTP methods (GET, POST, PUT, DELETE)
- Business-oriented and consumer-centric
- Modern API approach for web services
- Stateless communication

<a id="212-grpc"></a>

### 2.1.2 **gRPC**
- High-performance RPC framework using Protocol Buffers
- Binary serialization for faster data transfer
- Bi-directional streaming support
- Strong typing and code generation
- Lower latency than REST

**Use Case**: When immediate response is needed, real-time operations

<a id="22-asynchronous-communication-event-driven"></a>

## 2.2 **Asynchronous Communication (Event-Driven)**

<a id="221-apache-kafka"></a>

### 2.2.1 **Apache Kafka**
- Distributed event streaming platform
- High-throughput, low-latency messaging
- Persistent message storage
- Scalable and fault-tolerant
- Ideal for real-time data pipelines

<a id="222-rabbitmq"></a>

### 2.2.2 **RabbitMQ**
- Message broker for queuing and routing messages
- Supports multiple messaging protocols
- Flexible routing capabilities
- Reliable message delivery
- Good for complex routing scenarios

**Use Case**: When loose coupling and eventual consistency are acceptable, background processing

---

<a id="3-orchestration-vs-choreography"></a>

# 3. **ORCHESTRATION VS CHOREOGRAPHY**

<a id="31-orchestration-traditional-soa"></a>

## 3.1 **Orchestration (Traditional SOA)**
- **Enterprise Service Bus (ESB)** handles central coordination
- Central controller dictates service interactions
- Single point of control and potential failure
- Easier to understand workflow
- Common in SOA architectures

<a id="32-choreography-microservices-approach"></a>

## 3.2 **Choreography (Microservices Approach)**
- **Microservices architecture favors choreography over orchestration**
- Services communicate directly without central coordinator
- Each service knows when to act based on events
- More resilient and scalable
- Follows "smart endpoints and dumb pipes" principle

<a id="33-smart-endpoints-and-dumb-pipes"></a>

## 3.3 **Smart Endpoints and Dumb Pipes**
- Services contain business logic (smart endpoints)
- Communication mechanisms are simple transport (dumb pipes)
- HTTP or message queues are just transport mechanisms
- Business rules reside in services, not in middleware
- Promotes service autonomy

---

<a id="4-microservices-deployment-patterns"></a>

# 4. **MICROSERVICES DEPLOYMENT PATTERNS**

<a id="41-multiple-services-per-host"></a>

## 4.1 **Multiple Services per Host**
**Description**: Multiple service instances deployed on the same host

**Advantages**:
- Requires fewer resources
- Cost-effective
- Simpler infrastructure management

**Disadvantages**:
- Difficult to monitor resource consumption per service
- Services compete for resources
- Potential for resource conflicts
- Harder to isolate failures

<a id="42-single-service-per-host"></a>

## 4.2 **Single Service per Host**
**Description**: Each service instance individually deployed on separate host

**Advantages**:
- Easy to monitor which service consumes more resources
- Better resource isolation
- Easier to scale individual services
- Clear failure boundaries

**Disadvantages**:
- More complex infrastructure
- Higher resource costs
- More hosts to manage
- Increased operational overhead

---

<a id="5-microservices-packaging-strategies"></a>

# 5. **MICROSERVICES PACKAGING STRATEGIES**

<a id="51-container-less-packaging"></a>

## 5.1 **Container-less Packaging**
- Executable is a JAR or WAR file
- Dependent frameworks are separate (not included)
- Does NOT include Tomcat, JBoss, etc.
- Requires runtime environment setup
- Smallest package size

<a id="52-self-contained-packaging"></a>

## 5.2 **Self-contained Packaging**
- Contains the executable AND frameworks
- Includes embedded server (like Spring Boot with embedded Tomcat)
- Reduces external dependencies
- Easier deployment
- Larger package size

<a id="53-in-container-packaging-recommended"></a>

## 5.3 **In-container Packaging (RECOMMENDED)**
- Executable, frameworks, and entire VM packaged together
- Uses container technology like **Docker, Kubernetes**
- **Best practice from DevOps perspective**
- Ensures development, testing, deployment environments are identical
- Version control for entire runtime environment
- Consistent across all team members
- Portable and reproducible

**Why In-container is Best**:
- Environment consistency across dev, test, prod
- "Works on my machine" problem eliminated
- Faster onboarding for new developers
- Simplified CI/CD pipelines
- Better resource utilization

---

<a id="6-migrating-from-monolith-to-microservices"></a>

# 6. **MIGRATING FROM MONOLITH TO MICROSERVICES**

<a id="61-migration-steps"></a>

## 6.1 **Migration Steps**

<a id="611-step-1-start-with-simple-and-loosely-coupled-functionali"></a>

### 6.1.1 **Step 1: Start with Simple and Loosely Coupled Functionality**
- Identify the least dependent module
- Extract low-risk components first
- Validate the approach with minimal impact

<a id="612-step-2-divide-backend-and-frontend"></a>

### 6.1.2 **Step 2: Divide Backend and Frontend**
- Separate presentation layer from business logic
- Create clear API boundaries
- Enable independent scaling of UI and backend

<a id="613-step-3-identify-modules-and-extract-them"></a>

### 6.1.3 **Step 3: Identify Modules and Extract Them**
- Analyze business domains
- Extract one module at a time
- Use Strangler Fig Pattern for gradual migration
- Maintain both systems during transition

---

<a id="7-modernizing-legacy-systems"></a>

# 7. **MODERNIZING LEGACY SYSTEMS**

<a id="71-api-wrapper-approach"></a>

## 7.1 **API Wrapper Approach**
**Banking Corporation Example**: Wrong approach to think complete migration is required before exposing APIs

**Correct Approaches**:
1. **API Wrappers**: Create modern interfaces around legacy systems
2. **Strangler Fig Pattern**: Gradually replace legacy functionality
3. **API Gateways**: Modern interface for third-party system integration

**Benefits**:
- Incremental approach
- Less risky than full-scale migration
- Less disruptive to business operations
- Allows gradual modernization
- Maintains business continuity

---

<a id="8-monolithic-vs-microservices-architecture"></a>

# 8. **MONOLITHIC VS MICROSERVICES ARCHITECTURE**

<a id="81-monolithic-architecture"></a>

## 8.1 **Monolithic Architecture**
- Entire application is a single, self-contained unit
- All functionalities interconnected and interdependent
- Cannot scale specific functionality independently
- Single deployment unit
- Tightly coupled components

<a id="82-microservices-architecture"></a>

## 8.2 **Microservices Architecture**
- Suite of small services, each handling a business functionality
- Each microservice deployed independently
- Can scale up and down based on business needs
- Made popular by **Netflix**
- Architecture of the present

<a id="83-key-differences"></a>

## 8.3 **Key Differences**
- **Monolith**: Tightly coupled applications
- **Microservices**: Services use APIs to form network and communicate
- **End-user experience**: No difference in usage from user perspective
- **Application boundaries**: Functionalities remain the same at boundaries

---

<a id="9-soa-and-esb-in-microservices-context"></a>

# 9. **SOA AND ESB IN MICROSERVICES CONTEXT**

<a id="91-coexistence-of-architectures"></a>

## 9.1 **Coexistence of Architectures**
- Microservices has NOT eliminated SOA and ESB
- Different integration types chosen based on:
  - Business need
  - Architecture requirements
  - Feasibility constraints
- Microservices and SOA can complement each other
- Integration approach depends on specific use case

---

<a id="10-the-12-factor-app-model"></a>

# 10. **THE 12-FACTOR APP MODEL**

<a id="101-complete-12-factors"></a>

## 10.1 **Complete 12 Factors**

<a id="1011-codebase"></a>

### 10.1.1 **Codebase**
- One codebase tracked in revision control
- Many deploys from single codebase
- Use Git, SVN, or similar version control

<a id="1012-dependencies"></a>

### 10.1.2 **Dependencies**
- Explicitly declare and isolate dependencies
- Never rely on implicit system-wide packages
- Use dependency management tools (pip, npm, maven)

<a id="1013-config"></a>

### 10.1.3 **Config**
- Store configuration in the environment
- Separate config from code
- Use environment variables
- Never commit credentials to codebase

<a id="1014-backing-services"></a>

### 10.1.4 **Backing Services**
- Treat backing services as attached resources
- Database, cache, message queue are resources
- Should be swappable without code changes

<a id="1015-build-release-run"></a>

### 10.1.5 **Build, Release, Run**
- Strictly separate build and run stages
- Build creates deployment package
- Release combines build with config
- Run executes the application

<a id="1016-processes"></a>

### 10.1.6 **Processes**
- Execute app as one or more stateless processes
- Share nothing between processes
- Store persistent data in backing services

<a id="1017-port-binding"></a>

### 10.1.7 **Port Binding**
- Export services via port binding
- Self-contained application
- No reliance on runtime injection

<a id="1018-concurrency"></a>

### 10.1.8 **Concurrency**
- Scale out via the process model
- Horizontal scaling preferred
- Different process types for different workloads

<a id="1019-disposability"></a>

### 10.1.9 **Disposability**
- Maximize robustness with fast startup and graceful shutdown
- Processes should be disposable
- Minimal startup time
- Clean shutdown on termination signal

<a id="10110-devprod-parity"></a>

### 10.1.10 **Dev/Prod Parity**
- Keep development, staging, and production as similar as possible
- Minimize gaps between environments
- Same backing services across environments
- Continuous deployment practices

<a id="10111-logs"></a>

### 10.1.11 **Logs**
- Treat logs as event streams
- Never manage log files
- Write to stdout/stderr
- Use log aggregation tools

<a id="10112-admin-processes"></a>

### 10.1.12 **Admin Processes**
- Run admin/management tasks as one-off processes
- Database migrations, console sessions
- Use same codebase and config
- Ship admin code alongside application

---

<a id="11-api-fundamentals-evolution"></a>

# 11. **API FUNDAMENTALS & EVOLUTION**

<a id="111-dashboard-apis-modern-rest"></a>

## 11.1 **Dashboard APIs (Modern REST)**
- **Data Formats**: JSON, XML
- **Forms**: Request/Response structure
- **Consumer-Centric**: Built for API consumers' needs
- Easy to use, well-documented
- Flexible and lightweight

<a id="112-soap-traditional"></a>

## 11.2 **SOAP (Traditional)**
- **XML-based**: Uses XML exclusively
- **Producer-Centric**: Built from service provider perspective
- Complex, rigid structure
- WS-* standards (WS-Security, WS-ReliableMessaging)
- Enterprise-focused

<a id="113-openapi-concept"></a>

## 11.3 **OpenAPI Concept**
- **Industry standard** for describing REST APIs (formerly Swagger)
- Machine-readable API specification
- Enables automatic documentation generation
- Language-agnostic API contracts

<a id="114-public-apis-cloud-apis"></a>

## 11.4 **Public APIs (Cloud APIs)**
- APIs exposed to external developers
- Examples: **Twilio** (messaging), **Google** (maps, cloud), **Stripe** (payments)
- **Pricing models**: Free tier, pay-as-you-go, subscription
- Developer portals for documentation

<a id="115-open-banking-apis"></a>

## 11.5 **Open Banking APIs**
**Three Key Roles:**
1. **Producer**: Banks creating and exposing APIs
2. **Distributor**: Platforms aggregating multiple bank APIs
3. **Integrator**: Third parties building apps using bank APIs

**Follows OpenAPI** standards for consistent implementation

---

<a id="12-api-design-approaches"></a>

# 12. **API DESIGN APPROACHES**

<a id="121-api-contract-concept"></a>

## 12.1 **API Contract Concept**
**Definition**: Agreement between API provider and consumer defining structure, behavior, and expectations

<a id="122-traditional-way-code-first"></a>

## 12.2 **Traditional Way (Code-First)**
1. **Business requirements** defined first
2. Development team builds API
3. Documentation created after development
4. Testing happens post-development
5. **Problem**: Documentation often outdated, inconsistencies

<a id="123-modern-way-contract-first-design-first"></a>

## 12.3 **Modern Way (Contract-First / Design-First)**
1. **Design API contract** first (OpenAPI specification)
2. **Sample/Mock** API created from contract
3. Develop backend to match contract
4. **Benefits**: Consistency, parallel development, automatic documentation

<a id="124-api-design-languages"></a>

## 12.4 **API Design Languages**

<a id="1241-raml-restful-api-modeling-language"></a>

### 12.4.1 **RAML (RESTful API Modeling Language)**
- YAML-based API specification
- Human-readable format
- Supports reusable patterns and traits
- Good for large API designs
- Example structure: Resources, Methods, Data Types

<a id="1242-oas-openapi-specification-previously-swagger"></a>

### 12.4.2 **OAS (OpenAPI Specification) - Previously Swagger**
- JSON/YAML format
- Industry standard (most popular)
- Extensive tooling ecosystem
- Automatic documentation generation
- **Difference from RAML**: OAS more widely adopted, better tool support

<a id="125-api-design-tools"></a>

## 12.5 **API Design Tools**
- **API Blueprint**: Markdown-based API design
- **Postman**: API development and testing
- **Stoplight**: Visual API designer
- **Swagger Editor**: OAS editor
- **Insomnia**: API client and design

---

<a id="13-api-response-structure"></a>

# 13. **API RESPONSE STRUCTURE**

<a id="131-response-data-formats"></a>

## 13.1 **Response Data Formats**

<a id="1311-json-javascript-object-notation"></a>

### 13.1.1 **JSON (JavaScript Object Notation)**
- Lightweight, human-readable
- Native JavaScript support
- Most popular for REST APIs
- Easy parsing in all languages

<a id="1312-xml-extensible-markup-language"></a>

### 13.1.2 **XML (eXtensible Markup Language)**
- Structured, hierarchical
- Used in SOAP and legacy systems
- More verbose than JSON
- Strong schema validation

<a id="1313-response-tabletabular-format"></a>

### 13.1.3 **Response Table/Tabular Format**
- Structured data in rows/columns
- CSV format for downloads
- Used for reporting APIs

<a id="132-api-response-modeling-best-practices"></a>

## 13.2 **API Response Modeling Best Practices**
- **Consistent structure** across all endpoints
- **Envelope pattern**: Wrap data with metadata
- **Include metadata**: Timestamps, pagination info
- **Error consistency**: Standard error format
- **Versioning in response**: API version identifier

<a id="133-response-techniques"></a>

## 13.3 **Response Techniques**

<a id="1331-filtering"></a>

### 13.3.1 **Filtering**
- Client requests specific fields only
- Query parameter: `?fields=name,email,phone`
- Reduces payload size
- Improves performance
- Example: `/users?status=active&role=admin`

<a id="1332-pagination"></a>

### 13.3.2 **Pagination**
- Split large datasets into pages
- **Offset-based**: `?offset=0&limit=20`
- **Cursor-based**: `?cursor=abc123&limit=20`
- **Page-based**: `?page=1&size=20`
- Response includes: total count, next/previous links
- **Best practice**: Default page size (e.g., 20 items)

<a id="1333-sorting"></a>

### 13.3.3 **Sorting**
- Order results by specific fields
- Query parameter: `?sort=created_at&order=desc`
- Multiple fields: `?sort=lastname,firstname`
- Ascending/Descending indicators: `+field` or `-field`
- Example: `/products?sort=-price` (descending price)

<a id="134-complete-response-structure-example"></a>

## 13.4 **Complete Response Structure Example**
```
{
  "status": "success",
  "data": [...],
  "metadata": {
    "total": 100,
    "page": 1,
    "limit": 20
  },
  "links": {
    "self": "/api/users?page=1",
    "next": "/api/users?page=2"
  }
}
```

---

<a id="14-http-status-codes-complete-table"></a>

# 14. **HTTP STATUS CODES (COMPLETE TABLE)**

<a id="141-1xx-informational"></a>

## 14.1 **1xx - Informational**
- **100 Continue**: Client should continue request
- **101 Switching Protocols**: Server switching protocols

<a id="142-2xx-success"></a>

## 14.2 **2xx - Success**
- **200 OK**: Request successful, response returned
- **201 Created**: Resource successfully created
- **202 Accepted**: Request accepted for processing
- **204 No Content**: Success but no response body

<a id="143-3xx-redirection"></a>

## 14.3 **3xx - Redirection**
- **301 Moved Permanently**: Resource permanently moved
- **302 Found**: Temporary redirect
- **304 Not Modified**: Cached version is still valid

<a id="144-4xx-client-errors"></a>

## 14.4 **4xx - Client Errors**
- **400 Bad Request**: Invalid request syntax
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: No permission to access
- **404 Not Found**: Resource doesn't exist
- **405 Method Not Allowed**: HTTP method not supported
- **409 Conflict**: Request conflicts with current state
- **422 Unprocessable Entity**: Validation errors
- **429 Too Many Requests**: Rate limit exceeded

<a id="145-5xx-server-errors"></a>

## 14.5 **5xx - Server Errors**
- **500 Internal Server Error**: Generic server error
- **502 Bad Gateway**: Invalid response from upstream
- **503 Service Unavailable**: Server temporarily unavailable
- **504 Gateway Timeout**: Upstream server timeout

<a id="146-error-response-format"></a>

## 14.6 **Error Response Format**
Standard structure includes:
- **Status code**: HTTP status code
- **Error code**: Application-specific error code (e.g., "USER_NOT_FOUND")
- **Message**: Human-readable error description
- **Details**: Additional error information
- **Timestamp**: When error occurred
- **Request ID / Correlation ID (CUID)**: Unique identifier for tracking

**Example Error Response:**
```
{
  "status": 404,
  "error_code": "RESOURCE_NOT_FOUND",
  "message": "User not found",
  "details": "No user exists with ID 12345",
  "timestamp": "2025-11-22T10:30:00Z",
  "request_id": "c7f2a3b9-1234-5678-90ab-cdef12345678"
}
```

---

<a id="15-api-security"></a>

# 15. **API SECURITY**

<a id="151-security-schemes"></a>

## 15.1 **Security Schemes**

<a id="1511-oauth-20"></a>

### 15.1.1 **OAuth 2.0**
- **Authorization framework** (not authentication)
- Token-based access control
- **Grant types**: Authorization Code, Client Credentials, Implicit, Password
- Most secure for third-party access
- Used for delegated access (e.g., "Login with Google")

<a id="1512-basic-authentication"></a>

### 15.1.2 **Basic Authentication**
- Username:Password encoded in Base64
- Sent in Authorization header
- **Simple but insecure** without HTTPS
- Use only with TLS/SSL
- Not recommended for production APIs

<a id="1513-api-keys"></a>

### 15.1.3 **API Keys**
- Unique identifier for API consumers
- Simple authentication method
- Passed in header, query, or cookie
- **Security risk**: Can be leaked, no expiration
- Good for tracking usage

<a id="1514-jwt-json-web-tokens"></a>

### 15.1.4 **JWT (JSON Web Tokens)**
- **Self-contained** tokens with user info
- Three parts: Header, Payload, Signature
- **Stateless**: No server-side session storage
- Can include expiration time
- Used with OAuth 2.0 as access token

<a id="1515-oauth-20-vs-basic-vs-jwt"></a>

### 15.1.5 **OAuth 2.0 vs Basic vs JWT**
- **Basic Auth**: Simplest, least secure
- **API Keys**: Simple tracking, moderate security
- **JWT**: Stateless, scalable, modern
- **OAuth 2.0**: Most secure, complex, standard for delegated access

<a id="152-authentication-vs-authorization"></a>

## 15.2 **Authentication vs Authorization**
- **Authentication**: Who you are (identity verification)
- **Authorization**: What you can do (permission checking)

---

<a id="16-api-versioning"></a>

# 16. **API VERSIONING**

<a id="161-why-versioning-matters"></a>

## 16.1 **Why Versioning Matters**
- Maintain backward compatibility
- Allow API evolution without breaking clients
- Support multiple client versions simultaneously

<a id="162-versioning-strategies"></a>

## 16.2 **Versioning Strategies**

<a id="1621-uri-versioning"></a>

### 16.2.1 **URI Versioning**
- Version in URL path: `/api/v1/users`, `/api/v2/users`
- **Most common and visible**
- Easy to understand and implement
- Clear separation between versions

<a id="1622-header-versioning"></a>

### 16.2.2 **Header Versioning**
- Version in HTTP header: `Accept: application/vnd.api.v1+json`
- Cleaner URLs
- More flexible but less visible

<a id="1623-query-parameter-versioning"></a>

### 16.2.3 **Query Parameter Versioning**
- Version in query string: `/api/users?version=1`
- Simple but not RESTful
- Can be confusing with other parameters

<a id="1624-content-negotiation"></a>

### 16.2.4 **Content Negotiation**
- Use Accept header: `Accept: application/vnd.myapi.v2+json`
- RESTful approach
- More complex to implement

**Best Practice**: Use **URI versioning** (v1, v2) for simplicity and clarity

---

<a id="17-richardson-maturity-model"></a>

# 17. **RICHARDSON MATURITY MODEL**

<a id="171-overview"></a>

## 17.1 **Overview**
Model developed by **Leonard Richardson** to measure API's RESTfulness
Four levels (0-3) indicating REST maturity

<a id="172-level-0-the-swamp-of-pox-plain-old-xml"></a>

## 17.2 **Level 0 - The Swamp of POX (Plain Old XML)**
- **Single endpoint** for all operations
- **Single HTTP method** (usually POST)
- RPC-style API calls
- No use of HTTP features
- **Example**: SOAP web services
- **Least RESTful**

<a id="173-level-1-resources"></a>

## 17.3 **Level 1 - Resources**
- **Multiple endpoints** (resources)
- Each resource has unique URI
- Still uses single HTTP method (POST)
- **Example**: `/users`, `/products`, `/orders`
- Better organization but not truly RESTful

<a id="174-level-2-http-verbs"></a>

## 17.4 **Level 2 - HTTP Verbs**
- **Proper use of HTTP methods** (GET, POST, PUT, DELETE)
- **Correct HTTP status codes** (200, 404, 500)
- GET for retrieval, POST for creation
- Idempotent operations (PUT, DELETE)
- **Most common REST APIs** are at this level

<a id="175-level-3-hypermedia-controls-hateoas"></a>

## 17.5 **Level 3 - Hypermedia Controls (HATEOAS)**
- **Hypermedia As The Engine Of Application State**
- Responses include **links to related resources**
- Self-descriptive messages
- Client navigates API through links
- **True RESTful** implementation
- **Rarely implemented** (complex)

**Key Takeaway**: Most production REST APIs are **Level 2**. Level 3 (HATEOAS) is ideal but rarely necessary.

---

<a id="18-api-naming-conventions"></a>

# 18. **API NAMING CONVENTIONS**

<a id="181-resource-naming-restful"></a>

## 18.1 **Resource Naming (RESTful)**

<a id="1811-use-nouns-not-verbs"></a>

### 18.1.1 **Use Nouns, Not Verbs**
- ✅ Good: `/users`, `/products`, `/orders`
- ❌ Bad: `/getUsers`, `/createProduct`, `/deleteOrder`

<a id="1812-plural-nouns-for-collections"></a>

### 18.1.2 **Plural Nouns for Collections**
- ✅ Good: `/users`, `/products`
- ❌ Bad: `/user`, `/product`

<a id="1813-lowercase-and-hyphens"></a>

### 18.1.3 **Lowercase and Hyphens**
- ✅ Good: `/user-profiles`, `/order-items`
- ❌ Bad: `/UserProfiles`, `/order_items`

<a id="1814-hierarchical-structure"></a>

### 18.1.4 **Hierarchical Structure**
- Nested resources: `/users/{userId}/orders`
- Shallow nesting preferred (max 2 levels)

<a id="1815-avoid-file-extensions"></a>

### 18.1.5 **Avoid File Extensions**
- ✅ Good: `/users`
- ❌ Bad: `/users.json`

<a id="182-http-methods-restful-verbs"></a>

## 18.2 **HTTP Methods (RESTful Verbs)**

<a id="1821-get"></a>

### 18.2.1 **GET**
- **Retrieve** resource(s)
- Safe and idempotent
- No side effects
- `/users` - Get all users
- `/users/123` - Get specific user

<a id="1822-post"></a>

### 18.2.2 **POST**
- **Create** new resource
- Not idempotent (multiple calls create multiple resources)
- `/users` - Create new user

<a id="1823-put"></a>

### 18.2.3 **PUT**
- **Update/Replace** entire resource
- Idempotent (same result with multiple calls)
- `/users/123` - Replace user 123

<a id="1824-patch"></a>

### 18.2.4 **PATCH**
- **Partial update** of resource
- Update specific fields only
- Idempotent
- `/users/123` - Update some fields of user 123

<a id="1825-delete"></a>

### 18.2.5 **DELETE**
- **Remove** resource
- Idempotent
- `/users/123` - Delete user 123

<a id="1826-idempotent-methods"></a>

### 18.2.6 **Idempotent Methods**
- **GET, PUT, DELETE**: Same result with repeated calls
- **POST**: Not idempotent (creates new resource each time)

---

<a id="19-hateoas-hypermedia"></a>

# 19. **HATEOAS (Hypermedia)**

<a id="191-full-form"></a>

## 19.1 **Full Form**
**Hypermedia As The Engine Of Application State**

<a id="192-concept"></a>

## 19.2 **Concept**
- API responses include **hyperlinks to related resources**
- Client discovers API capabilities through links
- **Self-descriptive** API navigation
- Part of Richardson Maturity Model **Level 3**

<a id="193-hateoas-response-example"></a>

## 19.3 **HATEOAS Response Example**
```
{
  "user_id": 123,
  "name": "John Doe",
  "links": [
    {
      "rel": "self",
      "href": "/users/123"
    },
    {
      "rel": "orders",
      "href": "/users/123/orders"
    },
    {
      "rel": "profile",
      "href": "/users/123/profile"
    }
  ]
}
```

<a id="194-benefits"></a>

## 19.4 **Benefits**
- Loose coupling between client and server
- API evolution without breaking clients
- Discoverable API

<a id="195-reality"></a>

## 19.5 **Reality**
- **Rarely implemented** in practice
- Adds complexity
- Most APIs stop at Level 2 (HTTP verbs + status codes)

---

<a id="20-api-management-tools"></a>

# 20. **API MANAGEMENT TOOLS**

<a id="201-popular-tools"></a>

## 20.1 **Popular Tools**

<a id="2011-mulesoft-anypoint-platform"></a>

### 20.1.1 **MuleSoft Anypoint Platform**
- Enterprise-grade API management
- API design, deployment, monitoring
- Integration with multiple systems
- Strong governance features

<a id="2012-google-apigee"></a>

### 20.1.2 **Google Apigee**
- Cloud-based API management
- Analytics and monitoring
- Developer portal
- Rate limiting and security

<a id="2013-amazon-api-gateway"></a>

### 20.1.3 **Amazon API Gateway**
- AWS-native API management
- Serverless integration
- Auto-scaling
- Pay-per-use pricing

<a id="2014-kong"></a>

### 20.1.4 **Kong**
- Open-source API gateway
- Plugin architecture
- High performance
- Microservices-friendly

<a id="2015-microsoft-azure-api-management"></a>

### 20.1.5 **Microsoft Azure API Management**
- Azure-integrated solution
- Developer portal
- API versioning
- Security and throttling

<a id="2016-postman"></a>

### 20.1.6 **Postman**
- API development and testing
- Collaboration features
- Mock servers
- Documentation generation

<a id="2017-swaggeropenapi-tools"></a>

### 20.1.7 **Swagger/OpenAPI Tools**
- API design and documentation
- Code generation
- Interactive documentation
- Industry standard

<a id="202-key-features-of-api-management-tools"></a>

## 20.2 **Key Features of API Management Tools**
1. **API Gateway**: Single entry point
2. **Developer Portal**: Self-service documentation
3. **Analytics**: Usage tracking and monitoring
4. **Security**: Authentication, authorization, threat protection
5. **Rate Limiting**: Prevent abuse
6. **Monetization**: Usage-based billing
7. **Versioning**: Multiple API versions
8. **Testing**: API testing and validation

---

<a id="12-api-design-patterns-and-standards"></a>

# 21. **API DESIGN PATTERNS AND STANDARDS**

<a id="211-architectural-patterns"></a>

## 21.1 **Architectural Patterns**
- **URI (Uniform Resource Identifier) Design**
- **REST Design**
- **REST-like Design**
- **SOAP**
- **RPC**
- **Falcor**
- **GraphQL**
- **gRPC**

<a id="212-data-formats"></a>

## 21.2 **Data Formats**

<a id="2121-json-ld-lightweight-linked-data"></a>

### 21.2.1 **JSON-LD (Lightweight Linked Data)**
- Based on JSON format
- Lightweight data interchange
- Human-readable

<a id="2122-javascript-object-notation"></a>

### 21.2.2 **JavaScript Object Notation**
- Open standard file format
- Human-readable text for data objects
- Attribute-value pairs and array data types

<a id="213-communication-patterns"></a>

## 21.3 **Communication Patterns**

<a id="2131-push-and-pull-models"></a>

### 21.3.1 **Push and Pull Models**
- Restrict unwanted messages and traffic on internet
- Control data flow

<a id="2132-websockets"></a>

### 21.3.2 **WebSockets**
- Advanced technology for interactive communication
- Full-duplex communication
- Real-time data transfer

<a id="2133-http2-server-push"></a>

### 21.3.3 **HTTP/2 Server Push**
- Server can "push" content to client/user
- Before client requests
- Reduces latency

<a id="2134-server-sent-events-sse"></a>

### 21.3.4 **Server-Sent Events (SSE)**
- Standard for browser/user to receive updates from server
- Over HTTP connection
- One-way communication

<a id="2135-odata-open-data-protocol"></a>

### 21.3.5 **OData (Open Data Protocol)**
- ISO/IEC approved, OASIS standard
- Defines best practices for building and consuming RESTful APIs
- Standard query language

---

<a id="15-three-tier-web-application-architecture"></a>

# 22. **THREE-TIER WEB APPLICATION ARCHITECTURE**

<a id="221-presentation-tier"></a>

## 22.1 **Presentation Tier**
- Manages front-end interface
- Technologies: HTML5, CSS3, JavaScript, Angular
- User interaction layer

<a id="222-applicationservice-tier"></a>

## 22.2 **Application/Service Tier**
- Implements core business logic
- Backend languages: Java, Python, NodeJS, PHP, DotNet
- Business rules and processing

<a id="223-persistence-tier"></a>

## 22.3 **Persistence Tier**
- Handles data storage and querying
- Database management
- Data integrity and retrieval

---

<a id="16-web-frameworks-comparison"></a>

# 23. **WEB FRAMEWORKS COMPARISON**

<a id="231-full-stack-framework"></a>

## 23.1 **Full Stack Framework**

<a id="2311-django-python"></a>

### 23.1.1 **Django (Python)**
- "Batteries-included" framework
- Complete system for building web applications
- Includes ORM (Object-Relational Mapper)
- Built-in admin panel
- Comprehensive solution

<a id="232-lightweightmicro-framework"></a>

## 23.2 **Lightweight/Micro Framework**

<a id="2321-flask-python"></a>

### 23.2.1 **Flask (Python)**
- Minimalist framework
- Provides only core features
- Flexibility to choose libraries
- Smaller footprint
- Gives developers choice in architecture

<a id="233-modern-api-framework"></a>

## 23.3 **Modern API Framework**

<a id="2331-fastapi-python"></a>

### 23.3.1 **FastAPI (Python)**
- High-performance framework
- Specifically designed for building modern APIs
- Automatic documentation generation
- Fast execution speed
- Built for asynchronous programming
- Automatic type checking
- Interactive API documentation

<a id="234-why-fastapi-for-modern-development"></a>

## 23.4 **Why FastAPI for Modern Development**

**Traditional frameworks (Flask, Django)** were powerful but built before:
- Asynchronous programming became standard
- Automatic type checking was essential
- Interactive API docs were expected

**Modern API Development Needs**:
- Fast execution
- Type-safe code
- Async-friendly architecture
- Auto-documented APIs

---

<a id="real-world-considerations"></a>

# 24. **REAL-WORLD CONSIDERATIONS**

<a id="241-monitoring-and-observability"></a>

## 24.1 **Monitoring and Observability**
- Critical for distributed systems
- Log aggregation across services
- Distributed tracing
- Metrics and alerting

<a id="242-data-management"></a>

## 24.2 **Data Management**
- Each service manages its own database
- Eventual consistency models
- Event sourcing patterns
- CQRS for read/write separation

<a id="243-security-considerations"></a>

## 24.3 **Security Considerations**
- Service-to-service authentication
- API gateway for external access
- Secret management
- Network security policies

<a id="244-testing-strategies"></a>

## 24.4 **Testing Strategies**
- Unit tests for individual services
- Integration tests for service interactions
- Contract testing between services
- End-to-end testing for critical flows

<a id="245-devops-practices"></a>

## 24.5 **DevOps Practices**
- CI/CD pipelines per service
- Infrastructure as Code
- Container orchestration (Kubernetes)
- Automated deployment strategies

MICROSOFT SERVICES
    Java

    .Net

    Spring Boot

    Cloud Foundry

    OpenShift

    Cassandra

    Redis

memcache

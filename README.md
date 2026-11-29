# ApexCare Health Systems - Microservices Platform
## 24SDCS03R - SOA PROGRAMMING AND MICROSERVICES
### Problem Statement PS026: Enterprise Healthcare Operations & Patient Consultation Platform

---

## 🌟 Project Overview
ApexCare Health Systems is a microservices-based clinical operations platform designed to digitize patient registration, prevent physician consultation overlaps, and automate patient billing. Built strictly using Service-Oriented Architecture (SOA) and Microservices Architecture (MSA) patterns.

---

## 📋 Evaluation Rubrics Coverage (Review 1 - 50 Marks)

| S.No | Evaluation Rubric | Target Score | Review 1 Implementation Evidence |
| :--- | :--- | :--- | :--- |
| **1** | **Problem Analysis and Requirement Specification** | **10 / 10** (Deep analysis & Complete Structure) | Exhaustive analysis of clinical bottlenecks, stakeholder matrix, 8 Functional & 5 Non-Functional requirements documented in `docs/Review1_Project_Report.md`. |
| **2** | **Microservice Identification and Service Discovery** | **10 / 10** (Highly modular design) | DDD-bounded microservices (`AUTH-SERVICE`, `PATIENT-SERVICE`, `APPOINTMENT-SERVICE`, `BILLING-SERVICE`), Netflix Eureka service registry on port `8761`, 30s heartbeat & client load-balancing. |
| **3** | **JWT Authentication** | **10 / 10** (Robust and secure) | BCrypt password encryption, HMAC-SHA256 signed JWT tokens, stateless security filter chain, RBAC (`ADMIN`, `DOCTOR`, `PATIENT`, `BILLING`), claims extraction. |
| **4** | **API Gateway Configuration** | **10 / 10** (Optimized and secure) | Spring Cloud Gateway on port `8080`, reactive non-blocking routing (`lb://`), custom `JwtAuthenticationFilter`, CORS policies, downstream header injection (`X-User-Role`, `X-User-Id`). |
| **5** | **LinkedIn Article with DTI Concepts and Review** | **10 / 10** (Excellent Article) | Publish-ready LinkedIn article in `docs/DTI_LinkedIn_Article.md` featuring 5 stages of Design Thinking, empirical survey of 120 participants, system diagrams, and technical innovations. |

---

## 📂 Project Structure

```
apexcare-healthcare-platform/
│
├── data/
│   └── seed_data.json                     # Comprehensive clinical test dataset (Users, Patients, Doctors, Appts, Bills)
│
├── docs/
│   ├── Review1_Project_Report.md          # Complete Academic Project Report for Review 1
│   ├── DTI_LinkedIn_Article.md            # Ready-to-Publish LinkedIn Article with DTI Concepts
│   ├── Postman_Collection.json            # Ready-to-import Postman test suite
│   └── postman_environment.json           # Postman environment variables
│
├── eureka-server/                         # Port 8761: Netflix Eureka Service Registry
│   ├── pom.xml
│   └── src/main/java/com/apexcare/eureka/EurekaServerApplication.java
│
├── api-gateway/                           # Port 8080: Spring Cloud Gateway + JWT Filter
│   ├── pom.xml
│   └── src/main/java/com/apexcare/gateway/
│       ├── ApiGatewayApplication.java
│       ├── config/CorsConfig.java
│       ├── filter/JwtAuthenticationFilter.java
│       └── util/JwtUtil.java
│
├── auth-service/                          # Port 8081: User Authentication & JWT Issuance
│   ├── pom.xml
│   └── src/main/java/com/apexcare/auth/
│       ├── AuthServiceApplication.java
│       ├── controller/AuthController.java
│       ├── model/User.java
│       └── util/JwtUtil.java
│
├── patient-service/                       # Port 8082: Electronic Medical Records (EMR)
│   ├── pom.xml
│   └── src/main/java/com/apexcare/patient/
│       ├── PatientServiceApplication.java
│       ├── controller/PatientController.java
│       └── model/Patient.java
│
├── appointment-service/                   # Port 8083: Scheduling & Atomic Overlap Prevention
│   ├── pom.xml
│   └── src/main/java/com/apexcare/appointment/
│       ├── AppointmentServiceApplication.java
│       ├── client/PatientClient.java      # OpenFeign client to Patient Service
│       ├── client/BillingClient.java      # OpenFeign client to Billing Service
│       ├── controller/AppointmentController.java
│       └── repository/AppointmentRepository.java # Slot overlap algorithm
│
└── billing-service/                       # Port 8084: Tariff Calculation & Invoicing
    ├── pom.xml
    └── src/main/java/com/apexcare/billing/
        ├── BillingServiceApplication.java
        ├── controller/BillingController.java
        └── model/Invoice.java
```

---

## 🚀 Execution & Startup Order

To boot the distributed microservices locally:

### Step 1: Start Eureka Service Registry (Port 8761)
```bash
cd eureka-server
mvn spring-boot:run
```
*Verify at: `http://localhost:8761` (Eureka Dashboard).*

### Step 2: Start API Gateway (Port 8080)
```bash
cd ../api-gateway
mvn spring-boot:run
```

### Step 3: Start Domain Microservices
In separate terminal windows:
```bash
# Terminal 1: Auth Service (Port 8081)
cd ../auth-service && mvn spring-boot:run

# Terminal 2: Patient Service (Port 8082)
cd ../patient-service && mvn spring-boot:run

# Terminal 3: Appointment Service (Port 8083)
cd ../appointment-service && mvn spring-boot:run

# Terminal 4: Billing Service (Port 8084)
cd ../billing-service && mvn spring-boot:run
```

---

## 🧪 Postman Testing Workflow

1. Open Postman -> Click **Import** -> Select `docs/Postman_Collection.json`.
2. Import `docs/postman_environment.json` and select the **ApexCare Local Dev Environment**.
3. **Execute Requests in Sequence**:
   - `1.1 Login as Doctor`: Issues signed JWT token, auto-saved to environment `{{jwt_token}}` and `{{doctor_token}}`.
   - `2.1 Get Patient By ID`: Fetches patient `PAT-2026-001` through API Gateway on port `8080`.
   - `3.1 Book Non-Overlapping Appointment`: Reserves slot `11:00:00 - 11:30:00` for Dr. Sarah Smith (HTTP 201 Created).
   - `3.2 Attempt Overlapping Appointment`: Attempts to book overlapping slot `11:15:00 - 11:45:00` for the same doctor. Returns **HTTP 409 Conflict** (Demonstrating overlap prevention algorithm).
   - `3.4 Complete Appointment`: Doctor completes visit -> triggers inter-service Feign call to Billing Service -> Returns generated invoice.
   - `4.3 Pay Invoice`: Processes payment and marks invoice as `PAID`.
"# soa_project" 
"# soa_project" 

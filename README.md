# Arya Pandey

**Java Backend Developer | Software Engineer** · Pune, India

Building reliable backend systems with Java 21, Spring Boot, PostgreSQL, Redis, and Apache Kafka.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arya2919-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arya2919/)
[![Portfolio](https://img.shields.io/badge/Portfolio-arya--portfolio-1F2937?style=flat-square&logo=googlechrome&logoColor=white)](https://arya2919.github.io/arya-portfolio/)
[![FlashCart Demo](https://img.shields.io/badge/Live_Demo-FlashCart-2563EB?style=flat-square&logo=vercel&logoColor=white)](https://flashcart.embarko.app)

---

## About Me

2026 B.Tech Computer Science and Engineering graduate (ITER, Siksha 'O' Anusandhan University) with a 6-month Software Engineering Internship at **ITJOBXS**. I specialize in **Java backend engineering**—designing REST APIs, relational data models, concurrency-safe workflows, and event-driven microservices with a focus on correctness, testing, and system reliability.

---

## Featured Projects

### [FlashCart](https://github.com/arya2919/flashcart) — Distributed E-Commerce Microservices Platform
> Event-driven e-commerce backend, React storefront, and interactive Engineering Lab built across 7 Spring Boot microservices.

- **Stack:** Java 21 · Spring Boot 3.5 · Spring Cloud Gateway · PostgreSQL 16 · Apache Kafka · Redis · Elasticsearch · Docker · Kubernetes · React.js
- **Challenge:** Preventing inventory overselling and maintaining cross-service consistency under high checkout concurrency.
- **Solution:** Implemented database-per-service isolation, concurrency-safe inventory reservations, idempotent checkout flows, transactional outbox event publishing over Kafka, Redis caching/rate-limiting, and Elasticsearch product search.
- **Verified Result:** Prevented inventory overselling across **1,000 competing logical order attempts** (two 500-order local k6 runs against 100 units: exact 100 confirmed per run, 0 oversold, 8/8 consistency audit checks passed).
- **Links:** [Repository](https://github.com/arya2919/flashcart) · [Live Preview](https://flashcart.embarko.app) · [Benchmark Results](https://github.com/arya2919/flashcart/blob/main/docs/benchmarks/results.md)

### [URL Shortener at Scale](https://github.com/arya2919/url_shortener) — Multi-Module URL Shortening & Click Analytics Service
> Horizontally scalable URL shortener with sub-millisecond cache-aside redirects and asynchronous click analytics.

- **Stack:** Java 21 · Spring Boot · PostgreSQL 16 · Redis (Cache + Streams) · Docker · NGINX · JUnit 5 · k6
- **Challenge:** Serving low-latency `302` redirects while recording accurate daily click analytics without blocking request threads.
- **Solution:** Built a multi-module service (`api-service` + `analytics-worker`) using Base62-encoded PostgreSQL sequences, expiration-aware Redis cache-aside with negative caching and DB fallback, JWT authentication, and Redis Streams consumer groups with `XAUTOCLAIM` recovery.
- **Links:** [Repository](https://github.com/arya2919/url_shortener) · [Architecture](https://github.com/arya2919/url_shortener/blob/main/docs/architecture.md) · [Design Decisions](https://github.com/arya2919/url_shortener/blob/main/docs/design-decisions.md)

### [RankFinder](https://github.com/arya2919/rankfinder) — Automated SERP Rank Tracking Platform
> Search engine ranking monitor with database-backed caching and automated evaluation testing.

- **Stack:** Java 21 · Spring Boot · REST APIs · H2 · Docker · JUnit 5
- **Challenge:** Tracking keyword ranking changes over time while reducing redundant third-party search API calls.
- **Solution:** Integrated external Google SERP lookups with database-backed caching, historical position delta tracking, and an automated 50-query evaluation test suite.
- **Links:** [Repository](https://github.com/arya2919/rankfinder)

---

## Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-1F2937?style=flat-square) ![Microservices](https://img.shields.io/badge/Microservices-1F2937?style=flat-square) ![JDBC](https://img.shields.io/badge/JDBC-1F2937?style=flat-square) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![H2](https://img.shields.io/badge/H2-1F2937?style=flat-square) |
| **Messaging, Caching & Search** | ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) |
| **DevOps & Tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **Testing** | ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white) ![Mockito](https://img.shields.io/badge/Mockito-1F2937?style=flat-square) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |

---

## Experience

**Software Engineer Intern — ITJOBXS** *(Jan 2026 – Jun 2026)*
- Developed and maintained two backend modules for user management and job listings, implementing 8 CRUD operations with Java, JDBC, MySQL, the DAO design pattern, and parameterized `PreparedStatement` queries.
- Added input validation, structured exception handling, and 20 unit and integration tests using JUnit 5.
- Built automated email notification workflows using JavaMail and SMTP.

---

## Competitive Programming & Achievements

- **LeetCode:** Contest Rating `1591` · `200+` problems solved *(profile-reported snapshot)*
- **CodeChef:** Contest Rating `1520` · Division 3 *(profile-reported snapshot)*
- **Hackathon:** First Prize — HackNation Hackathon, Nirman Techfest
- **Certifications:** Postman API Fundamentals Student Expert · Java Backend Development

---

## Current Engineering Interests

- Distributed systems & event-driven architecture
- Concurrency control & idempotent API design
- Database consistency & transaction management
- Backend performance benchmarking & software reliability

---

## Connect

- **LinkedIn:** [linkedin.com/in/arya2919](https://www.linkedin.com/in/arya2919/)
- **Portfolio:** [arya2919.github.io/arya-portfolio](https://arya2919.github.io/arya-portfolio/)
- **GitHub:** [github.com/arya2919](https://github.com/arya2919)

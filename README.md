<h1 align="center">Hi, I'm Sandeep Meena</h1>

<p align="center">
  <b>Java Backend Developer (Fresher)</b><br/>
  Spring Boot · REST APIs · Spring Security · JPA / Hibernate · PostgreSQL · MySQL
</p>

<p align="center">
  B.Tech CSE (2026) · Madhya Pradesh, India<br/>
  Open to Java / Spring Boot fresher roles and internships
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sandeep-meena57"><img src="https://img.shields.io/badge/LinkedIn-Sandeep%20Meena-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

## About

I'm a computer science student who builds backend systems with Java and Spring Boot. My projects are built around what backend teams actually work on: designing REST APIs, securing them with JWT and role-based access, modelling data with JPA/Hibernate, and deploying something real instead of leaving it on localhost.

I'm looking for a fresher or internship role on a Java backend team where I can learn from code reviews and production systems.

---

## Featured projects

### 🌾 Smart Farming Assistant

**Weather-based crop advisory for farmers in Madhya Pradesh** — Spring Boot REST API + React web app.

[Backend repo](https://github.com/Sandeep-meena57/smartfarm-backend) · [Live frontend](https://smartfarm-web-one.vercel.app)

- Farmers register, add the crops they grow, and get a daily **"Today"** view with rule-based advice (heat, cold, rain, irrigation, disease risk, harvest timing) built from a weather forecast.
- A scheduled job checks conditions every 3 hours and creates high-severity notifications, pushed to the client over **WebSocket (STOMP)**.
- Admin features: manage crops, fertilizers, market prices and pest alerts; answer farmer queries.

**Backend:** Java 21 · Spring Boot 3 · Spring Security with stateless **JWT** auth + BCrypt · role-based access (`FARMER` / `ADMIN`) via method security · Spring Data **JPA / Hibernate** on **PostgreSQL** · Bean Validation + global exception handler · weather API integration with **Caffeine** caching · OpenAPI/Swagger docs · Dockerfile (multi-stage) · JUnit 5 + Mockito tests for the weather service and password-change logic.

**Frontend:** React · Vite · Tailwind CSS · UI in English, Hindi, Marathi and Punjabi.

**Honest notes:** hosted on free tiers (Render + Vercel), so the first request after idle can be slow. Market prices are admin-entered data; there is no live mandi-price feed yet.

---

### 💸 PayGo — digital payments backend

**Wallet and money-transfer backend in the style of UPI apps** — Spring Boot + React.

**Status: in development. Runs locally; not deployed yet.**

[Repo](https://github.com/Sandeep-meena57/PayGo-backend)
<!-- BEFORE PASTING: this link only works if PayGo-backend is public. If it stays private, delete the line above. -->

- JWT-based register / login.
- Wallets and peer-to-peer transfers using an **`Idempotency-Key`** header, so a retried request is not applied twice.
- Ledger-based transaction history.
- Money handled with `BigDecimal`; constructor injection, DTOs and global exception handling throughout.
- MySQL for local development, PostgreSQL profile for production.
- React + Vite frontend.
<!-- VERIFY every bullet above against the PayGo code before publishing. Remove anything that is not implemented. -->

**Known gaps:** not deployed yet; no automated test suite yet.
<!-- VERIFY: delete the "no automated test suite" part once you have added tests. -->

---

## Tech I've used in projects

| Area | Technologies |
| :--- | :--- |
| Language | Java 21 |
| Backend | Spring Boot, Spring Web (REST), Spring Security (JWT), Spring Data JPA, Hibernate, Bean Validation, Spring Scheduling, Spring Cache (Caffeine), WebSocket |
| Databases | PostgreSQL, MySQL |
| Tools | Maven, Git & GitHub, Docker, Swagger / OpenAPI (springdoc) |
| Testing | JUnit 5, Mockito |
| Frontend (working level) | React, Vite, Tailwind CSS |
| Deployment | Render, Vercel, Supabase |

---

## What's next

- Smart Farming Assistant: password-reset flow, more test coverage.
- PayGo: deployment.

---

## Contact

[LinkedIn](https://www.linkedin.com/in/sandeep-meena57)
<!-- Optional: add your email here as a plain mailto link if you want recruiters to reach you directly. -->

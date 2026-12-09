# Apna Bhopal 

```
apna-bhopal-v2/
├── apna-bhopal/            port 8081  Business service (+ Auth, website, admin)   ~ "Course Service" + "Auth Service"
├── review-service/         port 8082  Review service (own DB)                     ~ "Enrollment Service"
├── notification-service/   port 8083  OTP delivery (email / SMS)                   extra helper service
├── apna-bhopal-web/        port 5173  React frontend (Vite dev) / 8080 in Docker
├── docs/                              Postman collection
├── docker-compose.yml                 run everything with one command
└── .github/workflows/ci.yml           tests on every push / pull request
```

## Capstone deliverables
| Deliverable | Where |
|---|---|
| Frontend source code | [`apna-bhopal-web/`](apna-bhopal-web/) (React + Vite) |
| Backend microservices source code | [`apna-bhopal/`](apna-bhopal/), [`review-service/`](review-service/), [`notification-service/`](notification-service/) |
| Database script | [`database/`](database/) – `schema.sql`, `seed-data.sql` |
| README file | this file + [`apna-bhopal-web/README.md`](apna-bhopal-web/README.md) |
| API documentation / API list | [`docs/API.md`](docs/API.md) (51 endpoints), Swagger UI on each service, [Postman collection](docs/ApnaBhopal.postman_collection.json) |
| Screenshots of major screens | [Screenshots](#screenshots) below ([`docs/screenshots/`](docs/screenshots/)) |
| Test cases / results | [`docs/TEST_CASES.md`](docs/TEST_CASES.md) (64 tests, all passing) + GitHub Actions runs |
| Git repository link | https://github.com/dev17040025-collab/apna-bhopal |
| Short project demonstration | Demo video: [YouTube](https://www.youtube.com/watch?v=58DZgRQvOmo) · Script: [`docs/DEMO.md`](docs/DEMO.md) |

## How the services talk
```
Browser ──► apna-bhopal (8081)          listings, login (OTP + JWT), admin
Browser ──► review-service (8082)       reviews (same JWT token works here)
review-service ──► apna-bhopal          GET /api/internal/businesses/{city}/{slug}  (exists? LIVE? owner?)
apna-bhopal ──► review-service          DELETE /internal/reviews/business/{id}      (when a listing is deleted)
apna-bhopal ──► notification-service    POST /internal/otp                           (send OTP email/SMS)
```
Internal calls carry the header `X-Internal-Api-Key`.

## Blueprint mapping
| Blueprint | Apna Bhopal | Endpoints |
|---|---|---|
| Course: add / update / delete | Business (owner + admin) | `POST /api/owner/businesses`, `PUT /api/owner/businesses/{id}`, `DELETE /api/owner/businesses/{id}`, `DELETE /api/admin/businesses/{id}` |
| Course: get all / search | Business list + search | `GET /api/public/bhopal/businesses?q=&category=&areaId=` |
| Course: get by ID | Business detail | `GET /api/public/bhopal/businesses/{slug}`, `GET /api/owner/businesses/{id}` |
| Enrollment: enroll | Write / update a review | `POST /api/user/bhopal/businesses/{slug}/reviews` (8082) |
| Enrollment: get by student | My reviews | `GET /api/user/reviews` (8082) |
| Enrollment: already enrolled? | Have I reviewed it? | `GET /api/user/bhopal/businesses/{slug}/reviews/mine` (8082) |
| Auth (optional) | OTP login + JWT, roles CLIENT / OWNER / ADMIN | `/api/auth/send-otp`, `/api/auth/verify-otp`, `/api/auth/me` |

## React frontend (`apna-bhopal-web/`)

A separate React (JavaScript/JSX) + Tailwind app (Vite) that calls the backend APIs. Run it from VS Code
after the 3 Spring Boot services are up:

```bash
cd apna-bhopal-web
npm install     # first time only
npm run dev     # http://localhost:5173
```

The Vite dev proxy sends `/api` + `/uploads` to apna-bhopal (8081) and review calls to review-service (8082).
Details, folder structure and page list: [apna-bhopal-web/README.md](apna-bhopal-web/README.md).
The old static pages (`apna-bhopal/src/main/resources/static`) still work at http://localhost:8081 until the React app fully replaces them.

## Run (STS / Eclipse)
1. File > Import > Maven > Existing Maven Projects > select `apna-bhopal-v2` > tick all 3 > Finish.
2. Start `apna-bhopal` (8081), `review-service` (8082), `notification-service` (8083).
3. Open http://localhost:8081

`app.notification.enabled=false` (default): OTP is printed in the apna-bhopal console (dev mode), notification-service is optional.

## Environment variables (production)
| Variable | Used by | Meaning |
|---|---|---|
| INTERNAL_API_KEY | apna-bhopal, review-service | shared key for internal calls (must match) |
| NOTIFICATION_API_KEY | apna-bhopal, notification-service | shared key (must match) |
| DB_PASSWORD, JWT_SECRET | apna-bhopal, review-service | MySQL password; JWT signing key (same in both, 32+ chars) |
| NOTIFICATION_ENABLED | apna-bhopal | `true` = send OTP via notification-service |
| ADMIN_EMAILS | apna-bhopal | comma-separated admin emails created at startup |
| FRONTEND_ORIGINS | review-service | browser origins allowed by CORS |
| OTP_PROVIDER, MAIL_USERNAME, MAIL_PASSWORD | notification-service | `console` / `email` (Gmail App Password) |
| FAST2SMS_API_KEY, MSG91_AUTH_KEY, MSG91_TEMPLATE_ID | notification-service | paid SMS providers (optional) |

## Automated tests (JUnit 5 & Vitest)

Backend tests use **JUnit 5 (Jupiter)**, **Mockito**, and **Spring MockMvc** against an in-memory **H2** database (`@ActiveProfiles("test")`), so no running MySQL instance is required.

### Backend (JUnit 5)
Run all tests across a service with `mvn test`, or run a single test class via `mvn test -Dtest=AuthServiceTest` (or in STS/Eclipse: *Right-click project/class > Run As > JUnit Test*).

* **`apna-bhopal` (port 8081)**
  * **Unit tests (JUnit 5 + Mockito):**
    * `AuthServiceTest` — portal role eligibility (`CLIENT`, `OWNER`, `ADMIN`) and OTP dispatch boundaries without starting the Spring context.
  * **Integration / API tests (`@SpringBootTest` + `MockMvc`):**
    * `AuthApiTest` — OTP generation, verification, rate limiting, and JWT issuance.
    * `SecurityApiTest` — role-based access control and ownership enforcement.
    * `PublicApiTest` — public business search, filtering, and slug lookups.
    * `BusinessLifecycleApiTest` — owner/admin CRUD flows and cross-service cleanup.
    * `ValidationAndDocsApiTest` — `@Valid` 400 error payloads and `/v3/api-docs` OpenAPI availability.
* **`review-service` (port 8082)**
  * `ReviewApiTest` — review creation, updates, and duplicate checks with the business service mocked.
* **`notification-service` (port 8083)**
  * `NotificationApiTest`, `CircuitBreakerTest`, `EmailOtpProviderTest` — internal API key auth, fallback/circuit-breaker handling, and email OTP formatting.

### Frontend (`apna-bhopal-web`)
* Run `npm test` (**Vitest + React Testing Library**) — covers OTP input behavior, protected route guards, and utility helpers.


## API documentation (Swagger)
Each service publishes OpenAPI docs (springdoc):
| Service | Swagger UI | OpenAPI JSON |
|---|---|---|
| apna-bhopal | http://localhost:8081/swagger-ui.html | /v3/api-docs |
| review-service | http://localhost:8082/swagger-ui.html | /v3/api-docs |
| notification-service | http://localhost:8083/swagger-ui.html | /v3/api-docs |

Click **Authorize** and paste a JWT (from `/api/auth/verify-otp`) to try protected endpoints; for notification-service
paste the internal API key. A ready Postman collection (52 requests, saves tokens automatically) is in
[docs/ApnaBhopal.postman_collection.json](docs/ApnaBhopal.postman_collection.json).

Request bodies are validated with Bean Validation (`@Valid` + `@NotBlank`, `@Size`, `@Email`, `@Pattern`, `@Min/@Max`);
errors come back as `400 {"error": "..."}`.

## Run everything with Docker
```bash
cp .env.example .env      # fill in DB_PASSWORD, JWT_SECRET, keys (and Gmail for real OTP emails)
docker compose up --build
```
Website: http://localhost:8080 · APIs: 8081 / 8082 / 8083 · MySQL: localhost:3307.
nginx in the web container plays the same role as the Vite proxy (`apna-bhopal-web/nginx.conf`).

## First-time setup (secrets)
Passwords are not in Git. In **apna-bhopal/** and **review-service/**:
1. Copy `secrets.properties.example` to `secrets.properties` (same folder).
2. Fill in your MySQL password and a JWT secret (32+ characters, the SAME in both services).

`secrets.properties` is listed in `.gitignore`, so it is never committed.
Alternative: set environment variables `DB_PASSWORD` and `JWT_SECRET`.

## Free OTP login (email)
Login works with **email OTP (free)** or mobile OTP. OTP rules: 6 digits (SecureRandom), stored only as a BCrypt hash,
valid 5 minutes, max 3 wrong attempts, 60 seconds before a new OTP. Firebase is optional (`FIREBASE_ENABLED=true`).

notification-service (`OTP_PROVIDER`): `console` (dev, default) | `email` (free) | `fast2sms` | `msg91` (paid SMS).

Gmail setup (free, ~500 emails/day): Google Account > Security > 2-Step Verification ON > App passwords > create one.
```
OTP_PROVIDER=email
MAIL_USERNAME=yourname@gmail.com
MAIL_PASSWORD=<16-character app password>
```
Main app: `app.notification.enabled=true`; admin login by email: `ADMIN_EMAILS=you@gmail.com`.

Existing local database (only once, after this change):
```sql
USE apnabhopal;
DROP TABLE otp_token;                                 -- only temporary OTPs; recreated on start
ALTER TABLE app_user MODIFY mobile VARCHAR(10) NULL;  -- mobile is optional now
```

Test with curl:
```bash
curl -X POST localhost:8081/api/auth/send-otp -H "Content-Type: application/json" \
     -d '{"email":"you@gmail.com","role":"CLIENT"}'
curl -X POST localhost:8081/api/auth/verify-otp -H "Content-Type: application/json" \
     -d '{"email":"you@gmail.com","otp":"123456","role":"CLIENT","name":"Your Name"}'
```

## Capstone guideline checklist
| Guideline | Where |
|---|---|
| 2+ Spring Boot microservices, one calling another | 3 services; review ↔ business, business → notification |
| Course-type service with CRUD | apna-bhopal businesses (owner + admin) |
| Enrollment-type service | review-service (own database) |
| Roles + security | JWT, OTP login, CLIENT / OWNER / ADMIN, ownership checks, internal API keys |
| Database | MySQL, database per service, JPA/Hibernate |
| Validation + error handling | Bean Validation + `@RestControllerAdvice` → `{"error"}` |
| Backend tests | JUnit 5 + MockMvc + Mockito (H2 test profile) |
| Frontend | React app `apna-bhopal-web` + Vitest tests |
| API docs | Swagger UI on every service + Postman collection |
| Git workflow | feature branches → pull requests → `main`, CI on every PR |
| Deployment-ready | Dockerfiles + docker-compose |

## Screenshots
| Home | Categories |
|---|---|
| ![Home](docs/screenshots/01-home.png) | ![Categories](docs/screenshots/02-categories.png) |
| **Email OTP login (Customer / Owner / Admin)** | **Add business (multi-step form)** |
| ![Login](docs/screenshots/03-login-otp.png) | ![Add business](docs/screenshots/04-add-business.png) |
| **Business detail + review** | **Admin: business moderation** |
| ![Business review](docs/screenshots/05-business-review.png) | ![Admin moderation](docs/screenshots/06-admin-moderation.png) |
| **Admin: categories** | |
| ![Admin categories](docs/screenshots/07-admin-categories.png) | |

## Team & Roles

| Contributor | GitHub | Role |
| :--- | :--- | :--- |
| **Arvind Yadav** | [@arvindyadav2028](https://github.com/arvindyadav2028) | Project Lead / Frontend  |
| **Devendra Singh** | [@dev17040025-collab](https://github.com/dev17040025-collab) | Backend |
| **Arpit Sahu** | [@arpitsahu2203](https://github.com/arpitsahu2203) | Testing & Microservices |
| **Arnav Singh** | [@knightrishi](https://github.com/knightrishi) | Backend |

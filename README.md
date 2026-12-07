# HustleHub+: Secure Freelance Marketplace

[![CI/CD Pipeline](https://github.com/LEA-GO/hustlehub-freelance-marketplace/actions/workflows/ci.yml/badge.svg)](https://github.com/LEA-GO/hustlehub-freelance-marketplace/actions/workflows/ci.yml)

HustleHub+ is a full-stack MERN marketplace. Freelancers sell services as gigs and clients book them. A booking becomes a (simulated) payment only once the freelancer accepts it. Security drove the design: on every request the API checks **who is allowed to do this**, and it never trusts the browser.

![Browsing and searching gigs as a client](documents/screenshots/03-browse-gigs.png)

## Highlights

- **Three roles, enforced on the server.** Clients, freelancers and administrators each get their own pages. Every protected route verifies the JWT, reloads the user from MongoDB, checks the role and checks that the record belongs to that user.
- **Freelancer-approval booking flow.** A booking stays `pending` until the owner of the gig accepts or rejects it. Only an accepted booking records a payment.
- **Income and SARS tax estimate.** Freelancers see their earnings per gig and per month. They also get an income tax estimate for the current South African tax year, with SVG charts, provisional tax dates and a VAT threshold check.
- **Layered security.** HTTPS with HSTS, a strict Content Security Policy, allow-list validation, NoSQL injection and XSS sanitising, rate limits, a per-account login lockout and a breached-password check against Have I Been Pwned.
- **Docker.** MongoDB, the API and an nginx HTTPS frontend run in three containers as non-root users, with health checks.
- **CI/CD.** A GitHub Actions pipeline lints, tests and builds both apps and audits their dependencies. It also runs Semgrep and Gitleaks, starts the containers to run the full Postman collection against them, and scans the image with Trivy.
- **Observability.** Structured Pino logs carry a request ID on every line and contain no secrets. They can be forwarded to Axiom for dashboards and alerts.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 8 |
| Backend | Node.js, Express 4, Mongoose 9, JWT, bcrypt, express-validator, Helmet, express-rate-limit, Pino |
| Database | MongoDB Atlas, MongoDB 8 in Docker |
| Testing | Jest and Supertest, Vitest and Testing Library, Postman and Newman |
| DevOps | Docker Compose, nginx, GitHub Actions, Semgrep, Gitleaks, Trivy, Axiom |

## Screenshots

| A freelancer accepting a booking request | The income and tax dashboard |
| --- | --- |
| ![The freelancer's bookings page with Accept and Reject buttons](documents/screenshots/04-freelancer-decision.png) | ![The income and tax page with summary figures and a monthly chart](documents/screenshots/08-income-and-tax.png) |

The [technical guide](documents/technical-guide.md#screenshots) has more screenshots.

## My Role

A team of four built HustleHub+. Each member owned features from the database to the screen. My work (Leago Tema):

- **React frontend foundation:** the Vite setup with HTTPS and an API proxy, routing, role-based navigation, route guards, the shared API client and login state. The token is kept in memory and `sessionStorage`, never in `localStorage`.
- **Income and SARS tax estimate, end to end:** the tax calculator and tax tables, the validated `/api/v1/income/tax` endpoint, and the Income and tax dashboard with its charts.
- **Central error handler:** turns MongoDB and validation errors into safe JSON responses, with no stack traces and no submitted values.
- **Testing:** most of the frontend tests, the income and tax backend tests, and much of the Postman/Newman suite (92 requests, 202 assertions).
- **CI/CD fixes:** got all four pipeline jobs passing. The fixes were secrets generated at run time, a Semgrep gate on high-severity findings, Trivy pinned to a safe version after a supply-chain compromise, and a MongoDB start-up fix for newer Linux kernels.
- **Integration and documentation:** merged the team's work into one application and fixed what stopped the pieces working together. I also wrote the technical guide and the security review.

## Team

| Member | Main areas |
| --- | --- |
| Arlo Staples | Accounts and administration, the login lockout, the breached-password check |
| Atlegang Seboge | Gigs, Docker and nginx, structured logging, the freelancer-approval booking flow |
| Khumo Machoga | Bookings, payments, security middleware, the GitHub Actions pipeline |
| Leago Tema | React frontend foundation, income and tax estimate, testing, integration, documentation |

## Getting Started

### With Docker

You need Docker Desktop and OpenSSL. Git for Windows includes OpenSSL.

```bash
cp .env.docker.example .env        # then replace JWT_SECRET, ADMIN_PASSWORD and LOG_HASH_SECRET
cd backend && npm run generate-cert && cd ..
docker compose up --build --wait
```

Open <https://localhost:8443> and accept the self-signed certificate warning.

### Without Docker

You need Node.js 20.19+ or 22.12+ and a MongoDB connection string. A free MongoDB Atlas cluster works.

```bash
cd backend
npm install
cp .env.example .env               # set MONGODB_URI, JWT_SECRET and ADMIN_PASSWORD
npm run generate-cert
npm run dev                        # API on https://localhost:5000
```

Then, in a second terminal:

```bash
cd frontend
npm install
npm run dev                        # app on https://localhost:5173
```

The [technical guide](documents/technical-guide.md#running-the-application) explains every setting, the administrator account and troubleshooting.

## Testing

| Suite | How to run it | Result |
| --- | --- | --- |
| Backend (Jest and Supertest) | `npm test` in `backend` | 87 tests passing |
| Frontend (Vitest and Testing Library) | `npm test` in `frontend` | 59 tests passing |
| API end to end (Postman and Newman) | See the [technical guide](documents/technical-guide.md#api-tests-postman-and-newman) | 92 requests, 202 assertions, 0 failed |

## Documentation

- [Technical guide](documents/technical-guide.md): architecture, data model, data flows, API endpoints, security controls, the OWASP-mapped security review, CI/CD, Docker, logging, testing and known limitations.
- [Architecture diagram](documents/architecture.md)

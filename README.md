# Herbal Supplements E-Commerce Platform

A Bachelor of Science in Software Engineering research project for Exquisite Health Solutions, Zetech University, December 2026.

## Overview

A web application for product discovery, ordering, mobile-money payment initiation and order fulfilment. Customers browse products and track order status; vendors manage permitted resources; administrators manage products, vendors, orders and delivery agents.

## Technology

React, TypeScript, Vite, Tailwind CSS, Express, Prisma, PostgreSQL, Redis, Auth0, Safaricom Daraja, Cloudinary, Sentry, Nginx and Docker Compose.

## Repository structure

```text
backend/          API, Prisma schema and migrations
frontend/         React storefront and dashboards
nginx/            Reverse proxy configuration
scripts/          Operational scripts
.github/workflows/ CI configuration
```

## Prerequisites

Docker Engine and Docker Compose v2; Node.js 22 (for local development); an Auth0 SPA and API; Cloudinary credentials; Daraja sandbox credentials for payment tests.

## Configuration

Copy the example files only when local configuration does not already exist:

```bash
cp -n .env.example .env
cp -n backend/.env.example backend/.env
```

Set unique database passwords and configure the Auth0 domain, SPA client ID and API identifier in the root environment file. Set the matching backend Auth0 settings, database connection name (`AUTH0_DB_CONNECTION`), Cloudinary cloud name, API key, API secret and signed upload preset in `backend/.env`. Configure Daraja sandbox credentials and a public HTTPS callback base URL. The payment client appends the callback secret to that base URL; do not append it twice. Keep secrets outside version control.

In Auth0 SPA settings, register the exact browser origin (for example `http://localhost` or `http://localhost:8080`) under Allowed Callback URLs, Allowed Logout URLs and Allowed Web Origins. Enable the intended database connection. Configure offline access and refresh token rotation if using refresh tokens.

## Start the application

```bash
docker compose up -d --build
docker compose ps
docker compose logs migrate
bash scripts/pre-flight.sh
```

Open http://localhost. The migration service applies pending migrations and configures the restricted application database role. For a fresh demonstration database only, inspect the seed script before running `docker compose run --rm migrate npm run prisma:seed`.

## Development

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
```

Do not run a second local backend concurrently with the Docker backend. Stop with `docker compose down` (retains named volumes).

## Database maintenance

```bash
docker compose run --rm migrate npx prisma migrate status
docker compose run --rm migrate npx prisma migrate deploy
```

Back up existing data before applying migrations. Do not reset a database containing real customer records.

## Verification

```bash
cd backend
npm ci
npx prisma validate
npx prisma generate
npm run build
npm run lint
cd ../frontend
npm ci
npm run build
npm run lint
```

Run `npm run test:unit` in the backend after adding the unit-test suite. Run the documented functional, integration, authorization and usability tests separately using synthetic data. Record actual results in the final project report. No test pass rate is asserted here.

## Known limitations

Delivery tracking is status-based, not live GPS. Delivery agents are managed by administrators and do not have independent rider accounts. Refund records do not transfer funds; the full administrator refund workflow is incomplete. Payment reconciliation currently detects stale pending payments rather than automatically determining their provider outcome. Live payment settlement and production readiness require separate verification and client approval.

## Security and deployment

Use HTTPS in production, restricted database credentials, verified account ownership, protected secrets and regular backups. Do not expose database dumps, real customer records or environment files. GitHub hosts source code; running the application requires a compatible server or container hosting environment. Production deployment is subject to client authorization and operational review.

## Author

Reuben Gathii Wanga — Bachelor of Science in Software Engineering, Zetech University.

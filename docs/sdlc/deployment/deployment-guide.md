# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa-host | React 19 static SPA | Static hosting (AWS Amplify Hosting / S3 + CloudFront) on its own origin | CDN-served static assets | dev |
| api-service | FastAPI 0.115 under Uvicorn | AWS App Runner (container) on its own origin | 1 instance in dev, horizontal later | dev |
| postgres | PostgreSQL 16 | Amazon RDS for PostgreSQL 16 | Single instance (dev tier) | dev |
| document-bucket | Amazon S3 | S3 private bucket | Managed | dev |
| sendgrid | SendGrid | SaaS transactional email | Managed | dev |
| google-maps | Google Maps Platform | SaaS maps/geocoding API called from the browser | Managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_spa_host["spa-host<br/>React 19 static SPA"]
  n_api_service["api-service<br/>FastAPI 0.115 under Uvicorn"]
  n_postgres["postgres<br/>PostgreSQL 16"]
  n_document_bucket["document-bucket<br/>Amazon S3"]
  n_sendgrid["sendgrid<br/>SendGrid"]
  n_google_maps["google-maps<br/>Google Maps Platform"]
  n_spa_host -->|"HTTPS (Authorization: Bearer)"| n_api_service
  n_spa_host -->|"HTTPS"| n_google_maps
  n_api_service -->|"TLS (PostgreSQL wire)"| n_postgres
  n_api_service -->|"HTTPS (AWS SDK / pre-signed URLs)"| n_document_bucket
  n_api_service -->|"HTTPS (SendGrid API)"| n_sendgrid
  n_spa_host -->|"HTTPS (pre-signed URL download)"| n_document_bucket
```
<!-- sdlc:auto:end topology -->

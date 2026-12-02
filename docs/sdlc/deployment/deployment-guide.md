# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build served from its own origin (S3 + CloudFront static hosting) | Static assets | CDN edge cache | dev |
| API Service | FastAPI 0.115 under Uvicorn on a container host (ECS/App Runner) | Python 3.12 | 1 instance in dev, horizontal later | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single instance (dev tier) | dev |
| Document Bucket | Amazon S3 (private bucket, presigned access) | S3 | Managed | dev |
| Maps Provider | Google Maps Platform (browser JS + geocoding) | External SaaS | Managed | dev |
| Email Provider | SendGrid transactional email | External SaaS | Managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React 19 static build served from its own origin (S3 + CloudFront static hosting)"]
  n_API_Service["API Service<br/>FastAPI 0.115 under Uvicorn on a container host (ECS/App Runner)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Document_Bucket["Document Bucket<br/>Amazon S3 (private bucket, presigned access)"]
  n_Maps_Provider["Maps Provider<br/>Google Maps Platform (browser JS + geocoding)"]
  n_Email_Provider["Email Provider<br/>SendGrid transactional email"]
  n_SPA_Host -->|"HTTPS (Authorization: Bearer)"| n_API_Service
  n_SPA_Host -->|"HTTPS"| n_Maps_Provider
  n_API_Service -->|"PostgreSQL/TLS"| n_Database
  n_API_Service -->|"HTTPS (SDK + presigned URLs)"| n_Document_Bucket
  n_API_Service -->|"HTTPS"| n_Email_Provider
```
<!-- sdlc:auto:end topology -->

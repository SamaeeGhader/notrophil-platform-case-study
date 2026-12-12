# Notrophil Education Operations Platform

**A modular education, counseling, sales, and advisor-management platform**

[فارسی](README.fa.md) · [Live website](https://notruphil.com/)

**Status:** Active and maintained  
**Backend:** PHP · Laravel 8  
**Architecture:** Modular Monolith alongside legacy components  
**Data / Infrastructure:** MySQL · PostgreSQL · Redis · Docker  
**Additional platforms:** NuxtJS · WordPress

## Overview

Notrophil is an operational web platform that coordinates education, counseling, and organizational workflows. It covers sales lead intake and follow-up, advisor recruitment and assessment, examinations, admission selection, contracts, referrals, SMS communication, management reporting, and integrations with WordPress and external services.

The original application was largely monolithic. As the platform and its business workflows grew, I initiated and led its gradual transition toward a **Modular Monolith**, aiming to improve maintainability, readability, domain separation, testability, and the ability to evolve the legacy application without a full rewrite.

## My role

**Backend Developer & Software Architect**

My direct design and development responsibilities included:
- Sales and lead management
- Ambassador and referral management
- Advisor recruitment workflows
- Advisor examination management
- Admission-selection workflows
- Advisor contract lifecycle
- SMS infrastructure and provider integrations
- Public-relations module
- WordPress plugins and integrations
- NuxtJS-based rank-estimation and GPA-calculation tools embedded in WordPress

I also contributed to debugging, maintenance, and technical improvements across other areas. Some other platform areas were primarily developed by other team members.

## Engineering highlights

- Incremental modernization of a legacy Laravel application
- Domain-oriented modules, module-specific routes and migrations
- Transactional workflows and concurrency controls using database transactions, row-level locks, and Redis/cache locks
- Background processing with Laravel Queues and Redis
- SMS workflows with provider-status synchronization, logging, and duplicate-send protection
- Multi-stage business workflows with lifecycle transitions and audit history
- Integrations with WordPress, SMS providers, VoIP, BigBlueButton, payment services, and legacy systems
- AI-assisted engineering with Codex, with human review of architecture, business rules, and final changes

## Technology stack

| Area | Technologies |
|---|---|
| Backend | PHP, Laravel 8, Eloquent, Queue, Scheduler, Events, Listeners |
| API | Passport, Sanctum, Guzzle, Swagger/OpenAPI, SOAP, HTTP APIs, webhooks |
| Frontend | Blade, JavaScript, jQuery, Axios, Bootstrap 4, Sass/SCSS |
| Additional UI | NuxtJS |
| Data | MySQL, PostgreSQL (selected auxiliary workflows), Redis, file storage |
| Infrastructure | Docker, PHP-FPM, Supervisor, cron, Composer, npm |
| Quality | PHPUnit, Unit and Feature tests, browser and operational acceptance checks |
| Integrations | WordPress, Mediana, Kavenegar, BigBlueButton, VoIP, payment services |

## Documentation

- [Architecture](docs/architecture.md)
- [Modules and responsibilities](docs/modules.md)
- [Engineering challenges](docs/engineering-challenges.md)
- [AI-assisted development](docs/ai-assisted-development.md)
- [Privacy and publication policy](docs/privacy.md)
- [Project backlog](TASKS.md)

## Confidentiality

This repository is a **public technical case study only**. It does not contain private application source code, production configuration, credentials, customer records, database dumps, or operational secrets. Screenshots are intentionally pending and will be added only after review and redaction.

## Accuracy notes

The documented versions were extracted from the project dependency information. The codebase contains both legacy and modularized areas, so architecture and code organization are not uniform throughout. This case study does not claim that the complete automated test suite currently passes; validation has included local/server checks, browser testing, and operational acceptance testing.

---

**Hatam Samaee Ghader**  
Backend Developer · PHP / Laravel · Software Architecture

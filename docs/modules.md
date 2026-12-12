# Modules and Responsibilities

This document distinguishes my direct design/development responsibilities from other areas that exist in the platform.

## Direct responsibilities

### Sales — `app/Modules/SaleV2`
Lead intake, ownership and assignment, call queues, case reservation, call outcomes, interactions, follow-ups, booking handoff, duplicate checks, reporting, and operator concurrency controls.

### Ambassadors and Referrals — `app/Modules/Referral`
Referral-code generation and validation, ambassador management, referred-person tracking, contact outcomes, conversion tracking, rewards, KPIs, duplicate prevention, and mutation history.

### Advisor Recruitment — `app/Modules/AdvisorRecruitmentV2`
Candidate applications and profiles, document review, multi-stage application workflow, exam scheduling, deadlines, evaluation, onboarding, contract handoff, lifecycle SMS, and management reporting.

### Advisor Examination — `app/Modules/AdvisorExamV2`
Question library, exam creation and import, exam batches, participant assignment, exam delivery, answer capture, result management, quality checks, and operator QA tools.

### Admission Selection — `app/Modules/AdmissionSelectionV2`
Program and capacity catalog, admission-data import, eligibility rules, search and filtering, rank estimation, preference ordering, selection wizard, printable forms, advisor contracts, and supporting documents.

### Advisor Contract Lifecycle — `app/Modules/AdvisorContractLifecycle`
Contract lifecycle and periods, date calculations, status changes, lifecycle events, renewal tracking, and history.

### SMS infrastructure
Mediana and Kavenegar integrations, message templates, synchronous and queued sending, dedicated queues, provider-status synchronization, send-intent records, deduplication, logging, and controlled resend review.

### WordPress and NuxtJS tools
Custom WordPress plugins, data transfer and synchronization between the panel and WordPress, advisor data updates, integration debugging, plus two NuxtJS tools: university entrance-rank estimation and GPA calculation. Both NuxtJS tools were designed and developed by me and delivered through WordPress.

## Other platform areas

The platform also contains renewal workflows, counseling lead management, cancellation and unit-change workflows, and NeutroMatch assessment capabilities. The main development of NeutroMatch was carried out by other team members; my contribution there was primarily collaboration and issue resolution, not primary module ownership.

I also contributed to debugging, maintenance, and technical improvements across other parts of the platform.

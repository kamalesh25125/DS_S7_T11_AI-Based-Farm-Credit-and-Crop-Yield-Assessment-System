# AI-Based Farm Credit & Crop Yield Assessment System

An integrated web platform concept that combines **crop-yield estimation** and **farm-credit assessment** to support more informed agricultural and lending decisions.

![Project](https://img.shields.io/badge/Domain-Agriculture%20%7C%20FinTech-2f855a)
![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript-3178c6)
![Backend%20Services](https://img.shields.io/badge/Backend-Supabase-3ecf8e)

## Project Overview

Agricultural borrowers and lenders often need to consider both expected crop performance and a farmer's financial position. This project brings these assessment areas together in one application.

The platform combines crop-yield estimation with a structured farm-credit scoring approach. Assessment records are stored using **Supabase**. The application is organized into seven React and TypeScript modules.

## Core Capabilities

### 1. Crop-Yield Assessment
- Estimates crop yield using the project's assessment logic.
- Presents yield-related results alongside relevant agricultural benchmarks.
- Includes state-level and national yield benchmarks to provide comparison context.

### 2. Farm-Credit Assessment
- Uses a transparent **100-point credit score**.
- Evaluates five weighted components as part of the scoring approach.
- Applies debt-to-income penalty tiers.
- Uses loan-eligibility tiers to communicate the assessment outcome.

### 3. Explainable Assessment Results
- Provides factor-by-factor scoring breakdowns.
- Keeps assessment inputs traceable to the resulting score.
- Includes a confidence indicator to communicate the assessment's confidence.
- Uses rule-based assessment engines for structured and consistent evaluation.

### 4. Web Application & Data
- React and TypeScript frontend organized into seven modules.
- Supabase integration for storing assessment records.
- Combines the crop-yield and farm-credit workflows in one platform.

## System Workflow

```mermaid
flowchart TD
    A[User enters farmer and crop details] --> B[Web application]
    B --> C[Crop-yield assessment]
    B --> D[Farm-credit assessment]
    C --> E[Yield estimate and benchmark comparison]
    D --> F[100-point credit score]
    D --> G[Debt-to-income and eligibility tiers]
    E --> H[Assessment results]
    F --> H
    G --> H
    H --> I[Explainable result breakdown]
    I --> J[Supabase assessment records]
```

*This diagram describes the high-level project workflow; it is not intended to represent every internal implementation detail.*

## Technology Stack

| Technology | Role |
|---|---|
| React | User interface |
| TypeScript | Typed application development |
| Supabase | Assessment data storage |
| Rule-based logic | Credit and yield assessment workflows |

## Credit Scoring Approach

The farm-credit assessment uses a 100-point scoring framework built from five weighted components. The project also includes debt-to-income penalty tiers and loan-eligibility tiers.

The result is intended to be more interpretable than a single unexplained score: the platform provides a breakdown of contributing factors so users can understand how the assessment was formed.

> **Important:** This project is an academic decision-support prototype. Its score and eligibility output should not be treated as an actual lending decision or a substitute for a regulated credit assessment.

## Evaluation

The project description reports **89% accuracy** for crop-yield and farm-credit assessment. The exact interpretation of this figure depends on the evaluation dataset, metric definition, and methodology; it should be verified against the project's evaluation materials before being treated as a validated production result.

## Repository Contents

- `Project_abstract_DS.docx` — project abstract.
- `README.md` — project overview and documentation.

The repository can be expanded with the complete application source, installation instructions, sample data, screenshots, and evaluation details to make the implementation easier to reproduce and review.

## Project Information

| Detail | Description |
|---|---|
| Project | AI-Based Farm Credit and Crop Yield Assessment System |
| Domain | Agriculture Technology · FinTech · Decision Support |
| Team size | 3 |
| Year | 2026 |
| Frontend | React · TypeScript |
| Data platform | Supabase |
| Reported evaluation | 89% accuracy (project-reported; methodology should be consulted) |

## Project Material

- [Project Abstract](Project_abstract_DS.docx)

## Future Improvements

- Document the model or rule methodology and evaluation dataset in detail.
- Add reproducible setup and deployment instructions.
- Include representative screenshots and sample assessment scenarios.
- Expand validation with clearly defined metrics and baseline comparisons.
- Improve data validation, access control, and auditability for assessment records.

---

*Developed as a team academic project. The README distinguishes project-reported results and described capabilities from features that still need additional implementation or validation documentation.*

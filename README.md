# PipelineCI API Documentation

**Live site:** https://pipeline-mintlify-docs.vercel.app

PipelineCI is a sample CI/CD automation API. I made it up to show end-to-end API documentation work: concept guides, a quickstart and a complete API reference generated from an OpenAPI spec.

> PipelineCI is a portfolio project, not a real product. Its external links don't go anywhere.

## What's inside

| Section | Contents |
|---|---|
| **Getting started** | A quickstart that goes from API key to your first triggered pipeline |
| **Concepts** | What CI/CD is, core concepts (pipelines, jobs, environments, artifacts), authentication, error handling |
| **API reference** | 20 endpoints in 5 groups (Pipelines, Jobs, Environments, Artifacts, Webhooks), generated from [`openapi.yaml`](openapi.yaml) |
| **Changelog** | Versioned release notes |

## What this project shows

- Writing an **OpenAPI 3 spec** and producing interactive reference pages from it
- Separating **concepts, tasks and reference**, so each page has one job
- Consistent request/response examples, error documentation and webhook docs
- **Docs-as-code**: MDX in Git, Mintlify, and continuous deployment to Vercel

## Run locally

```bash
npm i -g mint
mint dev
```

Then open http://localhost:3000.

## Tech

Mintlify · MDX · OpenAPI 3 · Vercel

---

Written by [Emmanuel Aguchukwu](https://github.com/therevealer), technical writer and docs engineer.

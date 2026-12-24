---
title: "Health Vietnam"
description: "Bilingual health platform offering 60 browser-private clinical calculators, 52 evidence-based quizzes, 5 installable Agent Skills (SKILL.md), and a zero-auth remote MCP server (12 read-only tools)."
category: "ai-tools"
type: "tool"
url: "https://healthvietnam.com"
pricing: "free"
tags:
  - mcp
  - agent-skills
  - clinical-tools
  - openapi
  - a2a
status: "published"
dateAdded: "2026-12-24"
---

# Health Vietnam

## Why Use It

Health Vietnam (`v1.2.0`) exposes deterministic clinical reference calculators, structured health knowledge hubs, and a 134,700+ Vietnam medical and BHYT facility directory through open agent-friendly protocols — making verified medical reference formulas and regional facility lookups easy to integrate into MCP clients and coding agents without API keys or PHI storage.

## Key Capabilities

- **Zero-Auth Remote MCP Server (`https://healthvietnam.com/mcp`):** Streamable HTTP endpoint serving 12 read-only tools including `calculate_health_metric`, `recommend_clinical_tools`, `search_medical_guides`, `get_clinical_methodology`, `search_medical_directory`, and `calculate_vn_salary_benefits` (`/.well-known/mcp.json`).
- **Browser-Private Clinical Tools & Quizzes:** 60 clinical calculators (`60/60` also callable via MCP) and 52 health quizzes across 28 specialties with public Methodology Centers.
- **5 Installable Agent Skills (`SKILL.md`):** Open-licensed clinical, nutrition, maternal-wellness, lab-interpreter, and SEA multilingual navigation skills (`npx skills add healthvietnam/healthvietnam.com`).
- **Discovery Specs & Multilingual Coverage:** OpenAPI `v1.3.0`, A2A `v1.2.0` agent card, and a 15-language directory (educational reference only; Zero-PHI).

## Source & Access Notes

- GitHub repository (skills, docs, schemas, `CC-BY-4.0`): [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)
- Non-browser HTTP clients querying `/openapi.json` or `/mcp` should send a descriptive `User-Agent` header.

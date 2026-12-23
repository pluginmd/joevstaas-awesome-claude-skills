---
name: health-vietnam
description: Query Health Vietnam's public, zero-auth Remote MCP server and OpenAPI reference for 60 evidence-based clinical calculators, 52 health quiz methodologies across 28 specialties, herb-drug interaction checks, and 134,700+ Vietnam medical & BHYT facilities across 8 languages (Zero-PHI, educational reference only).
---

# Health Vietnam Clinical Reference & MCP Skill

Use this skill when a user asks for evidence-based clinical formulas, lab interpretation references, symptom triage education, herb-drug interaction checks, preventive screening guidelines, or Vietnam hospital/clinic and BHYT directory lookups across Vietnamese, English, Simplified Chinese, Thai, Indonesian, Lao, Khmer, or Burmese.

## Public Discovery & Endpoints (Zero-Auth, Read-Only)

- **Remote MCP (Streamable HTTP, 12 read-only tools):** `https://healthvietnam.com/mcp`
- **Discovery Index:** `https://healthvietnam.com/llms.txt`
- **OpenAPI 3.1 Spec:** `https://healthvietnam.com/openapi.json`
- **A2A Agent Card:** `https://healthvietnam.com/.well-known/agent-card.json`
- **Canonical Source Repository & 5 Specialized Skills:** `https://github.com/healthvietnam/healthvietnam.com`

No API key, OAuth flow, or account registration is required.

## Example MCP Client Configuration

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

## Example Live Verification Calls

```bash
# Check public OpenAPI 3.1 specification
curl -fsSL -A "HealthVietnam-Skill/1.0" https://healthvietnam.com/openapi.json | head -c 400

# Verify MCP Streamable HTTP endpoint availability
curl -fsSI -A "HealthVietnam-Skill/1.0" https://healthvietnam.com/mcp
```

## Core Workflow

1. **Red-flag triage first:** If the prompt mentions acute emergency signs (chest pressure/pain, FAST stroke symptoms, severe dyspnea, anaphylaxis, dengue warning signs, uncontrolled bleeding, or hypertensive crisis >= 180/120 mmHg with symptoms), lead immediately with urgent emergency care guidance (`115` in Vietnam, `911` in US, `1669` in Thailand) before educational context.
2. **Enforce Zero-PHI:** Never pass patient names, phone numbers, national IDs, exact dates of birth, or raw medical records; strip to anonymous clinical parameters only.
3. **Call read-only MCP tools:**
   - `recommend_clinical_tools` → `calculate_health_metric` (all 60 calculators) → `get_clinical_methodology`
   - `get_health_quiz_methodology` (52 evidence-based quizzes across 28 specialties)
   - `search_medical_guides`, `search_medical_hubs`, `search_medical_directory` (134,700+ Vietnam facilities & 5,900+ BHYT codes), and `get_medical_knowledge_graph`.
4. **Cite canonical HTML URLs & disclaimer:** Link exact `https://healthvietnam.com` canonical pages and methodology dossiers returned by the tools (never fabricate URLs or cite `.md` paths), and state clearly that output is educational reference only, not medical diagnosis or treatment.

## Known Gotchas & Limitations

- **Bot protection on raw HTML fetches:** Standard web HTML pages may block default script user agents (`403`); always use the MCP endpoint (`/mcp`), `/llms.txt`, `/openapi.json`, or `/.well-known/agent-card.json` for automated agent access.
- **Educational scope only:** Clinical calculators and quiz methodologies are reference tools (`CC-BY-4.0`) and are not a substitute for evaluation by a licensed clinician.

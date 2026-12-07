# Claude Artifacts Export — Manifest

**Exported:** 2026-12-07  
**Total artifacts found:** 10 (7 personal, 3 shared)

## Personal Artifacts (Yours)

### 1. Kamala Nagar Stewardship Data Guide & Land Survey
- **Type:** Claude Doc (Docs connector)
- **Link:** https://claude.ai/artifact/Ugb3LKhauNQuKgF7fcH5g1
- **Last updated:** 2026-11-20
- **Status:** ✅ Created. Cannot export via HTML (is a Claude Doc). Open link directly or download from claude.ai → Docs.

### 2. 4Acres Earth — Architecture & Data Guide
- **Type:** Web page
- **Link:** https://claude.ai/artifact/1ga6SH1n7JvGNP2NepKQub
- **Last updated:** 2026-09-07
- **Content:** Deep technical guide covering Spring Boot backend (Java 21, PostGIS), Next.js frontend (Mapbox GL JS v3), data model, migrations, external APIs (GBIF, SoilGrids, GFW), caching strategy, and production scale considerations.
- **File saved:** `4Acres-Earth-Architecture-Data-Guide.html` (truncated for size; see link for full content)

### 3. 4Acres Earth — Third-Party Tools, Licensing & Cost Assessment
- **Type:** Web page
- **Link:** https://claude.ai/artifact/XkbhZ9Lf3d8rybSHpCF4uA
- **Last updated:** 2026-09-07
- **Content:** Licensing analysis, cost breakdown by MAU scale, Mapbox GL JS proprietary SDK note, GFW commercial terms, production dependencies (Clerk auth, AWS RDS, Sentry, etc.), total cost projections.

### 4. Leads System Manual | Tntra
- **Type:** Web page (sidebar nav)
- **Link:** https://claude.ai/artifact/We2Lm599rF4hsvoSYrxtjU
- **Last updated:** 2026-08-18
- **Content:** Internal manual for lead ingestion. Covers n8n credentials setup, three lead sources (website, email, LinkedIn), leads queue review/approval/rejection, PipeDrive sync, Jira Epic creation, notifications, and error handling.

### 5. AI Email Extraction — Integration Proposal
- **Type:** Web page
- **Link:** https://claude.ai/artifact/TyhR1uFcKE2msV8XSdFkva
- **Last updated:** 2026-08-14
- **Content:** Options analysis for replacing regex parsing. Recommended: AWS Bedrock + Claude 3.5 Haiku. Covers cost (~$0.0009/email), architecture (Bedrock token refresh, Ingest Handler sub-workflow), and DevOps checklist.

### 6. n8n Leads Inbound Workflow — Prompt Spec
- **Type:** Web page
- **Link:** https://claude.ai/artifact/B1JbTUa2xRvAwASFuwmZAB
- **Last updated:** 2026-08-03
- **Content:** Copy-ready n8n workflow specification. Three source workflows (website webhook, email trigger, LinkedIn webhook) + shared Ingest Handler sub-workflow. Full payload schema, credentials reference, error handling, and deliverable file names.

### 7. Trove → Athena Health Migration
- **Type:** Web page
- **Link:** https://claude.ai/artifact/DjTx6Gf4gHq5h68aQ7VoqX
- **Last updated:** 2026-07-09
- **Content:** Architecture comparison for aip-python-be migration from Trove Health to Athena Health. File-level changes (5 rewrites, 6 mods, 3 keeps), three architectural shifts (Auth: JWT→OAuth2, Webhook: passive→active subscription, Patient: enroll→search), API surface mapping.

## Shared Artifacts (Others own these)

### 8. 4AcresEarth Admin – Land Management
- **Link:** https://claude.ai/artifact/M8yngdhMbjZbQTjDaS89ba
- **Type:** Design artifact
- **Last updated:** 2026-10-06 (you last opened it)

### 9. 4Acres Earth
- **Link:** https://claude.ai/artifact/5ztrTPpVvLoDk8tfFkCKY7
- **Type:** Web page
- **Last updated:** 2026-10-06 (you last opened it)

### 10. Tulip / Gurukula — End-to-End Understanding
- **Link:** https://claude.ai/artifact/D1cbZj2JaVoMoqEwvKFjbM
- **Type:** Web page
- **Last updated:** 2026-08-12 (you last opened it)

---

## How to Access Full Content

1. **Claude Docs** (Artifact #1): Open the link directly at claude.ai. Download from the Docs menu if needed.

2. **Web pages & designs** (Artifacts #2–10): Click the link to view in your browser. Use browser Save As / Download if you need an offline copy.

3. **This manifest:** Use it as a quick reference to what you have. Each artifact is linkable and independently accessible.

---

## Next Steps

To complete the export:
1. ✅ Claude Code sessions archived
2. ⏳ Claude Chat export (from claude.ai Settings → Privacy → Export Data — download link will arrive by email)
3. ✅ Artifacts manifested and linked above

The full export is ready at **`~/Desktop/claude-export/`** with subfolders:
- `claude-code/` — 122 session .jsonl files in one tar.gz
- `claude-chat/` — waiting for the web export
- `generated-outputs/` — this manifest + links to all artifacts

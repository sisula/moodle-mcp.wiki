# Welcome to the `moodle-mcp` Wiki

**Multi-University Moodle 5.1 MCP & REST Gateway with Stateless OAuth 2.1 (PKCE + DCR).**

Connect **Claude**, **ChatGPT**, **Cursor**, or **Antigravity** directly to Sri Lankan university Moodle LMS portals — without storing passwords, without a database, and with strict per-user isolation.

---

## Live Links

| Resource | URL |
| :--- | :--- |
| **Web Portal & Docs** | [https://moodle-mcp.srwusc123-501.workers.dev/](https://moodle-mcp.srwusc123-501.workers.dev/) |
| **MCP Endpoint (Streamable HTTP + OAuth 2.1)** | `https://moodle-mcp.srwusc123-501.workers.dev/mcp` |
| **OpenAPI 3.1 Spec** | [https://moodle-mcp.srwusc123-501.workers.dev/openapi.json](https://moodle-mcp.srwusc123-501.workers.dev/openapi.json) |
| **Health Probe** | [https://moodle-mcp.srwusc123-501.workers.dev/health](https://moodle-mcp.srwusc123-501.workers.dev/health) |

---

## Quick Start — Connect Your AI Client

### Option A: Automatic Browser Sign-In (OAuth 2.1 — Recommended)
Works with **Claude.ai / Claude Desktop Connectors**, **ChatGPT Connectors**, and **`mcp-remote`**.

1. Add the MCP Server URL in your client:
   ```text
   https://moodle-mcp.srwusc123-501.workers.dev/mcp
   ```
2. Click **Connect** to open the Moodle MCP Auth Portal in your browser.
3. Choose your university, sign in with your Moodle credentials (or Moodle Security Key), and approve read-only access.
4. Your client receives a PKCE-verified access token and a 30-day rotating refresh token automatically.

### Option B: Manual Bearer Token (Antigravity / Cursor)
1. Sign in at [https://moodle-mcp.srwusc123-501.workers.dev/](https://moodle-mcp.srwusc123-501.workers.dev/) and copy your sealed `mcp_token`.
2. Add it to your MCP config (`~/.gemini/antigravity/mcp_config.json` or `.cursor/mcp.json`):
   ```json
   {
     "mcpServers": {
       "moodle-lms": {
         "serverUrl": "https://moodle-mcp.srwusc123-501.workers.dev/mcp",
         "headers": {
           "Authorization": "Bearer <YOUR_MCP_TOKEN>"
         }
       }
     }
   }
   ```

---

## Supported Universities

| ID | Short Name | Institution | Official Moodle URL |
| :--- | :--- | :--- | :--- |
| `susl` | **SUSL** | Sabaragamuwa University of Sri Lanka | `https://lms.sab.ac.lk` |
| `uom` | **UoM** | University of Moratuwa | `https://online.uom.lk` |
| `ucsc` | **UCSC** | University of Colombo School of Computing | `https://ugvle.ucsc.cmb.ac.lk` |
| `pdn` | **UoP** | University of Peradeniya | `https://feels.pdn.ac.lk` |
| `sjp` | **USJ** | University of Sri Jayewardenepura | `https://lms.sjp.ac.lk` |
| `kln` | **UoK** | University of Kelaniya | `https://cal.kln.ac.lk` |
| `ruh` | **UoR** | University of Ruhuna | `https://lms.ruh.ac.lk` |
| `wyb` | **WUSL** | Wayamba University of Sri Lanka | `https://lms.wyb.ac.lk` |
| `uwu` | **UWU** | Uva Wellassa University | `https://lms.uwu.ac.lk` |
| `rjt` | **RUSL** | Rajarata University of Sri Lanka | `https://lms.rjt.ac.lk` |

Additional Moodle instances can be allowlisted via `EXTRA_UNIVERSITIES_JSON`.

---

## MCP Tools & Slash Prompts

### Core Tools (14)
- `moodle_get_study_briefing` — All-in-one weekly briefing (active courses, overdue/upcoming deadlines with attachments & submission checks, quizzes, calendar events, and unread notifications).
- `moodle_get_courses` — List enrolled courses with progress and completion status.
- `moodle_get_course_contents` — Retrieve course sections, modules, resources, and downloadable `pluginfile.php` URLs.
- `moodle_read_file` — Authenticated, SSRF-safe download and zero-dependency text extraction for **PDF** (with per-font `/ToUnicode` CMap & `/ObjStm` support), **PPTX**, **DOCX**, **XLSX**, **HTML**, **CSV**, and code/text files (works on both lecture resources and assignment instruction PDFs).
- `moodle_get_assignments` — List assignments with due dates, cut-off dates, cleaned intro text, and attached instruction files (`attachments`).
- `moodle_get_submission_status` — Check submission status (`submitted` / `draft` / `new`), uploaded files, `assignment_attachments`, and grading feedback.
- `moodle_get_forum_posts` — Read recent lecturer announcements (`news` forums prioritized) and forum discussions.
- `moodle_get_quizzes` — List quizzes, open/close windows, time limits, and past attempts/scores.
- `moodle_get_grades` — Fetch itemized course grades and totals.
- `moodle_get_upcoming_events` — Retrieve upcoming Moodle calendar deadlines and events.
- `moodle_get_notifications` — Fetch recent popup notifications.
- `moodle_get_site_info` — Return authenticated user profile and Moodle site release metadata.
- `moodle_get_public_config` — Fetch public Moodle configuration for an allowlisted university.
- `moodle_call_function` — Raw Moodle REST passthrough (disabled by default in production).

### Built-in Slash Prompts (5)
- `weekly-briefing` — Prioritized weekly study briefing and completion plan.
- `missing-submissions` — Audits upcoming/overdue assignments and flags unsubmitted work.
- `summarize-lecture` — Extracts a lecture PDF/PPTX via `moodle_read_file` and builds exam notes.
- `revision-plan` — Generates a multi-day exam revision schedule based on course sections and grades.
- `gpa-audit` — Consolidates grades across courses to estimate semester GPA standing.

---

## Architecture & Security Model

- **Zero Password Storage:** Passwords are exchanged once against Moodle's `/login/token.php?service=moodle_mobile_app` and discarded immediately.
- **Stateless AES-256-GCM Sealing:** Session cookies (`v1.*`), OAuth clients (`mc_v1.*`), single-use auth codes (`oa_v1.*`), and 30-day rotating refresh tokens (`rt_v1.*`) are encrypted and integrity-checked with domain-separated keys derived from `SESSION_SECRET`.
- **Per-User Isolation:** Every `MoodleClient` and in-memory cache key is strictly scoped to `${uni}:${userid}:...`.
- **SSRF Protection:** Only allowlisted HTTPS university hosts are permitted, and `moodle_read_file` rejects any URL whose origin does not exactly match the authenticated user's Moodle host.
- **Rate Limiting & Standards:** Sliding-window IP rate limiting (`429 Too Many Requests` + `Retry-After`) and RFC 7807 Problem Details errors.

---

## Self-Hosting & Deployment

### Cloudflare Workers (Recommended)
```bash
npm install
npm --prefix web install
npm run build:web
npx cf auth login
printf "SESSION_SECRET=%s\n" "$(openssl rand -hex 32)" > .dev.vars
npx cf deploy --secrets-file .dev.vars
```

### Docker + PM2 + Nginx + Cloudflare Tunnel
```bash
cp .env.example .env
# Populate SESSION_SECRET, CORS_ORIGINS, PUBLIC_API_URL, CLOUDFLARE_TUNNEL_TOKEN
docker compose up -d --build
```

---

## Credits
Built on top of the official **Moodle® External Web Services API** ([moodle.org](https://moodle.org)) and the **Model Context Protocol (MCP)** ([modelcontextprotocol.io](https://modelcontextprotocol.io)). *Moodle® is a registered trademark of Moodle Pty Ltd; `moodle-mcp` is an independent open-source project.*
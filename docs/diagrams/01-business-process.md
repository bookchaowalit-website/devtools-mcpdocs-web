# 01 — Business process (As-Is / To-Be)

devtools-mcpdocs-web คือทะเบียนจดเครื่องมือ/สคีมา MCP ฝั่งเบราว์เซอร์ (เก็บใน localStorage) พร้อม endpoint JSON-RPC ที่ไม่มี state ซึ่งให้โน้ตอ้างอิง MCP สั้นๆ ที่เขียนไว้ในโค้ด ผู้เยี่ยมชมเพิ่ม ค้นหา กรองตาม lifecycle และลบรายการ (มี Undo) ได้ และ MCP route ไม่เห็นทะเบียนในเบราว์เซอร์

Last reviewed: 2026-11-28 · commit `8c66f5a`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / register page (App shell)"]
  SEEDR["lib/mcpdocs.ts SEED (search_docs, Active)"] --> PAGE
  PAGE --> READ["read localStorage mcpdocs-v2"]
  READ -->|"missing or invalid"| SEEDUSE["use SEED"]
  READ --> LIST["records, sidebar counts by lifecycle"]
  LIST --> FIND["filterRecords: lifecycle + search name, details, lifecycle"]
  LIST --> ADD["addRecord: name, details, Draft / Active / Done"]
  ADD -->|"blank name"| ERR["refused, inline error"]
  LIST --> DEL["removeRecord, Undo for 6 s (one Undo restores all removals in window)"]
  ADD --> SAVE["serializeRecords to localStorage"]
  DEL --> SAVE
  AGENT["MCP client"] --> RPC["POST /api/mcp JSON-RPC"]
  RPC -->|"initialize, tools/list"| META["server info, 3 tools"]
  RPC -->|"get_protocol_docs, get_integration_guide, search_docs"| REF["lib/reference.ts authored notes (5 sections, 4 guides, search index)"]
  RPC -->|"unknown method, tool, section or platform, bad JSON"| E400["HTTP 400 JSON-RPC error"]
  V -->|"/more-projects"| REDIR["308 redirect to bookchaowalit.com"]
  PAGE -.->|"errors only, if DSN set"| SENTRY["Sentry (PII scrubbed)"]
  PUSH["push or PR to main"] --> CI["GitHub CI: lint, typecheck, tests 92% gate, build, security scan"]
```

Sources: `lib/mcpdocs.ts`, `lib/local-store.ts`, `lib/reference.ts`, `app/page.tsx`, `app/api/mcp/route.ts`, `next.config.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- ทะเบียนในเบราว์เซอร์กับโน้ตใน MCP เป็นคนละข้อมูล MCP เป็นสรุปสั้นที่เขียนมือ ไม่ใช่สเปกจริง
- ไม่มี workflow deploy ใน repo; ตาม PRODUCT.md (2026-10-23) deploy ด้วย Vercel CLI และ Git link ชี้ repo เก่า [ต้องยืนยัน] สถานะวันนี้
- `NEXT_PUBLIC_SENTRY_DSN` บน production: [ต้องยืนยัน]

## To-Be (จาก PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["GitHub CI"]
  CI --> GIT["Vercel Git link to devtools-mcpdocs-web"]
  GIT --> LIVE["mcpdocs.bookchaowalit.com runs latest main"]
```

Sources: `PRODUCT.md` (owner action D9)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | deploy ด้วย CLI และ Git link ชี้ repo เก่า (commit ของ L2 ยังไม่ deploy) → เชื่อม Vercel Git กับ `devtools-mcpdocs-web` | decide | owner | `PRODUCT.md` owner action D9 [ต้องยืนยัน] สถานะปัจจุบัน |

## Open questions

- Vercel Git link ของโปรเจกต์ `bookchaowalit-mcpdocs-frontend` ยังชี้ repo เก่าอยู่หรือไม่
- `NEXT_PUBLIC_SENTRY_DSN` ตั้งบน production หรือไม่

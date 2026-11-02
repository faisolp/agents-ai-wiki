# agents-ai-wiki (jsony-reader)

Append-only wiki log manager for the `llm-wiki` structure. Manages
`{Project}/wiki/.system/audit.log.json`.

Pure Python 3, **no dependencies** (stdlib only).

Source: [https://github.com/faisolp/agents-ai-wiki](https://github.com/faisolp/agents-ai-wiki)

> **Note:** This repo contains the Python-based `jsony-reader` and agent prompt templates.
> The production `jsony-reader` binary (Rust, dual-schema support) is part of the
> `wiki-agent` skill at `~/.pi/agent/skills/wiki-agent/scripts/jsony-reader/`.

## Install

### Unix (Linux / macOS)

```bash
bash install.sh                       # installs to ~/.pi/scripts/jsony-reader
# or specify a destination:
bash install.sh /custom/path
```

After install, the binary lives at `~/.pi/scripts/jsony-reader/jsony-reader`.

### Windows (PowerShell)

```powershell
.\install.ps1                         # installs to $env:USERPROFILE\.pi\scripts\jsony-reader
# or specify a destination:
.\install.ps1 C:\tools\jsony-reader
```

You can also **run directly from the repo folder** without installing — the
`jsony-reader.cmd` batch wrapper is checked in and works immediately:

```cmd
jsony-reader --path MyProject init
jsony-reader --path MyProject add '{"title":"hello"}'
```

> **Tip:** After installing, add the destination directory to your `PATH` so
> `jsony-reader` works from any terminal. The installer will print the
> one-liner command to do this.

## Commands

| Command | Description |
|---|---|
| `jsony-reader --path {Project} init [--force]` | create an empty `audit.log.json` |
| `jsony-reader --path {Project} add '<json>'` | append an entry (arg or stdin) |
| `jsony-reader --path {Project} last [N]` | show N most recent (default 5) |
| `jsony-reader --path {Project} list [--limit N] [--json]` | list entries (oldest→newest) |
| `jsony-reader --path {Project} validate` | check every entry against the schema |
| `jsony-reader --path {Project} summary` | aggregate statistics |

`--path` defaults to the current directory; the log always resolves to
`<path>/wiki/.system/audit.log.json`.

## Entry schema

Required: `date` (YYYY-MM-DD), `title`. `date` auto-fills to today if omitted on `add`.
Recognized: `type`/`operation` (init|add|fix|update|feature|implement|ingest|manual),
`status`, `summary`/`notes`, `details`, `files`, `metrics`.

```bash
jsony-reader --path {Project} add '{"date":"2026-06-20","operation":"manual","title":"Update config","status":"success","notes":"..."}'

# stdin also works:
cat entry.json | jsony-reader --path {Project} add
```

## About the JSONY core

`jsony_core.py` is the recursive-descent JSONY parser adapted from
`Kyle-Helmick/Python-JSONY` (GPL-3.0). The original was a teaching exercise:
it parsed one whitespace-free line into a tree and called `exit(1)` on any
error. This adaptation makes it usable as a library — errors raise
`JsonyError`, a `.to_python()` converter recovers real dict/list/str/float/
bool/None values, and a pre-tokenizer adds tolerance for **whitespace,
trailing commas, and `//` + `/* */` comments**.

JSONY is used as the *parse path* for inbound `add` payloads. The log file
itself is written as strict JSON (via the stdlib) so any other tool can read
it; `validate`/`last`/etc. read strict JSON first and fall back to the JSONY
parser if the file was hand-edited into a loose form.

**Known quirk:** JSONY (like JSON) has a single number type and parses every
number as a float, so `1` round-trips through `add` parsing as `1.0`. This is
harmless for the log (its fields are strings) but worth knowing if you store
numeric `metrics`.

---

# การกำหนด Skill ให้กับ Agent ใน Project

## 1. Claude Code (claude-code / Claude Desktop)

### ใช้กับ Claude Desktop (prompts)

สร้างไฟล์ `.claude/prompts/` ใน project ของคุณ:

```
{Project}/
├── .claude/
│   └── prompts/
│       ├── llm-wiki.md         ← ใช้ AGENTS.linux.md หรือ AGENTS.windows.md
│       └── custom-skill.md     ← skill อื่น ๆ ตามต้องการ
```

**ขั้นตอน:**

1. **คัดลอกไฟล์ AGENTS** ไปที่ `.claude/prompts/llm-wiki.md`:
   - Linux/macOS: คัดลอก `AGENTS.linux.md`
   - Windows: คัดลอก `AGENTS.windows.md`

2. **เพิ่ม skill อื่น ๆ** ใน `.claude/prompts/` แต่ละไฟล์จะเป็น prompt ที่เรียกใช้เฉพาะเมื่อต้องการ

3. **เรียกใช้ skill** ใน Claude Desktop โดยพิมพ์ `/llm-wiki` ในแชท

### ใช้กับ Claude Code (CLI)

เพิ่มไฟล์ `.clauderc` หรือ `CLAUDE.md` ที่ root ของ project:

```bash
# คัดลอก AGENTS สำหรับ platform ของคุณ
cp AGENTS.linux.md CLAUDE.md    # Linux/macOS
# หรือ
cp AGENTS.windows.md CLAUDE.md  # Windows
```

Claude Code จะอ่าน `CLAUDE.md` อัตโนมัติเมื่ออยู่ใน project directory

## 2. pi (pi-coding-agent)

### ใช้กับ pi Agent

pi อ่าน **built-in skills** จาก `~/.pi/agent/skills/` และ **custom skills** จาก `{Project}/.agents/skills/` หรือ `{userprofile}/.pi/.agents/skills/`

**ขั้นตอน:**

1. **คัดลอก AGENTS** ไปที่ `{Project}/AGENTS.md` (หรือชื่ออื่น):
   - Linux/macOS: คัดลอก `AGENTS.linux.md`
   - Windows: คัดลอก `AGENTS.windows.md`

2. **pi อ่านไฟล์ที่ root ของ project** โดยอัตโนมัติ — ไม่ต้องกำหนดค่าเพิ่ม

### วิธีกำหนด Skill ให้ pi

pi รองรับ **built-in skills** ที่ติดตั้งไว้ที่ `~/.pi/agent/skills/` และ **custom skills** ใน project:

> **หมายเหตุ:**
> - `~/.pi/agent/skills/` — built-in skills (ติดตั้งมาพร้อม pi)
> - `{userprofile}/.pi/.agents/skills/` — global custom skills (ทุก project ใช้ได้)
> - `{Project}/.agents/skills/` — project-specific skills (ใช้เฉพาะ project นี้)

#### Built-in Skills (มีอยู่แล้ว)

```bash
# ดู skills ทั้งหมด
ls ~/.pi/agent/skills/

# ตัวอย่าง skills ที่มี:
# - wiki-agent          ← AI Wiki agent (ใช้ jsony-reader binary)
# - context7            ← Library documentation lookup
# - brave-search        ← Web search
# - frontend-design     ← Frontend UI design
# - notebooklm          ← Google NotebookLM API
# - genimage            ← Image generation
# - webapp-testing      ← Browser testing
```

#### Custom Skills (สร้างเอง)

สร้างโฟลเดอร์ `{Project}/.agents/skills/` สำหรับ custom skills ใน project (หรือ `{userprofile}/.pi/.agents/skills/` สำหรับ global):

```
{Project}/
└── .agents/
    └── skills/
        └── my-custom-skill/
            ├── SKILL.md        ← คำแนะนำและ triggers ของ skill
            └── scripts/        ← scripts ที่ skill ใช้
```

**ตัวอย่าง `SKILL.md`:**

```markdown
---
name: my-custom-skill
description: อธิบายว่า skill นี้ทำอะไร — ถูก trigger เมื่อไหร่
---

# My Custom Skill

## When to Use
เมื่อผู้ใช้ต้องการ...

## Steps
1. ทำ...
2. ทำ...
```

**การ activate:**
- pi จะตรวจจับ custom skills ใน `{Project}/.agents/skills/` อัตโนมัติเมื่ออยู่ใน project (global skills ที่ `{userprofile}/.pi/.agents/skills/` ใช้ได้ทุก project)
- Trigger โดย `description` ใน frontmatter (เช่น "build graph", "ingest")
- เรียกใช้ด้วย `/skill:my-custom-skill` เพื่อ force load (หากโมเดลไม่โหลดอัตโนมัติ)

#### ตัวอย่าง: wiki-agent skill

`wiki-agent` เป็น skill อันทรงพลังที่ติดตั้งไว้แล้ว:

**ตำแหน่ง:** `~/.pi/agent/skills/wiki-agent/`
**Binary:** `~/.pi/agent/skills/wiki-agent/scripts/jsony-reader/target/release/jsony-reader`

```bash
# เรียกใช้ workflow ต่าง ๆ ใน project
jsony-reader --path {Project} last 5      # ดู log ล่าสุด
jsony-reader --path {Project} add '{...}' # เพิ่ม log entry
jsony-reader --path {Project} validate    # ตรวจสอบ schema
```

**Triggers ของ wiki-agent:**
- `ingest <file>` — ingest source document
- `query: <question>` — ค้นหาและรวมข้อมูล
- `health` — ตรวจสอบความสมบูรณ์
- `lint` — ตรวจสอบคุณภาพเนื้อหา
- `build graph` — สร้าง knowledge graph
- `insert log` — เพิ่ม log entry ด้วยตนเอง

### เปรียบเทียบ Claude vs pi

| | Claude Code/Desktop | pi |
|---|---|---|
| **Location** | `.claude/prompts/` หรือ `CLAUDE.md` | `{Project}/AGENTS.md` |
| **Global config** | `~/.claude/settings.json` | `~/.pi/agent/prompts/orchestrator.md` |
| **Custom skills** | `.claude/prompts/*.md` | `{userprofile}/.pi/.agents/skills/` (global) · `{Project}/.agents/skills/` (project) · `~/.pi/agent/skills/` (built-in)
| **Built-in skills** | ต้อง install เอง | มีอยู่แล้ว (`wiki-agent`, `context7`, `brave-search` ฯลฯ) |
| **Call skill** | `/filename.md` | Trigger โดย description ใน frontmatter |

## Project Configuration Files

| ไฟล์ | Platform | ใช้กับ |
|---|---|---|
| `AGENTS.linux.md` | Linux/macOS/Unix | pi, Claude (CLI/Desktop) |
| `AGENTS.windows.md` | Windows | pi, Claude (CLI/Desktop) |
| `CLAUDE.linux.md` | Linux/macOS/Unix | Claude Code/Desktop only |
| `CLAUDE.windows.md` | Windows | Claude Code/Desktop only |

> **แนะนำ:** ใช้ `AGENTS.linux.md` หรือ `AGENTS.windows.md` เป็นหลัก เพราะรองรับทั้ง Claude และ pi

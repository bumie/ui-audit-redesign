---
name: ui-audit-redesign
description: >-
  Audit an existing desktop or web application's UI/code and produce a faithful 1:1
  interactive HTML audit & multi-page redesign prototype with non-overlapping dashed
  callout annotations and plain-language explanations. Use when the user asks to audit
  a product's UI/buttons, simplify/redesign an interface, or generate an annotated HTML
  UI prototype.
---

# UI Audit & Multi-Page Redesign Skill

Use this standardized **two-stage interactive workflow** whenever auditing an existing product's UI or designing a simplified redesign prototype. Never modify the product's actual source code until Stage 2 is explicitly approved by the user.

---

## Stage 1: Full-Product Multi-Page Audit (Read-Only Analysis + Annotated HTML)

1. **Inspect Real Source Code First**:
   - Locate and read the actual UI files (e.g., WinForms, WPF, React, Vue, HTML) and backend handlers/routes.
   - Inventory **all existing pages, tabs, and popups/dialogs** — never invent or omit controls.
2. **Load the Reference HTML Template**:
   - Read `assets/audit-shell-template.html` (relative to this skill directory) and use its exact layout shell, CSS classes, SVG callout routing, and JS interaction logic.
3. **1:1 Multi-Page Replica + Built-In "Redesign Preview" Button**:
   - Recreate every existing page/dialog in HTML matching the real product's proportions, row structure, labels, and visual style (`mode: "audit"`).
   - **Prominent Mode-Switch Button**: Place a prominent primary button in the top-center/header bar labeled **「查看改版后的样式」** right alongside the current page tabs. Clicking it switches smoothly into the AI-proposed redesigned multi-page view (`mode: "redesign"`) with a **「返回原版样式」** button to toggle back anytime.
   - **Preserve Active Page Across Mode Switch**: Every page in `audit` and `redesign` MUST declare a matching `data-key` (e.g. `data-key="main"`, `data-key="settings"`, `data-key="page3"`). When the user is viewing Page N (e.g., Page 3) and clicks **「查看改版后的样式」**, keep them on the **same corresponding Page N** in `redesign` (only falling back to its merged destination or Page 1 if that page was removed).
   - **Complete Full-Fidelity Redesign UI (Never Partial Snippets)**: The `redesign` view MUST render the **complete, end-to-end redesigned product across every page** (including all retained headers, toolbars, tables, preview panes, status bars, footers, and settings groups) — never show only the changed parts or abbreviated placeholders. The user must see the exact finished product as a whole.
   - **Why-Changed Callouts in Redesign View**: Every control in the redesigned view MUST also have outer-margin dashed callouts explaining in plain Chinese **what the redesigned layout looks like and why it was changed that way** (what clutter was removed, what moved to Settings, what was added, and why buttons were repositioned).
   - **Real Click-to-Jump Navigation**: Every button/link that opens another page or dialog in the real app (and in the redesign view) MUST use `data-goto="<page-id>"` so single-clicking it jumps directly to that page.
   - **Identical Fixed Window Size**: Every `.app-shell` page across both modes MUST use the exact same fixed width, fixed height, and outer margins (e.g. `w-[1000px] h-[720px] xl:mx-[320px] flex flex-col`) so switching pages or toggling between Current vs. Redesign never jumps horizontally or vertically.
4. **Five-Category Audit Annotation + Mandatory Layout & Placement Checklist**:
   Classify every notable control, page element, and missing capability into one of 5 categories (`keep`, `delete`, `modify`, `move`, `add`).
   In addition to button-level checks, you **MUST** inspect the **overall spatial layout** of every page against these 5 concrete ergonomics rules and annotate layout flaws directly on the affected **row/region** (not just individual buttons):
   - **Rule A — Action-Target Proximity (关联就近)**: Buttons MUST sit next to the area they operate on. (e.g., "Download Selected", "Download All", "Export Excel", and "Clear List" operate on the **results table**, so putting them up next to the URL input box is a layout bug — move them to the table toolbar!).
   - **Rule B — Awkward Gaps & Imbalanced Rows (空缺与失衡)**: Flag any row/column with lopsided empty voids, wasted height, or cramped corners while adjacent space sits unused. Propose how to redistribute widths/rows so the grid feels balanced.
   - **Rule C — Destructive Action Isolation (防误触隔离)**: Never place destructive buttons ("清空列表", "删除") right next to high-frequency positive actions ("导出", "下载", "保存"); separate them to the far end or add explicit spacing.
   - **Rule D — No In-Field Crowding (不往输入框里硬塞按钮)**: Never tuck action pills ("粘贴/清空") inside a text input's corner where they overlap text or look cramped; place them cleanly beside or in the input's own header/footer bar.
   - **Rule E — Clear Primary/Secondary Hierarchy (主次分明)**: Each logical step/bar should have at most one strong primary-colored CTA; secondary actions use neutral styling.
   - **Rule F — Settings Consolidation Criteria (收敛到全局设置页的判断标准)**: Systematically separate low-frequency global preferences from high-frequency workspace actions:
     - **Move into `设置页` (`move`)**: One-time or low-frequency preferences (default model/engine, GPU/CPU device, default language, default save directory, default scraping/comment policy e.g. "评论：不采集", auto-include subfolders, launch-at-startup, account/login/cookie management, hotword/config folders, history/cache cleanup).
     - **Keep on Workspace (`keep`)**: High-frequency per-task actions (paste/drop input, start/stop/pause, select/download/export) and per-run overrides (e.g., "force rerun this batch").
     - **Main Page Pairing (No Duplicate Settings Buttons or Clutter Pills)**:
       - **Check if a Settings entry already exists first**: If the app already has a Settings button/tab in its sidebar, topbar, or menu (e.g., `⚙ 软件设置` in a left sidebar), **DO NOT** add another `⚙ 设置` button in the workspace toolbar — that creates a redundant duplicate! Only add a `⚙ 设置` button when the app previously had **no** Settings page/entry.
       - **Do NOT force read-only summary pills**: When moving a setting (like "评论默认：不采集") into Settings, **remove it cleanly** from the toolbar — do NOT leave a "评论默认：不采集" read-only pill cluttering the action bar. Only use a quiet, non-intrusive status text in an existing header/status area if the user genuinely needs to verify critical runtime state (e.g., GPU/CPU or output folder) at a glance.
5. **Stop & Ask for Confirmation**:
   - Present the Stage 1 HTML artifact link and summarize the key decisions (what to delete, modify, move, or add) for the user to review and give feedback.

---

## Stage 2: Feedback-Driven Redesign Prototype (HTML Preview First, No Code Edits)

Once the user reviews Stage 1 and provides their feedback (which items to delete, modify, move, or add):

1. **Do NOT Edit Product Source Code Yet**:
   - Generate a new **Stage 2 Redesign HTML Prototype** using `assets/audit-shell-template.html`, reflecting the user's exact decisions (e.g., simplified Page 1 主页面 + consolidated Page 2 设置页 + any remaining sub-pages).
2. **Preserve All Prototype Rules**:
   - **Identical Fixed Window Dimensions** across all redesigned pages.
   - **Working Single-Click Navigation** (`data-goto`) between every page (e.g., `⚙ 设置` -> Settings page; `← 返回` / `保存` / `取消` -> Main page).
   - **Annotated Callouts** on the redesigned controls explaining in plain language why each item was kept, moved here, or newly added.
3. **Iterate or Implement**:
   - If the user requests further UI tweaks, update only the Stage 2 HTML prototype until approved.
   - Only begin editing real application source files and rebuilding binaries after the user explicitly confirms the Stage 2 prototype.

---

## Mandatory HTML & Copywriting Guardrails

- **Opaque Outer-Margin Callouts**: `#hover-callout` MUST have an opaque background (`var(--card, #FFFFFF)`) and MUST be positioned in the left/right blank margins outside `.app-shell` — never overlapping UI text.
- **Whitespace-Routed Dashed Lines**: SVG dashed lines MUST exit vertically (`10px`) from the control's top or bottom edge into row whitespace before routing horizontally to the outer margin, never crossing over neighboring buttons.
- **Hover + Click-to-Pin**: `mouseenter` previews the callout; `click` on non-navigation `[data-note]` elements pins (`已固定`) the card; clicking the next element switches it; `click` on `[data-goto]` navigation elements jumps pages immediately.
- **Plain-Language Chinese ("大白话")**: Write all callout titles, reasons, and suggestions in everyday, user-friendly language explaining what it does, why to change it, and what benefit it brings. Avoid technical jargon unless the user explicitly asks for code details.

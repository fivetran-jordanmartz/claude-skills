---
name: se-qbr-deck-builder
description: >
  Builds a branded Fivetran QBR (Quarterly Business Review) Google Slides deck for SE
  holdover/owned account reviews with management. Automatically researches each account
  using the FivetranKnowledge MCP (Gong calls, Zendesk tickets, Jira enhancements,
  Salesforce data), combines with SE-provided context, and outputs a complete infographic-
  style deck to Google Drive. Use when: "build my QBR deck", "prepare my QBR", "create
  QBR slides", "QBR presentation", "account review deck", "MBR deck".
---

# Fivetran SE QBR Deck Builder

Builds a branded, infographic-style QBR deck in Google Slides for SE management reviews
of holdover/existing customer accounts. The deck is 4–5 slides: one portfolio overview
of all accounts, plus 3 deep-dive slides on manager-chosen accounts.

---

## When to Use This Skill

Trigger on phrases like:
- "build my QBR deck" / "prepare my QBR" / "create QBR slides"
- "account review deck" / "MBR deck" / "quarterly review presentation"
- "SE QBR" / "build my slides for the QBR"

---

## Prerequisites

The SE needs ONE of the following for Google Slides output:
- **Option A (Recommended):** Google OAuth credentials (`credentials.json`) in their home directory — see setup below
- **Option B:** A Google account to paste an Apps Script (no local install needed)

For Looker usage data: export the Account Consumption PDF before starting — see **Looker PDF Export** section below.

The FivetranKnowledge MCP must be authenticated (handled automatically if already set up in this session).

---

## Looker Account Consumption PDF Export (Before Each QBR)

This takes ~30 seconds and gives the skill all the spend/usage data it needs.

1. Go to **https://fivetran.looker.com/dashboards/6907** (SE Account Consumption FY27)
2. Apply the filter: **SE Owner Email = your email**
3. Click the **gear/settings icon** (top right) → **Download** → **PDF**
4. Options: ✅ **Expand tables to show all rows** | ✅ **Fit page to dashboard**
5. Save the file to your **Downloads folder** — the filename will be something like:
   `SE_Account_Consumption_FY27_2026-04-02T1005.pdf`
6. Tell the skill the filename (or just say "I saved the PDF" — the skill will find the most recent match)

The PDF contains: Account Name, Expected Monthly Usage, Actual Monthly Spend per month (L4M), L4M Usage Against Commit %, and Actual Usage vs Expected in dollars. The skill reads all of this automatically.

---

## Full Flow

### PHASE 0: Kickoff — Gather SE Context

Ask the SE the following questions (can be answered in one message or conversationally):

```
SE QBR DECK BUILDER

Let's build your QBR deck! I'll need a few things to get started:

1. Your name (for the title slide)
2. What quarter/period is this QBR for? (e.g., "Q1 FY26", "Q2 2026")
3. Your Account Consumption PDF filename (saved to ~/Downloads).
   If not yet exported: see the "Looker Account Consumption PDF Export" section above — takes ~30 seconds.
   If already saved: just give the filename or say "it's in my Downloads".
4. Are there any accounts you own that are NOT in this report?
   (e.g., recently onboarded accounts, accounts managed in another system, or new logos not yet using Fivetran)
5. Which 3 accounts has your manager asked you to deep-dive on?
```

Wait for the SE to provide this information before continuing.

---

### PHASE 1: Research — Portfolio Overview Data

#### 1A. Read MAR data from the SE's Account Consumption PDF

Use the Read tool to read the PDF from the SE's Downloads folder:

```
Read: ~/Downloads/<SE_PROVIDED_FILENAME>.pdf
```

If the SE said "it's in my Downloads" without giving a filename, use Glob to find the most
recent file matching `SE_Account_Consumption_*.pdf` in `~/Downloads`.

**Parse the following fields from each account row in the PDF:**

| Field | Where to find it |
|-------|-----------------|
| Account Name | First column of each section table |
| Expected Monthly Usage | "Expected Monthly Usage" column (the commit baseline) |
| Actual Monthly Spend (most recent month) | Last populated "Actual Monthly Spend" column |
| Prior Month Actual Spend | Second-to-last populated "Actual Monthly Spend" column |
| MoM Delta | "Delta rel. Previous Monthly Spend" for most recent month |
| L4M Usage vs Commit % | "Overall weighted L4M Usage Against Commit" column |
| Actual Usage vs Expected ($) | Rightmost "Actual Usage Against Expected Usage Dollars" column |
| Section | Under-Using Accounts / Positive Usage Accounts / ELAs |

**The PDF has 3 sections** — parse all three:
- **Under-Using Accounts**: L4M below 100% of commit
- **Positive Usage Accounts**: Actual spend exceeds commit (no commit, or over commit)
- **ELAs**: Enterprise License Agreements (flat monthly fee, 100% by definition)

**Include all accounts from the PDF** — the PDF IS the SE's holdover account list. No separate
cross-reference needed. Also include any accounts the SE flagged in Phase 0 Q4 as missing from the report.
Ignore rows with $0 across ALL months (placeholder/inactive rows with no spend ever).

If the PDF cannot be read or is not found:
```
⚠️  I couldn't find your Account Consumption PDF in ~/Downloads.
    Please export it from https://fivetran.looker.com/dashboards/6907:
    Gear icon → Download → PDF → expand all tables → fit to dashboard → save to Downloads.
    Then let me know the filename.
```

#### 1B. Search Gong for call activity signal (all portfolio accounts)

For each account in the SE's portfolio, run:
```
mcp__FivetranKnowledge__gongio: "<account name> call"  (n=2)
```
Use result count as an activity signal (active / light / quiet) for the portfolio slide.

#### 1C. Build portfolio summary table for Slide 2

For each account, extract all 4 months of spend from the PDF (Dec, Jan, Feb, Mar) plus the commit baseline:

| Account | Commit Baseline | Feb (FY Start) | Mar (Current) | FY Growth | L4M Sparkline | vs Commit | Activity |
|---------|----------------|----------------|---------------|-----------|---------------|-----------|----------|
| ...     | ...            | ...            | ...           | ...       | ...           | ...       | ...      |

**FY Growth** = % change from Feb (FY27 start) to most recent month.
- e.g. GardaWorld: Feb $12,222 → Mar $16,801 = **+37.5% since FY start**

**L4M Sparkline** = 4-bar mini chart using Dec/Jan/Feb/Mar spend values, scaled relative to each account's own max. Shows the shape of the trend (accelerating, flat, declining).

**vs Commit** = L4M Usage Against Commit % from PDF (show as colored badge: green ≥100%, yellow 75–99%, red <75%). ELA accounts always show "ELA — 100%".

**Feb = FY27 start** — always use Feb as the baseline for FY growth calculations, since FY27 began in February.

Source all spend numbers from the PDF. Never fabricate metrics.

---

### PHASE 2: Deep Research — 3 Focus Accounts

For each of the 3 manager-chosen accounts, run the following research in parallel:

#### 2A. Gong Calls (past 3 months of activities)
```
mcp__FivetranKnowledge__gongio: "<account name> 2026"
```
Extract:
- Key topics discussed in recent calls
- Activities completed (demos, workshops, EBRs, technical reviews)
- Named contacts (champion, economic buyer, technical contact)
- Any commitments made or next steps mentioned

#### 2B. Zendesk Support Tickets
```
mcp__FivetranKnowledge__zendesk_new: "<account name> support ticket"
```
Extract:
- Open ticket count and subjects
- Resolved tickets from past 3 months
- Any recurring issues or escalations
- Severity levels (P1/P2/P3)

#### 2C. Jira Enhancement Requests
```
mcp__FivetranKnowledge__jira: "<account name> enhancement feature request"
```
Extract:
- Open feature requests/enhancement tickets
- Priority levels
- Any tickets that are In Progress or recently resolved
- Product area (connector, platform, UI, etc.)

#### 2D. Salesforce Account Data
```
mcp__FivetranKnowledge__salesforce: "<account name> account opportunity"
```
Extract:
- Contract tier / ARR
- Current connectors in use
- Any open opportunities or upsell notes
- Account health indicators

After completing research for all 3 accounts, present a brief summary to the SE:

```
RESEARCH COMPLETE

For [Account 1]:
- Found X Gong calls in last 90 days
- Found X Zendesk tickets (Y open, Z resolved)
- Found X Jira enhancement tickets
- Salesforce data: [key findings]

[Repeat for Account 2 and Account 3]

Now I need a few things from you for each account that I can't pull from the tools.
Let's go one account at a time — I'll ask you specific questions for each.
```

---

### PHASE 3: SE Input — Strategic Context Per Account

**Interview one account at a time.** Do NOT present all questions as a form dump.
Ask conversationally, wait for a response, then move to the next account.

For each account, ask these questions in this order, as natural conversation:

---

#### Question sequence per account:

**Q1 — Present Gong summaries first, then ask to confirm/fill gaps:**

Before asking the SE anything, surface what you already found. Format it clearly:

```
Here's what I found in Gong for [ACCOUNT NAME]:

  📞 [Date] — "[Call title]"
     [2-3 sentence summary of key topics, decisions, next steps]

  📞 [Date] — "[Call title]"
     [2-3 sentence summary]

  [Repeat for each call found]

Does this capture the key activity? Anything missing, wrong, or worth adding
(other meetings, emails, on-sites, etc.)?
```

If Gong returned no calls or empty briefs, say:
```
I didn't find any Gong call records for [ACCOUNT NAME] this year.
What's happened with this account so far in FY27? Walk me through any key
meetings or conversations — even rough dates are fine.
```

The SE's response + the Gong summaries together become the "Completed Activities"
section on the slide. The deck should show the Gong call titles/dates as sourced items,
with SE additions noted separately. SEs can edit the slide text directly after generation.

**Q2 — Lunch & Learns (ask specifically, not as a checkbox):**
```
Have you run any Lunch & Learns or product sessions with [ACCOUNT NAME]?
If so, what was the topic and roughly when?

And of these features — which ones have you walked them through or at least
brought up in conversation? Just call out the ones that apply:
  · Activations
  · Run Cache
  · Data Lakes / Managed Data Lake
  · Hybrid Deployment
  · Connector SDK / Custom Connectors
  · dbt Transformations
  · AI/ML Connectors
  · ODI
```

**Q3 — Connectors in use:**
```
What data sources and connectors are they currently running?
(e.g., Salesforce → Snowflake, MySQL → BigQuery — whatever you know)
```

**Q4 — Expansion opportunities:**
```
Where do you see the best expansion opportunities with [ACCOUNT NAME]?
Think about: new business units, new use cases, additional connectors,
or tier upsell — whatever feels most realistic.
```

**Q5 — Planned activities and next steps:**
```
What are the key things you're planning to do with [ACCOUNT NAME] over
the next 3 months to move the account forward?
```

**Q6 — Overall strategy (ask last — synthesize from their answers):**
```
Last one: in 2-3 sentences, what's your headline strategy for this account
and what does winning look like by end of FY27?
```

---

After completing all 6 questions for Account 1, say:
```
Got it — moving on to [ACCOUNT 2 NAME]. Same questions...
```

Repeat for all 3 accounts. Then proceed to Phase 4.

**Important:** Use what you already found in Gong/Zendesk/Jira as context when asking.
For example: *"I saw in Gong that you discussed Workday connector pricing with Tyler —
is that still an active opportunity?"* This makes the interview feel informed, not generic.

---

### PHASE 4: Build the Deck

Once all data is collected, generate the Google Slides presentation using **Google Apps Script** (Method 1 below — no install needed). The Python method (Method 2) is available for users who prefer a local setup.

---

## METHOD 1: Google Apps Script (Recommended — No Install Needed)

No local installation or credentials required. Apps Script runs entirely in the browser.

### Script Generation

Generate a complete Google Apps Script (`.gs`) file. Always use a new versioned filename each time
(e.g. `qbr_deck_builder_v2.gs`). Never overwrite the previous version — the SE needs to paste a
fresh file so they know exactly which version they ran.

The canonical reference implementation is `qbr_deck_builder_v5.gs` (Chris Rudolph, Q2 FY27).
Always generate output matching that design. Below is the full script structure:

```javascript
/**
 * Fivetran SE QBR Deck Builder
 * SE: <SE_NAME> | Quarter: <QUARTER> | Generated: <DATE>
 */
function createQBRDeck() {

  // ── Brand Colors — MUST use 0-255 integers (not 0-1 floats) ─────────────
  // Using 0-1 floats causes ALL text to appear near-black on dark backgrounds.
  const PURPLE    = {r:61,  g:46,  b:156};  // #3D2E9C
  const PURPLE_DK = {r:42,  g:30,  b:122};  // #2A1E7A
  const LIME      = {r:200, g:229, b:0};    // #C8E500
  const NAVY      = {r:13,  g:27,  b:42};   // #0D1B2A
  const CYAN      = {r:0,   g:180, b:200};  // #00B4C8
  const WHITE     = {r:255, g:255, b:255};
  const CHARCOAL  = {r:26,  g:26,  b:46};   // #1A1A2E
  const MIDGRAY   = {r:139, g:156, b:180};  // #8B9CB4
  const NAVY_CARD = {r:20,  g:38,  b:58};   // slightly lighter navy for alternating rows
  const GREEN_BG  = {r:25,  g:135, b:84};   // badge for ≥100% commit
  const AMBER     = {r:200, g:140, b:20};   // badge for 75–99% commit
  const RED       = {r:220, g:53,  b:69};   // badge for <75% commit

  const W = 720, H = 405;
  const SE_NAME = "<SE_NAME>";
  const QUARTER = "<QUARTER>";
  const DATE    = "<DATE>";

  // ── Portfolio Data ────────────────────────────────────────────────────────
  // One array; `section` field controls which portfolio slide the row appears on:
  //   "positive" = on/above commit, or no-commit accounts with growing usage
  //   "ela"      = Enterprise License Agreement (flat fee; always 100%)
  //   "under"    = below commit — needs attention
  //   "pending"  = zero spend, not yet active in FY27 (pipeline / opportunity accounts)
  const PORTFOLIO = [
    {name:"<Account>", dec:<n>, jan:<n>, feb:<n>, mar:<n>, commit:<n>, vs_commit:<pct|null>, section:"positive"},
    {name:"<Account>", dec:<n>, jan:<n>, feb:<n>, mar:<n>, commit:<n>, vs_commit:100.0,      section:"ela"},
    {name:"<Account>", dec:<n>, jan:<n>, feb:<n>, mar:<n>, commit:<n>, vs_commit:<pct>,      section:"under"},
    {name:"<Account>", dec:0,   jan:0,   feb:0,   mar:0,   commit:0,   vs_commit:null,       section:"pending"},
  ];

  // ── Deep-Dive Accounts (3 manager-chosen accounts) ───────────────────────
  const ALL_FEATURES = ["Activations","Run Cache","Data Lakes","Hybrid Deployment",
                        "Connector SDK","dbt Transformations","AI/ML Connectors","ODI"];
  const ACCOUNTS = [
    {
      name: "<Account Name>",
      tier: "<ENTERPRISE | COMMERCIAL | ENTERPRISE  |  HVR>",
      dec:<n>, jan:<n>, feb:<n>, mar:<n>,
      commit:<n>,
      vs_commit_pct:<number|null>,   // L4M% from PDF; null if no commit baseline
      fy_growth_pct:<number>,        // ((mar - feb) / Math.max(feb,1)) * 100, 1 decimal
      strategy: "<2-4 sentences>",
      sources: ["Source → Destination"],
      whitespace: ["Opportunity 1", "Opportunity 2"],
      activities_completed: ["Date  —  Activity description"],
      activities_planned:   ["Timeframe  —  Planned activity"],
      lunches_and_learns:   [{date:"<date>", topic:"<topic>"}],  // [] if none
      features_positioned:  ["<feature name>"],  // subset of ALL_FEATURES
      support_tickets:    [{subject:"<subject>", status:"Open|In Progress|Resolved"}],  // [] if none
      jira_enhancements:  [{id:"<ID>", summary:"<summary>", status:"Open|In Progress|Closed"}]  // [] if none
    },
  ];

  // ═══════════════════════════════════════════════════════════════════════════
  // HELPERS (all nested inside createQBRDeck — this is the correct Apps Script pattern)
  // ═══════════════════════════════════════════════════════════════════════════

  function fill(shape, c) {
    shape.getFill().setSolidFill(c.r, c.g, c.b);
    shape.getBorder().setTransparent();
    return shape;
  }
  function rect(slide, l, t, w, h, c) {
    return fill(slide.insertShape(SlidesApp.ShapeType.RECTANGLE, l, t, w, h), c);
  }
  // txt() — always sets LEFT alignment by default (Google Slides defaults to CENTER,
  // which caused all non-flagged text to appear centered/shifted right in wide boxes)
  function txt(slide, str, l, t, w, h, o) {
    const shape = slide.insertShape(SlidesApp.ShapeType.RECTANGLE, l, t, w, h);
    shape.getFill().setTransparent();
    shape.getBorder().setTransparent();
    const tr = shape.getText();
    tr.setText(str);
    const ts = tr.getTextStyle();
    if (o.c)      ts.setForegroundColor(o.c.r, o.c.g, o.c.b);
    if (o.sz)     ts.setFontSize(o.sz);
    if (o.bold)   ts.setBold(true);
    if (o.italic) ts.setItalic(true);
    tr.getParagraphs().forEach(p => {
      const ps = p.getRange().getParagraphStyle();
      if (o.center)     ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.CENTER);
      else if (o.right) ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.END);
      else              ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.START);
    });
    if (o.vmid) shape.setContentAlignment(SlidesApp.ContentAlignment.MIDDLE);
    return shape;
  }
  function fmt(n) {
    if (!n || n === 0) return '$0';
    if (n >= 1000) return '$' + (n/1000).toFixed(1) + 'K';
    return '$' + n;
  }
  function clearSlide(slide) {
    slide.getPageElements().forEach(e => e.remove());
  }

  // ── Portfolio slide helpers ───────────────────────────────────────────────
  // 7-column layout: Name / Commit/Mo / Feb FY Start / Mar Current / FY Growth / L4M Trend / vs Commit
  const COL = {
    name:   {x:10,  w:158},
    commit: {x:170, w:72},
    feb:    {x:244, w:72},
    mar:    {x:318, w:80},
    growth: {x:400, w:66},
    spark:  {x:468, w:84},
    badge:  {x:554, w:152}
  };
  function portfolioHeaders(slide) {
    rect(slide, 0, 52, W, 18, CHARCOAL);
    [['ACCOUNT','name'],['COMMIT/MO','commit'],['FEB  FY START','feb'],
     ['MAR  CURRENT','mar'],['FY GROWTH','growth'],['L4M TREND','spark'],
     ['vs COMMIT','badge']].forEach(([h,k]) =>
      txt(slide, h, COL[k].x+2, 54, COL[k].w-2, 14, {c:CYAN, sz:6.5, bold:true}));
  }
  function portfolioRow(slide, a, i) {
    const ry = 72 + i*30;
    if (ry + 30 > H - 16) return false;
    rect(slide, 0, ry, W, 30, i%2===0 ? NAVY_CARD : NAVY);
    txt(slide, a.name,                       COL.name.x+3,   ry+3, COL.name.w-6,   24, {c:WHITE,   sz:9.5, bold:true, vmid:true});
    txt(slide, a.commit>0?fmt(a.commit):'—', COL.commit.x+2, ry+3, COL.commit.w-4, 24, {c:MIDGRAY, sz:9,   vmid:true});
    txt(slide, fmt(a.feb),                   COL.feb.x+2,    ry+3, COL.feb.w-4,    24, {c:WHITE,   sz:9,   vmid:true});
    txt(slide, fmt(a.mar),                   COL.mar.x+2,    ry+3, COL.mar.w-4,    24, {c:LIME,    sz:10,  bold:true, vmid:true});
    if (a.feb > 0) {
      const gp = ((a.mar-a.feb)/a.feb*100).toFixed(1);
      const gc = parseFloat(gp)>=0 ? {r:80,g:210,b:80} : RED;
      txt(slide, (parseFloat(gp)>=0?'▲ +':'▼ ')+gp+'%', COL.growth.x+2, ry+3, COL.growth.w-4, 24, {c:gc, sz:8.5, bold:true, vmid:true});
    } else {
      txt(slide, '—', COL.growth.x+2, ry+3, COL.growth.w-4, 24, {c:MIDGRAY, sz:9, vmid:true});
    }
    const sv=[a.dec,a.jan,a.feb,a.mar], maxSV=Math.max(...sv,1);
    const bW=14, bMaxH=20, bGap=4;
    sv.forEach((v,bi) => {
      const bH = Math.max(2, Math.round((v/maxSV)*bMaxH));
      rect(slide, COL.spark.x+bi*(bW+bGap), ry+30-4-bH, bW, bH, bi===3?LIME:bi===2?CYAN:{r:70,g:90,b:130});
    });
    if (a.section==='ela') {
      txt(slide, 'ELA', COL.badge.x, ry+3, COL.badge.w-2, 24, {c:CYAN, sz:9, bold:true, center:true, vmid:true});
    } else if (a.vs_commit!==null) {
      const bc2 = a.vs_commit>=100?GREEN_BG:a.vs_commit>=75?AMBER:RED;
      rect(slide, COL.badge.x+2, ry+6, COL.badge.w-8, 18, bc2);
      txt(slide, a.vs_commit.toFixed(1)+'%', COL.badge.x+2, ry+7, COL.badge.w-8, 16, {c:WHITE, sz:9, bold:true, center:true, vmid:true});
    } else {
      txt(slide, 'No commit', COL.badge.x, ry+3, COL.badge.w-2, 24, {c:MIDGRAY, sz:8, center:true, vmid:true});
    }
    return true;
  }
  // portfolioHeader sets navy background BEFORE clearing — must set background first,
  // then clear; otherwise the default white placeholder flashes behind the content.
  function portfolioHeader(slide, title, subtitle, accentColor) {
    slide.getBackground().setSolidFill(NAVY.r, NAVY.g, NAVY.b);
    clearSlide(slide);
    rect(slide, 0, 0, W, 50, PURPLE);
    rect(slide, 0, 48, W, 3, accentColor);  // colored accent stripe under header
    txt(slide, 'ACCOUNT PORTFOLIO  ·  '+QUARTER, 20, 6, 300, 13, {c:LIME, sz:7, bold:true});
    txt(slide, title, 20, 18, 420, 28, {c:WHITE, sz:17, bold:true, vmid:true});
    txt(slide, subtitle+'  ·  '+DATE, W-390, 22, 380, 20, {c:MIDGRAY, sz:8.5, right:true, vmid:true});
  }

  // ── CREATE PRESENTATION ──────────────────────────────────────────────────
  const pres = SlidesApp.create('QBR Deck — '+SE_NAME+' — '+QUARTER+' v<N>');
  const slides = pres.getSlides();

  // SLIDE 1: TITLE
  const s1 = slides[0];
  s1.getBackground().setSolidFill(PURPLE.r, PURPLE.g, PURPLE.b);
  clearSlide(s1);
  rect(s1, 0, 44, W, 3, LIME);
  rect(s1, 0, H-36, W, 36, PURPLE_DK);
  txt(s1, 'FIVETRAN SALES ENGINEERING  |  '+QUARTER, 20, 14, 560, 18, {c:LIME, sz:9, bold:true});
  txt(s1, SE_NAME, 20, 58, 640, 90, {c:WHITE, sz:44, bold:true, vmid:true});
  txt(s1, 'Quarterly Business Review  ·  '+DATE, 20, 162, 600, 30, {c:CYAN, sz:15, vmid:true});
  txt(s1, '≋  Fivetran  |  Sales Engineering', 20, H-30, 360, 22, {c:WHITE, sz:9, vmid:true});

  // SLIDE 2: Positive Growth & ELA
  const s2 = pres.appendSlide();
  portfolioHeader(s2, 'Positive Growth & ELA Accounts', 'On or above commit', LIME);
  portfolioHeaders(s2);
  [...PORTFOLIO.filter(a=>a.section==='positive'), ...PORTFOLIO.filter(a=>a.section==='ela')]
    .forEach((a,i) => portfolioRow(s2, a, i));
  txt(s2, 'Source: Account Consumption Dashboard  ·  fivetran.looker.com/dashboards/6907', 10, H-14, 640, 12, {c:MIDGRAY, sz:6.5});

  // SLIDE 3: Needs Attention (below commit)
  const s3 = pres.appendSlide();
  portfolioHeader(s3, 'Accounts Needing Attention', 'Below commit — growth opportunity', AMBER);
  portfolioHeaders(s3);
  PORTFOLIO.filter(a=>a.section==='under').forEach((a,i) => portfolioRow(s3, a, i));
  txt(s3, 'Source: Account Consumption Dashboard  ·  fivetran.looker.com/dashboards/6907', 10, H-14, 640, 12, {c:MIDGRAY, sz:6.5});

  // SLIDE 4: Not Yet Started (pipeline accounts)
  // Use a table format with "NOT STARTED" badge + suggested next step per account.
  // Generate a contextual suggested next step for each pending account based on name/industry.
  const s4 = pres.appendSlide();
  s4.getBackground().setSolidFill(NAVY.r, NAVY.g, NAVY.b);
  clearSlide(s4);
  rect(s4, 0, 0, W, 50, PURPLE);
  rect(s4, 0, 48, W, 3, MIDGRAY);
  txt(s4, 'ACCOUNT PORTFOLIO  ·  '+QUARTER, 20, 6, 300, 13, {c:LIME, sz:7, bold:true});
  txt(s4, 'Not Yet Started  —  Opportunity Pipeline', 20, 18, 560, 28, {c:WHITE, sz:17, bold:true, vmid:true});
  rect(s4, 0, 52, W, 18, CHARCOAL);
  txt(s4, 'ACCOUNT NAME',        12,  54, 220, 14, {c:CYAN, sz:6.5, bold:true});
  txt(s4, 'STATUS',              234, 54, 100, 14, {c:CYAN, sz:6.5, bold:true});
  txt(s4, 'SUGGESTED NEXT STEP', 336, 54, 370, 14, {c:CYAN, sz:6.5, bold:true});
  const pendingNotes = [/* one short contextual next step per pending account */];
  PORTFOLIO.filter(a=>a.section==='pending').forEach((a,i) => {
    const ry = 72 + i*28;
    if (ry+28 > H-14) return;
    rect(s4, 0, ry, W, 28, i%2===0?NAVY_CARD:NAVY);
    txt(s4, a.name, 12, ry+3, 218, 22, {c:WHITE, sz:9.5, bold:true, vmid:true});
    rect(s4, 234, ry+5, 96, 18, {r:50,g:60,b:80});
    txt(s4, 'NOT STARTED', 236, ry+6, 92, 16, {c:MIDGRAY, sz:6.5, bold:true, center:true, vmid:true});
    txt(s4, pendingNotes[i]||'', 336, ry+3, 372, 22, {c:MIDGRAY, sz:8, italic:true, vmid:true});
  });
  txt(s4, 'Source: Account Consumption Dashboard  ·  fivetran.looker.com/dashboards/6907', 10, H-14, 640, 12, {c:MIDGRAY, sz:6.5});

  // SLIDES 5–7: Deep Dive Accounts
  const topH=90, contentY=95, botBandY=335;
  const lX=8, lW=270, rX=282, rW=W-282-8;
  const L_STRAT=68, L_SRC=56, L_WS=106;
  const R_COMP=44, R_PLAN=56, R_LL=130;

  ACCOUNTS.forEach(acct => {
    const slide = pres.appendSlide();
    slide.getBackground().setSolidFill(NAVY.r, NAVY.g, NAVY.b);
    clearSlide(slide);

    // TOP BAND — purple, full width
    rect(slide, 0, 0, W, topH, PURPLE);
    txt(slide, acct.name, 6, 8, 280, 46, {c:WHITE, sz:22, bold:true, vmid:true});
    rect(slide, 14, 62, 130, 20, LIME);
    txt(slide, acct.tier, 16, 63, 126, 18, {c:{r:20,g:20,b:60}, sz:7.5, bold:true, center:true, vmid:true});

    // Spend trend bars (tX=340 avoids overlap with account name; cbY=70 keeps labels in purple band)
    const tX=340, bW=18, bMaxH=46, bGap=5, cbY=topH-20;
    const mv=[acct.dec,acct.jan,acct.feb,acct.mar], mL=['DEC','JAN','FEB','MAR'];
    const maxMV=Math.max(...mv,1);
    txt(slide, 'FY27 MONTHLY SPEND', tX, 4, 90, 12, {c:CYAN, sz:7, bold:true});
    mv.forEach((v,i) => {
      const bH = Math.max(3, Math.round((v/maxMV)*bMaxH));
      const bX = tX + i*(bW+bGap);
      // DEC/JAN = dark steel blue; FEB = CYAN (FY start); MAR = LIME (current)
      rect(slide, bX, cbY-bH, bW, bH, i===3?LIME:i===2?CYAN:{r:70,g:90,b:140});
      // Month label: 32pt wide box, sz:6, centered — prevents wrapping at narrow widths
      txt(slide, mL[i], bX-7, cbY+1, bW+14, 12, {c:i===2?CYAN:MIDGRAY, sz:6, center:true});
    });
    // NOTE: No FEB "FY START" tick mark rect — it creates a second bar merged with FEB (visual bug)

    // Current spend block (nX = tX + 4 bar slots + 12 gap)
    const nX = tX + 4*(bW+bGap) + 12;
    txt(slide, 'CURRENT SPEND', nX, 4, 150, 12, {c:CYAN, sz:7, bold:true});
    txt(slide, fmt(acct.mar), nX, 14, 150, 38, {c:LIME, sz:20, bold:true, vmid:true});
    const gp = acct.fy_growth_pct;
    txt(slide, (gp>=0?'▲ +':'▼ ')+gp+'% since Feb', nX, 54, 180, 14, {c:gp>=0?{r:80,g:210,b:80}:RED, sz:8, bold:true, vmid:true});
    if (acct.vs_commit_pct!==null) {
      const bC = acct.vs_commit_pct>=100?GREEN_BG:acct.vs_commit_pct>=75?AMBER:RED;
      rect(slide, nX, 70, 130, 16, bC);
      txt(slide, 'vs commit: '+acct.vs_commit_pct+'%', nX+2, 71, 126, 14, {c:WHITE, sz:7.5, bold:true, center:true, vmid:true});
    }

    // CONTENT CARDS
    rect(slide, lX, contentY,                      lW, L_STRAT, PURPLE_DK);
    rect(slide, lX, contentY+L_STRAT+5,            lW, L_SRC,   NAVY_CARD);
    rect(slide, lX, contentY+L_STRAT+L_SRC+10,     lW, L_WS,    NAVY_CARD);
    rect(slide, rX, contentY,                      rW, R_COMP,  NAVY_CARD);
    rect(slide, rX, contentY+R_COMP+5,             rW, R_PLAN,  NAVY_CARD);
    rect(slide, rX, contentY+R_COMP+R_PLAN+10,     rW, R_LL,    PURPLE_DK);

    txt(slide, 'ACCOUNT STRATEGY', lX+6, contentY+4, lW-12, 11, {c:LIME, sz:7, bold:true});
    txt(slide, acct.strategy, lX+6, contentY+16, lW-12, L_STRAT-20, {c:WHITE, sz:8});

    const sY = contentY+L_STRAT+5;
    txt(slide, 'ACTIVE CONNECTORS', lX+6, sY+4, lW-12, 11, {c:CYAN, sz:7, bold:true});
    acct.sources.forEach((s,i) => {
      const iy=sY+16+i*12; if (iy+11>sY+L_SRC) return;  // bounds check
      txt(slide, '→  '+s, lX+6, iy, lW-12, 11, {c:WHITE, sz:7.5});
    });

    const wY = contentY+L_STRAT+L_SRC+10;
    txt(slide, 'EXPANSION OPPORTUNITIES', lX+6, wY+4, lW-12, 11, {c:LIME, sz:7, bold:true});
    acct.whitespace.forEach((ws,i) => {
      const iy=wY+16+i*13; if (iy+12>wY+L_WS) return;  // bounds check
      txt(slide, '◆  '+ws, lX+6, iy, lW-12, 12, {c:WHITE, sz:7.5});  // ◆ diamond bullet
    });

    txt(slide, 'COMPLETED ACTIVITIES', rX+6, contentY+4, rW-12, 11, {c:CYAN, sz:7, bold:true});
    acct.activities_completed.forEach((a,i) => {
      const iy=contentY+16+i*13; if (iy+12>contentY+R_COMP) return;
      txt(slide, '●  '+a, rX+6, iy, rW-12, 12, {c:WHITE, sz:7.5});
    });

    const pY = contentY+R_COMP+5;
    txt(slide, 'PLANNED ACTIVITIES', rX+6, pY+4, rW-12, 11, {c:LIME, sz:7, bold:true});
    acct.activities_planned.forEach((a,i) => {
      const iy=pY+16+i*13; if (iy+12>pY+R_PLAN) return;
      txt(slide, '→  '+a, rX+6, iy, rW-12, 12, {c:WHITE, sz:7.5});
    });

    // L&L Tracker + Feature Positioning Checklist (combined card)
    const llY = contentY+R_COMP+R_PLAN+10;
    txt(slide, 'LUNCH & LEARNS  ·  FEATURE POSITIONING', rX+6, llY+4, rW-12, 11, {c:LIME, sz:7, bold:true});
    let llCur = llY+16;
    if (acct.lunches_and_learns.length===0) {
      txt(slide, 'No L&Ls yet', rX+6, llCur, rW-12, 11, {c:MIDGRAY, sz:7.5, italic:true});
    } else {
      acct.lunches_and_learns.forEach((ll,i) => {
        const iy=llCur+i*12; if (iy+11>llY+R_LL) return;
        txt(slide, '📅  '+ll.date+'  —  '+ll.topic, rX+6, iy, rW-12, 11, {c:WHITE, sz:7.5});
      });
    }
    llCur += Math.max(1, acct.lunches_and_learns.length)*12 + 6;
    if (llCur+11 <= llY+R_LL)
      txt(slide, 'FEATURES POSITIONED:', rX+6, llCur, rW-12, 11, {c:CYAN, sz:7, bold:true});
    llCur += 12;
    // 2-column feature grid: ✅ for positioned (LIME), ☐ for not yet positioned (MIDGRAY)
    ALL_FEATURES.forEach((f,i) => {
      const col2=i%2, row2=Math.floor(i/2);
      const fy=llCur+row2*13; if (fy+12>llY+R_LL) return;
      const pos=acct.features_positioned.includes(f);
      txt(slide, (pos?'✅  ':'☐   ')+f, rX+6+col2*(rW/2-2), fy, rW/2-6, 12, {c:pos?LIME:MIDGRAY, sz:7.5});
    });

    // BOTTOM BAND — CHARCOAL background + LIME top stripe
    rect(slide, 0, botBandY, W, H-botBandY, CHARCOAL);
    rect(slide, 0, botBandY, W, 2, LIME);  // LIME top stripe (visual anchor)
    rect(slide, W/2, botBandY+4, 1, H-botBandY-8, {r:55,g:65,b:85});  // center divider

    const hW = W/2 - 12;

    // Jira — left half
    txt(slide, 'ENHANCEMENT REQUESTS  (Jira)', 10, botBandY+4, hW, 11, {c:CYAN, sz:7, bold:true});
    if (acct.jira_enhancements.length===0) {
      txt(slide, 'No open enhancement requests', 10, botBandY+17, hW, 11, {c:MIDGRAY, sz:8, italic:true});
    } else {
      acct.jira_enhancements.forEach((j,i) => {
        const iy=botBandY+17+i*18; if (iy+16>H) return;
        const sc=j.status==='Open'?RED:j.status==='In Progress'?AMBER:{r:80,g:190,b:80};
        rect(slide, 10, iy+1, 2, 14, sc);          // left-border color indicator
        txt(slide, '['+j.id+']  '+j.summary, 16, iy, hW-54, 14, {c:WHITE, sz:8, vmid:true});
        rect(slide, hW-42, iy+2, 46, 12, sc);       // status pill
        txt(slide, j.status, hW-40, iy+3, 42, 10, {c:WHITE, sz:6, bold:true, center:true, vmid:true});
      });
    }

    // Zendesk — right half (show open/resolved summary first, then individual tickets)
    txt(slide, 'SUPPORT TICKET HISTORY  (Zendesk)', W/2+8, botBandY+4, hW, 11, {c:CYAN, sz:7, bold:true});
    const openCount = acct.support_tickets.filter(t=>t.status==='Open').length;
    const resolvedCount = acct.support_tickets.filter(t=>t.status==='Resolved').length;
    const sumStr = acct.support_tickets.length===0
      ? 'No tickets on record'
      : openCount>0
        ? openCount+' open  ·  '+resolvedCount+' resolved'
        : 'All resolved  ('+resolvedCount+' ticket'+(resolvedCount!==1?'s':'')+')';
    txt(slide, sumStr, W/2+8, botBandY+17, hW, 11,
        {c:acct.support_tickets.length===0?MIDGRAY:openCount>0?RED:{r:80,g:200,b:80}, sz:7.5, bold:true});
    acct.support_tickets.slice(0,3).forEach((tk,i) => {
      const iy=botBandY+30+i*18; if (iy+14>H) return;
      const sc=tk.status==='Open'?RED:tk.status==='In Progress'?AMBER:{r:80,g:190,b:80};
      rect(slide, W/2+8, iy+1, 2, 12, sc);
      txt(slide, tk.subject, W/2+14, iy, W-W/2-14-58, 14, {c:WHITE, sz:7.5, vmid:true});
      rect(slide, W-52, iy+2, 48, 12, sc);
      txt(slide, tk.status, W-50, iy+3, 44, 10, {c:WHITE, sz:6, bold:true, center:true, vmid:true});
    });
  });

  const url = 'https://docs.google.com/presentation/d/'+pres.getId()+'/edit';
  Logger.log('✅  Deck created: '+url);
}
```

---

### Apps Script Instructions (give these to the SE)

```
APPS SCRIPT SETUP — takes ~2 minutes

1. Go to https://script.google.com
2. Click "New project"
3. Delete all default code and paste the generated script
4. Click Save (Cmd/Ctrl+S) — name the project anything
5. Click Run → createQBRDeck
6. Authorize when prompted (Google will ask for Drive/Slides permissions)
7. Go to View → Logs to find your new deck URL
```

### Apps Script Generation Rules

When generating the `.gs` file, follow these technical requirements exactly.
Violations caused persistent layout bugs during development:

**File naming:** Always use a new versioned filename each time (e.g. `qbr_deck_builder_v2.gs`).
Never overwrite a previous version — the SE needs to paste a fresh file so they know
exactly which version they're running.

**Slide dimensions:** Google Slides default = **W=720pt × H=405pt** (10" × 5.625").
Do NOT use 960×540 or any other dimensions. All coordinates must fit within 720×405.

**Color values — CRITICAL:** ALL color values MUST use **0–255 integers** (not 0–1 floats).
This applies to both `setSolidFill(r,g,b)` AND `setForegroundColor(r,g,b)`.
Using 0–1 floats causes ALL text to render near-black — invisible on dark backgrounds.
```javascript
// ✅ CORRECT — text renders in proper colors
const PURPLE = {r:61, g:46, b:156};
const LIME   = {r:200, g:229, b:0};
// ❌ WRONG — text will be invisible (near-black on dark backgrounds)
const PURPLE = {r:0.239, g:0.180, b:0.612};
```

**Text alignment — CRITICAL:** Google Slides RECTANGLE shapes default to CENTER paragraph
alignment. All `txt()` calls must explicitly set `SlidesApp.ParagraphAlignment.START`
unless `center` or `right` is intentionally requested. Failing to do this makes all
left-aligned text (account names, strategy, activities) appear centered in its box —
visually appearing far to the right.

```javascript
tr.getParagraphs().forEach(p => {
  const ps = p.getRange().getParagraphStyle();
  if (o.center)     ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.CENTER);
  else if (o.right) ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.END);
  else              ps.setParagraphAlignment(SlidesApp.ParagraphAlignment.START);
});
```

**Shape types:** Use `insertShape(SlidesApp.ShapeType.RECTANGLE)` for all text boxes.
Do NOT use `insertTextBox()` — text boxes auto-expand beyond their specified height
and overflow onto adjacent elements.

**Clearing slides:** Use `getPageElements().forEach(e => e.remove())` to clear appended
slides. `getPlaceholders()` does not remove all default elements and leaves white boxes.

**Portfolio layout:** Generate **3 portfolio slides**, not 1:
- Slide 2: Positive Growth & ELA accounts (green accent)
- Slide 3: Accounts Needing Attention / below commit (amber accent)
- Slide 4: Not Yet Started / opportunity pipeline (gray accent)

**Bar chart — spend trend:**
- Bars: DEC/JAN = dark blue, FEB = CYAN (FY start baseline), MAR = LIME (current)
- Month labels: use 32pt wide boxes at sz:6 with `center:true` to avoid wrapping
  (narrow boxes + default CENTER alignment caused "DE\nC" wrapping at sz:7 in 26pt box)
- Do NOT include a separate "FY START" tick mark rect alongside the FEB bar —
  it renders as a second full-height bar merged with FEB, looking like a bug
- Do NOT put dollar amounts above individual bars — they overlap each other and
  collide with the "FY27 MONTHLY SPEND" title text
- Chart x-start (tX): position at ~340pt so chart section and "CURRENT SPEND" section
  don't overlap horizontally (both were previously at y=4 within the top band)

**Feature positioning checklist** (8 features, 2-column grid):
- Activations, Run Cache, Data Lakes, Hybrid Deployment,
  Connector SDK, dbt Transformations, AI/ML Connectors, ODI
  (NOT "Runtime Cache" or "Platform API")

**Status badge pills** (Jira/Zendesk bottom band):
- Make badge rects at least 46pt wide — narrower boxes cause "Resolved" to wrap
  even at sz:6 due to Google Slides internal shape padding

---

## Slide Content Completeness Rules

**ALWAYS include on every deep-dive slide:**
- [ ] Account name, tier, and current MAR
- [ ] Account strategy (3-4 sentences max)
- [ ] At least 2 sources/connectors listed
- [ ] White space opportunities (minimum 2)
- [ ] At least 1 completed activity in past 3 months (from Gong or SE input)
- [ ] At least 1 planned activity
- [ ] L&L section with feature checklist (mark positioned vs. not)
- [ ] Enhancement needs section (show "None identified" if no Jira tickets found)
- [ ] Support tickets section (show "No open tickets" if Zendesk returns none)

**NEVER:**
- Fabricate MAR numbers, ticket IDs, or dates not provided by SE or MCP tools
- Skip the L&L positioning checklist — always include all 8 features
- Use colors outside the Fivetran brand palette

---

## Fivetran Brand Reference

### Colors
| Role | Hex | Use |
|------|-----|-----|
| Primary Purple | `#3D2E9C` | Slide backgrounds, headers, key cards |
| Dark Purple | `#2A1E7A` | Strategy card backgrounds |
| Lime Green | `#C8E500` | Accent, callouts, ✅ positioned features, labels |
| Dark Navy | `#0D1B2A` | Main slide background |
| Cyan/Teal | `#00B4C8` | Section labels, subtitles, attribution |
| White | `#FFFFFF` | Body text on dark backgrounds |
| Charcoal | `#1A1A2E` | Bottom band, footer |
| Mid-gray | `#8B9CB4` | Subheadings, secondary text |

### Typography
- **Headlines**: Calibri Bold or Inter, 28–54pt, white
- **Section labels**: All-caps, 9–11pt, lime or cyan
- **Body text**: 10–13pt, white or light gray
- **Metrics/numbers**: Bold, 18–28pt, lime green
- **Ticket/ID labels**: Monospaced feel, 9pt

### Layout Principles
- Always dark background (NAVY or PURPLE) — never default white slides
- Use rounded rectangles (cornerRadius 6–8pt) for all content cards
- Thin separator lines in lime or cyan between sections
- Consistent 0.15" internal padding in all cards

---

## After Generation

Once the script runs successfully:

1. Print the Google Slides URL
2. Confirm number of slides created
3. Remind the SE:

```
YOUR QBR DECK IS READY

📊 View your deck: [GOOGLE SLIDES URL]

Before your review, verify:
□ Looker screenshot or chart exported and inserted on Slide 2
  (Dashboard: https://fivetran.looker.com/dashboards/6907)
□ Account logos added to each deep-dive slide header (optional)
□ Any sensitive ticket content reviewed before sharing
□ Slide notes reviewed — they contain speaker guidance for each section

Deck contains:
- Slide 1: Title
- Slide 2: Positive Growth & ELA accounts
- Slide 3: Accounts Needing Attention (below commit)
- Slide 4: Not Yet Started — opportunity pipeline
- Slides 5-7: Deep dives — {Account1}, {Account2}, {Account3}
```

---

## Data Source Notes for Skill Users

| Data | Source | How collected |
|------|--------|---------------|
| Usage / MAR (L4M spend + commit) | Looker Account Consumption PDF | SE exports PDF from dashboard 6907 (gear → Download → PDF, expand all rows); skill reads with Read tool |
| Account calls & activities | FivetranKnowledge Gong MCP | Auto-searched by this skill |
| Support tickets | FivetranKnowledge Zendesk MCP | Auto-searched by this skill |
| Enhancement requests | FivetranKnowledge Jira MCP | Auto-searched by this skill |
| Account/contract info | FivetranKnowledge Salesforce MCP | Auto-searched by this skill |
| Account strategy | SE direct input | Collected in Phase 3 |
| White space | SE direct input | Collected in Phase 3 |
| L&L history | SE direct input | Collected in Phase 3 |
| Planned activities | SE direct input | Collected in Phase 3 |

---

## Error Handling

| Situation | Action |
|-----------|--------|
| FivetranKnowledge MCP not authenticated | Prompt SE to authenticate: run `mcp__FivetranKnowledge__authenticate` |
| No Gong calls found for account | Note "No recent Gong calls found" — ask SE to describe completed activities manually |
| No Zendesk tickets found | Show "No open support tickets" in slide — do not fabricate |
| No Jira tickets found | Show "No enhancement requests on file" — do not fabricate |
| Google credentials not found | Walk SE through one-time setup OR offer Apps Script method |
| SE cannot access Looker dashboard | Ask SE to describe metrics verbally — note "Metrics provided by SE" on slide |
| Account not in MCP systems | Proceed with SE-provided context only — flag that no automated data was found |

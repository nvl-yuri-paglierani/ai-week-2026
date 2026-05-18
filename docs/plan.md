# AI Week 2026 — Conference Companion PWA

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build two installable PWAs (Yuri + Marco) hosted on GitHub Pages, each with a time-grid view of conference talks, tap-to-detail with speaker context and links, auto-saving notes in localStorage, and a Markdown export.

**Architecture:** Two self-contained HTML files (`yuri/index.html`, `marco/index.html`) with all CSS/JS/data inline. A service worker per app caches everything offline after first load. No build step, no runtime dependencies.

**Tech Stack:** Vanilla HTML/CSS/JS, Web Storage API, Service Worker API, GitHub Pages, `gh` CLI

**Spec:** `docs/superpowers/specs/2026-05-18-ai-week-companion-design.md` (in the Knowledge Base repo)

**Local repo path:** `/mnt/c/Users/yuri.paglierani/OneDrive - NOVALIA SRL/Desktop/Knowledge Base/Events/Conferences/2026_AI-Week/ai-week-2026/`

**GitHub repo:** `https://github.com/nvl-yuri-paglierani/ai-week-2026`

**Live URLs (once deployed):**
- Yuri: `https://nvl-yuri-paglierani.github.io/ai-week-2026/yuri/`
- Marco: `https://nvl-yuri-paglierani.github.io/ai-week-2026/marco/`

---

## Progress (aggiornato 2026-05-18)

| Task | Status | Note |
|------|--------|------|
| Task 1: Repo + Pages workflow | ✅ DONE | Pages abilitato via API; commit `7d0e69a` |
| Task 2: Yuri app shell | ✅ DONE | commit `d54c5e4`; spec review ✅ |
| Task 3: Yuri Day 1 data | ✅ DONE | commit `b789e3f`; 17 talks |
| Task 4: Yuri Day 2 data | ✅ DONE | commit `8809dbc`; 23 talks |
| Task 5: Speaker links Yuri | ✅ DONE | commit `7ef5f2d`; tutti i speaker |
| Task 6: Marco app shell | ✅ DONE | commit `571e452`; blue theme |
| Task 7: Marco Day 1 data | ✅ DONE | commit `a7ec6ac`; 19 talks |
| Task 8: Marco Day 2 data | ✅ DONE | commit `88c77bb`; 21 talks |
| Task 9: Speaker links Marco | ✅ DONE | commit `accfcf9`; tutti i speaker |
| Task 10: Service workers + manifests | ✅ DONE | commit `a090849` |
| Task 11: Final push + verify | ✅ DONE | push `accfcf9`; Pages deploy ✅ |

---

**Source schedules (read-only, do not modify):**
- `Events/Conferences/2026_AI-Week/Day-01/scaletta-yuri.md`
- `Events/Conferences/2026_AI-Week/Day-01/scaletta-marco.md`
- `Events/Conferences/2026_AI-Week/Day-02/scaletta-yuri.md`
- `Events/Conferences/2026_AI-Week/Day-02/scaletta-marco.md`

---

## Task 1: Create repo + GitHub Pages workflow

**Files:**
- Create: `ai-week-2026/README.md`
- Create: `ai-week-2026/.github/workflows/pages.yml`
- Create (empty): `ai-week-2026/yuri/index.html`, `ai-week-2026/yuri/manifest.json`, `ai-week-2026/yuri/sw.js`
- Create (empty): `ai-week-2026/marco/index.html`, `ai-week-2026/marco/manifest.json`, `ai-week-2026/marco/sw.js`

- [ ] **Step 1: Create repo and clone**

```bash
gh repo create nvl-yuri-paglierani/ai-week-2026 \
  --public \
  --description "AI Week 2026 conference companion PWA" \
  --clone
cd ai-week-2026
```

- [ ] **Step 2: Create folder structure**

```bash
mkdir -p yuri marco .github/workflows
touch yuri/index.html yuri/manifest.json yuri/sw.js
touch marco/index.html marco/manifest.json marco/sw.js
```

- [ ] **Step 3: Write README**

Write to `README.md`:
```markdown
# AI Week 2026 — Conference Companion

PWA conference note-taking companion for AI Week 2026 (19–20 Maggio 2026).

- **Yuri:** https://nvl-yuri-paglierani.github.io/ai-week-2026/yuri/
- **Marco:** https://nvl-yuri-paglierani.github.io/ai-week-2026/marco/

Open the URL on your phone → browser will offer "Add to Home Screen".
```

- [ ] **Step 4: Write GitHub Pages workflow**

Write to `.github/workflows/pages.yml`:
```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - id: deployment
        uses: actions/deploy-pages@v4
```

- [ ] **Step 5: Enable Pages in repo settings via gh CLI**

```bash
gh api repos/nvl-yuri-paglierani/ai-week-2026 \
  --method PATCH \
  -f has_pages=true 2>/dev/null || true
```

- [ ] **Step 6: Initial commit and push**

```bash
git add .
git commit -m "chore: init repo structure and GitHub Pages workflow"
git push -u origin main
```

- [ ] **Step 7: Verify workflow triggered**

```bash
gh run list --repo nvl-yuri-paglierani/ai-week-2026 --limit 3
```

Expected: one run listed for the Pages deploy job (may still be in_progress).

---

## Task 2: Build Yuri app shell

**Files:**
- Write: `yuri/index.html` — complete app with empty `TALKS = { d1: [], d2: [] }`

The data arrays (`d1`, `d2`) are left empty here and filled in Tasks 3 and 4.

- [ ] **Step 1: Write `yuri/index.html`**

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="AI Week · Yuri">
  <meta name="theme-color" content="#6366f1">
  <title>AI Week 2026 · Yuri</title>
  <link rel="manifest" href="manifest.json">
  <style>
    *{box-sizing:border-box;margin:0;padding:0}
    body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f8fafc;color:#1e293b}
    #app{max-width:480px;margin:0 auto;min-height:100vh}

    /* ── HEADER ── */
    .app-header{background:#6366f1;color:white;padding:16px;position:sticky;top:0;z-index:100}
    .app-header h1{font-size:18px;font-weight:700}
    .app-header .sub{font-size:12px;opacity:.8;margin-top:2px}
    .day-tabs{display:flex;gap:8px;margin-top:12px}
    .day-tab{flex:1;padding:9px;border:none;border-radius:8px;font-size:13px;font-weight:600;cursor:pointer;background:rgba(255,255,255,.2);color:white;transition:background .15s}
    .day-tab.active{background:white;color:#6366f1}

    /* ── GRID ── */
    .grid-wrap{padding:12px 12px 88px}
    .time-row{display:flex;gap:8px;margin-bottom:8px;align-items:flex-start}
    .time-lbl{width:42px;min-width:42px;font-size:11px;color:#64748b;font-weight:600;padding-top:11px}
    .talks-group{flex:1;display:flex;gap:6px}

    /* ── CARDS ── */
    .card{flex:1;background:white;border-radius:10px;padding:10px 12px;cursor:pointer;border:1.5px solid #e2e8f0;-webkit-tap-highlight-color:transparent}
    .card:active{transform:scale(.98)}
    .card.keynote{border-color:#f59e0b;background:#fffbeb}
    .card.noted{border-left:3px solid #6366f1}
    .card.past{opacity:.45}
    .card-badges{display:flex;gap:4px;flex-wrap:wrap;margin-bottom:5px}
    .badge{font-size:10px;padding:2px 7px;border-radius:10px;font-weight:600}
    .b-kn{background:#fef3c7;color:#92400e}
    .b-cf{background:#fee2e2;color:#dc2626}
    .b-sh{background:#dbeafe;color:#1d4ed8}
    .card-title{font-size:13px;font-weight:600;line-height:1.3;margin-bottom:3px}
    .card-spk{font-size:11px;color:#64748b}
    .card-sala{font-size:10px;color:#94a3b8;margin-top:2px}

    /* ── DOWNLOAD BAR ── */
    .dl-bar{position:fixed;bottom:0;left:0;right:0;z-index:100;padding:12px 16px;background:white;border-top:1px solid #e2e8f0}
    .btn-dl{width:100%;max-width:480px;display:block;margin:0 auto;padding:13px;background:#6366f1;color:white;border:none;border-radius:10px;font-size:14px;font-weight:600;cursor:pointer}
    .btn-dl:active{background:#4f46e5}

    /* ── DETAIL ── */
    #view-detail{display:none;background:#f8fafc;min-height:100vh}
    .det-header{background:#6366f1;color:white;padding:14px 16px;position:sticky;top:0;z-index:100;display:flex;align-items:center;gap:10px}
    .btn-back{background:rgba(255,255,255,.2);border:none;color:white;padding:8px 14px;border-radius:8px;font-size:13px;cursor:pointer;font-weight:600;white-space:nowrap}
    .det-body{padding:16px 16px 48px}
    .det-title{font-size:18px;font-weight:700;line-height:1.3;margin:8px 0 4px}
    .det-meta{font-size:13px;color:#64748b;margin-bottom:2px}
    .det-section{margin-top:20px}
    .det-section h3{font-size:11px;font-weight:700;color:#94a3b8;text-transform:uppercase;letter-spacing:.06em;margin-bottom:8px}
    .det-section p{font-size:14px;line-height:1.6;color:#374151}
    .conflict-box{background:#fff7ed;border:1px solid #fed7aa;border-radius:8px;padding:10px 12px;margin-top:12px;font-size:13px;color:#9a3412;line-height:1.5}
    .shared-box{background:#eff6ff;border:1px solid #bfdbfe;border-radius:8px;padding:10px 12px;margin-top:10px;font-size:13px;color:#1e40af}
    .links-row{display:flex;flex-wrap:wrap;gap:8px}
    .lchip{display:inline-block;background:#ede9fe;color:#5b21b6;padding:7px 14px;border-radius:20px;font-size:13px;text-decoration:none;font-weight:500}
    .lchip:active{background:#ddd6fe}
    .lchip.na{background:#f1f5f9;color:#94a3b8;pointer-events:none}
    textarea{width:100%;min-height:160px;border:1.5px solid #e2e8f0;border-radius:10px;padding:12px;font-size:15px;font-family:inherit;line-height:1.5;resize:vertical;color:#1e293b;background:white}
    textarea:focus{outline:none;border-color:#6366f1}
    .note-hint{font-size:11px;color:#22c55e;margin-top:4px;min-height:16px}
  </style>
</head>
<body>
<div id="app">

  <!-- GRID VIEW -->
  <div id="view-grid">
    <div class="app-header">
      <h1>AI Week · Yuri</h1>
      <div class="sub">19–20 Maggio 2026</div>
      <div class="day-tabs">
        <button class="day-tab active" id="tab-1" onclick="switchDay(1)">Day 1 · 19 Mag</button>
        <button class="day-tab"        id="tab-2" onclick="switchDay(2)">Day 2 · 20 Mag</button>
      </div>
    </div>
    <div id="grid-container" class="grid-wrap"></div>
    <div class="dl-bar">
      <button class="btn-dl" onclick="downloadNotes()">⬇ Download Note</button>
    </div>
  </div>

  <!-- DETAIL VIEW -->
  <div id="view-detail">
    <div class="det-header">
      <button class="btn-back" id="btn-back" onclick="showGrid()">← Day 1</button>
    </div>
    <div id="det-body" class="det-body"></div>
  </div>

</div>
<script>
// ── DATA (filled in Tasks 3 & 4) ──────────────────────────────
const TALKS = { d1: [], d2: [] };

// ── STATE ─────────────────────────────────────────────────────
let currentDay = 1;
const PERSON   = 'yuri';
const DATES    = { 1: '2026-05-19', 2: '2026-05-20' };

// ── GRID ──────────────────────────────────────────────────────
function switchDay(d) {
  currentDay = d;
  document.getElementById('tab-1').classList.toggle('active', d === 1);
  document.getElementById('tab-2').classList.toggle('active', d === 2);
  renderGrid();
}

function renderGrid() {
  const talks = TALKS['d' + currentDay];
  const now   = new Date();
  const today = now.toISOString().slice(0, 10);
  const evDate = DATES[currentDay];

  // Group by start time
  const byTime = {};
  talks.forEach(t => { (byTime[t.time] = byTime[t.time] || []).push(t); });
  const times = Object.keys(byTime).sort();

  const html = times.map(time => {
    const group  = byTime[time];
    const isPast = today === evDate
      ? now > parseLocalTime(evDate, time)
      : today > evDate;
    return `<div class="time-row">
      <div class="time-lbl">${time}</div>
      <div class="talks-group">${group.map(t => cardHtml(t, isPast)).join('')}</div>
    </div>`;
  }).join('');

  document.getElementById('grid-container').innerHTML = html;
}

function parseLocalTime(dateStr, timeStr) {
  const [h, m] = timeStr.split(':').map(Number);
  const d = new Date(dateStr); d.setHours(h, m, 0, 0); return d;
}

function cardHtml(t, isPast) {
  const noted = loadNote(t.id).trim() !== '';
  const cls   = ['card', t.keynote ? 'keynote' : '', noted ? 'noted' : '', isPast ? 'past' : ''].filter(Boolean).join(' ');
  const badges = [
    t.keynote ? '<span class="badge b-kn">⭐ keynote</span>' : '',
    t.conflict ? '<span class="badge b-cf">⚡ conflitto</span>' : '',
    t.shared   ? '<span class="badge b-sh">👥 condiviso</span>' : '',
  ].filter(Boolean).join('');
  return `<div class="${cls}" onclick="showDetail('${t.id}')">
    ${badges ? `<div class="card-badges">${badges}</div>` : ''}
    <div class="card-title">${t.title}</div>
    <div class="card-spk">${t.speaker}${t.org ? ' · ' + t.org : ''}</div>
    <div class="card-sala">${t.sala} · ${t.time}–${t.timeEnd}</div>
  </div>`;
}

// ── DETAIL ────────────────────────────────────────────────────
function showDetail(id) {
  const t = findTalk(id);
  if (!t) return;

  document.getElementById('btn-back').textContent = '← Day ' + currentDay;

  const linksHtml = t.links && t.links.length
    ? t.links.map(l => l.url
        ? `<a class="lchip" href="${l.url}" target="_blank" rel="noopener">${l.label}</a>`
        : `<span class="lchip na">${l.label}</span>`
      ).join('')
    : '<span class="lchip na">Nessun link disponibile</span>';

  document.getElementById('det-body').innerHTML = `
    <div class="card-badges">
      ${t.keynote  ? '<span class="badge b-kn">⭐ KEYNOTE</span>' : ''}
      ${t.conflict ? '<span class="badge b-cf">⚡ CONFLITTO</span>' : ''}
      ${t.shared   ? '<span class="badge b-sh">👥 CONDIVISO CON MARCO</span>' : ''}
    </div>
    <div class="det-title">${t.title}</div>
    <div class="det-meta">${t.speaker}${t.org ? ' · ' + t.org : ''}</div>
    <div class="det-meta">${t.time}–${t.timeEnd} · ${t.sala}</div>

    <div class="det-section">
      <h3>Perché</h3>
      <p>${t.perche}</p>
    </div>

    ${t.conflict ? `<div class="conflict-box">⚡ <strong>Conflitto:</strong> ${t.conflict}</div>` : ''}
    ${t.shared   ? `<div class="shared-box">👥 Talk condiviso con Marco — stessa sala, stesso orario.</div>` : ''}

    <div class="det-section">
      <h3>Speaker</h3>
      <p>${t.speaker_context || '<em style="color:#94a3b8">Info speaker non disponibile</em>'}</p>
    </div>

    <div class="det-section">
      <h3>Links</h3>
      <div class="links-row">${linksHtml}</div>
    </div>

    <div class="det-section">
      <h3>Note</h3>
      <textarea id="note-ta" placeholder="Scrivi le tue note qui…"
        oninput="saveNote('${id}', this.value)">${esc(loadNote(id))}</textarea>
      <div class="note-hint" id="note-hint"></div>
    </div>
  `;

  document.getElementById('view-grid').style.display   = 'none';
  document.getElementById('view-detail').style.display = 'block';
  window.scrollTo(0, 0);
}

function showGrid() {
  document.getElementById('view-detail').style.display = 'none';
  document.getElementById('view-grid').style.display   = '';
  renderGrid();
}

function findTalk(id) {
  return [...TALKS.d1, ...TALKS.d2].find(t => t.id === id) || null;
}

function esc(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

// ── NOTES ─────────────────────────────────────────────────────
function saveNote(id, text) {
  localStorage.setItem(`note_${PERSON}_${id}`, text);
  const h = document.getElementById('note-hint');
  if (h) { h.textContent = 'Salvato'; clearTimeout(h._t); h._t = setTimeout(() => { h.textContent = ''; }, 1500); }
}

function loadNote(id) {
  return localStorage.getItem(`note_${PERSON}_${id}`) || '';
}

// ── EXPORT ────────────────────────────────────────────────────
function downloadNotes() {
  const dayNames = { 1: '19 Maggio 2026', 2: '20 Maggio 2026' };
  let md = `# AI Week 2026 — Note Yuri\n_Esportato il ${new Date().toLocaleString('it-IT')}_\n\n---\n\n`;
  let any = false;

  [1, 2].forEach(d => {
    const withNotes = TALKS['d'+d].filter(t => loadNote(t.id).trim());
    if (!withNotes.length) return;
    any = true;
    md += `## Day ${d} — ${dayNames[d]}\n\n`;
    withNotes.forEach(t => {
      md += `### ${t.time} · ${t.title} — ${t.speaker}\n`;
      md += `**Sala:** ${t.sala} · ${t.time}–${t.timeEnd}\n\n`;
      md += loadNote(t.id).trim() + '\n\n';
    });
  });

  if (!any) { alert('Nessuna nota ancora scritta.'); return; }

  const blob = new Blob([md], { type: 'text/markdown;charset=utf-8' });
  const url  = URL.createObjectURL(blob);
  const a    = document.createElement('a');
  a.href     = url;
  const dt   = new Date();
  a.download = `ai-week-yuri-note-${dt.getFullYear()}${String(dt.getMonth()+1).padStart(2,'0')}${String(dt.getDate()).padStart(2,'0')}.md`;
  document.body.appendChild(a); a.click();
  document.body.removeChild(a); URL.revokeObjectURL(url);
}

// ── SERVICE WORKER ────────────────────────────────────────────
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('./sw.js').catch(() => {});
}

// ── INIT ──────────────────────────────────────────────────────
renderGrid();
</script>
</body>
</html>
```

- [ ] **Step 2: Verify shell in browser (desktop)**

Open `yuri/index.html` in a browser. Expected:
- Purple header with "AI Week · Yuri", Day 1 / Day 2 tabs
- Empty grid (no talks yet — normal)
- Download Note button at bottom
- Tapping a non-existent talk does nothing

- [ ] **Step 3: Commit**

```bash
git add yuri/index.html
git commit -m "feat(yuri): add app shell (empty data)"
```

---

## Task 3: Populate Yuri Day 1 talk data

**Files:**
- Modify: `yuri/index.html` — replace `d1: []` with the full array below

Replace `const TALKS = { d1: [], d2: [] };` with the block below (keep `d2: []` unchanged):

- [ ] **Step 1: Replace `d1` data in `yuri/index.html`**

Find `const TALKS = { d1: [], d2: [] };` and replace with:

```js
const TALKS = {
d1: [
  { id:'d1_t01', time:'09:30', timeEnd:'10:00', sala:'Maxi Stage 2',
    title:'Hybrid AI: Why AI in Organizations Is an Organizational, Technical, and Economic Choice',
    speaker:'Massimo Chiriatti', org:'Lenovo',
    perche:'Framework decisionale cloud vs on-premise vs hybrid per portare AI in produzione',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t02', time:'10:00', timeEnd:'10:30', sala:'Stage 4',
    title:'Agents that learn: a soft actor-critic approach',
    speaker:'Lorenzo Colombo Maria & Gagliardi', org:'TIM Enterprise',
    perche:'Architettura agentica con separazione reasoning/execution, RL con memoria globale, LLM-agnostic e on-premise',
    keynote:false,
    conflict:'10:00–10:30: in conflitto con Xference/HikmaAI (Maxi Stage 2) — entrambi tecnici e production-focused, scegliere al momento',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t03', time:'10:00', timeEnd:'10:30', sala:'Maxi Stage 2',
    title:'Securing a European Sovereign Inference Provider: a Technical Case Study',
    speaker:'Andrea Pili & Mauro Medda', org:'Xference / HikmaAI',
    perche:'Threat model, adversarial testing pre-deployment, runtime enforcement su LLM in produzione',
    keynote:false,
    conflict:'10:00–10:30: in conflitto con TIM Enterprise (Stage 4) — entrambi tecnici e production-focused, scegliere al momento',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t04', time:'11:00', timeEnd:'11:15', sala:'Main Stage',
    title:'Transformer Anecdotes: Attention Is All You Need',
    speaker:'Llion Jones', org:'Sakana AI',
    perche:'Co-autore dei Transformer: talk storico/accademico di spicco assoluto',
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t05', time:'11:15', timeEnd:'11:45', sala:'Maxi Stage 1',
    title:"AI doesn't start with models. It starts with control",
    speaker:'Andreas Unger & Philipp Niklaus', org:'BWO System',
    perche:"Prospettiva production-grade su come passare da idea a sistema AI operativo scalabile",
    keynote:false,
    conflict:"11:15–11:30 overlap: BWO System finisce alle 11:45, AWS/Anthropic iniziano alle 11:30 — entrare a metà nel talk AWS",
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t06', time:'11:30', timeEnd:'12:00', sala:'Standup Stage 2',
    title:'Building Agentic AI solutions with AWS: tools, best practices, and use cases',
    speaker:'Matteo Restelli & Walter Dal Mut', org:'AWS / Corley Cloud',
    perche:'Amazon Bedrock, AgentCore, Strands — pattern e best practice per agentic AI in produzione',
    keynote:false,
    conflict:'11:30–12:00: in conflitto con Gian Segato (Anthropic) al Podcast/TV Stage — Segato più raro',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t07', time:'11:30', timeEnd:'12:00', sala:'Podcast/TV Stage',
    title:'An exclusive interview with Gian Segato, Anthropic',
    speaker:'Gian Segato', org:'Anthropic',
    perche:'Data Science Manager for Research di Anthropic su evoluzione genAI e come si scala con Claude',
    keynote:false,
    conflict:'11:30–12:00: in conflitto con AWS (Standup Stage 2) — preferire Segato per la rarità',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t08', time:'12:30', timeEnd:'12:45', sala:'Tech Stage',
    title:'Evaluating and improving Replit Agent at scale',
    speaker:'Michele Catasta', org:'Replit',
    perche:'Framework di eval e miglioramento continuo di un coding agent — feedback loop tra usage reale e model improvement',
    keynote:true,
    conflict:'12:30–12:45: in conflitto con Pascale Fung (Main Stage) — Catasta più applicativo, Fung più research-oriented',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t09', time:'12:30', timeEnd:'12:45', sala:'Main Stage',
    title:'Towards AI that understands the Real World',
    speaker:'Pascale Fung', org:'AMI / HKUST',
    perche:'World models, ragionamento, pianificazione, memoria e azione — frontiera oltre il next-token prediction',
    keynote:true,
    conflict:'12:30–12:45: in conflitto con Michele Catasta (Tech Stage) — Fung più research-oriented',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t10', time:'12:45', timeEnd:'13:15', sala:'Stage 1',
    title:'The rise of AI Native Software Lifecycle',
    speaker:'Costantino Cavallo', org:'ALTERMAIND',
    perche:'Shift da scrittura codice a orchestrazione context, validation, governance — SDLC AI-native',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t11', time:'13:45', timeEnd:'14:15', sala:'Maxi Stage 1',
    title:'The Agent Operating System: Lessons from Building ElevenAgents by ElevenLabs',
    speaker:'Jozef Marko', org:'ElevenLabs',
    perche:'Speech recognition, turn-taking, deployment su telephony/web/mobile in un control plane unico',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t12', time:'14:00', timeEnd:'14:30', sala:'Stage 2',
    title:'Building AI: How an Italian LLM Is Created, Evolves, and Becomes Specialized',
    speaker:'Igor Bailo & Gianmarco Ciarfaglia', org:'Engineering Group',
    perche:'EngGPT 2 — LLM italiano addestrato da zero, scelte di training, specializzazione, AI Act compliance',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t13', time:'14:45', timeEnd:'15:00', sala:'Tech Stage',
    title:'Agentic AI for unstructured data: enterprise documents into operational knowledge',
    speaker:'Piergiorgio De Campo', org:'TIM Enterprise',
    perche:'Actor/Critic agentico + RL con RAG e GraphRAG, deployment on-premise, observability',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t14', time:'15:15', timeEnd:'15:45', sala:'Maxi Stage 1',
    title:"Building the AI Continent: Europe's Path towards Trusted and Applied AI",
    speaker:'Lucilla Sioli', org:'European Commission',
    perche:"Direttore Ufficio europeo per l'IA: aggiornamento operativo su AI Act enforcement",
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t15', time:'16:15', timeEnd:'16:30', sala:'Tech Stage',
    title:'Deploying AI Agents in Production: What Nobody Tells You Before You Start',
    speaker:'Alessandro La Ciura & Chiara Arlati', org:'LiveHelp',
    perche:'Data, governance, voice, guardrails, complessità agentica — da centinaia di implementazioni reali',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t16', time:'17:00', timeEnd:'17:15', sala:'Tech Stage',
    title:"AI is a tool, not a product. Quindi's experience in industrial production planning",
    speaker:'Davide Ganito', org:'Quindi',
    perche:'Caso concreto di AI in pianificazione produzione industriale',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t17', time:'17:00', timeEnd:'18:00', sala:'AI Play Stage',
    title:'MEETUP: Vibe Coding & Agentic AI',
    speaker:'Community', org:'',
    perche:'Networking con developer e builder su vibe coding e agentic AI',
    keynote:false, conflict:null, shared:false,
    speaker_context:'Sessione di networking informale — nessun relatore fisso.',
    links:[] },
],
d2: []
};
```

- [ ] **Step 2: Verify in browser**

Open `yuri/index.html`, click Day 1. Expected:
- 14 time slots visible (09:30 through 17:00)
- 10:00 slot shows two cards side by side with ⚡ badge
- 11:30 slot shows two cards side by side with ⚡ badge
- 12:30 slot shows two cards side by side with ⭐ and ⚡ badges
- 15:15 slot shows one card with ⭐ badge
- Tap any card → detail view opens, "← Day 1" back button, note textarea visible

- [ ] **Step 3: Commit**

```bash
git add yuri/index.html
git commit -m "feat(yuri): add Day 1 talk data"
```

---

## Task 4: Populate Yuri Day 2 talk data

**Files:**
- Modify: `yuri/index.html` — replace `d2: []` with the full array below

- [ ] **Step 1: Replace `d2` data in `yuri/index.html`**

Find `d2: []` and replace with:

```js
d2: [
  { id:'d2_t01', time:'09:45', timeEnd:'10:15', sala:'Standup Stage 1',
    title:'Boomi: the Backbone for the Agentic Transformation',
    speaker:'Gianluca Trifiletti & Costantino Croce', org:'Boomi',
    perche:'Infrastruttura di integrazione e orchestrazione per agenti: connectivity, data quality, scalabilità da experiment a enterprise scale',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t02', time:'10:00', timeEnd:'10:30', sala:'Stage 4',
    title:'Breaking Models, Building Trust: From Fundamentals to Live Red Teaming of LLMs',
    speaker:'Rafy Meghnagy', org:'Deloitte',
    perche:'AI Security Testing con simulazioni di attacco reali su LLM in produzione — utile per chi deploya e deve validare',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t03', time:'10:15', timeEnd:'10:30', sala:'Tech Stage',
    title:'The physics of intelligence',
    speaker:'Gian Segato', org:'Anthropic',
    perche:'Pattern misurabili e predicibili dietro il progresso AI, cosa ci dicono sui frontier models',
    keynote:false,
    conflict:'10:15–10:30: in conflitto con Sarkar (Main Stage) — Segato per prospettiva Anthropic, Sarkar per framework organizzativo; entrambi 15 min, sequenziali se si corre',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t04', time:'10:15', timeEnd:'10:30', sala:'Main Stage',
    title:'What Would You Do With a Thousand More Employees?',
    speaker:'Advait Sarkar', org:'Microsoft Research',
    perche:"I veri colli di bottiglia nell'era agentica: attenzione, autonomia, intenzione — framework per organizzazioni che scalano AI",
    keynote:false,
    conflict:'10:15–10:30: in conflitto con Gian Segato (Tech Stage)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t05', time:'10:15', timeEnd:'10:45', sala:'Standup Stage 1',
    title:'From Agentic Workforce: the Duferco Energia Case with BotmasterAI',
    speaker:'Massimiliano Cocurullo & Fabio Asselle', org:'Duferco / BotmasterAI',
    perche:'20 multi-agent systems, architettura enterprise 3-tier, 100% EU data residency, 50%+ riduzione tempi — dati concreti',
    keynote:false,
    conflict:'10:15–10:45: in conflitto con Omnyscient (Standup Stage 3) — stesso slot, stesso topic manifatturiero',
    shared:true, speaker_context:'', links:[] },

  { id:'d2_t06', time:'10:15', timeEnd:'10:45', sala:'Standup Stage 3',
    title:'Omnyscient: a next-generation GenAI solution for Manufacturing',
    speaker:'Federico Agostini', org:'Omnys',
    perche:'Multi-agent su Amazon Bedrock per manifattura: auto-inference su DB relazionali, API, OpenSearch, document repo',
    keynote:false,
    conflict:'10:15–10:45: in conflitto con Duferco (Standup Stage 1)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t07', time:'10:30', timeEnd:'11:00', sala:'AI Startup Summit - Stage 2',
    title:'Automating AI agents security and evaluation at enterprise scale',
    speaker:'Matteo Dora', org:'Giskard',
    perche:'Red teaming continuo automatizzato, knowledge base grounding, multi-turn attack simulation — governance operativa',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t08', time:'11:00', timeEnd:'11:30', sala:'Stage 3',
    title:'Building Agentic AI solutions with OCI: from prototype to production',
    speaker:'Luigi Saetta', org:'Oracle',
    perche:'Multi-agent su OCI, security, governance, observability, scalabilità, integrazione enterprise',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t09', time:'11:15', timeEnd:'11:45', sala:'Tech Stage',
    title:'Unsupervised Learning for Discovering Structure in Complex Systems',
    speaker:'Mark Hamilton', org:'Google DeepMind',
    perche:'Unsupervised semantic segmentation, teoria unificata di 20 metodi ML da una singola equazione',
    keynote:true,
    conflict:'11:15–11:45: in conflitto con Cloud-Native to AI-Native (Stage 3) — Hamilton prioritario per il livello accademico',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t10', time:'11:15', timeEnd:'11:45', sala:'Stage 3',
    title:'From Cloud-Native to AI-Native: Platform Engineering for Enterprise Outcomes',
    speaker:'Kevin Cochrane', org:'Vultr',
    perche:'GPU infrastructure globale per inference scalabile — shift architetturale da cloud-native ad AI-native',
    keynote:false,
    conflict:'11:15–11:45: in conflitto con Mark Hamilton (Tech Stage)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t11', time:'11:30', timeEnd:'12:00', sala:'AI Startup Summit - Stage 1',
    title:'My AI Foundry – Building Private & Sovereign Enterprise AI',
    speaker:'Ziad Mabrouk', org:'Archisphere',
    perche:'RAG, orchestrazione agenti, fine-tuning, governance, deployment ibrido SaaS/on-premise',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t12', time:'11:45', timeEnd:'12:15', sala:'Maxi Stage 1',
    title:'The Periodic Table of Machine Learning: Discovering Structure in the Chaos of AI',
    speaker:'Shaden Alshammari', org:'MIT CSAIL',
    perche:'Equazione unificante che connette oltre 20 metodi fondazionali del ML — ricerca fondamentale di altissimo livello',
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t13', time:'12:15', timeEnd:'12:45', sala:'Maxi Stage 1',
    title:'Taming the Agents: Where Neural Scale Meets Symbolic Control',
    speaker:"Andrea D'Onofrio & Daniele Cordioli", org:'Microsoft / Expert.ai',
    perche:'Guardrails che funzionano davvero per agenti enterprise: da prompt a decisione con controllo simbolico',
    keynote:false,
    conflict:"12:15–12:45: in conflitto con Piero Scaruffi (Stage 5) — Scaruffi per survey di frontiera, Taming per ingegneria pratica",
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t14', time:'12:15', timeEnd:'12:45', sala:'Stage 5',
    title:'The new wave of A.I. in the Bay Area',
    speaker:'Piero Scaruffi', org:'Silicon Valley AI Research Inst.',
    perche:'Trending AI topics Bay Area 2026: Sustainable AI, Diffusion models, World models, Internet of Agents, General-purpose Robots',
    keynote:true,
    conflict:'12:15–12:45: in conflitto con Taming the Agents (Maxi Stage 1)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t15', time:'12:30', timeEnd:'13:00', sala:'Maxi Stage 2',
    title:'Claude Code Routine and Skills: how to automate your tasks',
    speaker:'Giada Franceschini', org:'Boosha AI',
    perche:'Claude Code come agente locale: skills e routines per automazione ricorrente — direttamente rilevante per velocity',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t16', time:'13:30', timeEnd:'14:00', sala:'Podcast/TV Stage',
    title:'An exclusive interview with Llion Jones, "Attention Is All You Need"',
    speaker:'Llion Jones', org:'Sakana AI',
    perche:'Co-autore dei Transformer: storia del paper, stato della ricerca, Sakana AI — momento storico/accademico imperdibile',
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t17', time:'13:45', timeEnd:'14:15', sala:'Stage 5',
    title:'Creating from Chaos: Mathematical Intuition Behind Diffusion Models',
    speaker:'Davide Manzoni', org:'Brainlink',
    perche:'Matematica probabilistica e variabili latenti dietro i modelli generativi — talk tecnico fondazionale',
    keynote:false,
    conflict:"13:45–14:00 overlap: Anatomy of harness (Tech Stage) finisce alle 14:00, poi si passa qui",
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t18', time:'13:45', timeEnd:'14:00', sala:'Tech Stage',
    title:'Anatomy of the harness: Context, eval, fulfillment',
    speaker:'Giada Franceschini', org:'Boosha AI',
    perche:'Harness engineering: dove falliscono i sistemi agentici, come intervenire su context/eval/autorizzazioni',
    keynote:false,
    conflict:'13:45–14:00: finisce alle 14:00, poi spostarsi a Creating from Chaos (Stage 5)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t19', time:'14:15', timeEnd:'14:45', sala:'Main Stage',
    title:'Building with AI: The New Frontier',
    speaker:'Karen Hao & Michele Catasta', org:'journalist / Replit',
    perche:'Dialogo tra la giornalista di OpenAI e il President di Replit su come si costruisce AI nel 2026',
    keynote:true, conflict:null, shared:true, speaker_context:'', links:[] },

  { id:'d2_t20', time:'15:45', timeEnd:'16:15', sala:'Maxi Stage 1',
    title:'Sakana AI',
    speaker:'Llion Jones', org:'Sakana AI',
    perche:'Architetture alternative ai Transformer: storia, co-founders, lavoro corrente — tech talk di spicco',
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t21', time:'16:00', timeEnd:'16:30', sala:'Maxi Stage 2',
    title:'LeRobot: Making AI Robotics more accessible with end-to-end learning',
    speaker:'Steven Palma Morera', org:'Hugging Face',
    perche:'End-to-end learning per robotica accessibile — hardware AI che si muove nel mondo fisico',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t22', time:'16:00', timeEnd:'16:15', sala:'Tech Stage',
    title:'Your Brain on ChatGPT',
    speaker:'Nataliya Kosmyna', org:'MIT Media Lab',
    perche:'Effetti AI sul cervello umano, brain-computer interfaces, partnership AI-intelligenza umana',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t23', time:'17:00', timeEnd:'18:00', sala:'AI Play Stage',
    title:'MEETUP: Robotics and AI',
    speaker:'Steven Palma Morera', org:'Hugging Face',
    perche:'Networking con developer e builder su robotica e AI',
    keynote:false, conflict:null, shared:false,
    speaker_context:'Sessione di networking informale su robotica e AI.',
    links:[] },
]
```

- [ ] **Step 2: Verify in browser**

Click Day 2. Expected:
- 12 time slots from 09:45 to 17:00
- 10:15 slot: three cards (Gian Segato, Sarkar, Duferco) with overlap badges
- Duferco card shows 👥 badge
- 14:15 slot: Karen Hao + Catasta card shows ⭐ and 👥 badges
- Detail view for any card shows talk info and empty notes textarea

- [ ] **Step 3: Commit**

```bash
git add yuri/index.html
git commit -m "feat(yuri): add Day 2 talk data"
```

---

## Task 5: Research speaker links for Yuri (all days)

**Files:**
- Modify: `yuri/index.html` — fill `speaker_context` and `links` for every talk

For each speaker below, run the indicated WebSearch queries, then update the matching talk entry in `yuri/index.html`. Use `id` to locate the correct entry.

The pattern for each entry after research:
```js
speaker_context: 'One paragraph: who they are, what they have actually built or published, credential signal.',
links: [
  { label: 'LinkedIn',    url: 'https://linkedin.com/in/...' },
  { label: 'Paper / Blog', url: 'https://...' },
  // add or omit based on what you find; use { label: 'X', url: null } for unfound links
]
```

**Do not invent URLs.** If a URL cannot be confirmed via search, set `url: null`.

- [ ] **Llion Jones** (d1_t04, d2_t16, d2_t20)
  - Search: `"Llion Jones" Sakana AI transformer`
  - Search: `Llion Jones Google Scholar "Attention Is All You Need"`
  - Expected links: Sakana AI site, arXiv paper 1706.03762, LinkedIn or Twitter

- [ ] **Gian Segato** (d1_t07, d2_t03)
  - Search: `"Gian Segato" Anthropic`
  - Expected links: LinkedIn, Anthropic.com

- [ ] **Michele Catasta** (d1_t08, d2_t19)
  - Search: `"Michele Catasta" Replit president`
  - Expected links: Replit.com, LinkedIn, prior Google/EPFL research

- [ ] **Pascale Fung** (d1_t09)
  - Search: `"Pascale Fung" HKUST AMI AI`
  - Expected links: HKUST faculty page, Google Scholar, ACL Anthology

- [ ] **Lucilla Sioli** (d1_t14)
  - Search: `"Lucilla Sioli" European Commission AI Office`
  - Expected links: EC staff page or press release

- [ ] **Massimo Chiriatti** (d1_t01)
  - Search: `"Massimo Chiriatti" Lenovo AI`
  - Expected links: LinkedIn, Lenovo.com

- [ ] **Lorenzo Colombo Maria & Gagliardi / TIM Enterprise** (d1_t02)
  - Search: `"TIM Enterprise" "soft actor-critic" AI agents 2026`
  - Expected links: TIM Enterprise site, LinkedIn profiles if found

- [ ] **Andrea Pili / Xference — Mauro Medda / HikmaAI** (d1_t03)
  - Search: `"Xference" AI inference sovereign Europe`
  - Search: `"HikmaAI" LLM security`
  - Expected links: company sites

- [ ] **Jozef Marko / ElevenLabs** (d1_t11)
  - Search: `"Jozef Marko" ElevenLabs`
  - Expected links: ElevenLabs.io, LinkedIn

- [ ] **Mark Hamilton / Google DeepMind** (d2_t09)
  - Search: `"Mark Hamilton" Google DeepMind unsupervised segmentation`
  - Expected links: personal site or Google Scholar, DeepMind.com

- [ ] **Shaden Alshammari / MIT CSAIL** (d2_t12)
  - Search: `"Shaden Alshammari" MIT CSAIL machine learning`
  - Expected links: MIT page, Google Scholar, GitHub

- [ ] **Karen Hao** (d2_t19)
  - Search: `"Karen Hao" journalist AI "Empire of AI"`
  - Expected links: personal site, MIT Tech Review or Atlantic articles

- [ ] **Advait Sarkar / Microsoft Research** (d2_t04)
  - Search: `"Advait Sarkar" Microsoft Research AI`
  - Expected links: Microsoft Research page, Google Scholar

- [ ] **Piero Scaruffi** (d2_t14)
  - Search: `"Piero Scaruffi" AI Silicon Valley`
  - Expected links: scaruffi.com, LinkedIn

- [ ] **Steven Palma Morera / Hugging Face** (d2_t21, d2_t23)
  - Search: `"Steven Palma Morera" Hugging Face LeRobot`
  - Expected links: HuggingFace.co/lerobot, GitHub

- [ ] **Nataliya Kosmyna / MIT Media Lab** (d2_t22)
  - Search: `"Nataliya Kosmyna" MIT Media Lab brain computer`
  - Expected links: MIT Media Lab page, Google Scholar

- [ ] **Remaining speakers** (d1_t05 BWO System, d1_t06 Corley Cloud, d1_t10 ALTERMAIND, d1_t12 Engineering Group, d1_t13 TIM Enterprise De Campo, d1_t15 LiveHelp, d1_t16 Quindi, d2_t01 Boomi, d2_t02 Deloitte, d2_t05 Duferco/BotmasterAI, d2_t06 Omnys, d2_t07 Giskard, d2_t08 Oracle, d2_t10 Vultr, d2_t11 Archisphere, d2_t13 Microsoft/Expert.ai, d2_t15 Boosha AI, d2_t17 Brainlink, d2_t18 Boosha AI)
  - For each: search `"[Speaker Name]" [Org] AI` and `[Org] AI site:[org-domain]`
  - Add LinkedIn and company site where found; set `url: null` where not

- [ ] **Commit after all links filled**

```bash
git add yuri/index.html
git commit -m "feat(yuri): add speaker context and links for all talks"
```

---

## Task 6: Build Marco app shell

**Files:**
- Write: `marco/index.html` — copy of Yuri app with Marco's name and a different theme color

- [ ] **Step 1: Copy and adapt Yuri shell**

Copy `yuri/index.html` to `marco/index.html`, then make these exact substitutions:

| Find | Replace |
|------|---------|
| `#6366f1` (all occurrences) | `#0ea5e9` |
| `#4f46e5` | `#0284c7` |
| `AI Week · Yuri` | `AI Week · Marco` |
| `const PERSON   = 'yuri';` | `const PERSON   = 'marco';` |
| `# AI Week 2026 — Note Yuri` | `# AI Week 2026 — Note Marco` |
| `ai-week-yuri-note-` | `ai-week-marco-note-` |
| `CONDIVISO CON MARCO` | `CONDIVISO CON YURI` |
| `Talk condiviso con Marco` | `Talk condiviso con Yuri` |

Leave `const TALKS = { d1: [], d2: [] };` unchanged (filled in Tasks 7 & 8).

- [ ] **Step 2: Verify in browser**

Open `marco/index.html`. Expected: blue (#0ea5e9) header, "AI Week · Marco" title, empty grid.

- [ ] **Step 3: Commit**

```bash
git add marco/index.html
git commit -m "feat(marco): add app shell"
```

---

## Task 7: Populate Marco Day 1 talk data

**Files:**
- Modify: `marco/index.html` — replace `d1: []`

- [ ] **Step 1: Replace `d1` data in `marco/index.html`**

Find `const TALKS = { d1: [], d2: [] };` and replace with:

```js
const TALKS = {
d1: [
  { id:'d1_t01', time:'09:45', timeEnd:'10:15', sala:'Stage 1',
    title:'Reimagining work: the organizational revolution of AI',
    speaker:'Giovanni Macca', org:'Imaginars',
    perche:"Ridisegnare chi fa cosa con AI invece di fare le stesse cose più veloce — frame strategico per manager",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t02', time:'10:30', timeEnd:'11:00', sala:'AI Play Stage',
    title:'1,000 Trigger Points per Week: The Creative Architecture of €10M AI-First E-commerce',
    speaker:'Alessandro Gargiulo', org:'American Uncle',
    perche:"Architettura operativa di un'agenzia AI-first dietro e-commerce da €10M",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t03', time:'10:30', timeEnd:'11:00', sala:'AI Startup Summit - Stage 1',
    title:'Come espandere la tua startup in Silicon Valley: il percorso INNOVIT',
    speaker:'Jacopo Naidi', org:'INNOVIT',
    perche:'GTM verso il mercato USA per chi vuole posizionare prodotti AI oltre l\'Italia',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t04', time:'10:45', timeEnd:'11:00', sala:'Main Stage',
    title:'After AI: A Journey to Horizon X',
    speaker:'Scott Likens', org:'PwC',
    perche:'Global Chief AI Engineer PwC: framework "Horizon X" per i leader sulle tecnologie emergenti',
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t05', time:'11:15', timeEnd:'11:30', sala:'Main Stage',
    title:'AI in practice, practices for AI',
    speaker:'Stefano Sperimborgo', org:'Accenture',
    perche:'Da migliaia di progetti reali: cosa differenzia le aziende che generano valore oggi',
    keynote:false,
    conflict:'11:15–11:30: in conflitto con John Abel (Google Cloud) al Tech Stage — preferire Abel per prospettiva enterprise EMEA',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t06', time:'11:15', timeEnd:'11:30', sala:'Tech Stage',
    title:'Operationalizing the Agentic Enterprise — Scaling Google Cloud AI: From Pilots to Integrated Workflows',
    speaker:'John Abel', org:'Google Cloud',
    perche:'MD EMEA Google Cloud: transizione da passive tools a proactive agentic ecosystems',
    keynote:true,
    conflict:'11:15–11:30: in conflitto con Accenture (Main Stage) — preferire Abel',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t07', time:'12:30', timeEnd:'13:00', sala:'AI Startup Summit - Stage 1',
    title:'AI Growth Strategy',
    speaker:'Matteo Aliotta', org:'LTV',
    perche:'Go-to-market di prodotti e servizi nell\'era AI: trend 2026 per crescere',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t08', time:'12:45', timeEnd:'13:15', sala:'Stage 5',
    title:'Arsenalia e IVAS Group: how an Italian manufacturing SMB innovates',
    speaker:'Riccardo Zamana, Julian Beccari & Federico Colonna', org:'Arsenalia / IVAS',
    perche:'PMI manifatturiera italiana: velocità come vantaggio competitivo, AI dove impatta il P&L',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t09', time:'13:00', timeEnd:'13:30', sala:'AI Startup Summit - Stage 1',
    title:'How conversations within a company can become your competitive advantage',
    speaker:'Andrea di Foggia', org:'AskMentor',
    perche:'Analisi conversazioni di vendita: tasso di successo da 1% a 92% — dati reali',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t10', time:'13:15', timeEnd:'14:15', sala:'Stage 3',
    title:'Panel: Building an AI Valley in Italy: Vision, Strategies, and Reality',
    speaker:'Piero Scaruffi + others', org:'Silicon Valley AI Research Inst.',
    perche:'Ecosistema AI italiano con Piero Scaruffi — prospettiva di mercato strategica',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t11', time:'14:15', timeEnd:'14:45', sala:'Stage 1',
    title:'Arsenalia, Electrolux Professional Group & Microsoft: Governing Augmented Intelligence',
    speaker:'Daniele Palmitesta, Roberta Mattera Russo & Stefano Desiderio', org:'Arsenalia / Electrolux',
    perche:'Governance, training interno e adoption in una multinazionale: da sperimentazione a capability reale',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t12', time:'14:30', timeEnd:'15:00', sala:'Maxi Stage 2',
    title:'From clustering to action: how agentic AI transforms retail from reactive to autonomous',
    speaker:'Francesca Fortunato & Angela Sebastianelli', org:'Var Group',
    perche:'CRM + clustering comportamentale + agenti autonomi su fashion e-commerce reale',
    keynote:false,
    conflict:'14:30–14:45 overlap: Var Group finisce alle 15:00, ENI+Intesa inizia alle 14:45 — spostarsi alla parte centrale',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t13', time:'14:45', timeEnd:'15:15', sala:'Stage 5',
    title:'AI-powered Reinvention – The Transformation Journey of Intesa Sanpaolo and ENI',
    speaker:'Stefano Sperimborgo, Alessandra Fidanzi & Maddalena Amoruso', org:'Accenture / ENI / Intesa Sanpaolo',
    perche:'Due dei maggiori casi di adoption AI in Italia con risultati misurabili',
    keynote:true,
    conflict:'14:45: arrivare a metà dopo Var Group',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t14', time:'15:15', timeEnd:'15:30', sala:'Tech Stage',
    title:'Together, We Build: From AI Hacks to Team Infrastructure',
    speaker:'Yann Alexandre Petretti', org:'Notion',
    perche:'Ecosystem Lead EMEA Notion: shift da AI personale a sistema condiviso del team',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t15', time:'16:00', timeEnd:'16:30', sala:'AI Startup Summit - Stage 2',
    title:"AI Won't Fix Your Company. It Will Expose It.",
    speaker:'Alexandre Gagliano', org:'Aumentia',
    perche:'Come trasformare AI in un operating system con ROI misurabile — perché i progetti falliscono',
    keynote:false,
    conflict:"16:00–16:30: in conflitto con Daikin (Stage 4) — Gagliano più strategico/generale, Daikin più caso industriale concreto",
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t16', time:'16:00', timeEnd:'16:30', sala:'Stage 4',
    title:"How the paradigm shift brought AI into Daikin's processes",
    speaker:"Paolo Vaona & Francesco Aruta", org:'Horsa / Daikin Applied Europe',
    perche:'Caso industriale reale: qualità prodotto su scala globale, errori concreti e decisioni difficili',
    keynote:false,
    conflict:'16:00–16:30: in conflitto con Gagliano (AI Startup Summit Stage 2)',
    shared:false, speaker_context:'', links:[] },

  { id:'d1_t17', time:'16:30', timeEnd:'16:45', sala:'Main Stage',
    title:'Now That Everyone Can Build',
    speaker:'Aino Bergius', org:'Lovable',
    perche:'CEO Office Lovable: quando il building è accessibile a tutti, cosa differenzia chi trasforma l\'accesso in impatto',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t18', time:'17:00', timeEnd:'17:30', sala:'Standup Stage 2',
    title:'Management control in the age of AI: why invoicing is no longer enough',
    speaker:'Alessandro Bergamini', org:'OSM Finance',
    perche:'AI nel controllo di gestione delle PMI — ROI delle iniziative AI',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d1_t19', time:'17:30', timeEnd:'17:45', sala:'Main Stage',
    title:"AI Isn't Killing SaaS. It's Choosing the Winners",
    speaker:'Nicola Laganà', org:'Factorial',
    perche:'Risposta al crollo SaaS di febbraio 2026: chi sopravvive e chi guida il cambiamento',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },
],
d2: []
};
```

- [ ] **Step 2: Verify in browser — Marco Day 1**

Open `marco/index.html`, Day 1. Expected:
- 12 time slots from 09:45 to 17:30
- 11:15 slot: two cards with ⚡ badge (Accenture vs Google Cloud)
- 16:00 slot: two cards with ⚡ badge (Gagliano vs Daikin)
- 10:45 slot: Scott Likens card with ⭐ badge

- [ ] **Step 3: Commit**

```bash
git add marco/index.html
git commit -m "feat(marco): add Day 1 talk data"
```

---

## Task 8: Populate Marco Day 2 talk data

**Files:**
- Modify: `marco/index.html` — replace `d2: []`

- [ ] **Step 1: Replace `d2` data in `marco/index.html`**

Find `d2: []` and replace with:

```js
d2: [
  { id:'d2_t01', time:'09:45', timeEnd:'10:00', sala:'Tech Stage',
    title:'AI adoption: from skepticism to results',
    speaker:'Francesco Zucchetta', org:'Serenis',
    perche:"Come Serenis ha costruito un'organizzazione dove AI genera valore misurabile — fattori chiave del successo",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t02', time:'09:45', timeEnd:'10:15', sala:'Stage 5',
    title:'Arsenalia and Vibram Group: bringing final consumers and technology together with AI',
    speaker:'Alessandro Pacetti & Marco Dalla Libera', org:'Vibram / Arsenalia',
    perche:"Generative UI che trasforma know-how proprietario in conversazioni con consumatori finali su vibram.com — prodotto reale",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t03', time:'10:15', timeEnd:'10:45', sala:'Standup Stage 1',
    title:'From Human Workforce to Agentic Workforce: Duferco Energia',
    speaker:'Massimiliano Cocurullo & Fabio Asselle', org:'Duferco / BotmasterAI',
    perche:'Due anni di AI agentica in produzione, backlog ridotto in settimane, >50% riduzione costi — case study industriale con numeri',
    keynote:false, conflict:null, shared:true, speaker_context:'', links:[] },

  { id:'d2_t04', time:'10:30', timeEnd:'10:45', sala:'Main Stage',
    title:'Arsenalia and Despar: AI with people at the center',
    speaker:'Massimo Salviato & Omar Bortolato', org:'Despar Nord',
    perche:"L'adoption di AI parte dall'engagement delle persone — lezione di change management reale da un CEO del retail",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t05', time:'11:00', timeEnd:'11:15', sala:'Tech Stage',
    title:'Arsenalia and Tenova: AI at Full Speed',
    speaker:'Federico Favero, Federico Astigiano & Paolo Argenta', org:'Arsenalia / Tenova',
    perche:'AI nel B2B industriale pesante con Microsoft: roadmap già in produzione',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t06', time:'11:15', timeEnd:'11:45', sala:'Maxi Stage 1',
    title:'ITALGAS: AI put to the test within the strategic plan',
    speaker:'Nicola Favini & Marco Barra Caracciolo', org:'Logotel / Bludigit',
    perche:'Caso industriale energetico su piano strategico — AI alla prova dei risultati aziendali misurabili',
    keynote:false,
    conflict:'11:15–11:45: in conflitto con Greatest theft (Stage 5) — ITALGAS per caso industriale con dati',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t07', time:'11:15', timeEnd:'11:45', sala:'Stage 5',
    title:'The greatest theft or the greatest opportunity in human history?',
    speaker:'Guido Scorza', org:'',
    perche:"AI e IP: paradigma che ridefinisce il mercato — prospettiva strategica per chi posiziona prodotti AI",
    keynote:false,
    conflict:'11:15–11:45: in conflitto con ITALGAS (Maxi Stage 1)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t08', time:'12:00', timeEnd:'12:15', sala:'Tech Stage',
    title:'What do you mean we used 146 billion tokens in a month?',
    speaker:'Marco Lucarelli', org:'Deloitte',
    perche:'Dietro Solaria (76.000 utenti): 4 lezioni per ottimizzare costi AI a scala — gestione enterprise reale',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t09', time:'12:15', timeEnd:'12:30', sala:'Main Stage',
    title:'Who killed AI? How we moved from automation to superpowers',
    speaker:'Daniele Grandini', org:'Impresoft',
    perche:"Journey di un'organizzazione AI-first: dall'errore ai risultati, MBO ridisegnato in 4 settimane",
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t10', time:'12:30', timeEnd:'13:00', sala:'Stage 2',
    title:'Arsenalia and Santoni: when AI enters the atelier',
    speaker:'Alessio Biasiutti & Domenico Leone', org:'Arsenalia / Santoni',
    perche:'AI nel luxury manufacturing italiano: AI Design Assistant che libera i designer — resistenze reali e risultati tangibili',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t11', time:'13:00', timeEnd:'13:15', sala:'Main Stage',
    title:"Empathy doesn't scale. What AI cannot do and why it will be the competitive advantage of the next decade",
    speaker:'Silvia Wang', org:'Serenis',
    perche:"CEO di una delle scale-up AI italiane di maggior crescita: dove AI non può arrivare e perché è il vero vantaggio competitivo",
    keynote:true, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t12', time:'13:15', timeEnd:'13:45', sala:'Maxi Stage 1',
    title:'AI that produces Return on AI. The impact of AI in Bianchi bike manufacturing',
    speaker:'Fabio Oscari & Mauro Panigatti', org:'Quindi / Bianchi Bicycles',
    perche:'Caso manifatturiero con ROI misurato: AI in produzione bici',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t13', time:'14:00', timeEnd:'14:15', sala:'Main Stage',
    title:'INPS: The community hub serving citizens',
    speaker:'Gabriele Fava & Nicola Favini', org:'INPS / Logotel',
    perche:'Scala nazionale di adoption: 3M di utenti, AI embedded nei processi istituzionali — benchmark di complessità',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t14', time:'14:15', timeEnd:'14:45', sala:'Main Stage',
    title:'Building with AI: The New Frontier',
    speaker:'Karen Hao & Michele Catasta', org:'journalist / Replit',
    perche:'Dialogo tra la giornalista "Empire of AI" e il President di Replit: costruire prodotti AI nel 2026, dinamiche di mercato',
    keynote:true, conflict:null, shared:true, speaker_context:'', links:[] },

  { id:'d2_t15', time:'14:45', timeEnd:'15:15', sala:'Maxi Stage 1',
    title:"Why the leaders who win the Agentic AI race won't be the ones who moved fastest",
    speaker:'Marinela Profi', org:'SAS',
    perche:'Global AI Strategy Lead SAS, TED speaker: 4 trappole nascoste nelle strategie AI — vantaggio competitivo nell\'era agentica',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t16', time:'15:00', timeEnd:'15:30', sala:'Standup Stage 2',
    title:'Turning AI Into New Revenue Streams, Not Just Efficiency Gains',
    speaker:'Michael Mansard & Francesco Del Bello', org:'Zuora / Haier Europe',
    perche:'Come creare nuovi modelli di business con AI: dalle lavastoviglie ai SaaS — GTM oltre l\'efficienza',
    keynote:false,
    conflict:'15:00–15:30: in conflitto con PwC (Stage 2) — PwC per benchmark adoption interna, Turning AI per GTM e nuovi revenue model',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t17', time:'15:00', timeEnd:'15:30', sala:'Stage 2',
    title:'AI Growth Path: Training and Adoption in PwC',
    speaker:'Roberta Sirone & Enrico Beretta', org:'PwC',
    perche:"Journey interno PwC: da 'Client Zero' a KPI di utilizzo, cosa ha funzionato e cosa no",
    keynote:false,
    conflict:'15:00–15:30: in conflitto con Turning AI (Standup Stage 2)',
    shared:false, speaker_context:'', links:[] },

  { id:'d2_t18', time:'15:30', timeEnd:'16:00', sala:'Podcast/TV Stage',
    title:'An exclusive interview with Karen Hao',
    speaker:'Karen Hao', org:'journalist',
    perche:'Dinamiche di potere, strutture e impatto globale che modellano il futuro AI — contesto strategico',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t19', time:'16:00', timeEnd:'16:30', sala:'Podcast/TV Stage',
    title:'An exclusive interview with Michele Catasta, Replit',
    speaker:'Michele Catasta', org:'Replit',
    perche:'Vibe Coding e come Replit sta trasformando lo sviluppo software — implicazioni per chi deploya veloce',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t20', time:'16:30', timeEnd:'17:00', sala:'Maxi Stage 2',
    title:'From Manual Work to Digital Labour: the Agentic transformation of the Enterprise',
    speaker:'Antonio Di Marzo', org:'EPAM',
    perche:'Shift da automatizzare task a orchestrare agenti cognitivi: chi governa determina se AI diventa leva reale',
    keynote:false, conflict:null, shared:false, speaker_context:'', links:[] },

  { id:'d2_t21', time:'17:30', timeEnd:'18:00', sala:'Podcast/TV Stage',
    title:'Live Podcast: Closing Ceremony of AI WEEK 2026',
    speaker:'Pasquale Viscanti & Giacinto Fiore', org:'',
    perche:'Cerimonia di chiusura con riflessioni sui momenti più significativi — sintesi strategica della due giorni',
    keynote:false, conflict:null, shared:false,
    speaker_context:'Conduttori del podcast ufficiale AI Week.',
    links:[] },
]
```

- [ ] **Step 2: Verify in browser — Marco Day 2**

Open `marco/index.html`, Day 2. Expected:
- 13 time slots from 09:45 to 17:30
- 10:15 Duferco shows 👥 badge
- 14:15 Karen Hao + Catasta shows ⭐ + 👥 badges
- 15:00 slot: two cards side by side with ⚡ badge

- [ ] **Step 3: Commit**

```bash
git add marco/index.html
git commit -m "feat(marco): add Day 2 talk data"
```

---

## Task 9: Research speaker links for Marco (unique speakers)

**Files:**
- Modify: `marco/index.html` — fill `speaker_context` and `links`

Speakers shared with Yuri (copy data from `yuri/index.html` for these, no re-search needed):
- Massimiliano Cocurullo & Fabio Asselle (Duferco/BotmasterAI) — d2_t03 in Marco = d2_t05 in Yuri
- Karen Hao — d2_t14 and d2_t18 in Marco = d2_t19 in Yuri
- Michele Catasta — d2_t19 in Marco = d2_t19 in Yuri
- Piero Scaruffi — d1_t10 in Marco = d2_t14 in Yuri
- Stefano Sperimborgo (Accenture) — appears in both

Speakers unique to Marco (run WebSearch for each):

- [ ] **Scott Likens / PwC** (d1_t04)
  - Search: `"Scott Likens" PwC "Chief AI Engineer" OR "Global AI"`
  - Expected: PwC.com, LinkedIn

- [ ] **John Abel / Google Cloud** (d1_t06)
  - Search: `"John Abel" Google Cloud EMEA Managing Director`
  - Expected: Google Cloud site, LinkedIn

- [ ] **Silvia Wang / Serenis** (d2_t11)
  - Search: `"Silvia Wang" Serenis CEO`
  - Expected: Serenis.it, LinkedIn

- [ ] **Marinela Profi / SAS** (d2_t15)
  - Search: `"Marinela Profi" SAS AI strategy TED`
  - Expected: SAS.com, LinkedIn, TED talk if available

- [ ] **Aino Bergius / Lovable** (d1_t17)
  - Search: `"Aino Bergius" Lovable AI`
  - Expected: lovable.dev, LinkedIn

- [ ] **Michael Mansard / Zuora** (d2_t16)
  - Search: `"Michael Mansard" Zuora`
  - Expected: Zuora.com, LinkedIn

- [ ] **Guido Scorza** (d2_t07)
  - Search: `"Guido Scorza" AI IP Garante Privacy Italy`
  - Expected: institutional page or blog, LinkedIn

- [ ] **Remaining Marco-unique speakers** (Giovanni Macca/Imaginars, Alessandro Gargiulo/American Uncle, Jacopo Naidi/INNOVIT, Matteo Aliotta/LTV, Andrea di Foggia/AskMentor, Daniele Palmitesta/Arsenalia, Yann Petretti/Notion, Alexandre Gagliano/Aumentia, Arsenalia case study speakers, Francesco Zucchetta/Serenis, Marco Lucarelli/Deloitte, Daniele Grandini/Impresoft, Gabriele Fava/INPS, Antonio Di Marzo/EPAM)
  - For each: search `"[Name]" [Org]`; add LinkedIn and company site

- [ ] **Commit**

```bash
git add marco/index.html
git commit -m "feat(marco): add speaker context and links for all talks"
```

---

## Task 10: Service workers + manifests

**Files:**
- Write: `yuri/sw.js`, `yuri/manifest.json`
- Write: `marco/sw.js`, `marco/manifest.json`

- [ ] **Step 1: Write `yuri/sw.js`**

```js
const CACHE = 'ai-week-yuri-v1';
const ASSETS = ['./', './index.html', './manifest.json'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS)));
  self.skipWaiting();
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(cached => cached || fetch(e.request))
  );
});
```

- [ ] **Step 2: Write `yuri/manifest.json`**

```json
{
  "name": "AI Week 2026 · Yuri",
  "short_name": "AI Week",
  "start_url": "./",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#6366f1",
  "icons": [
    {
      "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%236366f1'/><text y='.9em' font-size='80' x='10'>🤖</text></svg>",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
```

- [ ] **Step 3: Write `marco/sw.js`**

Same content as `yuri/sw.js` with `CACHE` renamed:

```js
const CACHE = 'ai-week-marco-v1';
const ASSETS = ['./', './index.html', './manifest.json'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS)));
  self.skipWaiting();
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(cached => cached || fetch(e.request))
  );
});
```

- [ ] **Step 4: Write `marco/manifest.json`**

```json
{
  "name": "AI Week 2026 · Marco",
  "short_name": "AI Week",
  "start_url": "./",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0ea5e9",
  "icons": [
    {
      "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%230ea5e9'/><text y='.9em' font-size='80' x='10'>🤖</text></svg>",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
```

- [ ] **Step 5: Commit**

```bash
git add yuri/sw.js yuri/manifest.json marco/sw.js marco/manifest.json
git commit -m "feat: add service workers and PWA manifests"
```

---

## Task 11: Final push, verify deploy, and test on mobile

**Files:** none (verification only)

- [ ] **Step 1: Push all commits**

```bash
git push
```

- [ ] **Step 2: Wait for Pages deploy**

```bash
gh run watch --repo nvl-yuri-paglierani/ai-week-2026
```

Expected: workflow completes with green checkmark.

- [ ] **Step 3: Verify Yuri URL**

Open `https://nvl-yuri-paglierani.github.io/ai-week-2026/yuri/` in desktop browser. Expected:
- App loads with purple header
- Day 1 grid shows all 17 talks
- Day 2 tab switches correctly
- All talk cards are tappable
- Detail view opens, notes textarea works
- Notes survive page refresh (localStorage)
- Download Note button generates `.md` file (write a test note first)

- [ ] **Step 4: Verify Marco URL**

Open `https://nvl-yuri-paglierani.github.io/ai-week-2026/marco/`. Same checklist with blue header and Marco's talks.

- [ ] **Step 5: Mobile install test (Android)**

On Android phone:
1. Open Chrome, navigate to Yuri URL
2. Tap ⋮ menu → "Add to Home Screen"
3. Confirm install
4. Open from home screen — expected: no browser chrome, purple standalone app
5. Enable airplane mode → reload — expected: app still loads from cache

- [ ] **Step 6: Mobile install test (iOS)**

On iPhone:
1. Open Safari, navigate to Yuri URL
2. Tap Share → "Add to Home Screen"
3. Open from home screen — expected: no Safari chrome

- [ ] **Step 7: Smoke test notes + export on mobile**

1. Tap a keynote talk
2. Write "test note" in the textarea
3. Press home, reopen app — note must still be there
4. Tap Download Note — `.md` file downloads to Files app
5. Open file — verify talk title and note text are present

- [ ] **Step 8: Repeat steps 5–7 for Marco URL**

- [ ] **Step 9: Final commit (if any fixes needed from mobile testing)**

```bash
git add -p
git commit -m "fix: mobile testing adjustments"
git push
```

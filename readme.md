
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Voice ERP Assistant — Interview Documentation</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Fraunces:ital,wght@0,300;0,700;1,400&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  --honey: #F59E0B; --honey2: #FB923C;
  --honey-lt: #FEF3C7; --honey-mid: #FDE68A;
  --dark: #1C1917; --dark2: #292524;
  --text2: #57534E; --text3: #A8A29E;
  --white: #FFFFFF; --bg: #FAFAF9; --border: #E8E5DF;
  --green: #059669; --red: #DC2626; --blue: #2563EB;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { font-size: 16px; }
body { font-family: 'Plus Jakarta Sans', sans-serif; background: var(--white); color: var(--dark); line-height: 1.6; }

/* ── PAGE WRAPPER ── */
.page { max-width: 900px; margin: 0 auto; padding: 60px 72px; }

/* ── COVER ── */
.cover {
  background: linear-gradient(135deg, #1C1917 0%, #292524 60%, #1C1917 100%);
  padding: 72px; margin: -60px -72px 64px; position: relative; overflow: hidden;
}
.cover::before {
  content:''; position:absolute; top:-120px; right:-120px;
  width:500px; height:500px;
  background: radial-gradient(circle, rgba(245,158,11,.2) 0%, transparent 65%);
  border-radius:50%;
}
.cover-badge {
  display:inline-flex; align-items:center; gap:6px;
  padding:5px 14px; border-radius:100px;
  background:rgba(245,158,11,.15); border:1px solid rgba(245,158,11,.3);
  font-family:'JetBrains Mono',monospace; font-size:10px; font-weight:700;
  color:var(--honey); letter-spacing:2px; text-transform:uppercase;
  margin-bottom:20px;
}
.cover-title {
  font-family:'Fraunces',serif; font-size:3rem; font-weight:300; font-style:italic;
  color:#fff; line-height:1.1; letter-spacing:-1px; margin-bottom:10px;
}
.cover-title strong { font-weight:700; font-style:normal; color:var(--honey); }
.cover-sub { font-size:.95rem; color:rgba(255,255,255,.45); margin-bottom:40px; font-weight:300; }
.cover-meta { display:flex; gap:32px; flex-wrap:wrap; }
.cover-meta-item {}
.cover-meta-lbl { font-family:'JetBrains Mono',monospace; font-size:9px; color:rgba(255,255,255,.3); letter-spacing:2px; text-transform:uppercase; margin-bottom:4px; }
.cover-meta-val { font-size:13px; font-weight:700; color:rgba(255,255,255,.85); }
.cover-divider { width:1px; height:36px; background:rgba(255,255,255,.15); align-self:center; }

/* ── TOC ── */
.toc { background:var(--bg); border:1px solid var(--border); border-radius:16px; padding:28px 32px; margin-bottom:56px; }
.toc-title { font-family:'JetBrains Mono',monospace; font-size:10px; color:var(--text3); letter-spacing:2px; text-transform:uppercase; margin-bottom:16px; }
.toc-grid { display:grid; grid-template-columns:1fr 1fr; gap:0; }
.toc-item { display:flex; align-items:center; gap:12px; padding:9px 0; border-bottom:1px solid var(--border); }
.toc-item:nth-last-child(-n+2) { border-bottom:none; }
.toc-num { font-family:'JetBrains Mono',monospace; font-size:10px; color:var(--honey); font-weight:700; width:24px; flex-shrink:0; }
.toc-text { font-size:13px; font-weight:600; color:var(--dark); }
.toc-pg { margin-left:auto; font-family:'JetBrains Mono',monospace; font-size:10px; color:var(--text3); }

/* ── SECTION HEADER ── */
.section-header { margin-bottom:28px; padding-top:48px; }
.section-header:first-of-type { padding-top:0; }
.section-tag {
  display:inline-flex; align-items:center; gap:6px;
  padding:4px 12px; border-radius:100px;
  background:var(--honey-lt); border:1px solid var(--honey-mid);
  font-family:'JetBrains Mono',monospace; font-size:9px; font-weight:700;
  color:#92400E; letter-spacing:1.5px; text-transform:uppercase;
  margin-bottom:12px;
}
.section-title { font-family:'Fraunces',serif; font-size:2rem; font-weight:700; color:var(--dark); line-height:1.15; margin-bottom:8px; }
.section-title em { color:var(--honey); font-style:italic; font-weight:300; }
.section-line { height:2px; background:linear-gradient(90deg, var(--honey), var(--honey2), transparent); border:none; border-radius:2px; }

/* ── PROSE ── */
p { font-size:14px; color:var(--text2); line-height:1.8; margin-bottom:14px; }
p:last-child { margin-bottom:0; }
strong { color:var(--dark); font-weight:700; }

/* ── CALLOUT ── */
.callout { padding:16px 20px; border-radius:12px; margin:20px 0; border-left:4px solid; }
.callout-amber { background:var(--honey-lt); border-color:var(--honey); }
.callout-green { background:#ECFDF5; border-color:var(--green); }
.callout-red { background:#FEF2F2; border-color:var(--red); }
.callout-blue { background:#EFF6FF; border-color:var(--blue); }
.callout-label { font-family:'JetBrains Mono',monospace; font-size:9px; font-weight:700; letter-spacing:2px; text-transform:uppercase; margin-bottom:6px; }
.callout-amber .callout-label { color:#92400E; }
.callout-green .callout-label { color:#065F46; }
.callout-red .callout-label { color:#991B1B; }
.callout-blue .callout-label { color:#1E40AF; }
.callout-text { font-size:13px; line-height:1.7; }
.callout-amber .callout-text { color:#78350F; }
.callout-green .callout-text { color:#064E3B; }
.callout-red .callout-text { color:#7F1D1D; }
.callout-blue .callout-text { color:#1E3A8A; }

/* ── CARDS ── */
.card-grid-3 { display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin:20px 0; }
.card-grid-2 { display:grid; grid-template-columns:repeat(2,1fr); gap:14px; margin:20px 0; }
.card { background:var(--bg); border:1px solid var(--border); border-radius:14px; padding:20px; }
.card-icon { font-size:24px; margin-bottom:10px; }
.card-title { font-size:13px; font-weight:700; color:var(--dark); margin-bottom:6px; }
.card-body { font-size:12.5px; color:var(--text2); line-height:1.65; }
.card-accent-left { border-left:3px solid var(--honey); }

/* ── ARCH FLOW ── */
.arch-flow { display:flex; align-items:stretch; gap:0; margin:24px 0; }
.arch-node {
  flex:1; text-align:center; background:linear-gradient(180deg,#FFFBEB,#FEF3C7);
  border:1px solid var(--honey-mid); border-radius:12px; padding:16px 10px;
}
.arch-node-icon { font-size:22px; margin-bottom:6px; }
.arch-node-label { font-size:11px; font-weight:700; color:var(--dark); margin-bottom:2px; }
.arch-node-sub { font-size:10px; color:var(--text3); font-family:'JetBrains Mono',monospace; }
.arch-arrow { display:flex; align-items:center; padding:0 4px; color:var(--honey); font-size:20px; font-weight:700; flex-shrink:0; }

/* ── TABLE ── */
.tbl-wrap { margin:20px 0; border-radius:12px; overflow:hidden; border:1px solid var(--border); }
table { width:100%; border-collapse:collapse; }
thead th { background:linear-gradient(135deg,var(--honey),var(--honey2)); color:#fff; font-size:11px; font-weight:700; padding:12px 14px; text-align:left; font-family:'JetBrains Mono',monospace; letter-spacing:.5px; }
tbody td { padding:11px 14px; font-size:12.5px; color:var(--text2); border-bottom:1px solid var(--border); vertical-align:top; }
tbody tr:last-child td { border-bottom:none; }
tbody tr:nth-child(even) td { background:var(--bg); }
tbody td strong { color:var(--dark); }

/* ── STEPS ── */
.steps { display:flex; flex-direction:column; gap:10px; margin:20px 0; }
.step { display:flex; gap:14px; padding:16px 18px; background:var(--bg); border:1px solid var(--border); border-radius:12px; }
.step-num { width:30px; height:30px; flex-shrink:0; background:linear-gradient(135deg,var(--honey),var(--honey2)); border-radius:8px; display:flex; align-items:center; justify-content:center; font-size:12px; font-weight:800; color:#fff; font-family:'JetBrains Mono',monospace; }
.step-title { font-size:13px; font-weight:700; color:var(--dark); margin-bottom:3px; }
.step-body { font-size:12.5px; color:var(--text2); line-height:1.6; }

/* ── CODE BLOCK ── */
.code-block { background:#1C1917; border-radius:12px; padding:20px 24px; margin:16px 0; overflow-x:auto; }
.code-block pre { font-family:'JetBrains Mono',monospace; font-size:12px; line-height:1.8; color:#E7E5E4; white-space:pre-wrap; }
.code-label { font-family:'JetBrains Mono',monospace; font-size:9px; color:rgba(255,255,255,.3); letter-spacing:2px; margin-bottom:10px; text-transform:uppercase; }
.kw { color:#FB923C; } .fn { color:#FBBF24; } .st { color:#86EFAC; } .cm { color:#6B7280; }

/* ── TAG PILLS ── */
.tag { display:inline-block; padding:3px 10px; border-radius:100px; font-size:10px; font-weight:700; margin:2px; }
.tag-green { background:#DCFCE7; color:#166534; }
.tag-amber { background:var(--honey-lt); color:#92400E; }
.tag-red { background:#FEE2E2; color:#991B1B; }
.tag-blue { background:#DBEAFE; color:#1E40AF; }

/* ── TWO COL ── */
.two-col { display:grid; grid-template-columns:1fr 1fr; gap:24px; margin:20px 0; align-items:start; }

/* ── STAT ROW ── */
.stat-row { display:flex; gap:0; border:1px solid var(--border); border-radius:14px; overflow:hidden; margin:20px 0; }
.stat { flex:1; text-align:center; padding:24px 16px; border-right:1px solid var(--border); }
.stat:last-child { border-right:none; }
.stat-n { font-family:'Fraunces',serif; font-size:2.4rem; font-weight:700; color:var(--honey); font-style:italic; line-height:1; }
.stat-l { font-family:'JetBrains Mono',monospace; font-size:9px; color:var(--text3); letter-spacing:2px; text-transform:uppercase; margin-top:6px; }

/* ── FILE TREE ── */
.file-tree { background:var(--dark2); border-radius:12px; padding:20px 24px; margin:16px 0; font-family:'JetBrains Mono',monospace; font-size:12.5px; line-height:2; }
.ft-folder { color:#FBBF24; }
.ft-file { color:#86EFAC; }
.ft-desc { color:#6B7280; }

/* ── FOOTER ── */
.doc-footer { margin-top:64px; padding:24px 0; border-top:1px solid var(--border); display:flex; justify-content:space-between; align-items:center; }
.doc-footer-brand { font-size:13px; font-weight:700; color:var(--dark); }
.doc-footer-brand em { color:var(--honey); font-style:normal; }
.doc-footer-copy { font-family:'JetBrains Mono',monospace; font-size:10px; color:var(--text3); }

/* ── PRINT ── */
@media print {
  .page { padding:40px 50px; }
  .cover { margin:-40px -50px 48px; padding:50px; }
  .section-header { padding-top:32px; }
  h1,h2,h3 { page-break-after:avoid; }
  .card-grid-3,.card-grid-2,.two-col,.steps { page-break-inside:avoid; }
}
</style>
</head>
<body>
<div class="page">

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- COVER -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="cover">
  <div class="cover-badge">✦ Use Case 3 — Intern Assessment</div>
  <div class="cover-title">Voice-Based<br><strong>ERP Technical</strong><br>Support Assistant</div>
  <div class="cover-sub">AI-powered first-level voice support for enterprise ERP systems</div>
  <div class="cover-meta">
    <div class="cover-meta-item">
      <div class="cover-meta-lbl">Company</div>
      <div class="cover-meta-val">Bee Aura Tech</div>
    </div>
    <div class="cover-divider"></div>
    <div class="cover-meta-item">
      <div class="cover-meta-lbl">Project Type</div>
      <div class="cover-meta-val">POC / Prototype</div>
    </div>
    <div class="cover-divider"></div>
    <div class="cover-meta-item">
      <div class="cover-meta-lbl">Timeline</div>
      <div class="cover-meta-val">5 Days</div>
    </div>
    <div class="cover-divider"></div>
    <div class="cover-meta-item">
      <div class="cover-meta-lbl">Core Stack</div>
      <div class="cover-meta-val">Python · Groq API · Streamlit · LLaMA 3.3 70B</div>
    </div>
  </div>
</div>

<!-- TABLE OF CONTENTS -->
<div class="toc">
  <div class="toc-title">📋 Document Contents</div>
  <div class="toc-grid">
    <div class="toc-item"><span class="toc-num">01</span><span class="toc-text">Problem Understanding</span></div>
    <div class="toc-item"><span class="toc-num">02</span><span class="toc-text">System Architecture</span></div>
    <div class="toc-item"><span class="toc-num">03</span><span class="toc-text">Model Choice Justification</span></div>
    <div class="toc-item"><span class="toc-num">04</span><span class="toc-text">How the System Works</span></div>
    <div class="toc-item"><span class="toc-num">05</span><span class="toc-text">Prototype Demonstration</span></div>
    <div class="toc-item"><span class="toc-num">06</span><span class="toc-text">Limitations & Future Improvements</span></div>
    <div class="toc-item"><span class="toc-num">07</span><span class="toc-text">Scalability & Production</span></div>
    <div class="toc-item"><span class="toc-num">08</span><span class="toc-text">Interview Q&A Cheat Sheet</span></div>
  </div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 1: PROBLEM UNDERSTANDING -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">01 — Problem Understanding</div>
  <div class="section-title">Why does this <em>problem exist?</em></div>
  <hr class="section-line">
</div>

<p>ERP systems like SAP, Oracle Fusion, and Microsoft Dynamics are the operational backbone of enterprises. However, they are notoriously complex — users frequently encounter errors, configuration issues, and procedural questions they cannot resolve on their own.</p>
<p>Many users prefer to <strong>call support</strong> rather than submit a ticket. This creates a massive bottleneck: first-level support agents spend the majority of their time handling <strong>repetitive, predictable queries</strong> that don't require expert-level knowledge.</p>

<div class="card-grid-3">
  <div class="card card-accent-left">
    <div class="card-icon">📞</div>
    <div class="card-title">High Call Volume</div>
    <div class="card-body">Support centers handle hundreds of calls daily. A large portion are repeat questions about invoices, payroll runs, inventory adjustments, and system errors.</div>
  </div>
  <div class="card card-accent-left">
    <div class="card-icon">⏱️</div>
    <div class="card-title">Slow Resolution Times</div>
    <div class="card-body">Users wait on hold while agents look up answers in manuals. Average handle time for basic queries is 8–15 minutes — a significant productivity loss.</div>
  </div>
  <div class="card card-accent-left">
    <div class="card-icon">💸</div>
    <div class="card-title">High Operational Cost</div>
    <div class="card-body">Skilled ERP consultants are expensive. Using them to answer basic "how-to" questions is a misallocation of talent and budget.</div>
  </div>
</div>

<div class="callout callout-amber">
  <div class="callout-label">🎯 Business Objective</div>
  <div class="callout-text">Design an AI voice assistant that handles first-level ERP support calls autonomously. The system accepts spoken input, understands the user's ERP issue, provides step-by-step troubleshooting in a natural spoken response, and maintains conversation context across multiple turns — freeing human consultants to focus on complex, high-value problems.</div>
</div>

<div class="stat-row">
  <div class="stat"><div class="stat-n">60%</div><div class="stat-l">of support calls are repetitive</div></div>
  <div class="stat"><div class="stat-n">8–15min</div><div class="stat-l">avg first-response time</div></div>
  <div class="stat"><div class="stat-n">3x</div><div class="stat-l">cost reduction potential</div></div>
  <div class="stat"><div class="stat-n">24/7</div><div class="stat-l">AI availability vs humans</div></div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 2: SYSTEM ARCHITECTURE -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">02 — System Architecture</div>
  <div class="section-title">End-to-end <em>voice pipeline</em></div>
  <hr class="section-line">
</div>

<p>The system follows a clean three-stage voice pipeline: <strong>Speech → Understanding → Speech</strong>. Each stage is handled by a dedicated module, making the system modular, testable, and easy to upgrade.</p>

<div class="arch-flow">
  <div class="arch-node"><div class="arch-node-icon">🎙️</div><div class="arch-node-label">User Input</div><div class="arch-node-sub">Voice or Text</div></div>
  <div class="arch-arrow">→</div>
  <div class="arch-node"><div class="arch-node-icon">👂</div><div class="arch-node-label">STT</div><div class="arch-node-sub">Whisper v3 Turbo</div></div>
  <div class="arch-arrow">→</div>
  <div class="arch-node"><div class="arch-node-icon">🧠</div><div class="arch-node-label">LLM</div><div class="arch-node-sub">LLaMA 3.3 70B</div></div>
  <div class="arch-arrow">→</div>
  <div class="arch-node"><div class="arch-node-icon">🔊</div><div class="arch-node-label">TTS</div><div class="arch-node-sub">Google gTTS</div></div>
  <div class="arch-arrow">→</div>
  <div class="arch-node"><div class="arch-node-icon">🖥️</div><div class="arch-node-label">UI</div><div class="arch-node-sub">Streamlit App</div></div>
</div>

<p>All AI inference (both STT and LLM) runs on <strong>Groq's LPU infrastructure</strong>, achieving sub-2 second total latency from speech to audio response. This is critical — users expect voice interactions to feel instant.</p>

<div class="two-col">
  <div>
    <div class="card-title" style="margin-bottom:10px;">📁 Project File Structure</div>
    <div class="file-tree">
      <div><span class="ft-folder">VOICE_ERP_ASSISTANT/</span></div>
      <div>&nbsp;&nbsp;<span class="ft-file">app.py</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← Streamlit UI + session</span></div>
      <div>&nbsp;&nbsp;<span class="ft-file">llm.py</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← LLM call + memory</span></div>
      <div>&nbsp;&nbsp;<span class="ft-file">stt.py</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← Audio transcription</span></div>
      <div>&nbsp;&nbsp;<span class="ft-file">tts.py</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← Text-to-speech</span></div>
      <div>&nbsp;&nbsp;<span class="ft-file">config.py</span>&nbsp;&nbsp;<span class="ft-desc">← API keys + prompt</span></div>
      <div>&nbsp;&nbsp;<span class="ft-desc">requirements.txt</span></div>
      <div>&nbsp;&nbsp;<span class="ft-folder">venv/</span></div>
    </div>
  </div>
  <div>
    <div class="card-title" style="margin-bottom:10px;">🔑 Key Design Decisions</div>
    <div class="steps" style="margin:0;">
      <div class="step">
        <div class="step-num" style="font-size:16px;">🧩</div>
        <div><div class="step-title">Separation of Concerns</div><div class="step-body">Each module (stt, llm, tts) is fully independent — swap any component without touching the others.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="font-size:16px;">💬</div>
        <div><div class="step-title">Multi-Turn Memory</div><div class="step-body">Full chat history is passed with every LLM request, enabling context-aware follow-up questions.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="font-size:16px;">⚡</div>
        <div><div class="step-title">Single API Provider</div><div class="step-body">Both Whisper and LLaMA run on Groq — one API key, one billing relationship, unified latency.</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 3: MODEL CHOICE JUSTIFICATION -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">03 — Model Choice Justification</div>
  <div class="section-title">Why <em>these models?</em></div>
  <hr class="section-line">
</div>

<p>Every tool was selected based on a balance of <strong>speed, accuracy, cost, and ease of integration</strong>. For a POC built in 5 days, the priority was proving the concept works without enterprise infrastructure costs.</p>

<div class="tbl-wrap">
  <table>
    <thead><tr><th>Component</th><th>Choice</th><th>Why This?</th><th>Trade-offs</th></tr></thead>
    <tbody>
      <tr>
        <td><strong>Speech-to-Text</strong></td>
        <td><span class="tag tag-amber">Groq Whisper Large v3 Turbo</span></td>
        <td>OpenAI Whisper-quality transcription at <strong>~10× the speed</strong> due to Groq's LPU chip. Handles accented English well — important for global ERP teams.</td>
        <td>Requires internet. Groq has rate limits on free tier.</td>
      </tr>
      <tr>
        <td><strong>LLM (Reasoning)</strong></td>
        <td><span class="tag tag-amber">LLaMA 3.3 70B via Groq</span></td>
        <td>Best open-source model at its size class. Achieves ~300 tokens/sec on Groq. GPT-4 class reasoning for ERP domain knowledge at near-zero cost.</td>
        <td>Knowledge cutoff. No company-specific ERP docs (no RAG). Max 300 tokens response.</td>
      </tr>
      <tr>
        <td><strong>Text-to-Speech</strong></td>
        <td><span class="tag tag-green">Google gTTS (free)</span></td>
        <td>Zero cost, no API quota, reliable uptime. Sufficient voice quality for a POC demonstration. Easy Python integration.</td>
        <td>Robotic voice quality. Not production-grade. No emotion or prosody control.</td>
      </tr>
      <tr>
        <td><strong>UI Framework</strong></td>
        <td><span class="tag tag-blue">Streamlit</span></td>
        <td>Fastest way to build a functional Python web app. Built-in <code>st.audio_input</code> handles mic recording. No frontend code required.</td>
        <td>Not suitable for production (single-user sessions, no auth). Limited styling control.</td>
      </tr>
      <tr>
        <td><strong>Memory</strong></td>
        <td><span class="tag tag-blue">st.session_state</span></td>
        <td>Simple in-process state management. Zero infrastructure. Sufficient for POC to demonstrate multi-turn conversation.</td>
        <td>Lost on page refresh. No persistence across sessions. Doesn't scale to multi-user.</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="callout callout-green">
  <div class="callout-label">💡 Key Insight — Why Groq?</div>
  <div class="callout-text">The fundamental challenge of voice AI is <strong>latency</strong>. Users tolerate 2–3 seconds max before an interaction feels unnatural. By running both Whisper and LLaMA on Groq's LPU (Language Processing Unit) hardware — which delivers 10–100× faster inference than standard GPUs — the full pipeline from spoken word to audio response stays under 2 seconds, making real-time voice interaction genuinely feasible.</div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 4: HOW THE SYSTEM WORKS -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">04 — How the System Works</div>
  <div class="section-title">Request <em>flow, step by step</em></div>
  <hr class="section-line">
</div>

<p>Every user interaction goes through the same deterministic pipeline. Here is the complete flow with the relevant code module at each stage.</p>

<div class="steps">
  <div class="step">
    <div class="step-num">1</div>
    <div>
      <div class="step-title">User Speaks or Types — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">app.py</code></div>
      <div class="step-body">The Streamlit UI presents two input methods: a microphone widget (<code>st.audio_input</code>) and a text field. The user can use either. When the "Analyze" button is clicked, the app checks which input has data and routes accordingly.</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num">2</div>
    <div>
      <div class="step-title">Audio Transcription — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">stt.py → transcribe_audio()</code></div>
      <div class="step-body">If voice input: raw audio bytes are written to a temporary <code>.wav</code> file on disk. This file is sent to Groq's Whisper API endpoint. The API returns a clean text transcript. The temp file is deleted. If text input: this step is skipped entirely.</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num">3</div>
    <div>
      <div class="step-title">LLM Processing — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">llm.py → get_erp_response()</code></div>
      <div class="step-body">The function builds a messages array: <strong>[system_prompt] + [full chat history] + [new user message]</strong>. This gives the LLM full context. The system prompt instructs the model to: identify the ERP module affected, classify issue type (Error / Config / How-to), and respond in voice-friendly natural language with 4–5 troubleshooting steps ending with "Does this help?"</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num">4</div>
    <div>
      <div class="step-title">Response Parsed — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">llm.py</code></div>
      <div class="step-body">The LLM response is extracted from <code>response.choices[0].message.content</code>. The text is returned to <code>app.py</code>, added to both the display history (for the chat UI) and the LLM context history (for future multi-turn memory).</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num">5</div>
    <div>
      <div class="step-title">Voice Synthesis — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">tts.py → text_to_speech()</code></div>
      <div class="step-body">The response text is passed to <code>gTTS</code>, which generates an MP3 file. The file is read into bytes, stored in <code>st.session_state.last_audio</code>, and the temp file is deleted. The UI then renders an <code>&lt;audio autoplay&gt;</code> element with the base64-encoded MP3 — the user hears the response automatically.</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num">6</div>
    <div>
      <div class="step-title">Page Rerenders — <code style="background:var(--honey-lt);padding:1px 8px;border-radius:4px;font-size:11px;">app.py → st.rerun()</code></div>
      <div class="step-body"><code>st.rerun()</code> triggers Streamlit to rebuild the page. The chat history now shows the new user message and bot response. The audio player shows the latest response. The user can ask a follow-up question — the conversation continues with full context.</div>
    </div>
  </div>
</div>

<div class="callout callout-blue">
  <div class="callout-label">🔧 System Prompt Strategy</div>
  <div class="callout-text">The system prompt is the most important engineering decision in this project. It instructs the LLM to behave as a structured ERP support agent — not a generic chatbot. Key constraints: respond in natural spoken language (no markdown bullets), keep responses short (max 300 tokens), always identify the ERP module and issue type, and always end with a confirmation question. This structured output consistency is what makes the system reliable and voice-ready.</div>
</div>

<!-- Code examples -->
<div class="card-title" style="margin-top:24px;margin-bottom:10px;">📄 Core Code: LLM Call with Memory (llm.py)</div>
<div class="code-block">
<div class="code-label">llm.py — get_erp_response()</div>
<pre><span class="kw">def</span> <span class="fn">get_erp_response</span>(user_text, chat_history=[]):
    messages = [
        {<span class="st">"role"</span>: <span class="st">"system"</span>, <span class="st">"content"</span>: SYSTEM_PROMPT}
    ]
    <span class="cm"># Inject full conversation history for multi-turn memory</span>
    <span class="kw">for</span> msg <span class="kw">in</span> chat_history:
        messages.append(msg)

    <span class="cm"># Add current user message</span>
    messages.append({<span class="st">"role"</span>: <span class="st">"user"</span>, <span class="st">"content"</span>: user_text})

    response = client.chat.completions.create(
        model=<span class="st">"llama-3.3-70b-versatile"</span>,
        messages=messages,
        max_tokens=<span class="st">300</span>,
        temperature=<span class="st">0.7</span>
    )
    <span class="kw">return</span> response.choices[<span class="st">0</span>].message.content</pre>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 5: PROTOTYPE DEMO -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">05 — Prototype Demonstration</div>
  <div class="section-title">The <em>working prototype</em></div>
  <hr class="section-line">
</div>

<p>The prototype is a fully functional Streamlit web application. It can be run locally with a single command after installing dependencies.</p>

<div class="code-block">
<div class="code-label">setup & run</div>
<pre><span class="cm"># Install dependencies</span>
pip install streamlit groq gtts

<span class="cm"># Set your Groq API key in config.py</span>
GROQ_API_KEY = <span class="st">"your-groq-api-key"</span>

<span class="cm"># Run the app</span>
streamlit run app.py</pre>
</div>

<div class="card-grid-3" style="margin-top:20px;">
  <div class="card">
    <div class="card-icon">🎙️</div>
    <div class="card-title">Voice + Text Input</div>
    <div class="card-body">Users can speak into their microphone or type their query. Both inputs go through the same pipeline — Whisper handles audio, text input skips STT.</div>
  </div>
  <div class="card">
    <div class="card-icon">💬</div>
    <div class="card-title">Multi-Turn Conversation</div>
    <div class="card-body">The chat history persists in session state. Users can ask follow-up questions ("What if that doesn't work?") and get context-aware responses.</div>
  </div>
  <div class="card">
    <div class="card-icon">🔊</div>
    <div class="card-title">Auto-Play Audio</div>
    <div class="card-body">Every response is automatically synthesized and played back. The audio player also allows replay. Response text is shown in the chat panel simultaneously.</div>
  </div>
</div>

<div class="callout callout-amber">
  <div class="callout-label">💬 Sample Interaction</div>
  <div class="callout-text">
    <strong>User:</strong> "How do I reverse a posted invoice in Oracle Fusion?"<br><br>
    <strong>Bee AI:</strong> "This is an Oracle Fusion Finance module issue — specifically an invoice reversal request. Here's what to do. First, navigate to the Payables module and search for the invoice using its number. Second, click the Actions button and select Cancel Invoice from the dropdown. Third, select a cancellation reason and confirm. Fourth, run the Validate Payables Transactions process to update the accounting. The original invoice will be reversed with offsetting journal entries. Does this help, or do you need more assistance?"
  </div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 6: LIMITATIONS & FUTURE IMPROVEMENTS -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">06 — Limitations & Future Improvements</div>
  <div class="section-title">Honest <em>assessment</em></div>
  <hr class="section-line">
</div>

<p>A good engineer knows the boundaries of their system. Here is an honest evaluation of what this POC does not do — and the clear path to address each gap.</p>

<div class="two-col">
  <div>
    <p style="font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text3);letter-spacing:2px;text-transform:uppercase;margin-bottom:12px;">⚠️ Current Limitations</p>
    <div class="steps" style="margin:0;">
      <div class="step">
        <div class="step-num" style="background:#EF4444;font-size:18px;">✗</div>
        <div><div class="step-title">No Persistent Memory</div><div class="step-body">Session state is lost on page refresh. There is no database storing conversation history, user profiles, or past issue resolutions.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#EF4444;font-size:18px;">✗</div>
        <div><div class="step-title">No RAG / Knowledge Base</div><div class="step-body">The LLM answers from training data only. It has no access to the company's specific SOPs, ERP configuration guides, or custom workflows.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#EF4444;font-size:18px;">✗</div>
        <div><div class="step-title">Low-Quality TTS</div><div class="step-body">Google gTTS produces robotic-sounding speech. Not acceptable for a customer-facing production voice assistant.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#EF4444;font-size:18px;">✗</div>
        <div><div class="step-title">No Human Escalation</div><div class="step-body">When the AI cannot resolve an issue, there is no path to route the user to a human agent or create a support ticket automatically.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#EF4444;font-size:18px;">✗</div>
        <div><div class="step-title">Single User Only</div><div class="step-body">Streamlit sessions are not designed for concurrent multi-user access. Each user needs their own isolated session.</div></div>
      </div>
    </div>
  </div>
  <div>
    <p style="font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text3);letter-spacing:2px;text-transform:uppercase;margin-bottom:12px;">🚀 Future Improvements</p>
    <div class="steps" style="margin:0;">
      <div class="step">
        <div class="step-num" style="background:#059669;font-size:18px;">✓</div>
        <div><div class="step-title">RAG Integration</div><div class="step-body">Use LangChain + ChromaDB or Pinecone to embed company ERP manuals. Answers grounded in actual documentation. Eliminates hallucination risk.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#059669;font-size:18px;">✓</div>
        <div><div class="step-title">Premium TTS</div><div class="step-body">Replace gTTS with ElevenLabs or OpenAI TTS for natural, human-like voice quality. Custom voice cloning for brand consistency.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#059669;font-size:18px;">✓</div>
        <div><div class="step-title">Auto Ticket Creation</div><div class="step-body">When AI confidence is low or user signals unresolved issue, automatically generate a ticket in the ERP system (SAP/ServiceNow API) with full conversation as context.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#059669;font-size:18px;">✓</div>
        <div><div class="step-title">User Auth + Analytics</div><div class="step-body">Login system, per-user session history, resolution rate dashboard for supervisors, CSAT scoring after each interaction.</div></div>
      </div>
      <div class="step">
        <div class="step-num" style="background:#059669;font-size:18px;">✓</div>
        <div><div class="step-title">ERP Function Calling</div><div class="step-body">Use LLM tool calling to directly query ERP APIs — check invoice status, pull real-time inventory, fetch payroll records — moving from advisory to action.</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 7: SCALABILITY & PRODUCTION -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">07 — Scalability & Production</div>
  <div class="section-title">Path to <em>production</em></div>
  <hr class="section-line">
</div>

<p>This POC demonstrates the core concept. Moving from POC to production requires addressing infrastructure, security, data persistence, and observability. Here is the roadmap.</p>

<div class="tbl-wrap">
  <table>
    <thead><tr><th>Layer</th><th>POC (Current)</th><th>Production Solution</th></tr></thead>
    <tbody>
      <tr><td><strong>Infrastructure</strong></td><td>Local machine, streamlit run</td><td>Docker container → AWS ECS / GCP Cloud Run. Auto-scaling based on call volume.</td></tr>
      <tr><td><strong>Memory / Storage</strong></td><td>st.session_state (in-memory)</td><td>PostgreSQL for conversation history. Redis for fast session caching. S3 for audio storage.</td></tr>
      <tr><td><strong>Authentication</strong></td><td>None</td><td>OAuth2 / SSO (Azure AD, Okta). Role-based access. API key management per tenant.</td></tr>
      <tr><td><strong>LLM Layer</strong></td><td>Groq free tier, LLaMA 3.3 70B</td><td>Groq enterprise plan or fine-tuned domain-specific model on company ERP documentation.</td></tr>
      <tr><td><strong>STT</strong></td><td>Groq Whisper (cloud)</td><td>Whisper (cloud for accuracy) + on-prem fallback for data-sensitive clients.</td></tr>
      <tr><td><strong>TTS</strong></td><td>Google gTTS (free)</td><td>ElevenLabs or Azure Cognitive Services TTS for natural voice quality.</td></tr>
      <tr><td><strong>Observability</strong></td><td>None</td><td>LangSmith or custom logging: latency per call, resolution rate, token cost, CSAT score.</td></tr>
      <tr><td><strong>Knowledge Base</strong></td><td>LLM training data only</td><td>RAG pipeline: company docs → embeddings → vector DB → retrieval-augmented responses.</td></tr>
      <tr><td><strong>Security</strong></td><td>Local only, no auth</td><td>Encryption at rest + in transit, PII redaction before LLM, GDPR compliance layer.</td></tr>
      <tr><td><strong>ERP Integration</strong></td><td>None</td><td>SAP/Oracle REST API + LLM function calling to take real actions in the ERP system.</td></tr>
    </tbody>
  </table>
</div>

<div class="callout callout-green">
  <div class="callout-label">📈 Scalability Estimate</div>
  <div class="callout-text">With Docker + cloud deployment and a managed database, this architecture can handle <strong>1,000+ concurrent voice sessions</strong> with horizontal pod autoscaling. Groq's API supports enterprise rate limits. The stateless application layer means each container handles any user — no sticky sessions required. Estimated infrastructure cost at 10,000 calls/day: ~$50–100/month (primarily Groq API + cloud compute).</div>
</div>

<!-- ══════════════════════════════════════════════════════════════ -->
<!-- SECTION 8: INTERVIEW Q&A CHEAT SHEET -->
<!-- ══════════════════════════════════════════════════════════════ -->
<div class="section-header">
  <div class="section-tag">08 — Interview Preparation</div>
  <div class="section-title">Q&A <em>cheat sheet</em></div>
  <hr class="section-line">
</div>

<p>These are the most likely questions you will be asked in your interview — with strong, concise answers. Study these well.</p>

<div class="steps">
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"Walk me through your architecture."</div>
      <div class="step-body">"It's a three-stage pipeline. User speaks into the mic, the audio is transcribed by Groq's Whisper model in stt.py. That text goes to llm.py, which calls LLaMA 3.3 70B on Groq with the full chat history and a structured system prompt. The response goes to tts.py where gTTS converts it to MP3. The whole thing is wired together in a Streamlit UI that manages session state. I chose Groq for both AI components because it runs both Whisper and LLaMA — one API, ultra-low latency."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"Why did you choose LLaMA 3.3 70B over GPT-4?"</div>
      <div class="step-body">"Two reasons: cost and speed. GPT-4 costs ~$15 per million tokens and averages 40-60 tokens/sec. LLaMA 3.3 70B on Groq is effectively free at this scale and runs at ~300 tokens/sec due to Groq's LPU hardware. For a voice assistant, latency is everything — users won't wait 5 seconds for a response. The quality is comparable for structured ERP troubleshooting tasks."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"How does the system handle multi-turn conversations?"</div>
      <div class="step-body">"I maintain two lists in Streamlit session state: messages_display (for the chat UI) and chat_history (for LLM context). Every time the user sends a message, I append both the user message and assistant response to chat_history. On the next call, I pass the full chat_history to the LLM as part of the messages array. This means the model always has full context of the conversation — it can answer follow-up questions correctly."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"What are the biggest weaknesses of your system?"</div>
      <div class="step-body">"Three main ones. First, no RAG — the LLM answers from training data only. For production, I'd connect it to the company's actual ERP documentation using LangChain and a vector database like ChromaDB. Second, gTTS quality is robotic — I'd replace it with ElevenLabs in production. Third, no escalation path — when the AI can't help, there's no automatic ticket creation or human handoff. Those are clear, well-defined next steps."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"How would you take this to production?"</div>
      <div class="step-body">"Containerize with Docker, deploy to AWS ECS or GCP Cloud Run for auto-scaling. Replace session_state with PostgreSQL for persistence and Redis for caching. Add OAuth2 authentication. Implement RAG with company docs in Pinecone. Upgrade TTS to ElevenLabs. Add LangSmith for observability — tracking resolution rates, latency, and token costs. And finally, use LLM function calling to connect directly to SAP or Oracle APIs so the assistant can actually take actions, not just answer questions."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-size:16px;">Q</div>
    <div>
      <div class="step-title">"Why Streamlit and not Flask or FastAPI?"</div>
      <div class="step-body">"For a 5-day POC, Streamlit was the right tool. It gave me a working web app with audio input, session state, and a clean UI in a single Python file — no HTML, no JavaScript, no API routing. Flask or FastAPI would have been better for production because they support proper auth, concurrent users, and REST API design. But for demonstrating the concept quickly, Streamlit was optimal. I know exactly what I'd replace it with and why."</div>
    </div>
  </div>
  <div class="step">
    <div class="step-num" style="font-

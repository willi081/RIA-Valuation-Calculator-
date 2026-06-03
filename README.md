# RIA-Valuation-Calculator-
RIA Valuation Calucator and Deal Structure 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RIA Practice Valuation Calculator | OneAscent Financial</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --dark: #1A3A2A; --mid: #1D9E75; --light: #D4EFE5; --light2: #E8F7F0;
    --gray1: #F5F5F5; --gray2: #E0E0E0; --text: #1A1A1A; --muted: #666;
    --white: #fff; --blue: #1351AA; --red: #C0392B;
  }
  body { font-family: Arial, sans-serif; font-size: 14px; color: var(--text); background: #F0F4F2; }
  .page { max-width: 960px; margin: 0 auto; padding: 24px 16px 48px; }



  .tab-bar { display: flex; gap: 3px; background: var(--dark); padding: 4px 6px; border-radius: 8px 8px 0 0; }
  .tab-btn { flex: 1; padding: 9px 6px; font-size: 13px; font-weight: 600; text-align: center;
    background: transparent; color: rgba(255,255,255,.6); border: none; cursor: pointer;
    border-radius: 5px; transition: all .15s; }
  .tab-btn.active { background: var(--mid); color: white; }
  .tab-btn:hover:not(.active) { background: rgba(255,255,255,.1); color: white; }
  .tab-panel { display: none; background: white; border-radius: 0 0 10px 10px;
    border: 1.5px solid var(--gray2); border-top: none; padding: 24px; }
  .tab-panel.active { display: block; }

  .section-title { font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: .07em;
    color: var(--mid); border-bottom: 2px solid var(--light); padding-bottom: 6px; margin: 20px 0 14px; }
  .section-title:first-child { margin-top: 0; }

  .input-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .input-grid.triple { grid-template-columns: 1fr 1fr 1fr; }
  @media(max-width:600px) { .input-grid, .input-grid.triple { grid-template-columns: 1fr; } }
  .field { display: flex; flex-direction: column; gap: 5px; }
  .field label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); }
  .field input[type=text], .field input[type=number], .field select {
    padding: 8px 10px; border: 1.5px solid var(--gray2); border-radius: 6px;
    font-size: 14px; font-family: Arial; color: var(--blue); font-weight: 600;
    background: #FAFEFF; transition: border-color .15s; }
  .field select { cursor: pointer; appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath fill='%231351AA' d='M1 1l5 5 5-5'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 10px center; padding-right: 28px; }
  .field input:focus, .field select:focus { outline: none; border-color: var(--mid); background: white; }
  .field .hint { font-size: 11px; color: var(--muted); margin-top: 2px; line-height: 1.4; }

  .slider-row { display: flex; align-items: center; gap: 10px; }
  .slider-row input[type=range] { flex: 1; accent-color: var(--mid); }
  .slider-val { font-size: 14px; font-weight: 700; color: var(--dark); min-width: 48px; text-align: right; }

  .risk-table { width: 100%; border-collapse: collapse; margin-top: 4px; }
  .risk-table th { background: var(--dark); color: white; font-size: 11px; font-weight: 700;
    text-transform: uppercase; padding: 8px 10px; text-align: left; }
  .risk-table td { padding: 8px 10px; border-bottom: 1px solid var(--gray2); vertical-align: top; }
  .risk-table tr:nth-child(even) td { background: var(--gray1); }
  .risk-table input[type=number] { width: 56px; text-align: center; padding: 5px 6px;
    border: 1.5px solid var(--gray2); border-radius: 5px; font-weight: 700; color: var(--blue); font-size: 13px; }
  .risk-table .hint { font-size: 11px; color: var(--muted); margin-top: 3px; line-height: 1.35; }

  .result-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin: 16px 0; }
  @media(max-width:560px){ .result-grid { grid-template-columns: 1fr; } }
  .card { border-radius: 8px; padding: 14px 16px; }
  .card.dark { background: var(--dark); color: white; }
  .card.mid  { background: var(--mid); color: white; }
  .card.light { background: var(--light); color: var(--dark); }
  .card-label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .05em; opacity: .8; margin-bottom: 5px; }
  .card-val   { font-size: 26px; font-weight: 700; }
  .card-sub   { font-size: 11px; opacity: .7; margin-top: 3px; }

  .method-block { border: 1.5px solid var(--gray2); border-radius: 8px; padding: 16px; margin-bottom: 14px; }
  .method-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
  .method-title { font-size: 14px; font-weight: 700; color: var(--dark); }
  .badge { font-size: 11px; font-weight: 600; padding: 3px 10px; border-radius: 20px; }
  .badge-green { background: var(--light); color: var(--mid); }
  .badge-blue  { background: #E3EEF9; color: var(--blue); }
  .method-row  { display: flex; justify-content: space-between; align-items: baseline; }
  .method-val  { font-size: 20px; font-weight: 700; color: var(--dark); }
  .method-range{ font-size: 12px; color: var(--muted); margin-top: 2px; }
  .method-meta { text-align: right; font-size: 12px; color: var(--muted); line-height: 1.6; }
  .callout { background: var(--light2); border-left: 4px solid var(--mid); border-radius: 0 6px 6px 0;
    padding: 10px 14px; font-size: 12px; color: #2D5A45; line-height: 1.6; margin-top: 10px; }

  .bar-chart { margin: 16px 0; }
  .bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; }
  .bar-name { width: 140px; font-size: 12px; color: var(--muted); flex-shrink: 0; }
  .bar-track { flex: 1; background: var(--gray1); border-radius: 4px; height: 22px; overflow: hidden; }
  .bar-fill  { height: 100%; border-radius: 4px; transition: width .4s ease; display: flex; align-items: center; padding-left: 8px; }
  .bar-fill span { font-size: 11px; font-weight: 700; color: white; white-space: nowrap; }

  .deal-table { width: 100%; border-collapse: collapse; margin-top: 8px; }
  .deal-table th { background: var(--dark); color: white; font-size: 11px; font-weight: 700;
    text-transform: uppercase; padding: 8px 10px; text-align: left; }
  .deal-table th:not(:first-child) { text-align: right; }
  .deal-table td { padding: 9px 10px; border-bottom: 1px solid var(--gray2); font-size: 13px; }
  .deal-table td:not(:first-child) { text-align: right; }
  .deal-table tr:nth-child(even) td { background: var(--gray1); }
  .deal-table tr.total td { background: var(--dark); color: white; font-weight: 700; }

  .tranche-table { width: 100%; border-collapse: collapse; margin-top: 8px; }
  .tranche-table th { background: var(--dark); color: white; font-size: 11px; padding: 8px 10px; text-align: center; }
  .tranche-table th:first-child { text-align: left; }
  .tranche-table td { padding: 9px 10px; border-bottom: 1px solid var(--gray2); font-size: 13px; text-align: center; }
  .tranche-table td:first-child { text-align: left; }
  .tranche-table tr:nth-child(even) td { background: var(--gray1); }
  .tranche-table tr.total-row td { background: var(--mid); color: white; font-weight: 700; }

  .ownership-viz { margin: 16px 0; }
  .own-row { display: flex; height: 32px; border-radius: 6px; overflow: hidden; margin-bottom: 6px; }
  .own-seg { display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700;
    color: white; transition: width .4s ease; white-space: nowrap; overflow: hidden; }

  .run-btn { width: 100%; padding: 12px; background: var(--mid); color: white; border: none;
    border-radius: 7px; font-size: 15px; font-weight: 700; cursor: pointer; margin-top: 16px;
    letter-spacing: .02em; transition: background .15s; }
  .run-btn:hover { background: #168A62; }

  hr.div { border: none; border-top: 1.5px solid var(--gray2); margin: 20px 0; }
  .note-box { background: #FFFBEC; border: 1px solid #F0D060; border-radius: 6px;
    padding: 10px 14px; font-size: 12px; color: #6B5500; line-height: 1.6; margin-top: 12px; }

  /* Definitions section */
  .defs-section { margin-top: 32px; background: white; border-radius: 10px;
    border: 1.5px solid var(--gray2); padding: 24px; }
  .defs-section h2 { font-size: 14px; font-weight: 700; color: var(--dark);
    text-transform: uppercase; letter-spacing: .06em; margin-bottom: 16px;
    padding-bottom: 8px; border-bottom: 2px solid var(--light); }
  .def-group { margin-bottom: 24px; }
  .def-group-title { font-size: 11px; font-weight: 700; text-transform: uppercase;
    letter-spacing: .06em; color: var(--mid); margin-bottom: 10px; }
  .def-item { display: grid; grid-template-columns: 220px 1fr; gap: 12px;
    padding: 10px 0; border-bottom: 1px solid var(--gray2); }
  .def-item:last-child { border-bottom: none; }
  .def-term { font-size: 13px; font-weight: 700; color: var(--dark); }
  .def-desc { font-size: 13px; color: #444; line-height: 1.6; }
  @media(max-width:600px) { .def-item { grid-template-columns: 1fr; gap: 4px; } }
  /* OneAscent branding */
  .oa-header { background: var(--dark); border-radius: 10px 10px 0 0; overflow: hidden; margin-bottom: 0; }
  .oa-topbar { background: var(--mid); padding: 8px 28px; display: flex; align-items: center; justify-content: space-between; }
  .oa-topbar-left { display: flex; align-items: center; gap: 10px; }
  .oa-wordmark { font-size: 13px; font-weight: 700; color: white; letter-spacing: .06em; text-transform: uppercase; }
  .oa-divider-v { width: 1px; height: 16px; background: rgba(255,255,255,.35); }
  .oa-tagline { font-size: 11px; color: rgba(255,255,255,.75); letter-spacing: .03em; }
  .oa-topbar-right { font-size: 11px; color: rgba(255,255,255,.65); }
  .oa-hero { padding: 20px 28px 18px; }
  .oa-hero h1 { font-size: 22px; font-weight: 700; color: white; margin-bottom: 5px; }
  .oa-hero p  { font-size: 13px; color: rgba(255,255,255,.7); line-height: 1.5; }
  .oa-hero-meta { display: flex; gap: 16px; margin-top: 10px; flex-wrap: wrap; }
  .oa-pill { font-size: 11px; font-weight: 600; color: rgba(255,255,255,.8);
    background: rgba(255,255,255,.12); border-radius: 20px; padding: 3px 10px;
    border: 1px solid rgba(255,255,255,.2); }
  .oa-footer { margin-top: 32px; background: var(--dark); border-radius: 10px;
    padding: 20px 28px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
  .oa-footer-left { display: flex; flex-direction: column; gap: 4px; }
  .oa-footer-brand { font-size: 14px; font-weight: 700; color: white; letter-spacing: .04em; }
  .oa-footer-sub { font-size: 12px; color: rgba(255,255,255,.55); }
  .oa-footer-right { font-size: 11px; color: rgba(255,255,255,.45); text-align: right; max-width: 420px; line-height: 1.6; }
  .oa-footer-links { display: flex; gap: 16px; margin-top: 8px; }
  .oa-footer-links a { font-size: 12px; color: var(--mid); text-decoration: none; }
  .oa-footer-links a:hover { text-decoration: underline; }
  @media(max-width:600px) { .oa-topbar { flex-direction: column; align-items: flex-start; gap: 4px; }
    .oa-footer { flex-direction: column; } .oa-footer-right { text-align: left; } }

</style>
</head>
<body>
<div class="page">

<div class="oa-header">
  <div class="oa-topbar">
    <div class="oa-topbar-left">
      <span class="oa-wordmark">OneAscent Financial</span>
      <span class="oa-divider-v"></span>
      <span class="oa-tagline">Advisory Business Development Series</span>
    </div>
    <span class="oa-topbar-right">Advisor Resource &nbsp;·&nbsp; Internal Use</span>
  </div>
  <div class="oa-hero">
    <h1>RIA Practice Valuation Calculator</h1>
    <p>Multi-method valuation with deal structure modeling and succession planning frameworks for faith-led RIA advisors.</p>
    <div class="oa-hero-meta">
      <span class="oa-pill">Revenue &amp; EBITDA Multiples</span>
      <span class="oa-pill">Deal Structure Modeling</span>
      <span class="oa-pill">Tranche Schedules</span>
      <span class="oa-pill">Quality Score Rationale</span>
    </div>
  </div>
</div>

<div class="tab-bar">
  <button class="tab-btn active" onclick="showTab('inputs')">Practice Inputs</button>
  <button class="tab-btn" onclick="showTab('valuation')">Valuation</button>
  <button class="tab-btn" onclick="showTab('deal')">Deal Structure</button>
  <button class="tab-btn" onclick="showTab('tranches')">Tranche Model</button>
</div>

<!-- ══ INPUTS ══════════════════════════════════════════════════════════════ -->
<div class="tab-panel active" id="panel-inputs">
  <div class="section-title">Revenue &amp; Financials</div>
  <div class="input-grid">
    <div class="field">
      <label>Total AUM ($M)</label>
      <input type="number" id="aum" value="120" step="5" oninput="calc()">
      <span class="hint">Total assets under management in millions</span>
    </div>
    <div class="field">
      <label>Average Fee Rate (%)</label>
      <input type="number" id="fee_rate" value="0.85" step="0.05" oninput="calc()">
      <span class="hint">Blended advisory fee rate (e.g. 0.85)</span>
    </div>
    <div class="field">
      <label>Gross Revenue ($K) — TTM</label>
      <input type="number" id="gross_rev" value="1020" step="10" oninput="calc()">
      <span class="hint">Trailing 12-month gross revenue in thousands</span>
    </div>
    <div class="field">
      <label>EBITDA Margin (%)</label>
      <div class="slider-row">
        <input type="range" id="ebitda_margin" min="10" max="55" value="32" step="1"
          oninput="document.getElementById('margin_num').value=this.value; document.getElementById('m_out').textContent=this.value+'%'; calc()">
        <input type="number" id="margin_num" value="32" min="10" max="55" step="1"
          style="width:60px;text-align:center;padding:5px 6px;border:1.5px solid var(--gray2);border-radius:6px;font-weight:700;color:var(--blue);font-size:13px;"
          oninput="document.getElementById('ebitda_margin').value=this.value; document.getElementById('m_out').textContent=this.value+'%'; calc()">
        <span class="slider-val" id="m_out">32%</span>
      </div>
      <span class="hint">Operating profit margin — use slider or type directly</span>
    </div>
    <div class="field">
      <label>Recurring Revenue (%)</label>
      <div class="slider-row">
        <input type="range" id="recurring" min="50" max="100" value="88" step="1" oninput="sl('recurring','r_out',v=>v+'%'); calc()">
        <span class="slider-val" id="r_out">88%</span>
      </div>
    </div>
    <div class="field">
      <label>Client Retention (%)</label>
      <div class="slider-row">
        <input type="range" id="retention" min="80" max="100" value="94" step="1" oninput="sl('retention','ret_out',v=>v+'%'); calc()">
        <span class="slider-val" id="ret_out">94%</span>
      </div>
    </div>
  </div>

  <div class="section-title">Practice Profile</div>
  <div class="input-grid triple">
    <div class="field">
      <label>Years in Business</label>
      <input type="number" id="years" value="18" oninput="calc()">
    </div>
    <div class="field">
      <label>Number of Advisors</label>
      <input type="number" id="advisors" value="3" oninput="calc()">
    </div>
    <div class="field">
      <label>Total Clients</label>
      <input type="number" id="clients" value="185" oninput="calc()">
    </div>
    <div class="field">
      <label>Average Client Age</label>
      <input type="number" id="client_age" value="62" oninput="calc()">
      <span class="hint">Used for client demographics scoring</span>
    </div>
  </div>

  <div class="section-title">Risk Factors &nbsp;<span style="font-size:11px;font-weight:400;color:var(--muted);">Enter a score 1–5 &nbsp;(1 = Best · 5 = Worst)</span></div>
  <table class="risk-table">
    <thead><tr><th style="width:30%">Factor</th><th style="width:10%;text-align:center">Score</th><th>Guidance</th></tr></thead>
    <tbody>
      <tr>
        <td><strong>Key-Person Risk</strong></td>
        <td style="text-align:center"><input type="number" id="r_keyperson" value="2" min="1" max="5" step="1" oninput="clamp(this); calc()"></td>
        <td><div class="hint">1 = Team runs independently &nbsp;·&nbsp; 3 = Moderate founder role &nbsp;·&nbsp; 5 = Fully founder-dependent</div></td>
      </tr>
      <tr>
        <td><strong>Client Concentration</strong></td>
        <td style="text-align:center"><input type="number" id="r_concentration" value="2" min="1" max="5" step="1" oninput="clamp(this); calc()"></td>
        <td><div class="hint">1 = Well diversified — no single client dominates &nbsp;·&nbsp; 3 = Moderate concentration — several meaningful relationships &nbsp;·&nbsp; 5 = High concentration — few clients represent most of revenue</div></td>
      </tr>
      <tr>
        <td><strong>Growth Trend (3yr)</strong></td>
        <td style="text-align:center"><input type="number" id="r_growth" value="2" min="1" max="5" step="1" oninput="clamp(this); calc()"></td>
        <td><div class="hint">1 = 10%+ AUM growth/yr &nbsp;·&nbsp; 3 = 5–10%/yr &nbsp;·&nbsp; 5 = Declining AUM</div></td>
      </tr>
      <tr>
        <td><strong>Client Demographics</strong></td>
        <td style="text-align:center"><input type="number" id="r_demographics" value="3" min="1" max="5" step="1" oninput="clamp(this); calc()"></td>
        <td><div class="hint">1 = Avg age &lt;55 &nbsp;·&nbsp; 3 = 55–65 &nbsp;·&nbsp; 5 = &gt;70 average age</div></td>
      </tr>
      <tr>
        <td><strong>Practice Infrastructure</strong></td>
        <td style="text-align:center"><input type="number" id="r_infra" value="2" min="1" max="5" step="1" oninput="clamp(this); calc()"></td>
        <td><div class="hint">1 = Documented, scalable processes &nbsp;·&nbsp; 3 = Moderate &nbsp;·&nbsp; 5 = Everything in the owner's head</div></td>
      </tr>
    </tbody>
  </table>
  <button class="run-btn" onclick="showTab('valuation')">Run Valuation →</button>
</div>

<!-- ══ VALUATION ════════════════════════════════════════════════════════════ -->
<div class="tab-panel" id="panel-valuation">
  <div class="section-title">Blended Valuation</div>
  <div class="result-grid">
    <div class="card dark"><div class="card-label">Mid-Point Value</div><div class="card-val" id="v_mid">—</div><div class="card-sub">Blended 50/50</div></div>
    <div class="card light"><div class="card-label">Conservative</div><div class="card-val" id="v_low">—</div><div class="card-sub">–15% from mid</div></div>
    <div class="card light"><div class="card-label">Optimistic</div><div class="card-val" id="v_high">—</div><div class="card-sub">+18% from mid</div></div>
  </div>

  <div class="section-title">Quality Score</div>
  <div class="result-grid" style="grid-template-columns:1fr 1fr;margin-bottom:12px;">
    <div class="card mid"><div class="card-label">Practice Score</div><div class="card-val" id="v_score">—</div><div class="card-sub">Out of 100</div></div>
    <div class="card light"><div class="card-label">Multiple Adjustment</div><div class="card-val" id="v_adj">—</div><div class="card-sub">Applied to both methods</div></div>
  </div>
  <div id="score_rationale" style="border:1.5px solid var(--gray2);border-radius:8px;overflow:hidden;"></div>

  <hr class="div">
  <div class="section-title">By Methodology</div>

  <div class="method-block">
    <div class="method-header">
      <span class="method-title">Revenue Multiple</span>
      <span class="badge badge-green">Most common</span>
    </div>
    <div class="method-row">
      <div><div class="method-val" id="rv_val">—</div><div class="method-range" id="rv_range">—</div></div>
      <div class="method-meta">Multiple: <strong id="rv_mult">—</strong>x TTM revenue</div>
    </div>
    <div class="callout">Industry range 1.5–3.5x. Strong retention, recurring revenue, and low key-person risk push toward the upper end.</div>
  </div>

  <div class="method-block">
    <div class="method-header">
      <span class="method-title">EBITDA Multiple</span>
      <span class="badge badge-blue">PE/Institutional</span>
    </div>
    <div class="method-row">
      <div><div class="method-val" id="eb_val">—</div><div class="method-range" id="eb_range">—</div></div>
      <div class="method-meta">Multiple: <strong id="eb_mult">—</strong>x adjusted EBITDA</div>
    </div>
    <div class="callout">Industry range 5–12x. Larger institutionalized practices command higher multiples. Solo shops: 5–7x.</div>
  </div>

  <div class="section-title">Comparison</div>
  <div class="bar-chart" id="val_bars"></div>

  <button class="run-btn" onclick="showTab('deal')">Model Deal Structure →</button>
</div>

<!-- ══ DEAL STRUCTURE ═══════════════════════════════════════════════════════ -->
<div class="tab-panel" id="panel-deal">
  <div class="section-title">Deal Parameters</div>
  <div class="input-grid">
    <div class="field">
      <label>Transaction Type</label>
      <select id="deal_type_txt" onchange="applyDealDefaults(); calcDeal()">
        <option value="full_third_party">Full Sale — Third Party</option>
        <option value="full_internal">Full Sale — Internal (Team Buyout)</option>
        <option value="partial_junior">Partial Sale — Junior Advisor Buy-In</option>
        <option value="gradual">Gradual Buyout — Multiple Advisors</option>
        <option value="equity_grant">Equity Grant / Sweat Equity</option>
      </select>
      <span class="hint">See definitions below for detail on each type</span>
    </div>
    <div class="field">
      <label>% of Business Being Sold</label>
      <div class="slider-row">
        <input type="range" id="pct_sold" min="5" max="100" value="100" step="5" oninput="sl('pct_sold','pct_out',v=>v+'%'); calcDeal()">
        <span class="slider-val" id="pct_out">100%</span>
      </div>
    </div>
    <div class="field">
      <label>Internal Discount (%)</label>
      <input type="number" id="int_disc" value="0" min="0" max="30" step="1" oninput="calcDeal()">
      <span class="hint">0% for third-party; 10–20% for internal/junior deals</span>
    </div>
    <div class="field">
      <label>Down Payment (%)</label>
      <div class="slider-row">
        <input type="range" id="down_pct" min="0" max="80" value="30" step="5" oninput="sl('down_pct','down_out',v=>v+'%'); calcDeal()">
        <span class="slider-val" id="down_out">30%</span>
      </div>
    </div>
    <div class="field">
      <label>Earn-Out (%)</label>
      <div class="slider-row">
        <input type="range" id="earnout_pct" min="0" max="40" value="15" step="5" oninput="sl('earnout_pct','eo_out',v=>v+'%'); calcDeal()">
        <span class="slider-val" id="eo_out">15%</span>
      </div>
    </div>
    <div class="field">
      <label>Seller Note Rate (%)</label>
      <input type="number" id="note_rate" value="6.5" min="0" max="15" step="0.25" oninput="calcDeal()">
    </div>
    <div class="field">
      <label>Earn-Out Period (years)</label>
      <input type="number" id="earnout_yrs" value="2" min="1" max="5" oninput="calcDeal()">
    </div>
    <div class="field">
      <label>Seller Note Term (years)</label>
      <input type="number" id="note_term" value="5" min="1" max="10" oninput="calcDeal()">
    </div>
    <div class="field">
      <label>Transition Period (months)</label>
      <input type="number" id="transition_mos" value="24" min="6" max="60" step="6" oninput="calcDeal()">
    </div>
    <div class="field">
      <label>Transition Comp ($K/yr)</label>
      <input type="number" id="transition_comp" value="120" min="0" step="10" oninput="calcDeal()">
    </div>
  </div>

  <hr class="div">
  <div class="section-title">Deal Summary</div>
  <table class="deal-table">
    <thead><tr><th>Component</th><th>Amount</th><th>% of Deal</th><th>Timing</th></tr></thead>
    <tbody id="deal_rows"></tbody>
  </table>
  <div id="deal_note" class="callout" style="margin-top:14px;"></div>

  <button class="run-btn" onclick="showTab('tranches')">Model Tranche Schedule →</button>
</div>

<!-- ══ TRANCHES ═════════════════════════════════════════════════════════════ -->
<div class="tab-panel" id="panel-tranches">
  <div class="section-title">Tranche Configuration</div>
  <div class="input-grid">
    <div class="field">
      <label>Number of Tranches</label>
      <input type="number" id="num_tranches" value="3" min="2" max="5" step="1" oninput="calcTranches()">
    </div>
    <div class="field">
      <label>Equity at Closing (%)</label>
      <input type="number" id="close_equity" value="0" min="0" max="50" step="5" oninput="calcTranches()">
      <span class="hint">% transferred immediately at close (0 if all tranches are deferred)</span>
    </div>
    <div class="field">
      <label>Tranche Pricing Method</label>
      <select id="val_method" onchange="calcTranches()">
        <option value="formula">Formula-Based (AUM-Indexed)</option>
        <option value="fixed">Fixed Price</option>
        <option value="reappraised">Re-Appraised Each Tranche</option>
      </select>
      <span class="hint">See definitions below</span>
    </div>
    <div class="field">
      <label>AUM Growth Assumption (%/yr)</label>
      <input type="number" id="aum_growth" value="7" min="0" max="25" step="1" oninput="calcTranches()">
      <span class="hint">Used to project AUM hurdles at each tranche date</span>
    </div>
    <div class="field">
      <label>Acceleration Option</label>
      <select id="accel_option" onchange="calcTranches()">
        <option value="yes">Yes — buyer can purchase early at 5% premium</option>
        <option value="no">No — fixed schedule only</option>
      </select>
      <span class="hint">See definitions below</span>
    </div>
    <div class="field">
      <label>AUM Hurdle Required?</label>
      <select id="aum_hurdle_yn" onchange="calcTranches()">
        <option value="yes">Yes — AUM milestone required per tranche</option>
        <option value="no">No — time-based only</option>
      </select>
    </div>
  </div>

  <hr class="div">
  <div class="section-title">Ownership Transfer Schedule</div>
  <div class="ownership-viz" id="own_viz"></div>

  <table class="tranche-table">
    <thead><tr><th>Tranche</th><th>Equity %</th><th>Cumulative %</th><th>Amount</th><th>AUM Hurdle ($M)</th><th>Notes</th></tr></thead>
    <tbody id="tranche_rows"></tbody>
  </table>

  <div id="tranche_notes" class="callout" style="margin-top:14px;"></div>
</div>

</div><!-- /page -->

<!-- ══ DEFINITIONS ══════════════════════════════════════════════════════════ -->
<div class="defs-section">
  <h2>Definitions &amp; Reference Guide</h2>

  <div class="def-group">
    <div class="def-group-title">Transaction Types</div>
    <div class="def-item">
      <div class="def-term">Full Sale — Third Party</div>
      <div class="def-desc">Complete sale of 100% of the practice to an outside buyer — strategic acquirer, PE-backed aggregator, or another RIA. Typically commands the highest multiple with no internal discount. Expect 60–120 day LOI-to-close, full due diligence, and a structured earn-out to bridge any valuation gap.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Full Sale — Internal (Team Buyout)</div>
      <div class="def-desc">The existing advisory team purchases the practice from the founder. Usually carries a 10–15% internal discount versus market value in recognition of the buyers' sweat equity and lower transition risk. Seller financing via a seller note at below-market rates is typical.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Partial Sale — Junior Advisor Buy-In</div>
      <div class="def-desc">A junior advisor purchases a minority stake (typically 10–30%) as a first step toward full ownership. Discount of 15–20% is common. Must include a clearly defined path to majority ownership and a buy-sell agreement to govern future transactions. Without a written roadmap, junior advisors often leave at year 5–7.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Gradual Buyout — Multiple Advisors</div>
      <div class="def-desc">A group of advisors acquires equity over 5–10 years in installment tranches. Discount of 10–12% is typical. Each tranche should have a defined pricing method, AUM milestone, and right of first refusal to prevent partial interests from being sold externally.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Equity Grant / Sweat Equity</div>
      <div class="def-desc">Equity awarded as compensation — no cash changes hands. Discount of 20–30% vs. market value. Common structures include profits interests (no immediate tax for LLCs), restricted stock grants (taxable at vesting), or phantom equity (cash-equivalent, no actual ownership). Requires tax counsel — structure has material consequences for both parties.</div>
    </div>
  </div>

  <div class="def-group">
    <div class="def-group-title">Tranche Pricing Methods</div>
    <div class="def-item">
      <div class="def-term">Formula-Based (AUM-Indexed)</div>
      <div class="def-desc">Each tranche is priced using a pre-agreed formula — typically the closing revenue multiple applied to TTM revenue at the tranche date. Protects the seller if AUM grows and protects the buyer if it declines. Widely considered the fairest structure for multi-year buyouts. No third-party appraisal needed.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Fixed Price</div>
      <div class="def-desc">All tranches are priced at the valuation established at closing, regardless of what happens to AUM or revenue in the interim. Simpler to administer and gives the seller certainty. Works best when both parties expect stable or growing AUM and want to avoid future pricing disputes.</div>
    </div>
    <div class="def-item">
      <div class="def-term">Re-Appraised Each Tranche</div>
      <div class="def-desc">An independent valuation is conducted before each tranche transaction. Most accurate but also the most expensive and contentious — appraisers can disagree, and the process can delay or derail tranches. Best reserved for complex situations or where there's a meaningful disagreement about future value at the time of signing.</div>
    </div>
  </div>

  <div class="def-group">
    <div class="def-group-title">Acceleration Option</div>
    <div class="def-item">
      <div class="def-term">Yes — Early Purchase at 5% Premium</div>
      <div class="def-desc">The buyer has the option to purchase remaining tranches ahead of the scheduled dates by paying a 5% premium to the formula price. Gives the seller liquidity optionality and gives the buyer full ownership flexibility. The premium compensates the seller for accelerated timing and loss of remaining transition comp.</div>
    </div>
    <div class="def-item">
      <div class="def-term">No — Fixed Schedule Only</div>
      <div class="def-desc">Tranches trigger only on the pre-agreed dates and milestones. No early purchase allowed. Creates more certainty around transition timeline for the seller, but limits the buyer's ability to consolidate ownership if the business grows faster than expected.</div>
    </div>
  </div>
</div>

<script>
function v(id) { return parseFloat(document.getElementById(id).value) || 0; }
function s(id) { return document.getElementById(id).value || ''; }
function set(id, val) { const el = document.getElementById(id); if (el) el.textContent = val; }
function sl(id, outId, fmt) {
  document.getElementById(outId).textContent = fmt(document.getElementById(id).value);
}
function clamp(el) {
  let n = parseFloat(el.value);
  if (n < 1) el.value = 1;
  if (n > 5) el.value = 5;
}
function fmt$(n) {
  if (n >= 1000000) return '$' + (n/1000000).toFixed(2) + 'M';
  if (n >= 1000)    return '$' + Math.round(n/1000).toLocaleString() + 'K';
  return '$' + Math.round(n).toLocaleString();
}
function fmtPct(n) { return (n*100).toFixed(1) + '%'; }

function showTab(id) {
  document.querySelectorAll('.tab-btn').forEach((b, i) => {
    b.classList.toggle('active', ['inputs','valuation','deal','tranches'][i] === id);
  });
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  document.getElementById('panel-' + id).classList.add('active');
  if (id === 'valuation') { calc(); drawBars(); }
  if (id === 'deal') calcDeal();
  if (id === 'tranches') calcTranches();
}

// Auto-populate deal defaults when transaction type changes
function applyDealDefaults() {
  const type = s('deal_type_txt');
  const defaults = {
    full_third_party: { disc: 0,  down: 40, eo: 20, rate: 6.5, term: 5,  mos: 18, comp: 150 },
    full_internal:    { disc: 12, down: 25, eo: 10, rate: 5.5, term: 6,  mos: 24, comp: 120 },
    partial_junior:   { disc: 17, down: 20, eo: 10, rate: 5.0, term: 7,  mos: 36, comp: 100 },
    gradual:          { disc: 12, down: 15, eo: 5,  rate: 5.5, term: 7,  mos: 36, comp: 100 },
    equity_grant:     { disc: 25, down: 0,  eo: 0,  rate: 0,   term: 5,  mos: 12, comp: 0   },
  };
  const d = defaults[type];
  if (!d) return;
  document.getElementById('int_disc').value = d.disc;
  document.getElementById('down_pct').value = d.down;
  document.getElementById('down_out').textContent = d.down + '%';
  document.getElementById('earnout_pct').value = d.eo;
  document.getElementById('eo_out').textContent = d.eo + '%';
  document.getElementById('note_rate').value = d.rate;
  document.getElementById('note_term').value = d.term;
  document.getElementById('transition_mos').value = d.mos;
  document.getElementById('transition_comp').value = d.comp;
  // Sync pct_sold slider for partial/equity
  if (type === 'partial_junior') {
    document.getElementById('pct_sold').value = 25;
    document.getElementById('pct_out').textContent = '25%';
  } else if (type === 'equity_grant') {
    document.getElementById('pct_sold').value = 20;
    document.getElementById('pct_out').textContent = '20%';
  } else if (type === 'gradual') {
    document.getElementById('pct_sold').value = 100;
    document.getElementById('pct_out').textContent = '100%';
  } else {
    document.getElementById('pct_sold').value = 100;
    document.getElementById('pct_out').textContent = '100%';
  }
}

let _vals = {};

function buildRationale(riskAvg, score, qualAdj, retention, recurring, margin, years, advisors) {
  const el = document.getElementById('score_rationale');
  if (!el) return;

  // Score band
  let band, bandColor;
  if (score >= 80)      { band = 'Strong';      bandColor = '#1D9E75'; }
  else if (score >= 65) { band = 'Average';     bandColor = '#185FA5'; }
  else if (score >= 50) { band = 'Below Average'; bandColor = '#BA7517'; }
  else                  { band = 'Weak';         bandColor = '#C04040'; }

  // Build factor rows
  const factors = [
    {
      label: 'Key-Person Risk',
      score: v('r_keyperson'),
      good: 'Team operates independently — minimal key-person discount expected.',
      mid:  'Some founder dependency — buyers will price in transition risk.',
      bad:  'High founder dependency — significant discount likely; buyers want strong earn-out protection.'
    },
    {
      label: 'Client Concentration',
      score: v('r_concentration'),
      good: 'Well-diversified book — no single relationship dominates revenue.',
      mid:  'Moderate concentration — a few meaningful relationships that need active transition planning.',
      bad:  'High concentration — loss of one or two clients could materially impair value post-close.'
    },
    {
      label: 'Growth Trend',
      score: v('r_growth'),
      good: 'Strong growth trajectory — buyers will pay a premium for momentum.',
      mid:  'Steady growth — meets market expectations; no premium or discount.',
      bad:  'Flat or declining AUM — buyers will push for lower multiples and larger earn-outs.'
    },
    {
      label: 'Client Demographics',
      score: v('r_demographics'),
      good: 'Young client base — long revenue runway, lower near-term attrition risk.',
      mid:  'Mid-range client age — some attrition expected; transition planning is important.',
      bad:  'Aging client base — meaningful attrition risk over the earn-out window; buyers will discount.'
    },
    {
      label: 'Practice Infrastructure',
      score: v('r_infra'),
      good: 'Documented, scalable processes — reduces integration risk and increases buyer confidence.',
      mid:  'Moderate infrastructure — functional but room to improve before going to market.',
      bad:  'Underdeveloped systems — buyers see execution risk; invest 12–18 months here before transacting.'
    },
  ];

  // Additional financial factor notes
  const finNotes = [];
  if (retention >= 0.96) finNotes.push({ icon: '+', text: 'Exceptional client retention (96%+) — adds to revenue multiple.' });
  else if (retention < 0.90) finNotes.push({ icon: '−', text: 'Below-average retention (under 90%) — reduces revenue multiple.' });
  if (recurring >= 0.90) finNotes.push({ icon: '+', text: 'High recurring revenue (90%+) — strong positive signal for institutional buyers.' });
  else if (recurring < 0.80) finNotes.push({ icon: '−', text: 'Lower recurring revenue mix — reduces multiple; buyers prefer fee-based books.' });
  if (margin >= 0.35) finNotes.push({ icon: '+', text: 'Strong EBITDA margin (35%+) — premium EBITDA multiple supported.' });
  else if (margin < 0.20) finNotes.push({ icon: '−', text: 'Below-average EBITDA margin — review cost structure before going to market.' });
  if (advisors >= 3) finNotes.push({ icon: '+', text: 'Multi-advisor team — reduces key-person concentration and supports higher multiple.' });
  if (years >= 15) finNotes.push({ icon: '+', text: 'Established practice (15+ years) — track record reduces buyer perceived risk.' });

  function rowColor(s) {
    if (s <= 2) return '#E8F7F0';
    if (s <= 3) return '#FEF9EC';
    return '#FEF0EE';
  }
  function iconColor(s) {
    if (s <= 2) return '#1D9E75';
    if (s <= 3) return '#BA7517';
    return '#C04040';
  }
  function icon(s) {
    if (s <= 2) return '✓';
    if (s <= 3) return '~';
    return '✗';
  }
  function rationale(f) {
    if (f.score <= 2) return f.good;
    if (f.score <= 3) return f.mid;
    return f.bad;
  }

  let html = `<div style="background:${bandColor};color:white;padding:10px 14px;display:flex;justify-content:space-between;align-items:center;">
    <span style="font-size:13px;font-weight:700;">Score Rationale</span>
    <span style="font-size:13px;font-weight:700;">${score}/100 &nbsp;·&nbsp; ${band}</span>
  </div>`;

  // Risk factor rows
  factors.forEach(f => {
    html += `<div style="display:grid;grid-template-columns:160px 32px 1fr;align-items:start;gap:8px;padding:10px 14px;border-bottom:1px solid var(--gray2);background:${rowColor(f.score)};">
      <div style="font-size:12px;font-weight:700;color:#333;">${f.label}</div>
      <div style="font-size:16px;font-weight:700;color:${iconColor(f.score)};text-align:center;">${icon(f.score)}</div>
      <div style="font-size:12px;color:#444;line-height:1.5;">${rationale(f)}</div>
    </div>`;
  });

  // Financial factor notes
  if (finNotes.length > 0) {
    html += `<div style="padding:10px 14px;border-bottom:1px solid var(--gray2);background:#F8F8F8;">
      <div style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.05em;color:#888;margin-bottom:8px;">Financial Factors</div>`;
    finNotes.forEach(n => {
      const c = n.icon === '+' ? '#1D9E75' : '#C04040';
      html += `<div style="display:flex;gap:8px;align-items:baseline;margin-bottom:5px;">
        <span style="font-size:14px;font-weight:700;color:${c};min-width:14px;">${n.icon}</span>
        <span style="font-size:12px;color:#444;line-height:1.5;">${n.text}</span>
      </div>`;
    });
    html += `</div>`;
  }

  // Bottom summary
  const adjSign = qualAdj >= 0 ? '+' : '';
  html += `<div style="padding:10px 14px;background:#F2F2F2;font-size:12px;color:#555;line-height:1.6;">
    <strong>Net effect:</strong> ${adjSign}${Math.round(qualAdj*100)}% adjustment applied to base multiples.
    ${qualAdj >= 0.1 ? 'This practice scores well — position it with confidence going into any buyer conversation.' :
      qualAdj <= -0.1 ? 'Address the flagged items above before going to market — each one is an opportunity to close the gap.' :
      'Practice is in line with market averages — no material premium or discount expected on quality alone.'}
  </div>`;

  el.innerHTML = html;
}


function calc() {
  const aum      = v('aum');
  const grossRev = v('gross_rev');
  const margin   = v('ebitda_margin') / 100;
  const recurring= v('recurring') / 100;
  const retention= v('retention') / 100;

  const riskAvg  = (v('r_keyperson') + v('r_concentration') + v('r_growth') + v('r_demographics') + v('r_infra')) / 5;
  const qualScore= Math.round(100 - (riskAvg - 1) / 4 * 70);
  const qualAdj  = (qualScore - 65) / 100;

  // Revenue multiple
  let revBase = grossRev > 2000 ? 2.8 : grossRev > 1000 ? 2.3 : 1.8;
  if (retention >= 0.96) revBase += 0.2;
  else if (retention < 0.90) revBase -= 0.2;
  if (recurring >= 0.90) revBase += 0.15;
  else if (recurring < 0.80) revBase -= 0.15;
  const revMult = Math.max(1.5, Math.min(3.5, revBase + qualAdj * 1.2));
  const revVal  = grossRev * revMult * 1000;

  // EBITDA multiple
  let ebBase = aum > 200 ? 8 : aum > 100 ? 7 : 6;
  const ebMult = Math.max(5, Math.min(12, ebBase + qualAdj * 3));
  const ebitda = grossRev * margin;
  const ebVal  = ebitda * ebMult * 1000;

  // Blend 50/50 (AUM method removed)
  const blended = revVal * 0.5 + ebVal * 0.5;
  const low  = blended * 0.85;
  const high = blended * 1.18;

  _vals = { revVal, ebVal, blended, revMult, ebMult, ebitda, margin, grossRev, aum };

  set('v_mid',   fmt$(blended));
  set('v_low',   fmt$(low));
  set('v_high',  fmt$(high));
  set('v_score', qualScore);
  set('v_adj',   (qualAdj >= 0 ? '+' : '') + Math.round(qualAdj * 100) + '% on multiples');
  buildRationale(riskAvg, qualScore, qualAdj, retention, recurring, margin, v('years'), v('advisors'));
  set('rv_val',  fmt$(revVal));
  set('rv_range', fmt$(revVal*0.85) + ' – ' + fmt$(revVal*1.15));
  set('rv_mult', revMult.toFixed(2));
  set('eb_val',  fmt$(ebVal));
  set('eb_range', fmt$(ebVal*0.85) + ' – ' + fmt$(ebVal*1.15));
  set('eb_mult', ebMult.toFixed(1));
}

function drawBars() {
  if (!_vals.blended) return;
  const max = Math.max(_vals.revVal, _vals.ebVal);
  const bars = [
    { name: 'Revenue Multiple', val: _vals.revVal, color: '#1D9E75' },
    { name: 'EBITDA Multiple',  val: _vals.ebVal,  color: '#185FA5' },
  ];
  document.getElementById('val_bars').innerHTML = bars.map(b => `
    <div class="bar-row">
      <div class="bar-name">${b.name}</div>
      <div class="bar-track">
        <div class="bar-fill" style="width:${Math.round(b.val/max*100)}%;background:${b.color}">
          <span>${fmt$(b.val)}</span>
        </div>
      </div>
    </div>`).join('');
}

function calcDeal() {
  if (!_vals.blended) calc();
  const blended  = _vals.blended;
  const pctSold  = v('pct_sold') / 100;
  const intDisc  = v('int_disc') / 100;
  const downPct  = v('down_pct') / 100;
  const eoPct    = v('earnout_pct') / 100;
  const notePct  = Math.max(0, 1 - downPct - eoPct);
  const noteRate = v('note_rate') / 100;
  const noteTerm = v('note_term');
  const eoYrs    = v('earnout_yrs');
  const transMos = v('transition_mos');
  const transComp= v('transition_comp');

  const dealVal = blended * pctSold * (1 - intDisc);
  const downAmt = dealVal * downPct;
  const eoAmt   = dealVal * eoPct;
  const noteAmt = dealVal * notePct;

  let annualNote = '—';
  if (noteAmt > 0 && noteRate > 0 && noteTerm > 0) {
    annualNote = fmt$(noteAmt * noteRate / (1 - Math.pow(1 + noteRate, -noteTerm)) * 1000);
  }
  const transTotal = transComp * transMos / 12;

  const rows = [
    ['Effective Deal Value',        fmt$(dealVal),            '100%',           'Baseline'],
    ['Down Payment',                fmt$(downAmt),            fmtPct(downPct),  'At closing'],
    ['Earn-Out',                    fmt$(eoAmt),              fmtPct(eoPct),    `Over ${eoYrs} yr(s) — performance contingent`],
    ['Seller Note',                 fmt$(noteAmt),            fmtPct(notePct),  `${noteTerm} yrs @ ${v('note_rate').toFixed(2)}%`],
    ['Approx. Annual Note Payment', annualNote,               '—',              'Per amortization schedule'],
    ['Transition Comp (total)',      fmt$(transTotal * 1000),  '—',              `${transMos} months`],
  ];

  document.getElementById('deal_rows').innerHTML =
    rows.map((r, i) => {
      const isTot = i === 0;
      return `<tr class="${isTot?'total':''}"><td>${r[0]}</td><td>${r[1]}</td><td>${r[2]}</td><td style="font-size:12px;color:${isTot?'#fff':'#666'}">${r[3]}</td></tr>`;
    }).join('')
    + `<tr class="total"><td>Total Guaranteed Proceeds</td><td>${fmt$(downAmt + noteAmt)}</td><td>—</td><td></td></tr>`;

  const typeLabels = {
    full_third_party: 'Third-party sale — no internal discount. Full market valuation with earn-out bridge for any valuation gap.',
    full_internal:    `Internal discount of ${v('int_disc')}% applied. Below-market seller note rate is an additional benefit to the buying team.`,
    partial_junior:   `Junior advisor buy-in — ${v('int_disc')}% internal discount applied. Ensure a written path to majority ownership is in the agreement.`,
    gradual:          `Gradual buyout — ${v('int_disc')}% internal discount across tranches. Use a formula-based pricing method to avoid renegotiation disputes.`,
    equity_grant:     'Equity grant / sweat equity structure. No cash at closing. Work with a tax attorney — profits interest vs. restricted stock has material consequences for both parties.',
  };
  document.getElementById('deal_note').textContent = typeLabels[s('deal_type_txt')] || '';
}

function calcTranches() {
  if (!_vals.blended) calc();
  const blended   = _vals.blended;
  const pctSold   = v('pct_sold') / 100;
  const intDisc   = v('int_disc') / 100;
  const dealVal   = blended * pctSold * (1 - intDisc);
  const numT      = Math.min(5, Math.max(2, Math.round(v('num_tranches'))));
  const closeEq   = v('close_equity') / 100;
  const aum       = _vals.aum;
  const growth    = v('aum_growth') / 100;
  const hasHurdle = s('aum_hurdle_yn').startsWith('yes');
  const valMethod = s('val_method');
  const accel     = s('accel_option');

  const remainEq     = pctSold - closeEq;
  const eqPerTranche = numT > 0 ? remainEq / numT : 0;

  const rows = [];
  let cumEq = 0;

  if (closeEq > 0) {
    cumEq += closeEq;
    rows.push({ label: 'At Closing', eq: closeEq, cum: cumEq, amt: dealVal * (closeEq / pctSold), hurdle: null, note: 'Transferred at close' });
  }
  for (let i = 1; i <= numT; i++) {
    cumEq += eqPerTranche;
    const projAUM = hasHurdle ? aum * Math.pow(1 + growth, i) : null;
    rows.push({
      label: `Tranche ${i} — Year ${i}`,
      eq: eqPerTranche, cum: cumEq,
      amt: dealVal * (eqPerTranche / pctSold),
      hurdle: projAUM,
      note: hasHurdle ? `AUM ≥ $${projAUM.toFixed(1)}M required` : 'Time-based — no hurdle'
    });
  }

  document.getElementById('tranche_rows').innerHTML =
    rows.map(r => `<tr>
      <td>${r.label}</td>
      <td>${fmtPct(r.eq)}</td>
      <td>${fmtPct(r.cum)}</td>
      <td>${fmt$(r.amt)}</td>
      <td>${r.hurdle ? '$' + r.hurdle.toFixed(1) + 'M' : 'None'}</td>
      <td style="font-size:12px;color:#666">${r.note}</td>
    </tr>`).join('')
    + `<tr class="total-row"><td>Total</td><td>${fmtPct(pctSold)}</td><td>${fmtPct(pctSold)}</td><td>${fmt$(dealVal)}</td><td>—</td><td></td></tr>`;

  // Ownership viz
  const colors = ['#1D9E75','#185FA5','#BA7517','#6B3DC1','#C04040'];
  let vizHtml = '<div style="font-size:11px;color:#666;margin-bottom:6px;">Ownership transfer by tranche:</div><div class="own-row">';
  rows.forEach((r, i) => {
    const w = Math.round(r.eq / pctSold * 100);
    vizHtml += `<div class="own-seg" style="width:${w}%;background:${colors[i%colors.length]}" title="${r.label}: ${fmtPct(r.eq)}">${w > 8 ? fmtPct(r.eq) : ''}</div>`;
  });
  const remaining = 1 - pctSold;
  if (remaining > 0.01) vizHtml += `<div class="own-seg" style="width:${Math.round(remaining*100)}%;background:#D0D0D0;color:#555">${remaining > 0.08 ? fmtPct(remaining)+' retained' : ''}</div>`;
  vizHtml += '</div>';
  document.getElementById('own_viz').innerHTML = vizHtml;

  // Dynamic notes based on selections
  const notes = [];
  if (valMethod === 'formula') notes.push('Formula pricing: each tranche priced at the closing revenue multiple × TTM revenue at the tranche date — adjusts for growth or decline without a new appraisal.');
  if (valMethod === 'fixed')   notes.push('Fixed pricing: all tranches set at closing valuation. Simple and certain — but the buyer benefits if AUM grows significantly and the seller benefits if AUM declines.');
  if (valMethod === 'reappraised') notes.push('Re-appraised pricing: independent appraisal before each tranche. Most accurate but expensive and can create delays — use a pre-agreed appraiser selection process to avoid disputes.');
  if (accel === 'yes') notes.push('Acceleration option active: buyer may purchase remaining tranches early at a 5% premium to the formula price. Compensates seller for timing acceleration and lost transition comp.');
  if (hasHurdle) notes.push('AUM hurdles are contingencies, not forfeitures — if missed, the tranche defers 12 months and the buyer gets a second window before the seller can seek alternatives.');
  notes.push('Right of first refusal: include an ROFR clause in all tranche agreements to prevent any partial interest from being sold to an unvetted third party mid-deal.');
  document.getElementById('tranche_notes').innerHTML = notes.map(n => '• ' + n).join('<br><br>');
}

calc();
</script>

<div class="oa-footer">
  <div class="oa-footer-left">
    <span class="oa-footer-brand">OneAscent Financial</span>
    <span class="oa-footer-sub">Advisory Business Development &nbsp;·&nbsp; Advisor Experience Team</span>
    <div class="oa-footer-links">
      <a href="https://oneascent.com" target="_blank" rel="noopener">oneascent.com</a>
      <a href="mailto:advisors@oneascent.com">Contact Us</a>
    </div>
  </div>
  <div class="oa-footer-right">
    This calculator is for educational and planning purposes only. Values produced are estimates based on industry benchmarks and should not be relied upon as a formal appraisal or financial advice. Consult qualified legal, tax, and valuation professionals before entering any transaction.
  </div>
</div>

</body>
</html>

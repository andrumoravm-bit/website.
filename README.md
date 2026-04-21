<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MineralBoard v2 — Precios Minerales USD/kg | MPPDEMIB</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;600;700&family=DM+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#080c14;--bg2:#0f1520;--card:#141c2c;--cardH:#1a2540;--brd:#1c2a44;--t1:#e2e8f0;--t2:#7a8ba0;--t3:#4a5568;--blue:#3b82f6;--cyan:#06b6d4;--grn:#10b981;--grnB:rgba(16,185,129,.07);--red:#ef4444;--redB:rgba(239,68,68,.07);--gold:#f59e0b;--chart:#0b1018;--grid:rgba(30,45,74,.3);--bull:#10b981;--bullB:#059669;--bear:#ef4444;--bearB:#dc2626;--tog:#1e2d4a;--knob:#3b82f6;--noise:.3;--accent:#6366f1;--accentB:rgba(99,102,241,.08)}
[data-theme=light]{--bg:#f0f2f5;--bg2:#fff;--card:#f8f9fb;--cardH:#eef1f6;--brd:#d1d9e6;--t1:#1a202c;--t2:#5a6677;--t3:#8896ab;--blue:#2563eb;--cyan:#0891b2;--grn:#059669;--grnB:rgba(5,150,105,.07);--red:#dc2626;--redB:rgba(220,38,38,.07);--gold:#d97706;--chart:#fff;--grid:rgba(0,0,0,.05);--bull:#059669;--bullB:#047857;--bear:#dc2626;--bearB:#b91c1c;--tog:#d1d9e6;--knob:#2563eb;--noise:0;--accent:#4f46e5;--accentB:rgba(79,70,229,.06)}
*{margin:0;padding:0;box-sizing:border-box}::-webkit-scrollbar{width:5px}::-webkit-scrollbar-track{background:var(--bg2)}::-webkit-scrollbar-thumb{background:var(--t3);border-radius:3px}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--t1);min-height:100vh;transition:background .4s,color .4s}
body::before{content:'';position:fixed;inset:0;background:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.03'/%3E%3C/svg%3E");pointer-events:none;z-index:9999;opacity:var(--noise)}
.M{font-family:'JetBrains Mono',monospace}

/* HEADER */
.hdr{background:var(--bg2);border-bottom:1px solid var(--brd);padding:10px 20px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:100}
.logo{font-weight:700;font-size:18px;background:linear-gradient(135deg,var(--cyan),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.sub{font-size:9px;color:var(--t3);text-transform:uppercase;letter-spacing:.8px;max-width:560px;line-height:1.35}
.hR{display:flex;align-items:center;gap:10px}
.thm{display:flex;align-items:center;gap:6px;cursor:pointer;user-select:none}.trk{width:40px;height:20px;background:var(--tog);border-radius:10px;position:relative;border:1px solid var(--brd)}.knb{width:14px;height:14px;background:var(--knob);border-radius:50%;position:absolute;top:2px;left:2px;transition:transform .3s cubic-bezier(.4,0,.2,1)}[data-theme=light] .knb{transform:translateX(20px);background:var(--gold)}
.sts{display:flex;align-items:center;gap:5px;font-size:10px;padding:3px 8px;border-radius:4px;border:1px solid}.sts.ok{color:var(--grn);background:var(--grnB);border-color:rgba(16,185,129,.15)}.sts.sim{color:var(--gold);background:rgba(245,158,11,.06);border-color:rgba(245,158,11,.15)}.sts.err{color:var(--red);background:var(--redB);border-color:rgba(239,68,68,.15)}
.dot{width:6px;height:6px;border-radius:50%;animation:p 1.5s ease infinite}.sts.ok .dot{background:var(--grn)}.sts.sim .dot{background:var(--gold)}.sts.err .dot{background:var(--red)}@keyframes p{0%,100%{opacity:1}50%{opacity:.4}}
.clk{font-size:11px;color:var(--t2)}.cnt{font-size:9px;color:var(--t3);background:var(--card);padding:3px 7px;border-radius:3px;border:1px solid var(--brd)}

/* TOOLBAR */
.tb{padding:6px 20px;display:flex;align-items:center;gap:6px;border-bottom:1px solid var(--brd);background:var(--bg2);flex-wrap:wrap}
.btn{font-size:10px;padding:4px 10px;border-radius:4px;border:1px solid var(--brd);background:0;color:var(--t2);cursor:pointer;transition:all .2s;font-family:'DM Sans',sans-serif}.btn:hover{border-color:var(--blue);color:var(--t1)}.btn.a{background:var(--blue);border-color:var(--blue);color:#fff}
.btn-update{background:linear-gradient(135deg,var(--cyan),var(--blue));border:none;color:#fff;padding:5px 14px;font-weight:600;gap:4px;display:flex;align-items:center;font-size:10px;border-radius:4px;cursor:pointer;transition:all .2s;font-family:'DM Sans',sans-serif}.btn-update:hover{opacity:.85;transform:scale(1.02)}.btn-update:active{transform:scale(.98)}.btn-update.loading{opacity:.6;pointer-events:none}
.btn-update .spinner{width:12px;height:12px;border:2px solid rgba(255,255,255,.3);border-top-color:#fff;border-radius:50%;animation:sp .6s linear infinite;display:none}.btn-update.loading .spinner{display:inline-block}.btn-update.loading .btn-icon{display:none}
.sep{width:1px;height:18px;background:var(--brd)}

/* TAB BAR */
.tabs{display:flex;gap:0;border-bottom:1px solid var(--brd);background:var(--bg2)}
.tab{padding:8px 16px;font-size:11px;color:var(--t2);cursor:pointer;border-bottom:2px solid transparent;transition:all .2s;font-weight:500}.tab:hover{color:var(--t1);background:var(--cardH)}.tab.a{color:var(--blue);border-bottom-color:var(--blue);background:var(--card)}

/* MINERAL STRIP */
.sbar{display:flex;gap:0;padding:0;overflow-x:auto;border-bottom:1px solid var(--brd);background:var(--bg2)}
.si{padding:8px 14px;border-right:1px solid var(--brd);min-width:120px;cursor:pointer;flex-shrink:0;transition:background .2s}.si:hover{background:var(--cardH)}.si.a{background:var(--card);border-bottom:2px solid var(--blue)}
.sn{font-size:10px;color:var(--t3);text-transform:uppercase;letter-spacing:.5px}.sp{font-size:14px;font-weight:600}.sc{font-size:10px}.up{color:var(--grn)}.dn{color:var(--red)}

/* MAIN LAYOUT */
.ml{display:grid;grid-template-columns:1fr 340px;height:calc(100vh - 200px)}

/* CHART AREA */
.ca{padding:14px 18px;display:flex;flex-direction:column;overflow:hidden;min-height:0}
.ch{display:flex;justify-content:space-between;margin-bottom:10px;flex-wrap:wrap;gap:6px}.ci{width:34px;height:34px;border-radius:7px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700}.cn{font-size:20px;font-weight:700}.cu{font-size:10px;color:var(--t3)}.cp{font-size:26px;font-weight:700;text-align:right}.cc{font-size:12px;text-align:right}
.ccs{display:flex;gap:3px;margin-bottom:8px;align-items:center;flex-wrap:wrap}.ccb{font-size:9px;padding:3px 9px;border-radius:3px;border:1px solid var(--brd);background:0;color:var(--t2);cursor:pointer;font-family:'JetBrains Mono',monospace}.ccb.a{background:var(--blue);border-color:var(--blue);color:#fff}
.badge{font-size:9px;padding:2px 7px;border-radius:3px;border:1px solid;margin-left:auto}.badge.ok{color:var(--grn);border-color:rgba(16,185,129,.3)}.badge.sim{color:var(--gold);border-color:rgba(245,158,11,.3)}
.ccon{flex:1;background:var(--chart);border:1px solid var(--brd);border-radius:6px;overflow:hidden;min-height:250px;transition:background .4s}canvas{display:block}

/* SIDEBAR TABLE */
.side{border-left:1px solid var(--brd);background:var(--bg2);display:flex;flex-direction:column;overflow:hidden}
.sh{padding:10px 14px;border-bottom:1px solid var(--brd);font-size:10px;text-transform:uppercase;letter-spacing:1px;color:var(--t3);display:flex;justify-content:space-between;align-items:center}.scnt{background:var(--blue);color:#fff;padding:1px 5px;border-radius:3px;font-size:9px}
.tw{flex:1;overflow-y:auto}
table{width:100%;border-collapse:collapse}th{position:sticky;top:0;background:var(--card);font-size:8px;text-transform:uppercase;letter-spacing:.8px;color:var(--t3);padding:7px 8px;text-align:left;border-bottom:1px solid var(--brd);z-index:1}th:nth-child(n+2){text-align:right}
td{padding:7px 8px;border-bottom:1px solid rgba(30,45,74,.2);font-size:10px;transition:background .3s}td:nth-child(n+2){text-align:right}tr{cursor:pointer;transition:background .15s}tr:hover{background:var(--cardH)}tr.a{background:var(--card)}
.mc{display:flex;align-items:center;gap:6px}.md{width:7px;height:7px;border-radius:2px}.ms{font-weight:600}.mf{font-size:8px;color:var(--t3);display:block;margin-top:1px}
.pf{animation:fl .6s ease}@keyframes fl{0%{background:rgba(59,130,246,.12)}100%{background:transparent}}
.cb{display:inline-block;padding:1px 4px;border-radius:2px;font-size:9px;font-weight:500}.cb.up{background:var(--grnB);color:var(--grn)}.cb.dn{background:var(--redB);color:var(--red)}

/* BOTTOM STATS */
.bs{display:grid;grid-template-columns:repeat(5,1fr);border-top:1px solid var(--brd);background:var(--bg2)}.sb{padding:8px 14px;border-right:1px solid var(--brd);text-align:center}.sl{font-size:8px;text-transform:uppercase;letter-spacing:1px;color:var(--t3)}.sv{font-size:13px;font-weight:600}

/* RESPONSIVE */
@media(max-width:960px){
  .ml{grid-template-columns:1fr;height:auto}
  .ca{min-height:380px}
  .side{border-left:none;border-top:1px solid var(--brd);max-height:320px}
  .ccon{min-height:220px}
}
@media(max-width:640px){
  .hdr{padding:8px 12px;flex-wrap:wrap;gap:6px}
  .logo{font-size:15px}.sub{font-size:7px;letter-spacing:1px}
  .hR{gap:5px;flex-wrap:wrap;justify-content:flex-end}
  .clk{font-size:9px}.cnt{font-size:8px;padding:2px 5px}.last-update{font-size:8px;padding:2px 5px}
  .sts{font-size:8px;padding:2px 6px}.thm span.M{display:none}
  .tb{padding:5px 10px;gap:4px}.btn{font-size:9px;padding:3px 7px}.btn-update{font-size:9px;padding:4px 10px}.sep{height:14px}
  .tab{padding:6px 10px;font-size:10px}
  .sbar{-webkit-overflow-scrolling:touch}.si{padding:6px 10px;min-width:95px}.sn{font-size:9px}.sp{font-size:12px}.sc{font-size:9px}
  .ca{padding:10px 12px;min-height:320px}.cn{font-size:16px}.cp{font-size:20px}.cc{font-size:10px}.cu{font-size:8px}.ci{width:28px;height:28px;font-size:11px}.ccon{min-height:180px}
  .side{max-height:260px}td{padding:5px 6px;font-size:9px}th{padding:5px 6px;font-size:7px}
  .bs{grid-template-columns:repeat(3,1fr)}.sb{padding:6px 8px}.sl{font-size:7px}.sv{font-size:11px}
  .hist-panel{height:auto;max-height:calc(100vh - 160px)}.hist-header{padding:10px 12px;flex-wrap:wrap;gap:8px}.hist-title{font-size:12px}.hist-grid{padding:10px 12px}
  .hist-table td,.hist-table th{padding:5px 6px;font-size:8px}#histMineral{font-size:9px;padding:3px 6px}
}
@media(max-width:380px){
  .logo{font-size:13px}.sub{display:none}.hR{gap:4px}.clk,.cnt,.last-update{font-size:7px}
  .cn{font-size:14px}.cp{font-size:16px}.bs{grid-template-columns:repeat(2,1fr)}
}

/* HISTORY PANEL */
.hist-panel{display:none;flex-direction:column;height:calc(100vh - 200px);overflow:hidden}
.hist-panel.active{display:flex}
.ml.hidden{display:none}
.hist-grid{flex:1;overflow-y:auto;padding:16px 20px}
.hist-header{padding:14px 20px;border-bottom:1px solid var(--brd);display:flex;align-items:center;justify-content:space-between;background:var(--bg2)}
.hist-title{font-size:14px;font-weight:600}
.hist-subtitle{font-size:10px;color:var(--t3)}
.hist-table{width:100%;border-collapse:collapse;font-size:11px}
.hist-table thead{position:sticky;top:0;z-index:2}
.hist-table th{background:var(--card);padding:8px 10px;text-align:right;font-size:8px;text-transform:uppercase;letter-spacing:.8px;color:var(--t3);border-bottom:1px solid var(--brd)}
.hist-table th:first-child{text-align:left}
.hist-table td{padding:7px 10px;text-align:right;border-bottom:1px solid rgba(30,45,74,.15);font-size:10px}
.hist-table td:first-child{text-align:left;font-weight:500;color:var(--t2)}
.hist-table tr:hover{background:var(--cardH)}
.hist-table .today{background:var(--accentB);font-weight:600}
.hist-empty{text-align:center;padding:60px 20px;color:var(--t3)}
.hist-empty .icon{font-size:40px;margin-bottom:12px}

/* LOADING */
.lo{position:fixed;inset:0;z-index:10000;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;transition:opacity .5s}.lo.h{opacity:0;pointer-events:none}.lsp{width:40px;height:40px;border:3px solid var(--brd);border-top-color:var(--blue);border-radius:50%;animation:sp .8s linear infinite}@keyframes sp{to{transform:rotate(360deg)}}.lt{font-size:12px;color:var(--t2);margin-top:14px}

/* LAST UPDATE BADGE */
.last-update{font-size:9px;color:var(--t3);background:var(--card);padding:3px 8px;border-radius:3px;border:1px solid var(--brd)}
</style>
</head>
<body data-theme="dark">
<div class="lo" id="lo"><div class="lsp"></div><div class="lt M" id="ltx">Conectando...</div></div>

<div class="hdr">
  <div><div class="logo M">⬡ MINERALBOARD</div><div class="sub M">Ministerio del Poder Popular de Desarrollo Minero Ecológico e Industrias Básicas / Viceministerio de Inversiones y Políticas de Comercialización Minera</div></div>
  <div class="hR">
    <div class="thm" id="thm"><span id="ti">🌙</span><div class="trk"><div class="knb"></div></div><span class="M" style="font-size:9px;color:var(--t2)" id="tl">Oscuro</span></div>
    <div class="sts sim M" id="sts"><div class="dot"></div><span id="stx">CONECTANDO</span></div>
    <div class="clk M" id="clk">--:--:--</div>
    <div class="last-update M" id="lastUpd">Última act: --</div>
    <div class="cnt M" id="cnt">Ticks: 0</div>
  </div>
</div>

<div class="tb M">
  <button class="btn-update" id="btnUpdate" onclick="manualUpdate()">
    <span class="btn-icon">🔄</span>
    <span class="spinner"></span>
    Actualizar
  </button>
  <div class="sep"></div>
  <button class="btn a" data-f="all">Todos (10)</button>
  <button class="btn" data-f="precious">Preciosos</button>
  <button class="btn" data-f="base">Base</button>
  <div class="sep"></div>
  <button class="btn a" id="tct">📊 Velas</button>
  <button class="btn" id="tln">📈 Línea</button>
</div>

<!-- TABS: Panel de Control / Historial (tab Historial oculto por requerimiento) -->
<div class="tabs M">
  <div class="tab a" data-tab="dashboard" onclick="switchTab('dashboard')">📊 Panel de Control</div>
  <div class="tab" data-tab="history" onclick="switchTab('history')" style="display:none">📅 Historial de Días</div>
</div>

<!-- MINERAL STRIP -->
<div class="sbar" id="sbar"></div>

<!-- DASHBOARD VIEW -->
<div class="ml" id="mainLayout">
  <div class="ca">
    <div class="ch">
      <div style="display:flex;align-items:center;gap:10px">
        <div class="ci M" id="cic">Au</div>
        <div><div class="cn" id="cnm">Oro</div><div class="cu M" id="cun">USD/kg — COMEX</div></div>
      </div>
      <div><div class="cp M" id="cpx">—</div><div class="cc M" id="ccx">—</div></div>
    </div>
    <div class="ccs M">
      <button class="ccb" data-r="5">5D</button><button class="ccb" data-r="10">10D</button><button class="ccb a" data-r="30">30D</button><button class="ccb" data-r="90">90D</button><button class="ccb" data-r="0">Todo</button>
      <div class="badge sim M" id="bdg">⏳ Conectando...</div>
    </div>
    <div class="ccon"><canvas id="mc"></canvas></div>
  </div>
  <div class="side">
    <div class="sh M"><span>Metales — USD/kg</span><span class="scnt" id="mcnt">10</span></div>
    <div class="tw"><table class="M"><thead><tr><th>Mineral</th><th>USD/kg</th><th>% Var</th><th>Bolsa</th></tr></thead><tbody id="tb"></tbody></table></div>
  </div>
</div>

<!-- HISTORY VIEW -->
<div class="hist-panel" id="histPanel">
  <div class="hist-header">
    <div>
      <div class="hist-title">📅 Historial de Precios</div>
      <div class="hist-subtitle M" id="histSubtitle">Cargando datos históricos...</div>
    </div>
    <div style="display:flex;gap:6px;align-items:center">
      <select id="histMineral" class="M" style="font-size:10px;padding:4px 8px;border-radius:4px;border:1px solid var(--brd);background:var(--card);color:var(--t1);cursor:pointer">
        <option value="all">Todos los minerales</option>
      </select>
    </div>
  </div>
  <div class="hist-grid">
    <div class="hist-empty" id="histEmpty">
      <div class="icon">📭</div>
      <div style="font-size:13px;margin-bottom:6px">Sin datos históricos</div>
      <div style="font-size:10px">Los datos se cargarán desde la base de datos</div>
    </div>
    <table class="hist-table M" id="histTable" style="display:none">
      <thead id="histThead"></thead>
      <tbody id="histTbody"></tbody>
    </table>
  </div>
</div>

<div class="bs M">
  <div class="sb"><div class="sl">Máx Día</div><div class="sv" id="sH">—</div></div>
  <div class="sb"><div class="sl">Mín Día</div><div class="sv" id="sL">—</div></div>
  <div class="sb"><div class="sl">% Var Diaria</div><div class="sv" id="sV">—</div></div>
  <div class="sb"><div class="sl">Precio Anterior</div><div class="sv" id="sP">—</div></div>
  <div class="sb"><div class="sl">Fuente</div><div class="sv" id="sS" style="font-size:9px">—</div></div>
</div>

<script>
// ================================================================
// ⚡ CONFIGURACIÓN — PEGAR AQUÍ TUS URLs DE GOOGLE SHEETS CSV
// ================================================================
// Hoja "Datos" — precios actuales
const SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vQQjMsFwwlYFVo-618fjoUcF7k8klPIEdLW5wZcwy5R-Mcr3YRqWoGeKO66sVVW8uGVE3DjbkyG5pxy/pub?gid=1978501024&single=true&output=csv';

// Hoja "Historial" — datos diarios
const HISTORY_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vQQjMsFwwlYFVo-618fjoUcF7k8klPIEdLW5wZcwy5R-Mcr3YRqWoGeKO66sVVW8uGVE3DjbkyG5pxy/pub?gid=810961100&single=true&output=csv';

const SHEET_INTERVAL = 30000;

// ================================================================
// FORMATO NUMÉRICO VENEZOLANO: 147.456,29
// Miles separados por . y decimales por ,
// ================================================================
function fmtES(v, decimals) {
  if (v == null || isNaN(v)) return '—';
  const d = decimals != null ? decimals : (v >= 10000 ? 2 : v >= 1 ? 4 : 6);
  const parts = Math.abs(v).toFixed(d).split('.');
  // Add thousands separator with .
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, '.');
  return (v < 0 ? '-' : '') + parts[0] + ',' + parts[1];
}

// Price formatting — always Venezuelan style
function fp(v) {
  if (v == null || isNaN(v)) return '—';
  return '$' + fmtES(v, 2);
}

// Change formatting
function fc(v) {
  if (v == null || isNaN(v)) return '—';
  const sign = v >= 0 ? '+' : '';
  return sign + fmtES(v, 2);
}

// Percent formatting
function fpct(v) {
  if (v == null || isNaN(v)) return '—';
  return (v >= 0 ? '+' : '') + fmtES(v, 2) + '%';
}

// ================================================================
// 10 MINERALES
// ================================================================
const DB = [
  {id:'gold',sym:'Au',name:'Oro',cat:'precious',color:'#FFD700',ex:'COMEX',rawU:'USD/troy oz',fac:32.1507,raw:4586.41,rawMx:4868.25,rawMn:4505.31,rawV:-309.79,pct:-6.33},
  {id:'silver',sym:'Ag',name:'Plata',cat:'precious',color:'#C0C0C0',ex:'COMEX',rawU:'USD/troy oz',fac:32.1507,raw:69.66,rawMx:76.755,rawMn:65.638,rawV:-7.932,pct:-10.22},
  {id:'plat',sym:'Pt',name:'Platino',cat:'precious',color:'#E5E4E2',ex:'NYMEX',rawU:'USD/troy oz',fac:32.1507,raw:1928.15,rawMx:2050.50,rawMn:1858.70,rawV:-128.45,pct:-6.25},
  {id:'pall',sym:'Pd',name:'Paladio',cat:'precious',color:'#CED0CE',ex:'NYMEX',rawU:'USD/troy oz',fac:32.1507,raw:1448.00,rawMx:1519.00,rawMn:1412.50,rawV:-88.60,pct:-5.77},
  {id:'copper',sym:'Cu',name:'Cobre',cat:'base',color:'#B87333',ex:'COMEX',rawU:'USD/lb',fac:2.20462,raw:5.4558,rawMx:5.5535,rawMn:5.2985,rawV:-0.1382,pct:-2.47},
  {id:'alum',sym:'Al',name:'Aluminio',cat:'base',color:'#A8A9AD',ex:'LME',rawU:'USD/mt',fac:0.001,raw:3251.15,rawMx:3358.50,rawMn:3130.83,rawV:-164.03,pct:-4.80},
  {id:'nickel',sym:'Ni',name:'Níquel',cat:'base',color:'#727472',ex:'LME',rawU:'USD/mt',fac:0.001,raw:16921.00,rawMx:17049.25,rawMn:16350.50,rawV:-233.13,pct:-1.36},
  {id:'zinc',sym:'Zn',name:'Zinc',cat:'base',color:'#7D7D7D',ex:'LME',rawU:'USD/mt',fac:0.001,raw:3080.75,rawMx:3139.05,rawMn:3030.65,rawV:-60.70,pct:-1.93},
  {id:'tin',sym:'Sn',name:'Estaño',cat:'base',color:'#D3D4D5',ex:'LME',rawU:'USD/mt',fac:0.001,raw:46625.00,rawMx:46625.00,rawMn:46625.00,rawV:-1644.00,pct:-3.41},
  {id:'lead',sym:'Pb',name:'Plomo',cat:'base',color:'#5C5C5C',ex:'LME',rawU:'USD/mt',fac:0.001,raw:1887.65,rawMx:1917.75,rawMn:1875.55,rawV:-29.08,pct:-1.52},
];

// ================================================================
// 📊 HISTORIAL SEMILLA 2025–2026 (USD/kg)
// Precios mensuales basados en datos de mercado (COMEX, LME, WGC).
// Este historial se muestra desde la primera carga y se combina con
// los datos diarios que va agregando la hoja de Google Sheets a partir de hoy.
// ================================================================
const SEED_HISTORY = [
  {fecha:'2025-01-02', Oro:84336, Plata:949, Platino:30542, Paladio:30864, Cobre:8.94, Aluminio:2.56, Niquel:15.3, Zinc:2.84, 'Estaño':29.55, Plomo:1.93},
  {fecha:'2025-01-03', Oro:84477.28, Plata:950.2, Platino:30546.35, Paladio:31096.31, Cobre:8.94, Aluminio:2.55, Niquel:15.35, Zinc:2.84, 'Estaño':29.53, Plomo:1.93},
  {fecha:'2025-01-06', Oro:85140.74, Plata:966.22, Platino:30747.47, Paladio:31180.3, Cobre:8.93, Aluminio:2.55, Niquel:15.39, Zinc:2.86, 'Estaño':29.58, Plomo:1.94},
  {fecha:'2025-01-07', Oro:85498.8, Plata:955.94, Platino:30682.93, Paladio:31304.15, Cobre:8.99, Aluminio:2.55, Niquel:15.42, Zinc:2.86, 'Estaño':29.71, Plomo:1.93},
  {fecha:'2025-01-08', Oro:85819.58, Plata:948.98, Platino:30220.13, Paladio:31095.22, Cobre:8.95, Aluminio:2.57, Niquel:15.48, Zinc:2.84, 'Estaño':29.82, Plomo:1.93},
  {fecha:'2025-01-09', Oro:85877.49, Plata:953.64, Platino:30406.87, Paladio:31358.98, Cobre:9.0, Aluminio:2.58, Niquel:15.52, Zinc:2.85, 'Estaño':29.68, Plomo:1.93},
  {fecha:'2025-01-10', Oro:85842.97, Plata:963.39, Platino:30477.89, Paladio:31939.63, Cobre:8.96, Aluminio:2.57, Niquel:15.57, Zinc:2.87, 'Estaño':29.75, Plomo:1.94},
  {fecha:'2025-01-13', Oro:86909.91, Plata:971.48, Platino:30367.34, Paladio:31669.35, Cobre:9.05, Aluminio:2.56, Niquel:15.53, Zinc:2.88, 'Estaño':29.71, Plomo:1.95},
  {fecha:'2025-01-14', Oro:87156.7, Plata:992.21, Platino:30640.71, Paladio:31415.79, Cobre:9.02, Aluminio:2.56, Niquel:15.61, Zinc:2.86, 'Estaño':29.7, Plomo:1.96},
  {fecha:'2025-01-15', Oro:86806, Plata:980.6, Platino:30864, Paladio:31346, Cobre:9.04, Aluminio:2.59, Niquel:15.4, Zinc:2.86, 'Estaño':29.7, Plomo:1.95},
  {fecha:'2025-01-16', Oro:86760.32, Plata:980.11, Platino:30537.04, Paladio:31054.66, Cobre:9.02, Aluminio:2.59, Niquel:15.55, Zinc:2.86, 'Estaño':29.76, Plomo:1.95},
  {fecha:'2025-01-17', Oro:87419.99, Plata:989.02, Platino:30704.18, Paladio:30874.93, Cobre:9.09, Aluminio:2.6, Niquel:15.65, Zinc:2.86, 'Estaño':30.06, Plomo:1.95},
  {fecha:'2025-01-20', Oro:88538.54, Plata:993.38, Platino:30707.16, Paladio:30747.74, Cobre:9.1, Aluminio:2.61, Niquel:15.7, Zinc:2.86, 'Estaño':29.68, Plomo:1.96},
  {fecha:'2025-01-21', Oro:88730.98, Plata:989.64, Platino:30673.08, Paladio:30961.8, Cobre:9.2, Aluminio:2.6, Niquel:15.58, Zinc:2.88, 'Estaño':29.68, Plomo:1.95},
  {fecha:'2025-01-22', Oro:88766.26, Plata:982.37, Platino:30810.82, Paladio:30774.27, Cobre:9.23, Aluminio:2.6, Niquel:15.81, Zinc:2.87, 'Estaño':29.95, Plomo:1.94},
  {fecha:'2025-01-23', Oro:88774.77, Plata:989.41, Platino:31195.14, Paladio:30672.93, Cobre:9.26, Aluminio:2.6, Niquel:15.85, Zinc:2.88, 'Estaño':29.95, Plomo:1.94},
  {fecha:'2025-01-24', Oro:88442.8, Plata:993.9, Platino:31108.42, Paladio:31495.07, Cobre:9.19, Aluminio:2.6, Niquel:15.56, Zinc:2.86, 'Estaño':29.99, Plomo:1.95},
  {fecha:'2025-01-27', Oro:89642.71, Plata:999.1, Platino:30907.98, Paladio:31661.04, Cobre:9.23, Aluminio:2.61, Niquel:15.47, Zinc:2.87, 'Estaño':30.04, Plomo:1.96},
  {fecha:'2025-01-28', Oro:90196.47, Plata:1005.81, Platino:31013.33, Paladio:32242.69, Cobre:9.23, Aluminio:2.6, Niquel:15.5, Zinc:2.88, 'Estaño':30.06, Plomo:1.96},
  {fecha:'2025-01-29', Oro:90619.44, Plata:1002.58, Platino:30716.2, Paladio:32128.38, Cobre:9.24, Aluminio:2.6, Niquel:15.61, Zinc:2.88, 'Estaño':29.91, Plomo:1.97},
  {fecha:'2025-01-30', Oro:90478.2, Plata:993.48, Platino:30918.6, Paladio:31954.72, Cobre:9.19, Aluminio:2.6, Niquel:15.64, Zinc:2.86, 'Estaño':30.03, Plomo:1.97},
  {fecha:'2025-01-31', Oro:90254.26, Plata:1001.67, Platino:30980.65, Paladio:32362.14, Cobre:9.1, Aluminio:2.61, Niquel:15.58, Zinc:2.85, 'Estaño':30.34, Plomo:1.97},
  {fecha:'2025-02-03', Oro:91600.94, Plata:1005.37, Platino:31127.68, Paladio:32035.26, Cobre:9.12, Aluminio:2.61, Niquel:15.55, Zinc:2.85, 'Estaño':30.01, Plomo:1.98},
  {fecha:'2025-02-04', Oro:91451.99, Plata:1022.69, Platino:30960.14, Paladio:32011.89, Cobre:9.34, Aluminio:2.6, Niquel:15.38, Zinc:2.83, 'Estaño':30.15, Plomo:1.98},
  {fecha:'2025-02-05', Oro:91933.74, Plata:1020.16, Platino:30736.54, Paladio:31793.47, Cobre:9.39, Aluminio:2.61, Niquel:15.22, Zinc:2.83, 'Estaño':30.39, Plomo:1.99},
  {fecha:'2025-02-06', Oro:92062.23, Plata:1023.26, Platino:30652.68, Paladio:31529.23, Cobre:9.37, Aluminio:2.61, Niquel:15.4, Zinc:2.83, 'Estaño':30.18, Plomo:1.98},
  {fecha:'2025-02-07', Oro:91579.8, Plata:1028.56, Platino:30428.08, Paladio:31494.67, Cobre:9.37, Aluminio:2.63, Niquel:15.47, Zinc:2.84, 'Estaño':30.16, Plomo:1.97},
  {fecha:'2025-02-10', Oro:91844.52, Plata:1043.39, Platino:30899.36, Paladio:31744.35, Cobre:9.55, Aluminio:2.63, Niquel:15.6, Zinc:2.84, 'Estaño':30.23, Plomo:1.99},
  {fecha:'2025-02-11', Oro:92627.89, Plata:1029.18, Platino:30949.57, Paladio:31883.54, Cobre:9.53, Aluminio:2.61, Niquel:15.35, Zinc:2.81, 'Estaño':30.27, Plomo:1.98},
  {fecha:'2025-02-12', Oro:92804.99, Plata:1024.61, Platino:30835.06, Paladio:31285.19, Cobre:9.5, Aluminio:2.62, Niquel:15.55, Zinc:2.82, 'Estaño':30.29, Plomo:1.99},
  {fecha:'2025-02-13', Oro:92806.75, Plata:1022.8, Platino:30892.08, Paladio:31282.53, Cobre:9.34, Aluminio:2.62, Niquel:15.61, Zinc:2.82, 'Estaño':30.23, Plomo:1.99},
  {fecha:'2025-02-14', Oro:93550.84, Plata:1027.49, Platino:30939.56, Paladio:31283.86, Cobre:9.35, Aluminio:2.61, Niquel:15.61, Zinc:2.82, 'Estaño':30.59, Plomo:1.99},
  {fecha:'2025-02-17', Oro:94096.2, Plata:1028.47, Platino:31233.66, Paladio:31043.06, Cobre:9.43, Aluminio:2.62, Niquel:15.58, Zinc:2.85, 'Estaño':30.77, Plomo:1.97},
  {fecha:'2025-02-18', Oro:94123.34, Plata:1029.64, Platino:31295.11, Paladio:31338.91, Cobre:9.47, Aluminio:2.6, Niquel:15.49, Zinc:2.85, 'Estaño':30.97, Plomo:1.99},
  {fecha:'2025-02-19', Oro:94642.11, Plata:1018.04, Platino:31488.08, Paladio:30854.15, Cobre:9.58, Aluminio:2.61, Niquel:15.44, Zinc:2.87, 'Estaño':31.03, Plomo:1.97},
  {fecha:'2025-02-20', Oro:94474.7, Plata:1020.69, Platino:31504.35, Paladio:30914.07, Cobre:9.65, Aluminio:2.61, Niquel:15.58, Zinc:2.89, 'Estaño':30.86, Plomo:1.98},
  {fecha:'2025-02-21', Oro:94355.9, Plata:1023.31, Platino:31622.16, Paladio:31101.99, Cobre:9.57, Aluminio:2.63, Niquel:15.75, Zinc:2.87, 'Estaño':30.78, Plomo:1.98},
  {fecha:'2025-02-24', Oro:94911.42, Plata:1032.8, Platino:31708.98, Paladio:31048.86, Cobre:9.66, Aluminio:2.64, Niquel:15.9, Zinc:2.86, 'Estaño':31.1, Plomo:1.99},
  {fecha:'2025-02-25', Oro:94673.04, Plata:1032.23, Platino:31486.07, Paladio:30904.21, Cobre:9.6, Aluminio:2.65, Niquel:15.89, Zinc:2.87, 'Estaño':31.48, Plomo:1.99},
  {fecha:'2025-02-26', Oro:93999.69, Plata:1036.03, Platino:31498.64, Paladio:30578.8, Cobre:9.61, Aluminio:2.65, Niquel:15.84, Zinc:2.85, 'Estaño':31.29, Plomo:2.01},
  {fecha:'2025-02-27', Oro:94083.03, Plata:1035.6, Platino:31456.26, Paladio:31025.78, Cobre:9.6, Aluminio:2.66, Niquel:15.95, Zinc:2.86, 'Estaño':31.51, Plomo:2.0},
  {fecha:'2025-02-28', Oro:94661.65, Plata:1036.03, Platino:31427.22, Paladio:31391.94, Cobre:9.69, Aluminio:2.66, Niquel:15.81, Zinc:2.86, 'Estaño':31.37, Plomo:1.99},
  {fecha:'2025-03-03', Oro:94645.64, Plata:1047.98, Platino:31119.19, Paladio:31306.61, Cobre:9.77, Aluminio:2.65, Niquel:16.02, Zinc:2.87, 'Estaño':31.4, Plomo:2.0},
  {fecha:'2025-03-04', Oro:95022.56, Plata:1040.71, Platino:31223.85, Paladio:31020.39, Cobre:9.79, Aluminio:2.66, Niquel:16.03, Zinc:2.88, 'Estaño':31.5, Plomo:2.0},
  {fecha:'2025-03-05', Oro:94596.3, Plata:1053.88, Platino:31465.8, Paladio:31387.64, Cobre:9.76, Aluminio:2.66, Niquel:16.03, Zinc:2.87, 'Estaño':31.54, Plomo:1.99},
  {fecha:'2025-03-06', Oro:95103.19, Plata:1063.02, Platino:31754.95, Paladio:31730.27, Cobre:9.78, Aluminio:2.66, Niquel:16.04, Zinc:2.89, 'Estaño':31.32, Plomo:2.0},
  {fecha:'2025-03-07', Oro:94618.12, Plata:1044.04, Platino:31363.56, Paladio:31066.96, Cobre:9.88, Aluminio:2.65, Niquel:16.03, Zinc:2.87, 'Estaño':31.55, Plomo:2.0},
  {fecha:'2025-03-10', Oro:95590.62, Plata:1046.8, Platino:31367.52, Paladio:30915.72, Cobre:9.94, Aluminio:2.68, Niquel:16.1, Zinc:2.85, 'Estaño':31.66, Plomo:2.0},
  {fecha:'2025-03-11', Oro:95926.79, Plata:1058.17, Platino:31474.43, Paladio:31067.2, Cobre:9.92, Aluminio:2.68, Niquel:16.15, Zinc:2.88, 'Estaño':31.75, Plomo:2.01},
  {fecha:'2025-03-12', Oro:95517.85, Plata:1069.03, Platino:31465.19, Paladio:31013.67, Cobre:9.84, Aluminio:2.69, Niquel:16.0, Zinc:2.86, 'Estaño':32.01, Plomo:2.0},
  {fecha:'2025-03-13', Oro:95633.57, Plata:1072.16, Platino:31385.45, Paladio:31237.79, Cobre:9.99, Aluminio:2.66, Niquel:15.88, Zinc:2.88, 'Estaño':31.84, Plomo:2.01},
  {fecha:'2025-03-14', Oro:95827.41, Plata:1079.79, Platino:31482.66, Paladio:31036.57, Cobre:9.96, Aluminio:2.68, Niquel:15.93, Zinc:2.88, 'Estaño':31.86, Plomo:2.02},
  {fecha:'2025-03-17', Oro:96514.61, Plata:1077.64, Platino:31358.27, Paladio:31055.53, Cobre:10.07, Aluminio:2.67, Niquel:16.07, Zinc:2.88, 'Estaño':32.04, Plomo:2.02},
  {fecha:'2025-03-18', Oro:96939.84, Plata:1083.57, Platino:31474.99, Paladio:30619.03, Cobre:10.05, Aluminio:2.64, Niquel:16.07, Zinc:2.87, 'Estaño':32.2, Plomo:2.02},
  {fecha:'2025-03-19', Oro:97611.48, Plata:1080.58, Platino:31341.53, Paladio:30190.72, Cobre:9.97, Aluminio:2.63, Niquel:16.14, Zinc:2.86, 'Estaño':32.19, Plomo:2.02},
  {fecha:'2025-03-20', Oro:98223.87, Plata:1086.88, Platino:31313.17, Paladio:30200.35, Cobre:9.94, Aluminio:2.61, Niquel:16.19, Zinc:2.86, 'Estaño':32.07, Plomo:2.01},
  {fecha:'2025-03-21', Oro:98767.91, Plata:1063.71, Platino:31442.75, Paladio:30318.84, Cobre:9.92, Aluminio:2.63, Niquel:16.26, Zinc:2.84, 'Estaño':31.97, Plomo:2.01},
  {fecha:'2025-03-24', Oro:99252.39, Plata:1054.64, Platino:31707.28, Paladio:30622.54, Cobre:9.97, Aluminio:2.6, Niquel:16.38, Zinc:2.85, 'Estaño':31.86, Plomo:1.99},
  {fecha:'2025-03-25', Oro:99096.79, Plata:1062.76, Platino:31483.18, Paladio:30554.22, Cobre:10.03, Aluminio:2.58, Niquel:16.38, Zinc:2.85, 'Estaño':31.59, Plomo:1.98},
  {fecha:'2025-03-26', Oro:99312.67, Plata:1056.63, Platino:31442.45, Paladio:29805.84, Cobre:9.99, Aluminio:2.6, Niquel:16.1, Zinc:2.83, 'Estaño':31.36, Plomo:1.99},
  {fecha:'2025-03-27', Oro:99581.43, Plata:1076.06, Platino:31495.94, Paladio:29884.47, Cobre:10.01, Aluminio:2.59, Niquel:15.87, Zinc:2.82, 'Estaño':31.39, Plomo:1.99},
  {fecha:'2025-03-28', Oro:100104.71, Plata:1069.81, Platino:31566.84, Paladio:30514.33, Cobre:9.92, Aluminio:2.6, Niquel:15.84, Zinc:2.79, 'Estaño':31.81, Plomo:1.99},
  {fecha:'2025-03-31', Oro:101603.64, Plata:1074.86, Platino:31165.12, Paladio:30490.57, Cobre:9.88, Aluminio:2.56, Niquel:15.58, Zinc:2.77, 'Estaño':31.72, Plomo:1.98},
  {fecha:'2025-04-01', Oro:101354, Plata:1068, Platino:31427, Paladio:30382, Cobre:9.92, Aluminio:2.56, Niquel:15.82, Zinc:2.76, 'Estaño':31.45, Plomo:1.98},
  {fecha:'2025-04-02', Oro:101761.41, Plata:1061.7, Platino:31218.1, Paladio:30218.49, Cobre:9.85, Aluminio:2.55, Niquel:15.79, Zinc:2.74, 'Estaño':31.38, Plomo:1.97},
  {fecha:'2025-04-03', Oro:102328.56, Plata:1067.77, Platino:31284.56, Paladio:30381.3, Cobre:9.76, Aluminio:2.54, Niquel:15.8, Zinc:2.75, 'Estaño':31.1, Plomo:1.97},
  {fecha:'2025-04-04', Oro:103383.95, Plata:1066.56, Platino:31272.79, Paladio:30485.71, Cobre:9.8, Aluminio:2.54, Niquel:15.78, Zinc:2.74, 'Estaño':31.02, Plomo:1.97},
  {fecha:'2025-04-07', Oro:105378.69, Plata:1065.73, Platino:31198.03, Paladio:30274.53, Cobre:9.85, Aluminio:2.51, Niquel:15.8, Zinc:2.71, 'Estaño':30.84, Plomo:1.96},
  {fecha:'2025-04-08', Oro:105718.7, Plata:1069.06, Platino:31401.83, Paladio:30161.36, Cobre:9.86, Aluminio:2.5, Niquel:15.88, Zinc:2.71, 'Estaño':31.0, Plomo:1.96},
  {fecha:'2025-04-09', Oro:105729.04, Plata:1066.41, Platino:31432.22, Paladio:30185.9, Cobre:9.86, Aluminio:2.48, Niquel:15.81, Zinc:2.69, 'Estaño':30.85, Plomo:1.96},
  {fecha:'2025-04-10', Oro:105437.69, Plata:1072.81, Platino:31512.12, Paladio:30190.21, Cobre:9.78, Aluminio:2.47, Niquel:15.71, Zinc:2.66, 'Estaño':30.93, Plomo:1.96},
  {fecha:'2025-04-11', Oro:106045.6, Plata:1067.76, Platino:31435.57, Paladio:30299.76, Cobre:9.85, Aluminio:2.48, Niquel:15.57, Zinc:2.66, 'Estaño':30.97, Plomo:1.97},
  {fecha:'2025-04-14', Oro:107685.12, Plata:1059.96, Platino:31132.41, Paladio:29683.5, Cobre:9.83, Aluminio:2.45, Niquel:15.35, Zinc:2.62, 'Estaño':30.71, Plomo:1.96},
  {fecha:'2025-04-15', Oro:107820.09, Plata:1048.81, Platino:31141.59, Paladio:29742.78, Cobre:9.83, Aluminio:2.46, Niquel:15.37, Zinc:2.61, 'Estaño':30.73, Plomo:1.96},
  {fecha:'2025-04-16', Oro:108388.58, Plata:1043.53, Platino:31313.47, Paladio:29760.63, Cobre:9.78, Aluminio:2.45, Niquel:15.5, Zinc:2.62, 'Estaño':30.7, Plomo:1.96},
  {fecha:'2025-04-17', Oro:110144.79, Plata:1062.52, Platino:31346.57, Paladio:29577.5, Cobre:9.98, Aluminio:2.44, Niquel:15.41, Zinc:2.61, 'Estaño':30.96, Plomo:1.96},
  {fecha:'2025-04-18', Oro:109964.16, Plata:1066.87, Platino:31339.27, Paladio:29664.28, Cobre:9.83, Aluminio:2.43, Niquel:15.34, Zinc:2.62, 'Estaño':30.81, Plomo:1.96},
  {fecha:'2025-04-21', Oro:111260.74, Plata:1054.08, Platino:31041.82, Paladio:30150.73, Cobre:9.74, Aluminio:2.44, Niquel:15.34, Zinc:2.59, 'Estaño':30.56, Plomo:1.95},
  {fecha:'2025-04-22', Oro:112527, Plata:1070, Platino:30945, Paladio:30135, Cobre:9.7, Aluminio:2.42, Niquel:15.3, Zinc:2.61, 'Estaño':30.65, Plomo:1.93},
  {fecha:'2025-04-23', Oro:111250.36, Plata:1087.59, Platino:30805.31, Paladio:30365.29, Cobre:9.82, Aluminio:2.42, Niquel:15.21, Zinc:2.61, 'Estaño':30.74, Plomo:1.94},
  {fecha:'2025-04-24', Oro:110685.87, Plata:1069.21, Platino:30912.84, Paladio:30172.16, Cobre:9.69, Aluminio:2.42, Niquel:15.1, Zinc:2.63, 'Estaño':31.07, Plomo:1.95},
  {fecha:'2025-04-25', Oro:109786.79, Plata:1063.4, Platino:31122.09, Paladio:30522.62, Cobre:9.72, Aluminio:2.42, Niquel:15.45, Zinc:2.63, 'Estaño':30.93, Plomo:1.95},
  {fecha:'2025-04-28', Oro:107940.91, Plata:1051.62, Platino:31196.34, Paladio:30264.74, Cobre:9.81, Aluminio:2.45, Niquel:15.58, Zinc:2.64, 'Estaño':30.85, Plomo:1.95},
  {fecha:'2025-04-29', Oro:107667.72, Plata:1048.63, Platino:31517.69, Paladio:29976.13, Cobre:9.85, Aluminio:2.46, Niquel:15.33, Zinc:2.66, 'Estaño':30.61, Plomo:1.95},
  {fecha:'2025-04-30', Oro:106724.72, Plata:1057.12, Platino:30891.82, Paladio:29735.23, Cobre:9.86, Aluminio:2.46, Niquel:15.29, Zinc:2.66, 'Estaño':30.56, Plomo:1.95},
  {fecha:'2025-05-01', Oro:105776, Plata:1057, Platino:31346, Paladio:30543, Cobre:9.97, Aluminio:2.44, Niquel:15.51, Zinc:2.66, 'Estaño':31.0, Plomo:1.95},
  {fecha:'2025-05-02', Oro:105360.5, Plata:1058.72, Platino:31478.43, Paladio:30960.12, Cobre:9.94, Aluminio:2.44, Niquel:15.52, Zinc:2.66, 'Estaño':31.01, Plomo:1.94},
  {fecha:'2025-05-05', Oro:105452.99, Plata:1050.25, Platino:31334.26, Paladio:30473.4, Cobre:10.06, Aluminio:2.44, Niquel:15.67, Zinc:2.67, 'Estaño':30.79, Plomo:1.94},
  {fecha:'2025-05-06', Oro:105743.4, Plata:1045.74, Platino:31182.51, Paladio:30495.15, Cobre:10.05, Aluminio:2.43, Niquel:15.59, Zinc:2.66, 'Estaño':30.48, Plomo:1.95},
  {fecha:'2025-05-07', Oro:105267.33, Plata:1058.91, Platino:31071.65, Paladio:30130.57, Cobre:10.13, Aluminio:2.42, Niquel:15.51, Zinc:2.67, 'Estaño':30.62, Plomo:1.94},
  {fecha:'2025-05-08', Oro:105338.45, Plata:1056.2, Platino:31460.85, Paladio:30480.87, Cobre:10.3, Aluminio:2.41, Niquel:15.52, Zinc:2.66, 'Estaño':30.95, Plomo:1.95},
  {fecha:'2025-05-09', Oro:105609.35, Plata:1049.62, Platino:31356.7, Paladio:30009.19, Cobre:10.32, Aluminio:2.43, Niquel:15.5, Zinc:2.68, 'Estaño':31.13, Plomo:1.96},
  {fecha:'2025-05-12', Oro:104666.07, Plata:1045.03, Platino:31514.48, Paladio:30390.53, Cobre:10.34, Aluminio:2.43, Niquel:15.55, Zinc:2.71, 'Estaño':31.27, Plomo:1.97},
  {fecha:'2025-05-13', Oro:104744.23, Plata:1053.77, Platino:31905.07, Paladio:30564.23, Cobre:10.35, Aluminio:2.42, Niquel:15.63, Zinc:2.71, 'Estaño':31.14, Plomo:1.97},
  {fecha:'2025-05-14', Oro:104506.04, Plata:1047.39, Platino:31843.07, Paladio:31199.46, Cobre:10.31, Aluminio:2.44, Niquel:15.53, Zinc:2.7, 'Estaño':30.98, Plomo:1.97},
  {fecha:'2025-05-15', Oro:104972, Plata:1054, Platino:31668, Paladio:30864, Cobre:10.14, Aluminio:2.45, Niquel:15.58, Zinc:2.68, 'Estaño':31.2, Plomo:1.96},
  {fecha:'2025-05-16', Oro:105431.94, Plata:1056.34, Platino:32120.22, Paladio:30883.28, Cobre:10.14, Aluminio:2.47, Niquel:15.49, Zinc:2.66, 'Estaño':31.43, Plomo:1.96},
  {fecha:'2025-05-19', Oro:104740.55, Plata:1064.73, Platino:32486.64, Paladio:31616.27, Cobre:10.14, Aluminio:2.46, Niquel:15.38, Zinc:2.65, 'Estaño':31.33, Plomo:1.96},
  {fecha:'2025-05-20', Oro:104613.43, Plata:1054.47, Platino:32334.02, Paladio:31119.23, Cobre:10.14, Aluminio:2.46, Niquel:15.28, Zinc:2.66, 'Estaño':31.33, Plomo:1.96},
  {fecha:'2025-05-21', Oro:104796.09, Plata:1073.71, Platino:32617.86, Paladio:31365.56, Cobre:10.01, Aluminio:2.46, Niquel:15.13, Zinc:2.66, 'Estaño':31.41, Plomo:1.95},
  {fecha:'2025-05-22', Oro:105371.98, Plata:1066.99, Platino:32936.0, Paladio:30988.02, Cobre:10.07, Aluminio:2.47, Niquel:15.3, Zinc:2.66, 'Estaño':31.72, Plomo:1.96},
  {fecha:'2025-05-23', Oro:105397.77, Plata:1049.04, Platino:33449.04, Paladio:31080.13, Cobre:10.06, Aluminio:2.48, Niquel:15.5, Zinc:2.67, 'Estaño':31.41, Plomo:1.96},
  {fecha:'2025-05-26', Oro:105592.21, Plata:1056.04, Platino:34073.95, Paladio:30903.71, Cobre:10.19, Aluminio:2.49, Niquel:15.71, Zinc:2.67, 'Estaño':31.15, Plomo:1.96},
  {fecha:'2025-05-27', Oro:105900.66, Plata:1069.66, Platino:34304.88, Paladio:30977.47, Cobre:10.21, Aluminio:2.5, Niquel:15.8, Zinc:2.7, 'Estaño':31.2, Plomo:1.98},
  {fecha:'2025-05-28', Oro:106850.24, Plata:1086.89, Platino:34467.88, Paladio:31527.35, Cobre:10.2, Aluminio:2.49, Niquel:15.8, Zinc:2.68, 'Estaño':31.31, Plomo:1.97},
  {fecha:'2025-05-29', Oro:106652.39, Plata:1091.9, Platino:34277.85, Paladio:31718.16, Cobre:10.26, Aluminio:2.49, Niquel:15.6, Zinc:2.69, 'Estaño':31.69, Plomo:1.97},
  {fecha:'2025-05-30', Oro:107240.05, Plata:1101.59, Platino:33859.25, Paladio:31635.72, Cobre:10.25, Aluminio:2.5, Niquel:15.57, Zinc:2.69, 'Estaño':31.76, Plomo:1.97},
  {fecha:'2025-06-02', Oro:107080.37, Plata:1097.67, Platino:34510.84, Paladio:31951.28, Cobre:10.33, Aluminio:2.5, Niquel:15.6, Zinc:2.7, 'Estaño':32.02, Plomo:1.98},
  {fecha:'2025-06-03', Oro:107253.53, Plata:1107.81, Platino:34953.17, Paladio:31940.05, Cobre:10.44, Aluminio:2.52, Niquel:15.75, Zinc:2.69, 'Estaño':31.98, Plomo:1.98},
  {fecha:'2025-06-04', Oro:107333.84, Plata:1115.46, Platino:35173.57, Paladio:32092.67, Cobre:10.55, Aluminio:2.52, Niquel:15.64, Zinc:2.69, 'Estaño':31.94, Plomo:1.99},
  {fecha:'2025-06-05', Oro:107403.43, Plata:1106.47, Platino:35410.68, Paladio:31951.02, Cobre:10.54, Aluminio:2.51, Niquel:15.66, Zinc:2.7, 'Estaño':31.94, Plomo:1.99},
  {fecha:'2025-06-06', Oro:107697.98, Plata:1094.86, Platino:35412.11, Paladio:32168.03, Cobre:10.54, Aluminio:2.51, Niquel:15.44, Zinc:2.69, 'Estaño':31.83, Plomo:1.98},
  {fecha:'2025-06-09', Oro:108171.65, Plata:1108.67, Platino:36394.25, Paladio:32770.34, Cobre:10.6, Aluminio:2.53, Niquel:15.28, Zinc:2.67, 'Estaño':31.65, Plomo:2.01},
  {fecha:'2025-06-10', Oro:107749.1, Plata:1114.89, Platino:36512.01, Paladio:32812.9, Cobre:10.55, Aluminio:2.51, Niquel:15.17, Zinc:2.65, 'Estaño':31.71, Plomo:2.0},
  {fecha:'2025-06-11', Oro:107661.56, Plata:1123.82, Platino:36608.26, Paladio:33230.99, Cobre:10.52, Aluminio:2.53, Niquel:15.05, Zinc:2.67, 'Estaño':31.72, Plomo:2.0},
  {fecha:'2025-06-12', Oro:108079.89, Plata:1127.74, Platino:36915.7, Paladio:33159.45, Cobre:10.62, Aluminio:2.54, Niquel:15.16, Zinc:2.65, 'Estaño':31.62, Plomo:2.0},
  {fecha:'2025-06-13', Oro:108163.43, Plata:1136.75, Platino:36946.72, Paladio:33603.86, Cobre:10.61, Aluminio:2.52, Niquel:15.13, Zinc:2.62, 'Estaño':31.62, Plomo:1.99},
  {fecha:'2025-06-16', Oro:108274.28, Plata:1142.87, Platino:37493.71, Paladio:33600.49, Cobre:10.77, Aluminio:2.55, Niquel:15.03, Zinc:2.66, 'Estaño':31.56, Plomo:1.99},
  {fecha:'2025-06-17', Oro:109108.28, Plata:1126.84, Platino:37843.3, Paladio:33296.07, Cobre:10.77, Aluminio:2.55, Niquel:15.29, Zinc:2.65, 'Estaño':31.74, Plomo:2.0},
  {fecha:'2025-06-18', Oro:108931.33, Plata:1128.46, Platino:37986.56, Paladio:33518.57, Cobre:10.85, Aluminio:2.54, Niquel:15.24, Zinc:2.67, 'Estaño':31.87, Plomo:2.0},
  {fecha:'2025-06-19', Oro:108921.62, Plata:1131.35, Platino:37959.38, Paladio:33808.99, Cobre:10.79, Aluminio:2.56, Niquel:15.27, Zinc:2.66, 'Estaño':32.04, Plomo:2.01},
  {fecha:'2025-06-20', Oro:109266.18, Plata:1150.11, Platino:38081.07, Paladio:33691.15, Cobre:10.79, Aluminio:2.55, Niquel:15.19, Zinc:2.67, 'Estaño':32.13, Plomo:2.01},
  {fecha:'2025-06-23', Oro:108946.32, Plata:1161.41, Platino:38456.21, Paladio:33722.88, Cobre:10.94, Aluminio:2.56, Niquel:15.11, Zinc:2.7, 'Estaño':32.44, Plomo:2.01},
  {fecha:'2025-06-24', Oro:109056.9, Plata:1168.44, Platino:38674.54, Paladio:34235.69, Cobre:11.11, Aluminio:2.56, Niquel:15.21, Zinc:2.71, 'Estaño':32.41, Plomo:2.01},
  {fecha:'2025-06-25', Oro:109484.51, Plata:1155.71, Platino:39295.83, Paladio:34618.43, Cobre:11.14, Aluminio:2.57, Niquel:15.44, Zinc:2.7, 'Estaño':32.27, Plomo:2.01},
  {fecha:'2025-06-26', Oro:109286.45, Plata:1152.36, Platino:39391.47, Paladio:34688.34, Cobre:11.11, Aluminio:2.59, Niquel:15.24, Zinc:2.68, 'Estaño':32.44, Plomo:2.01},
  {fecha:'2025-06-27', Oro:109456.45, Plata:1154.07, Platino:39220.67, Paladio:34522.76, Cobre:11.12, Aluminio:2.59, Niquel:15.21, Zinc:2.7, 'Estaño':32.61, Plomo:2.02},
  {fecha:'2025-06-30', Oro:109879.38, Plata:1172.76, Platino:39850.68, Paladio:34664.54, Cobre:11.26, Aluminio:2.57, Niquel:15.28, Zinc:2.71, 'Estaño':32.8, Plomo:2.03},
  {fecha:'2025-07-01', Oro:109312, Plata:1180, Platino:39867, Paladio:34964, Cobre:11.36, Aluminio:2.58, Niquel:15.32, Zinc:2.72, 'Estaño':32.75, Plomo:2.03},
  {fecha:'2025-07-02', Oro:108766.48, Plata:1173.51, Platino:39943.81, Paladio:34909.69, Cobre:11.43, Aluminio:2.57, Niquel:15.33, Zinc:2.7, 'Estaño':32.45, Plomo:2.04},
  {fecha:'2025-07-03', Oro:108418.44, Plata:1173.72, Platino:39787.69, Paladio:34621.31, Cobre:11.45, Aluminio:2.57, Niquel:15.45, Zinc:2.72, 'Estaño':32.57, Plomo:2.04},
  {fecha:'2025-07-04', Oro:109248.53, Plata:1183.25, Platino:39969.14, Paladio:35220.95, Cobre:11.63, Aluminio:2.59, Niquel:15.62, Zinc:2.74, 'Estaño':32.85, Plomo:2.03},
  {fecha:'2025-07-07', Oro:108958.39, Plata:1191.56, Platino:40153.11, Paladio:35378.7, Cobre:11.83, Aluminio:2.59, Niquel:15.61, Zinc:2.73, 'Estaño':32.94, Plomo:2.05},
  {fecha:'2025-07-08', Oro:109284.33, Plata:1197.69, Platino:40934.69, Paladio:35976.16, Cobre:11.78, Aluminio:2.61, Niquel:15.46, Zinc:2.73, 'Estaño':33.04, Plomo:2.06},
  {fecha:'2025-07-09', Oro:108939.48, Plata:1204.2, Platino:41241.83, Paladio:36272.9, Cobre:11.81, Aluminio:2.62, Niquel:15.35, Zinc:2.76, 'Estaño':33.18, Plomo:2.05},
  {fecha:'2025-07-10', Oro:109386.21, Plata:1207.07, Platino:41287.89, Paladio:36013.82, Cobre:11.84, Aluminio:2.6, Niquel:15.55, Zinc:2.74, 'Estaño':33.12, Plomo:2.06},
  {fecha:'2025-07-11', Oro:109790.66, Plata:1214.71, Platino:41833.62, Paladio:36001.29, Cobre:11.83, Aluminio:2.61, Niquel:15.59, Zinc:2.74, 'Estaño':33.0, Plomo:2.07},
  {fecha:'2025-07-14', Oro:110175.82, Plata:1206.85, Platino:42407.19, Paladio:35872.37, Cobre:11.98, Aluminio:2.61, Niquel:15.46, Zinc:2.75, 'Estaño':33.14, Plomo:2.07},
  {fecha:'2025-07-15', Oro:109955, Plata:1215, Platino:42117, Paladio:36491, Cobre:12.13, Aluminio:2.62, Niquel:15.38, Zinc:2.77, 'Estaño':33.5, Plomo:2.06},
  {fecha:'2025-07-16', Oro:110075.09, Plata:1221.08, Platino:42402.57, Paladio:36363.85, Cobre:12.07, Aluminio:2.63, Niquel:15.57, Zinc:2.78, 'Estaño':33.72, Plomo:2.07},
  {fecha:'2025-07-17', Oro:110491.67, Plata:1203.45, Platino:42551.95, Paladio:36465.72, Cobre:12.0, Aluminio:2.62, Niquel:15.46, Zinc:2.79, 'Estaño':33.78, Plomo:2.05},
  {fecha:'2025-07-18', Oro:110411.38, Plata:1202.36, Platino:42196.25, Paladio:36594.58, Cobre:11.91, Aluminio:2.61, Niquel:15.34, Zinc:2.79, 'Estaño':33.68, Plomo:2.04},
  {fecha:'2025-07-21', Oro:109867.75, Plata:1205.85, Platino:42311.95, Paladio:36200.41, Cobre:11.74, Aluminio:2.61, Niquel:15.64, Zinc:2.78, 'Estaño':33.46, Plomo:2.05},
  {fecha:'2025-07-22', Oro:109470.76, Plata:1217.14, Platino:42735.95, Paladio:36147.09, Cobre:11.68, Aluminio:2.6, Niquel:15.55, Zinc:2.8, 'Estaño':33.6, Plomo:2.04},
  {fecha:'2025-07-23', Oro:110266.15, Plata:1228.21, Platino:42702.83, Paladio:36019.25, Cobre:11.61, Aluminio:2.6, Niquel:15.54, Zinc:2.79, 'Estaño':33.17, Plomo:2.05},
  {fecha:'2025-07-24', Oro:110224.72, Plata:1235.3, Platino:42524.88, Paladio:36206.43, Cobre:11.61, Aluminio:2.61, Niquel:15.5, Zinc:2.84, 'Estaño':33.21, Plomo:2.05},
  {fecha:'2025-07-25', Oro:110870.75, Plata:1223.16, Platino:42173.96, Paladio:35804.49, Cobre:11.55, Aluminio:2.62, Niquel:15.53, Zinc:2.8, 'Estaño':33.43, Plomo:2.06},
  {fecha:'2025-07-28', Oro:110496.26, Plata:1223.13, Platino:42384.9, Paladio:36102.4, Cobre:11.36, Aluminio:2.61, Niquel:15.43, Zinc:2.79, 'Estaño':33.5, Plomo:2.06},
  {fecha:'2025-07-29', Oro:110244.03, Plata:1225.14, Platino:41956.38, Paladio:36476.91, Cobre:11.22, Aluminio:2.61, Niquel:15.52, Zinc:2.78, 'Estaño':33.66, Plomo:2.05},
  {fecha:'2025-07-30', Oro:110120.43, Plata:1229.02, Platino:41737.58, Paladio:36651.09, Cobre:11.14, Aluminio:2.63, Niquel:15.43, Zinc:2.78, 'Estaño':33.63, Plomo:2.05},
  {fecha:'2025-07-31', Oro:109503.07, Plata:1224.98, Platino:42224.9, Paladio:36546.32, Cobre:11.01, Aluminio:2.63, Niquel:15.17, Zinc:2.76, 'Estaño':33.54, Plomo:2.05},
  {fecha:'2025-08-01', Oro:109794, Plata:1221, Platino:42278, Paladio:36410, Cobre:10.97, Aluminio:2.62, Niquel:15.29, Zinc:2.8, 'Estaño':33.35, Plomo:2.04},
  {fecha:'2025-08-04', Oro:109856.26, Plata:1214.31, Platino:42274.08, Paladio:35934.72, Cobre:10.74, Aluminio:2.6, Niquel:15.25, Zinc:2.81, 'Estaño':33.03, Plomo:2.03},
  {fecha:'2025-08-05', Oro:110161.72, Plata:1231.48, Platino:41915.04, Paladio:36177.82, Cobre:10.57, Aluminio:2.59, Niquel:15.44, Zinc:2.82, 'Estaño':32.97, Plomo:2.03},
  {fecha:'2025-08-06', Oro:110307.85, Plata:1231.1, Platino:42619.83, Paladio:36433.28, Cobre:10.32, Aluminio:2.6, Niquel:15.29, Zinc:2.82, 'Estaño':33.06, Plomo:2.03},
  {fecha:'2025-08-07', Oro:109648.73, Plata:1241.84, Platino:42697.68, Paladio:36192.41, Cobre:10.35, Aluminio:2.61, Niquel:15.42, Zinc:2.8, 'Estaño':33.25, Plomo:2.02},
  {fecha:'2025-08-08', Oro:110167.02, Plata:1235.22, Platino:42026.47, Paladio:36253.28, Cobre:10.19, Aluminio:2.61, Niquel:15.36, Zinc:2.8, 'Estaño':33.0, Plomo:2.01},
  {fecha:'2025-08-11', Oro:109625.83, Plata:1231.23, Platino:42487.76, Paladio:36503.19, Cobre:9.98, Aluminio:2.62, Niquel:15.15, Zinc:2.82, 'Estaño':33.02, Plomo:2.02},
  {fecha:'2025-08-12', Oro:109910.36, Plata:1223.91, Platino:42674.4, Paladio:36449.31, Cobre:10.09, Aluminio:2.61, Niquel:15.31, Zinc:2.83, 'Estaño':32.88, Plomo:2.03},
  {fecha:'2025-08-13', Oro:109360.86, Plata:1204.65, Platino:42821.83, Paladio:36762.56, Cobre:10.0, Aluminio:2.61, Niquel:15.46, Zinc:2.84, 'Estaño':32.87, Plomo:2.03},
  {fecha:'2025-08-14', Oro:108892.64, Plata:1206.7, Platino:42443.76, Paladio:35911.01, Cobre:9.84, Aluminio:2.62, Niquel:15.25, Zinc:2.83, 'Estaño':32.77, Plomo:2.03},
  {fecha:'2025-08-15', Oro:109633, Plata:1228, Platino:42438, Paladio:36330, Cobre:9.81, Aluminio:2.61, Niquel:15.2, Zinc:2.83, 'Estaño':33.2, Plomo:2.02},
  {fecha:'2025-08-18', Oro:110399.41, Plata:1244.74, Platino:42808.07, Paladio:36213.74, Cobre:9.8, Aluminio:2.63, Niquel:15.21, Zinc:2.85, 'Estaño':32.81, Plomo:2.03},
  {fecha:'2025-08-19', Oro:110435.91, Plata:1267.72, Platino:42816.9, Paladio:36427.95, Cobre:9.87, Aluminio:2.62, Niquel:15.32, Zinc:2.84, 'Estaño':33.23, Plomo:2.04},
  {fecha:'2025-08-20', Oro:110976.21, Plata:1258.01, Platino:42939.76, Paladio:36695.01, Cobre:9.77, Aluminio:2.61, Niquel:15.41, Zinc:2.82, 'Estaño':33.54, Plomo:2.03},
  {fecha:'2025-08-21', Oro:111355.33, Plata:1248.39, Platino:43245.56, Paladio:36963.46, Cobre:9.89, Aluminio:2.63, Niquel:15.51, Zinc:2.83, 'Estaño':33.35, Plomo:2.04},
  {fecha:'2025-08-22', Oro:110972.54, Plata:1249.5, Platino:43565.86, Paladio:37172.63, Cobre:10.0, Aluminio:2.63, Niquel:15.24, Zinc:2.83, 'Estaño':33.47, Plomo:2.03},
  {fecha:'2025-08-25', Oro:112504.35, Plata:1261.35, Platino:43527.08, Paladio:37535.43, Cobre:9.96, Aluminio:2.66, Niquel:15.3, Zinc:2.82, 'Estaño':33.81, Plomo:2.05},
  {fecha:'2025-08-26', Oro:111763.28, Plata:1276.18, Platino:43856.98, Paladio:37592.62, Cobre:10.0, Aluminio:2.66, Niquel:15.22, Zinc:2.85, 'Estaño':33.59, Plomo:2.06},
  {fecha:'2025-08-27', Oro:112909.54, Plata:1267.83, Platino:43999.15, Paladio:38078.56, Cobre:9.98, Aluminio:2.65, Niquel:15.2, Zinc:2.87, 'Estaño':33.57, Plomo:2.05},
  {fecha:'2025-08-28', Oro:113345.34, Plata:1272.54, Platino:43910.27, Paladio:37515.56, Cobre:9.91, Aluminio:2.64, Niquel:15.03, Zinc:2.85, 'Estaño':33.73, Plomo:2.04},
  {fecha:'2025-08-29', Oro:113108.88, Plata:1269.24, Platino:43852.89, Paladio:37130.55, Cobre:9.88, Aluminio:2.65, Niquel:14.96, Zinc:2.86, 'Estaño':33.69, Plomo:2.06},
  {fecha:'2025-09-01', Oro:113973, Plata:1297, Platino:44689, Paladio:37857, Cobre:10.08, Aluminio:2.65, Niquel:15.32, Zinc:2.86, 'Estaño':34.0, Plomo:2.03},
  {fecha:'2025-09-02', Oro:113461.64, Plata:1303.82, Platino:44759.97, Paladio:37702.58, Cobre:10.12, Aluminio:2.65, Niquel:15.21, Zinc:2.87, 'Estaño':34.12, Plomo:2.04},
  {fecha:'2025-09-03', Oro:113736.99, Plata:1322.6, Platino:44894.32, Paladio:37213.04, Cobre:10.17, Aluminio:2.65, Niquel:15.15, Zinc:2.88, 'Estaño':34.08, Plomo:2.05},
  {fecha:'2025-09-04', Oro:114264.27, Plata:1330.23, Platino:45273.85, Paladio:37741.62, Cobre:10.11, Aluminio:2.67, Niquel:15.22, Zinc:2.91, 'Estaño':34.23, Plomo:2.05},
  {fecha:'2025-09-05', Oro:114412.32, Plata:1325.66, Platino:45430.45, Paladio:37579.19, Cobre:10.07, Aluminio:2.66, Niquel:15.26, Zinc:2.9, 'Estaño':34.46, Plomo:2.04},
  {fecha:'2025-09-08', Oro:115894.61, Plata:1336.39, Platino:45830.72, Paladio:38205.72, Cobre:10.03, Aluminio:2.67, Niquel:15.24, Zinc:2.89, 'Estaño':34.24, Plomo:2.04},
  {fecha:'2025-09-09', Oro:115404.35, Plata:1348.58, Platino:45920.66, Paladio:37852.09, Cobre:10.06, Aluminio:2.68, Niquel:15.23, Zinc:2.89, 'Estaño':34.28, Plomo:2.04},
  {fecha:'2025-09-10', Oro:115233.35, Plata:1349.44, Platino:45943.21, Paladio:39255.16, Cobre:10.12, Aluminio:2.67, Niquel:15.4, Zinc:2.88, 'Estaño':34.43, Plomo:2.04},
  {fecha:'2025-09-11', Oro:116727.97, Plata:1345.63, Platino:46265.65, Paladio:39637.02, Cobre:10.17, Aluminio:2.67, Niquel:15.48, Zinc:2.9, 'Estaño':34.33, Plomo:2.04},
  {fecha:'2025-09-12', Oro:116697.24, Plata:1343.2, Platino:46254.99, Paladio:39968.08, Cobre:10.32, Aluminio:2.7, Niquel:15.46, Zinc:2.89, 'Estaño':34.29, Plomo:2.06},
  {fecha:'2025-09-15', Oro:118314, Plata:1366, Platino:46940, Paladio:39384, Cobre:10.36, Aluminio:2.68, Niquel:15.45, Zinc:2.9, 'Estaño':34.8, Plomo:2.05},
  {fecha:'2025-09-16', Oro:117965.42, Plata:1370.05, Platino:46940.78, Paladio:40157.42, Cobre:10.33, Aluminio:2.7, Niquel:15.61, Zinc:2.9, 'Estaño':34.96, Plomo:2.04},
  {fecha:'2025-09-17', Oro:118522.69, Plata:1376.1, Platino:46417.65, Paladio:40271.39, Cobre:10.4, Aluminio:2.68, Niquel:15.41, Zinc:2.89, 'Estaño':34.91, Plomo:2.04},
  {fecha:'2025-09-18', Oro:118611.91, Plata:1374.26, Platino:46916.76, Paladio:40077.54, Cobre:10.43, Aluminio:2.68, Niquel:15.49, Zinc:2.9, 'Estaño':35.15, Plomo:2.04},
  {fecha:'2025-09-19', Oro:119672.26, Plata:1398.68, Platino:46810.99, Paladio:40488.35, Cobre:10.58, Aluminio:2.68, Niquel:15.5, Zinc:2.9, 'Estaño':35.27, Plomo:2.05},
  {fecha:'2025-09-22', Oro:120543.36, Plata:1433.58, Platino:47272.31, Paladio:40743.83, Cobre:10.71, Aluminio:2.72, Niquel:15.46, Zinc:2.93, 'Estaño':35.48, Plomo:2.04},
  {fecha:'2025-09-23', Oro:120593.47, Plata:1423.16, Platino:47523.45, Paladio:40651.74, Cobre:10.71, Aluminio:2.73, Niquel:15.54, Zinc:2.97, 'Estaño':35.47, Plomo:2.05},
  {fecha:'2025-09-24', Oro:121407.9, Plata:1447.05, Platino:47783.37, Paladio:41094.06, Cobre:10.81, Aluminio:2.72, Niquel:15.54, Zinc:2.97, 'Estaño':35.44, Plomo:2.05},
  {fecha:'2025-09-25', Oro:122787.03, Plata:1447.37, Platino:48628.85, Paladio:40952.62, Cobre:10.78, Aluminio:2.73, Niquel:15.52, Zinc:2.95, 'Estaño':35.4, Plomo:2.05},
  {fecha:'2025-09-26', Oro:122647.37, Plata:1453.19, Platino:48105.69, Paladio:40879.03, Cobre:10.77, Aluminio:2.72, Niquel:15.43, Zinc:2.94, 'Estaño':35.53, Plomo:2.07},
  {fecha:'2025-09-29', Oro:123061.94, Plata:1470.13, Platino:49052.9, Paladio:41503.89, Cobre:10.84, Aluminio:2.73, Niquel:15.5, Zinc:2.95, 'Estaño':35.39, Plomo:2.06},
  {fecha:'2025-09-30', Oro:122654.37, Plata:1491.21, Platino:49498.21, Paladio:41356.41, Cobre:10.91, Aluminio:2.76, Niquel:15.46, Zinc:2.97, 'Estaño':35.67, Plomo:2.06},
  {fecha:'2025-10-01', Oro:124423, Plata:1483, Platino:49512, Paladio:41796, Cobre:10.86, Aluminio:2.74, Niquel:15.61, Zinc:2.96, 'Estaño':36.0, Plomo:2.06},
  {fecha:'2025-10-02', Oro:124306.95, Plata:1485.21, Platino:49577.96, Paladio:41093.51, Cobre:10.93, Aluminio:2.74, Niquel:15.68, Zinc:2.96, 'Estaño':36.63, Plomo:2.05},
  {fecha:'2025-10-03', Oro:124439.95, Plata:1503.41, Platino:50502.53, Paladio:41149.24, Cobre:11.07, Aluminio:2.74, Niquel:15.82, Zinc:2.97, 'Estaño':36.95, Plomo:2.07},
  {fecha:'2025-10-06', Oro:125671.22, Plata:1561.25, Platino:50531.41, Paladio:41834.33, Cobre:11.26, Aluminio:2.75, Niquel:15.73, Zinc:2.98, 'Estaño':37.06, Plomo:2.07},
  {fecha:'2025-10-07', Oro:126006.28, Plata:1561.25, Platino:50878.71, Paladio:42830.77, Cobre:11.25, Aluminio:2.74, Niquel:15.73, Zinc:2.98, 'Estaño':37.2, Plomo:2.06},
  {fecha:'2025-10-08', Oro:127035.82, Plata:1549.16, Platino:51371.47, Paladio:43301.0, Cobre:11.24, Aluminio:2.76, Niquel:15.69, Zinc:3.0, 'Estaño':37.07, Plomo:2.07},
  {fecha:'2025-10-09', Oro:127633.38, Plata:1526.62, Platino:51227.48, Paladio:43973.84, Cobre:11.33, Aluminio:2.77, Niquel:15.69, Zinc:3.0, 'Estaño':37.13, Plomo:2.08},
  {fecha:'2025-10-10', Oro:127650.3, Plata:1549.83, Platino:51716.57, Paladio:43535.75, Cobre:11.3, Aluminio:2.78, Niquel:15.79, Zinc:3.0, 'Estaño':36.99, Plomo:2.07},
  {fecha:'2025-10-13', Oro:129363.74, Plata:1582.82, Platino:52100.5, Paladio:43458.48, Cobre:11.29, Aluminio:2.81, Niquel:15.66, Zinc:3.02, 'Estaño':37.11, Plomo:2.07},
  {fecha:'2025-10-14', Oro:129901.63, Plata:1611.67, Platino:52259.93, Paladio:43633.64, Cobre:11.22, Aluminio:2.82, Niquel:15.84, Zinc:3.03, 'Estaño':37.39, Plomo:2.08},
  {fecha:'2025-10-15', Oro:130531, Plata:1601, Platino:52084, Paladio:44207, Cobre:11.35, Aluminio:2.81, Niquel:15.78, Zinc:3.03, 'Estaño':37.2, Plomo:2.08},
  {fecha:'2025-10-16', Oro:130001.03, Plata:1604.58, Platino:52338.13, Paladio:44527.2, Cobre:11.33, Aluminio:2.81, Niquel:15.83, Zinc:3.05, 'Estaño':37.45, Plomo:2.09},
  {fecha:'2025-10-17', Oro:130563.51, Plata:1596.48, Platino:52033.62, Paladio:44437.74, Cobre:11.43, Aluminio:2.82, Niquel:15.9, Zinc:3.03, 'Estaño':37.19, Plomo:2.09},
  {fecha:'2025-10-20', Oro:131079.57, Plata:1596.61, Platino:52649.33, Paladio:44591.05, Cobre:11.67, Aluminio:2.84, Niquel:15.94, Zinc:3.03, 'Estaño':37.48, Plomo:2.09},
  {fecha:'2025-10-21', Oro:130536.61, Plata:1619.49, Platino:52791.21, Paladio:43457.82, Cobre:11.57, Aluminio:2.83, Niquel:16.03, Zinc:3.04, 'Estaño':37.85, Plomo:2.08},
  {fecha:'2025-10-22', Oro:130391.57, Plata:1638.5, Platino:52623.52, Paladio:43351.41, Cobre:11.51, Aluminio:2.82, Niquel:16.05, Zinc:3.06, 'Estaño':37.54, Plomo:2.08},
  {fecha:'2025-10-23', Oro:130908.96, Plata:1641.04, Platino:53004.0, Paladio:43758.15, Cobre:11.47, Aluminio:2.82, Niquel:15.78, Zinc:3.05, 'Estaño':37.65, Plomo:2.09},
  {fecha:'2025-10-24', Oro:131110.0, Plata:1671.59, Platino:53009.37, Paladio:43811.43, Cobre:11.52, Aluminio:2.81, Niquel:15.84, Zinc:3.02, 'Estaño':37.87, Plomo:2.09},
  {fecha:'2025-10-27', Oro:131908.26, Plata:1675.98, Platino:52837.88, Paladio:43757.05, Cobre:11.66, Aluminio:2.83, Niquel:15.8, Zinc:3.04, 'Estaño':38.14, Plomo:2.1},
  {fecha:'2025-10-28', Oro:132779.16, Plata:1677.57, Platino:52881.0, Paladio:44760.51, Cobre:11.64, Aluminio:2.83, Niquel:15.69, Zinc:3.04, 'Estaño':38.1, Plomo:2.11},
  {fecha:'2025-10-29', Oro:133330.81, Plata:1689.14, Platino:53130.56, Paladio:45091.09, Cobre:11.79, Aluminio:2.85, Niquel:15.96, Zinc:3.02, 'Estaño':38.02, Plomo:2.1},
  {fecha:'2025-10-30', Oro:131856.1, Plata:1685.08, Platino:53729.83, Paladio:44782.91, Cobre:11.75, Aluminio:2.84, Niquel:15.89, Zinc:3.04, 'Estaño':37.9, Plomo:2.1},
  {fecha:'2025-10-31', Oro:131269.52, Plata:1686.57, Platino:53572.63, Paladio:45391.91, Cobre:11.77, Aluminio:2.83, Niquel:15.62, Zinc:3.04, 'Estaño':37.96, Plomo:2.1},
  {fecha:'2025-11-03', Oro:132304.45, Plata:1703.53, Platino:53424.19, Paladio:44583.17, Cobre:11.8, Aluminio:2.84, Niquel:15.73, Zinc:3.05, 'Estaño':38.26, Plomo:2.11},
  {fecha:'2025-11-04', Oro:131969.01, Plata:1686.44, Platino:53861.81, Paladio:45336.53, Cobre:11.76, Aluminio:2.84, Niquel:15.57, Zinc:3.06, 'Estaño':38.17, Plomo:2.12},
  {fecha:'2025-11-05', Oro:133910.22, Plata:1694.31, Platino:54151.12, Paladio:45195.44, Cobre:11.84, Aluminio:2.85, Niquel:15.71, Zinc:3.09, 'Estaño':38.5, Plomo:2.13},
  {fecha:'2025-11-06', Oro:133194.82, Plata:1691.41, Platino:53935.48, Paladio:45496.99, Cobre:11.78, Aluminio:2.87, Niquel:15.67, Zinc:3.09, 'Estaño':39.08, Plomo:2.14},
  {fecha:'2025-11-07', Oro:132617.33, Plata:1702.61, Platino:54379.56, Paladio:45179.7, Cobre:11.71, Aluminio:2.89, Niquel:15.79, Zinc:3.1, 'Estaño':39.04, Plomo:2.14},
  {fecha:'2025-11-10', Oro:133147.71, Plata:1711.09, Platino:54841.67, Paladio:45547.01, Cobre:11.68, Aluminio:2.91, Niquel:15.71, Zinc:3.11, 'Estaño':39.17, Plomo:2.12},
  {fecha:'2025-11-11', Oro:134424.19, Plata:1687.51, Platino:54636.53, Paladio:45095.68, Cobre:11.8, Aluminio:2.93, Niquel:15.92, Zinc:3.13, 'Estaño':38.79, Plomo:2.12},
  {fecha:'2025-11-12', Oro:134014.67, Plata:1697.92, Platino:54845.53, Paladio:45197.01, Cobre:11.92, Aluminio:2.9, Niquel:15.87, Zinc:3.11, 'Estaño':38.66, Plomo:2.12},
  {fecha:'2025-11-13', Oro:134628.82, Plata:1731.81, Platino:55334.77, Paladio:45269.26, Cobre:11.85, Aluminio:2.92, Niquel:15.86, Zinc:3.09, 'Estaño':38.7, Plomo:2.12},
  {fecha:'2025-11-14', Oro:135701.39, Plata:1737.58, Platino:55724.22, Paladio:45341.39, Cobre:11.84, Aluminio:2.95, Niquel:16.15, Zinc:3.1, 'Estaño':38.81, Plomo:2.1},
  {fecha:'2025-11-17', Oro:136201.39, Plata:1755.84, Platino:56005.76, Paladio:45639.77, Cobre:11.93, Aluminio:2.97, Niquel:16.2, Zinc:3.1, 'Estaño':39.06, Plomo:2.1},
  {fecha:'2025-11-18', Oro:135589.61, Plata:1774.6, Platino:56162.45, Paladio:45642.23, Cobre:11.88, Aluminio:2.94, Niquel:16.04, Zinc:3.09, 'Estaño':39.31, Plomo:2.1},
  {fecha:'2025-11-19', Oro:135267.1, Plata:1792.38, Platino:56111.07, Paladio:45702.52, Cobre:11.95, Aluminio:2.95, Niquel:15.88, Zinc:3.11, 'Estaño':39.14, Plomo:2.09},
  {fecha:'2025-11-20', Oro:136117.05, Plata:1804.99, Platino:56287.33, Paladio:45821.15, Cobre:12.06, Aluminio:2.93, Niquel:15.93, Zinc:3.12, 'Estaño':39.81, Plomo:2.1},
  {fecha:'2025-11-21', Oro:136751.1, Plata:1796.87, Platino:56975.39, Paladio:46044.77, Cobre:11.96, Aluminio:2.97, Niquel:15.82, Zinc:3.11, 'Estaño':39.85, Plomo:2.09},
  {fecha:'2025-11-24', Oro:137102.75, Plata:1824.42, Platino:57002.51, Paladio:46953.13, Cobre:11.88, Aluminio:2.99, Niquel:15.84, Zinc:3.14, 'Estaño':40.47, Plomo:2.11},
  {fecha:'2025-11-25', Oro:136868.33, Plata:1814.78, Platino:56967.58, Paladio:46706.12, Cobre:11.8, Aluminio:2.99, Niquel:15.84, Zinc:3.17, 'Estaño':40.64, Plomo:2.1},
  {fecha:'2025-11-26', Oro:136852.0, Plata:1823.07, Platino:56711.02, Paladio:47258.78, Cobre:11.8, Aluminio:2.98, Niquel:16.07, Zinc:3.15, 'Estaño':40.46, Plomo:2.09},
  {fecha:'2025-11-27', Oro:137496.42, Plata:1844.57, Platino:56878.28, Paladio:46357.55, Cobre:11.91, Aluminio:2.98, Niquel:16.07, Zinc:3.13, 'Estaño':40.47, Plomo:2.08},
  {fecha:'2025-11-28', Oro:137364.13, Plata:1853.21, Platino:56754.84, Paladio:46740.92, Cobre:11.95, Aluminio:2.99, Niquel:16.16, Zinc:3.15, 'Estaño':40.32, Plomo:2.08},
  {fecha:'2025-12-01', Oro:136962, Plata:1876, Platino:56922, Paladio:46458, Cobre:12.07, Aluminio:2.98, Niquel:16.22, Zinc:3.15, 'Estaño':40.65, Plomo:2.09},
  {fecha:'2025-12-02', Oro:137559.31, Plata:1887.67, Platino:57434.86, Paladio:46850.5, Cobre:12.05, Aluminio:3.0, Niquel:16.2, Zinc:3.17, 'Estaño':41.11, Plomo:2.1},
  {fecha:'2025-12-03', Oro:138755.75, Plata:1874.48, Platino:57259.23, Paladio:46725.84, Cobre:12.04, Aluminio:3.0, Niquel:16.17, Zinc:3.18, 'Estaño':41.28, Plomo:2.1},
  {fecha:'2025-12-04', Oro:137809.7, Plata:1897.88, Platino:57594.03, Paladio:46922.92, Cobre:12.07, Aluminio:3.02, Niquel:16.13, Zinc:3.17, 'Estaño':41.36, Plomo:2.1},
  {fecha:'2025-12-05', Oro:138198.53, Plata:1905.27, Platino:57182.08, Paladio:46415.35, Cobre:12.06, Aluminio:3.03, Niquel:16.27, Zinc:3.14, 'Estaño':41.41, Plomo:2.1},
  {fecha:'2025-12-08', Oro:137641.0, Plata:1968.21, Platino:57729.96, Paladio:47114.48, Cobre:12.3, Aluminio:3.03, Niquel:16.25, Zinc:3.18, 'Estaño':41.26, Plomo:2.1},
  {fecha:'2025-12-09', Oro:137747.53, Plata:1984.29, Platino:58023.62, Paladio:46779.65, Cobre:12.34, Aluminio:3.04, Niquel:16.14, Zinc:3.16, 'Estaño':41.22, Plomo:2.08},
  {fecha:'2025-12-10', Oro:138411.0, Plata:1979.45, Platino:58029.96, Paladio:46515.33, Cobre:12.27, Aluminio:3.06, Niquel:16.29, Zinc:3.14, 'Estaño':41.13, Plomo:2.09},
  {fecha:'2025-12-11', Oro:138041.74, Plata:1975.45, Platino:57868.79, Paladio:46228.48, Cobre:12.26, Aluminio:3.05, Niquel:16.44, Zinc:3.15, 'Estaño':41.09, Plomo:2.1},
  {fecha:'2025-12-12', Oro:138828.25, Plata:1972.7, Platino:57498.44, Paladio:46413.46, Cobre:12.16, Aluminio:3.07, Niquel:16.24, Zinc:3.15, 'Estaño':41.59, Plomo:2.1},
  {fecha:'2025-12-15', Oro:138248, Plata:2009, Platino:58707, Paladio:47583, Cobre:12.24, Aluminio:3.05, Niquel:16.35, Zinc:3.18, 'Estaño':41.8, Plomo:2.09},
  {fecha:'2025-12-16', Oro:138643.55, Plata:2005.88, Platino:58719.62, Paladio:47531.32, Cobre:12.38, Aluminio:3.05, Niquel:16.19, Zinc:3.2, 'Estaño':42.09, Plomo:2.09},
  {fecha:'2025-12-17', Oro:139840.39, Plata:2018.9, Platino:58389.21, Paladio:47578.6, Cobre:12.28, Aluminio:3.05, Niquel:16.14, Zinc:3.2, 'Estaño':42.13, Plomo:2.08},
  {fecha:'2025-12-18', Oro:139936.87, Plata:2029.83, Platino:58770.95, Paladio:47692.92, Cobre:12.15, Aluminio:3.07, Niquel:16.43, Zinc:3.22, 'Estaño':42.25, Plomo:2.08},
  {fecha:'2025-12-19', Oro:140354.02, Plata:2043.04, Platino:58496.89, Paladio:47809.69, Cobre:12.12, Aluminio:3.08, Niquel:16.38, Zinc:3.22, 'Estaño':42.29, Plomo:2.08},
  {fecha:'2025-12-22', Oro:143058.57, Plata:2051.26, Platino:58786.24, Paladio:47725.14, Cobre:12.32, Aluminio:3.09, Niquel:16.44, Zinc:3.22, 'Estaño':41.93, Plomo:2.07},
  {fecha:'2025-12-23', Oro:143793.28, Plata:2081.36, Platino:59203.42, Paladio:48407.45, Cobre:12.36, Aluminio:3.09, Niquel:16.38, Zinc:3.2, 'Estaño':41.93, Plomo:2.07},
  {fecha:'2025-12-24', Oro:144335.42, Plata:2079.13, Platino:59324.42, Paladio:47548.38, Cobre:12.44, Aluminio:3.1, Niquel:16.46, Zinc:3.19, 'Estaño':42.01, Plomo:2.08},
  {fecha:'2025-12-25', Oro:144939.11, Plata:2121.59, Platino:58920.93, Paladio:47641.03, Cobre:12.39, Aluminio:3.09, Niquel:16.36, Zinc:3.18, 'Estaño':42.37, Plomo:2.07},
  {fecha:'2025-12-26', Oro:145739, Plata:2105, Platino:59550, Paladio:48147, Cobre:12.52, Aluminio:3.1, Niquel:16.45, Zinc:3.19, 'Estaño':42.55, Plomo:2.08},
  {fecha:'2025-12-29', Oro:144410.51, Plata:2071.65, Platino:59326.01, Paladio:48787.86, Cobre:12.59, Aluminio:3.11, Niquel:16.55, Zinc:3.2, 'Estaño':42.88, Plomo:2.09},
  {fecha:'2025-12-30', Oro:143148.03, Plata:2073.79, Platino:59570.33, Paladio:48964.4, Cobre:12.63, Aluminio:3.13, Niquel:16.47, Zinc:3.18, 'Estaño':43.17, Plomo:2.09},
  {fecha:'2025-12-31', Oro:142380.57, Plata:2075.88, Platino:59351.94, Paladio:49206.43, Cobre:12.69, Aluminio:3.13, Niquel:16.55, Zinc:3.19, 'Estaño':43.35, Plomo:2.07},
  {fecha:'2026-01-01', Oro:141324.32, Plata:2075.07, Platino:59197.97, Paladio:48532.65, Cobre:12.72, Aluminio:3.12, Niquel:16.56, Zinc:3.19, 'Estaño':43.28, Plomo:2.06},
  {fecha:'2026-01-02', Oro:141819, Plata:2080, Platino:59365, Paladio:48306, Cobre:12.6, Aluminio:3.12, Niquel:16.5, Zinc:3.2, 'Estaño':43.0, Plomo:2.08},
  {fecha:'2026-01-05', Oro:141479.06, Plata:2107.29, Platino:59659.31, Paladio:48780.7, Cobre:12.66, Aluminio:3.1, Niquel:16.45, Zinc:3.2, 'Estaño':43.4, Plomo:2.09},
  {fecha:'2026-01-06', Oro:141675.56, Plata:2090.81, Platino:59680.52, Paladio:48559.66, Cobre:12.67, Aluminio:3.1, Niquel:16.53, Zinc:3.2, 'Estaño':43.52, Plomo:2.07},
  {fecha:'2026-01-07', Oro:140911.89, Plata:2145.8, Platino:59345.21, Paladio:48649.66, Cobre:12.73, Aluminio:3.09, Niquel:16.75, Zinc:3.2, 'Estaño':43.48, Plomo:2.09},
  {fecha:'2026-01-08', Oro:140544.84, Plata:2125.17, Platino:59311.24, Paladio:47994.84, Cobre:12.77, Aluminio:3.11, Niquel:16.7, Zinc:3.21, 'Estaño':43.62, Plomo:2.09},
  {fecha:'2026-01-09', Oro:140575.78, Plata:2138.39, Platino:59171.84, Paladio:48748.68, Cobre:12.77, Aluminio:3.13, Niquel:16.88, Zinc:3.18, 'Estaño':43.5, Plomo:2.08},
  {fecha:'2026-01-12', Oro:141520.95, Plata:2128.29, Platino:60377.46, Paladio:48043.87, Cobre:12.86, Aluminio:3.13, Niquel:16.85, Zinc:3.18, 'Estaño':43.45, Plomo:2.06},
  {fecha:'2026-01-13', Oro:141363.8, Plata:2100.89, Platino:59738.45, Paladio:48234.47, Cobre:12.87, Aluminio:3.15, Niquel:16.59, Zinc:3.19, 'Estaño':43.54, Plomo:2.06},
  {fecha:'2026-01-14', Oro:140716.85, Plata:2104.94, Platino:60087.3, Paladio:48172.33, Cobre:12.95, Aluminio:3.14, Niquel:16.79, Zinc:3.2, 'Estaño':43.5, Plomo:2.05},
  {fecha:'2026-01-15', Oro:140820, Plata:2115, Platino:59800, Paladio:48547, Cobre:12.9, Aluminio:3.14, Niquel:16.55, Zinc:3.21, 'Estaño':43.5, Plomo:2.07},
  {fecha:'2026-01-16', Oro:140081.91, Plata:2123.53, Platino:59746.71, Paladio:48698.32, Cobre:12.84, Aluminio:3.14, Niquel:16.48, Zinc:3.21, 'Estaño':43.47, Plomo:2.08},
  {fecha:'2026-01-19', Oro:140132.62, Plata:2146.97, Platino:59477.11, Paladio:48542.85, Cobre:12.76, Aluminio:3.16, Niquel:16.57, Zinc:3.21, 'Estaño':43.6, Plomo:2.06},
  {fecha:'2026-01-20', Oro:141276.2, Plata:2165.0, Platino:59623.87, Paladio:48612.23, Cobre:12.83, Aluminio:3.15, Niquel:16.55, Zinc:3.2, 'Estaño':43.54, Plomo:2.06},
  {fecha:'2026-01-21', Oro:141717.09, Plata:2150.96, Platino:59593.35, Paladio:48388.68, Cobre:12.71, Aluminio:3.17, Niquel:16.62, Zinc:3.21, 'Estaño':43.46, Plomo:2.07},
  {fecha:'2026-01-22', Oro:141715.48, Plata:2170.34, Platino:59729.8, Paladio:48495.84, Cobre:12.7, Aluminio:3.17, Niquel:16.64, Zinc:3.23, 'Estaño':43.87, Plomo:2.06},
  {fecha:'2026-01-23', Oro:142341.37, Plata:2117.92, Platino:59669.28, Paladio:48708.59, Cobre:12.8, Aluminio:3.17, Niquel:16.62, Zinc:3.21, 'Estaño':43.65, Plomo:2.07},
  {fecha:'2026-01-26', Oro:142878.68, Plata:2151.35, Platino:59865.07, Paladio:48578.12, Cobre:12.82, Aluminio:3.17, Niquel:16.6, Zinc:3.2, 'Estaño':43.58, Plomo:2.05},
  {fecha:'2026-01-27', Oro:142408.76, Plata:2128.79, Platino:60183.26, Paladio:49059.54, Cobre:12.74, Aluminio:3.14, Niquel:16.65, Zinc:3.2, 'Estaño':43.65, Plomo:2.04},
  {fecha:'2026-01-28', Oro:141149.98, Plata:2163.57, Platino:60120.59, Paladio:49258.33, Cobre:12.74, Aluminio:3.15, Niquel:16.48, Zinc:3.19, 'Estaño':43.4, Plomo:2.03},
  {fecha:'2026-01-29', Oro:140973.07, Plata:2131.99, Platino:59996.75, Paladio:48870.85, Cobre:12.65, Aluminio:3.15, Niquel:16.52, Zinc:3.17, 'Estaño':43.97, Plomo:2.03},
  {fecha:'2026-01-30', Oro:141907.28, Plata:2134.43, Platino:60408.0, Paladio:49258.53, Cobre:12.59, Aluminio:3.15, Niquel:16.91, Zinc:3.17, 'Estaño':44.04, Plomo:2.03},
  {fecha:'2026-02-02', Oro:142564.01, Plata:2131.5, Platino:60080.7, Paladio:49765.13, Cobre:12.62, Aluminio:3.12, Niquel:16.84, Zinc:3.16, 'Estaño':44.2, Plomo:2.03},
  {fecha:'2026-02-03', Oro:142677.5, Plata:2144.44, Platino:60290.93, Paladio:49080.16, Cobre:12.58, Aluminio:3.12, Niquel:16.61, Zinc:3.18, 'Estaño':44.36, Plomo:2.03},
  {fecha:'2026-02-04', Oro:142244.6, Plata:2144.27, Platino:60183.94, Paladio:49612.12, Cobre:12.65, Aluminio:3.16, Niquel:16.5, Zinc:3.17, 'Estaño':43.97, Plomo:2.02},
  {fecha:'2026-02-05', Oro:142219.07, Plata:2148.3, Platino:60092.79, Paladio:48823.85, Cobre:12.66, Aluminio:3.16, Niquel:16.66, Zinc:3.18, 'Estaño':43.69, Plomo:2.02},
  {fecha:'2026-02-06', Oro:141972.63, Plata:2182.46, Platino:60214.43, Paladio:48738.16, Cobre:12.63, Aluminio:3.14, Niquel:16.82, Zinc:3.21, 'Estaño':43.42, Plomo:2.02},
  {fecha:'2026-02-09', Oro:142262.53, Plata:2178.63, Platino:60831.73, Paladio:49533.53, Cobre:12.59, Aluminio:3.18, Niquel:16.79, Zinc:3.19, 'Estaño':43.72, Plomo:2.0},
  {fecha:'2026-02-10', Oro:143269.62, Plata:2192.44, Platino:60654.94, Paladio:49417.2, Cobre:12.52, Aluminio:3.18, Niquel:16.6, Zinc:3.18, 'Estaño':43.73, Plomo:2.01},
  {fecha:'2026-02-11', Oro:143765.1, Plata:2205.82, Platino:60625.88, Paladio:49113.1, Cobre:12.52, Aluminio:3.18, Niquel:16.69, Zinc:3.16, 'Estaño':43.64, Plomo:2.01},
  {fecha:'2026-02-12', Oro:144317.2, Plata:2233.95, Platino:60949.13, Paladio:48785.39, Cobre:12.64, Aluminio:3.17, Niquel:16.59, Zinc:3.16, 'Estaño':43.5, Plomo:2.01},
  {fecha:'2026-02-13', Oro:143921.01, Plata:2230.37, Platino:60597.28, Paladio:49383.17, Cobre:12.66, Aluminio:3.17, Niquel:16.74, Zinc:3.12, 'Estaño':43.79, Plomo:2.01},
  {fecha:'2026-02-16', Oro:143404.54, Plata:2230.25, Platino:60906.4, Paladio:49158.75, Cobre:12.63, Aluminio:3.17, Niquel:16.79, Zinc:3.14, 'Estaño':43.9, Plomo:2.01},
  {fecha:'2026-02-17', Oro:142661.52, Plata:2228.56, Platino:60273.51, Paladio:49319.02, Cobre:12.69, Aluminio:3.2, Niquel:16.78, Zinc:3.13, 'Estaño':44.29, Plomo:2.01},
  {fecha:'2026-02-18', Oro:142968.79, Plata:2238.19, Platino:60865.39, Paladio:48631.75, Cobre:12.69, Aluminio:3.2, Niquel:16.63, Zinc:3.11, 'Estaño':44.34, Plomo:2.0},
  {fecha:'2026-02-19', Oro:142736.03, Plata:2228.12, Platino:60761.31, Paladio:48936.15, Cobre:12.81, Aluminio:3.19, Niquel:16.9, Zinc:3.14, 'Estaño':44.62, Plomo:1.99},
  {fecha:'2026-02-20', Oro:142844.35, Plata:2208.71, Platino:60977.23, Paladio:49116.69, Cobre:12.81, Aluminio:3.19, Niquel:16.87, Zinc:3.13, 'Estaño':44.41, Plomo:1.99},
  {fecha:'2026-02-23', Oro:143684.86, Plata:2212.4, Platino:61020.58, Paladio:49700.17, Cobre:12.87, Aluminio:3.17, Niquel:16.83, Zinc:3.11, 'Estaño':44.59, Plomo:1.99},
  {fecha:'2026-02-24', Oro:144066.61, Plata:2243.09, Platino:60857.88, Paladio:49570.42, Cobre:12.89, Aluminio:3.19, Niquel:16.68, Zinc:3.13, 'Estaño':44.82, Plomo:1.99},
  {fecha:'2026-02-25', Oro:143903.28, Plata:2249.74, Platino:61092.38, Paladio:49795.74, Cobre:12.81, Aluminio:3.17, Niquel:16.69, Zinc:3.12, 'Estaño':44.94, Plomo:1.99},
  {fecha:'2026-02-26', Oro:144340.21, Plata:2249.65, Platino:60837.49, Paladio:50202.23, Cobre:12.79, Aluminio:3.17, Niquel:16.75, Zinc:3.12, 'Estaño':44.75, Plomo:1.99},
  {fecha:'2026-02-27', Oro:144299.56, Plata:2230.73, Platino:60295.74, Paladio:50260.11, Cobre:12.81, Aluminio:3.17, Niquel:16.93, Zinc:3.08, 'Estaño':45.11, Plomo:2.0},
  {fecha:'2026-03-02', Oro:143895.83, Plata:2251.8, Platino:60326.81, Paladio:49682.71, Cobre:12.86, Aluminio:3.2, Niquel:16.94, Zinc:3.09, 'Estaño':45.42, Plomo:1.99},
  {fecha:'2026-03-03', Oro:144954.69, Plata:2273.56, Platino:60773.27, Paladio:49372.94, Cobre:12.96, Aluminio:3.21, Niquel:16.98, Zinc:3.11, 'Estaño':45.46, Plomo:1.98},
  {fecha:'2026-03-04', Oro:145716.73, Plata:2267.8, Platino:61056.02, Paladio:49790.11, Cobre:12.98, Aluminio:3.21, Niquel:16.95, Zinc:3.11, 'Estaño':45.29, Plomo:1.98},
  {fecha:'2026-03-05', Oro:145246.94, Plata:2276.27, Platino:61019.64, Paladio:49761.88, Cobre:12.97, Aluminio:3.22, Niquel:16.99, Zinc:3.14, 'Estaño':45.0, Plomo:1.98},
  {fecha:'2026-03-06', Oro:145440.02, Plata:2237.93, Platino:61767.2, Paladio:49744.99, Cobre:12.91, Aluminio:3.22, Niquel:16.66, Zinc:3.14, 'Estaño':44.9, Plomo:1.98},
  {fecha:'2026-03-09', Oro:145646.14, Plata:2257.29, Platino:61868.02, Paladio:50761.61, Cobre:12.99, Aluminio:3.22, Niquel:16.87, Zinc:3.12, 'Estaño':45.28, Plomo:1.95},
  {fecha:'2026-03-10', Oro:145747.3, Plata:2254.05, Platino:61594.92, Paladio:50222.96, Cobre:13.08, Aluminio:3.19, Niquel:17.24, Zinc:3.14, 'Estaño':45.48, Plomo:1.97},
  {fecha:'2026-03-11', Oro:145738.82, Plata:2238.55, Platino:61951.25, Paladio:49410.62, Cobre:13.13, Aluminio:3.21, Niquel:17.19, Zinc:3.1, 'Estaño':45.59, Plomo:1.98},
  {fecha:'2026-03-12', Oro:145166.95, Plata:2204.37, Platino:61393.37, Paladio:49357.0, Cobre:13.21, Aluminio:3.24, Niquel:17.19, Zinc:3.09, 'Estaño':45.55, Plomo:1.99},
  {fecha:'2026-03-13', Oro:145577.64, Plata:2226.63, Platino:61536.47, Paladio:50088.92, Cobre:13.36, Aluminio:3.23, Niquel:17.11, Zinc:3.1, 'Estaño':45.52, Plomo:1.97},
  {fecha:'2026-03-16', Oro:146156.88, Plata:2224.7, Platino:62082.06, Paladio:50180.92, Cobre:13.44, Aluminio:3.22, Niquel:17.19, Zinc:3.07, 'Estaño':45.92, Plomo:1.97},
  {fecha:'2026-03-17', Oro:146785.54, Plata:2226.59, Platino:62192.39, Paladio:50369.59, Cobre:13.38, Aluminio:3.22, Niquel:17.27, Zinc:3.07, 'Estaño':46.24, Plomo:1.97},
  {fecha:'2026-03-18', Oro:147461.09, Plata:2273.16, Platino:61725.25, Paladio:49308.74, Cobre:13.33, Aluminio:3.21, Niquel:17.08, Zinc:3.07, 'Estaño':46.02, Plomo:1.98},
  {fecha:'2026-03-19', Oro:147964.58, Plata:2285.46, Platino:62550.73, Paladio:49193.91, Cobre:13.08, Aluminio:3.24, Niquel:17.05, Zinc:3.08, 'Estaño':45.59, Plomo:1.97},
  {fecha:'2026-03-20', Oro:148140.86, Plata:2271.73, Platino:61480.95, Paladio:49041.19, Cobre:13.19, Aluminio:3.25, Niquel:17.02, Zinc:3.13, 'Estaño':45.94, Plomo:1.99},
  {fecha:'2026-03-23', Oro:149235.28, Plata:2275.97, Platino:61054.32, Paladio:48854.73, Cobre:13.14, Aluminio:3.25, Niquel:16.97, Zinc:3.12, 'Estaño':46.0, Plomo:1.98},
  {fecha:'2026-03-24', Oro:149514.39, Plata:2266.3, Platino:61134.03, Paladio:48868.55, Cobre:13.22, Aluminio:3.23, Niquel:16.82, Zinc:3.13, 'Estaño':46.23, Plomo:1.99},
  {fecha:'2026-03-25', Oro:149766.96, Plata:2240.65, Platino:61214.41, Paladio:49010.21, Cobre:13.35, Aluminio:3.24, Niquel:16.81, Zinc:3.13, 'Estaño':46.27, Plomo:1.98},
  {fecha:'2026-03-26', Oro:149733.27, Plata:2255.1, Platino:61305.72, Paladio:48896.19, Cobre:13.34, Aluminio:3.23, Niquel:16.68, Zinc:3.11, 'Estaño':46.17, Plomo:1.98},
  {fecha:'2026-03-27', Oro:149842.67, Plata:2246.99, Platino:61591.59, Paladio:49117.68, Cobre:13.34, Aluminio:3.24, Niquel:16.81, Zinc:3.12, 'Estaño':46.09, Plomo:1.96},
  {fecha:'2026-03-30', Oro:150129.92, Plata:2255.9, Platino:61656.23, Paladio:49617.26, Cobre:13.18, Aluminio:3.22, Niquel:16.9, Zinc:3.13, 'Estaño':45.99, Plomo:1.97},
  {fecha:'2026-03-31', Oro:149667.62, Plata:2230.43, Platino:61708.14, Paladio:49906.23, Cobre:13.23, Aluminio:3.24, Niquel:17.1, Zinc:3.13, 'Estaño':45.98, Plomo:1.98},
  {fecha:'2026-04-01', Oro:149661, Plata:2237, Platino:61729, Paladio:50235, Cobre:13.23, Aluminio:3.23, Niquel:16.87, Zinc:3.09, 'Estaño':46.2, Plomo:1.97},
  {fecha:'2026-04-02', Oro:149052.14, Plata:2237.5, Platino:62129.31, Paladio:50557.21, Cobre:13.3, Aluminio:3.26, Niquel:16.78, Zinc:3.1, 'Estaño':46.2, Plomo:1.98},
  {fecha:'2026-04-03', Oro:149656.97, Plata:2248.91, Platino:62595.41, Paladio:50765.61, Cobre:13.27, Aluminio:3.25, Niquel:16.72, Zinc:3.11, 'Estaño':46.54, Plomo:1.97},
  {fecha:'2026-04-06', Oro:149539.63, Plata:2230.45, Platino:62532.87, Paladio:50232.27, Cobre:13.13, Aluminio:3.24, Niquel:16.51, Zinc:3.11, 'Estaño':46.43, Plomo:1.97},
  {fecha:'2026-04-07', Oro:151036.98, Plata:2214.26, Platino:61520.65, Paladio:50257.88, Cobre:13.21, Aluminio:3.22, Niquel:16.58, Zinc:3.1, 'Estaño':46.43, Plomo:1.96},
  {fecha:'2026-04-08', Oro:152998.07, Plata:2213.38, Platino:61680.46, Paladio:50073.56, Cobre:13.03, Aluminio:3.25, Niquel:16.46, Zinc:3.11, 'Estaño':46.13, Plomo:1.95},
  {fecha:'2026-04-09', Oro:152773.49, Plata:2253.47, Platino:61844.73, Paladio:50081.95, Cobre:13.05, Aluminio:3.25, Niquel:16.54, Zinc:3.12, 'Estaño':45.77, Plomo:1.96},
  {fecha:'2026-04-10', Oro:152956.64, Plata:2221.77, Platino:61461.2, Paladio:50112.21, Cobre:13.09, Aluminio:3.25, Niquel:16.47, Zinc:3.09, 'Estaño':46.47, Plomo:1.95},
  {fecha:'2026-04-13', Oro:153256.64, Plata:2216.62, Platino:61495.43, Paladio:50782.36, Cobre:13.12, Aluminio:3.27, Niquel:16.49, Zinc:3.1, 'Estaño':46.49, Plomo:1.95},
  {fecha:'2026-04-14', Oro:153371.82, Plata:2226.45, Platino:61168.78, Paladio:50247.05, Cobre:13.35, Aluminio:3.27, Niquel:16.57, Zinc:3.1, 'Estaño':46.5, Plomo:1.94},
  {fecha:'2026-04-15', Oro:153686.96, Plata:2221.76, Platino:61515.68, Paladio:49965.47, Cobre:13.33, Aluminio:3.28, Niquel:16.65, Zinc:3.09, 'Estaño':46.62, Plomo:1.94},
  {fecha:'2026-04-16', Oro:154546.6, Plata:2217.25, Platino:61766.87, Paladio:49804.77, Cobre:13.24, Aluminio:3.28, Niquel:16.76, Zinc:3.1, 'Estaño':46.79, Plomo:1.94},
  {fecha:'2026-04-17', Oro:154001, Plata:2218, Platino:61890, Paladio:50476, Cobre:13.34, Aluminio:3.25, Niquel:16.9, Zinc:3.08, 'Estaño':46.6, Plomo:1.96},
  {fecha:'2026-04-20', Oro:154074.79, Plata:2184.63, Platino:62082.86, Paladio:49982.82, Cobre:13.38, Aluminio:3.26, Niquel:16.83, Zinc:3.08, 'Estaño':46.88, Plomo:1.95},
  {fecha:'2026-04-21', Oro:154449.13, Plata:2196.61, Platino:62377.09, Paladio:49380.34, Cobre:13.37, Aluminio:3.27, Niquel:17.02, Zinc:3.07, 'Estaño':46.73, Plomo:1.97},
];

// ================================================================
// STATE
// ================================================================
let M=[], sel=null, cType='candle', cRange=30, ticks=0, filter='all', src='sim';
let sheetsOK=false, lastSheetData=null, historyData=[...SEED_HISTORY].reverse(), lastUpdateTime=null;
let hoverX=-1, hoverY=-1, hoverActive=false;

// ================================================================
// INIT
// ================================================================
async function init(){
  M = DB.map(d => {
    const p=d.raw*d.fac, mx=d.rawMx*d.fac, mn=d.rawMn*d.fac, v=d.rawV*d.fac;
    return {...d, price:p, prev:p, base:p, high:mx, low:mn, open:p-v, pct:d.pct};
  });
  sel = M[0];
  // Chart data built from history after fetch

  // Populate history mineral selector
  const sel2 = document.getElementById('histMineral');
  M.forEach(m => {
    const opt = document.createElement('option');
    opt.value = m.id;
    opt.textContent = m.sym + ' — ' + m.name;
    sel2.appendChild(opt);
  });
  sel2.onchange = renderHistory;

  document.getElementById('ltx').textContent = 'Cargando datos...';
  await fetchSheet();
  await fetchHistory();

  buildChartArrays();
  updClock(); updInfo(); render(); renderSum(); renderTbl(); updStatus();
  setTimeout(() => document.getElementById('lo').classList.add('h'), 700);

  setInterval(mainTick, 1000);
  setInterval(fetchSheet, SHEET_INTERVAL);
  setInterval(fetchHistory, 120000); // history every 2 min
}

// ================================================================
// TAB SWITCHING
// ================================================================
function switchTab(tab) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('a'));
  document.querySelector(`.tab[data-tab="${tab}"]`).classList.add('a');

  if (tab === 'dashboard') {
    document.getElementById('mainLayout').classList.remove('hidden');
    document.getElementById('histPanel').classList.remove('active');
  } else {
    document.getElementById('mainLayout').classList.add('hidden');
    document.getElementById('histPanel').classList.add('active');
    renderHistory();
  }
}

// ================================================================
// MANUAL UPDATE BUTTON
// ================================================================
async function manualUpdate() {
  const btn = document.getElementById('btnUpdate');
  btn.classList.add('loading');
  try {
    await fetchSheet();
    await fetchHistory();
  } finally {
    btn.classList.remove('loading');
  }
}

// ================================================================
// SMART FETCH — intenta directo, si CORS falla usa proxy
// ================================================================
const CORS_PROXIES = [
  url => 'https://api.allorigins.win/raw?url=' + encodeURIComponent(url),
  url => 'https://corsproxy.io/?' + encodeURIComponent(url),
];

async function smartFetch(url) {
  // Intento 1: directo (funciona en GitHub Pages / servidor)
  try {
    const r = await fetch(url + '&_t=' + Date.now(), {cache:'no-cache'});
    if(r.ok) { const t = await r.text(); if(t.length > 10) return t; }
  } catch(e) {
    console.log('⚠️ Fetch directo falló (CORS), intentando proxy...');
  }
  // Intento 2-3: proxies CORS (para abrir como file://)
  for(const proxy of CORS_PROXIES) {
    try {
      const r = await fetch(proxy(url), {cache:'no-cache'});
      if(r.ok) { const t = await r.text(); if(t.length > 10) { console.log('✅ Proxy CORS funcionó'); return t; } }
    } catch(e) { continue; }
  }
  throw new Error('No se pudo conectar a Google Sheets');
}

// ================================================================
// GOOGLE SHEETS CSV FETCH — CURRENT PRICES
// ================================================================
async function fetchSheet(){
  try{
    const t = await smartFetch(SHEET_URL);
    const parsed = parseCSV(t);
    if(parsed && Object.keys(parsed).length >= 3){
      lastSheetData = parsed;
      sheetsOK = true;
      src = 'sheets';
      lastUpdateTime = new Date();
      M.forEach(m => {
        const names = [m.name, m.name.normalize('NFD').replace(/[\u0300-\u036f]/g,''), m.sym];
        for(const n of names){
          if(parsed[n] && parsed[n] > 0){
            // Guardar el precio anterior ANTES de sobrescribir (para calcular % Var)
            if(m.price && m.price > 0 && Math.abs(m.price - parsed[n]) > 0.0001){
              m.prev = m.price;
            }
            m.base = parsed[n];
            m.price = parsed[n];  // ✅ SIEMPRE tomar el último precio de la hoja Datos
            // Recalcular % variación respecto al precio anterior
            if(m.prev && m.prev > 0){
              m.pct = ((m.price - m.prev) / m.prev) * 100;
            }
            break;
          }
        }
      });

      // ✅ Registrar el precio de HOY en el historial para que quede en el gráfico.
      // Si ya existe un registro para hoy, se actualiza; si no, se crea.
      const today = new Date().toISOString().slice(0,10);
      let todayRow = historyData.find(r => r.fecha === today);
      if(!todayRow){
        todayRow = {fecha: today};
        historyData.unshift(todayRow); // más reciente primero
      }
      const nameMap = {'gold':'Oro','silver':'Plata','plat':'Platino','pall':'Paladio','copper':'Cobre','alum':'Aluminio','nickel':'Niquel','zinc':'Zinc','tin':'Estaño','lead':'Plomo'};
      M.forEach(m => {
        const key = nameMap[m.id];
        if(key && m.price > 0) todayRow[key] = m.price;
      });
      document.getElementById('lastUpd').textContent = 'Última act: ' + lastUpdateTime.toLocaleDateString('es-VE',{day:'2-digit',month:'short'});
      console.log('✅ Datos:', Object.keys(parsed).length, 'minerales', parsed);
      // ✅ Re-renderizar inmediatamente con el precio recién actualizado
      updInfo(); renderSum(); renderTbl(); render();
    }
  } catch(e) {
    console.warn('Sheets fetch:', e);
    if(!sheetsOK) src = 'sim';
  }
  updStatus();
}

// ================================================================
// GOOGLE SHEETS CSV FETCH — HISTORY
// ================================================================
async function fetchHistory(){
  try {
    const t = await smartFetch(HISTORY_URL);
    const parsed = parseHistoryCSV(t);
    if(parsed && parsed.length > 0){
      // ✅ Fusionar con SEED_HISTORY: los datos de Google Sheets tienen prioridad
      // sobre las mismas fechas, y las fechas nuevas se suman al historial.
      const byDate = new Map();
      // Primero agregar el seed (fechas históricas 2025-2026)
      SEED_HISTORY.forEach(row => byDate.set(row.fecha, {...row}));
      // Luego los datos de Sheets sobrescriben por fecha
      parsed.forEach(row => {
        if(row.fecha){
          const existing = byDate.get(row.fecha) || {};
          byDate.set(row.fecha, {...existing, ...row});
        }
      });
      // Ordenar por fecha DESC (más reciente primero, que es lo que espera el resto del código)
      historyData = Array.from(byDate.values()).sort((a,b) => (a.fecha < b.fecha ? 1 : -1));
      console.log('✅ Historial:', historyData.length, 'registros (seed+sheets)');
      if(historyData.length>0) console.log('   Primera fecha:', historyData[historyData.length-1].fecha, '| Última:', historyData[0].fecha);
      buildChartArrays();
      renderHistory();
      render();
    }
  } catch(e) {
    console.warn('History fetch:', e);
    // Si falla, al menos ya tenemos SEED_HISTORY cargado desde el state inicial
    buildChartArrays();
    render();
  }
}

// Normalize any date format to YYYY-MM-DD
function normalizeFecha(s){
  if(!s) return null;
  s=String(s).trim();
  // Already YYYY-MM-DD
  if(/^\d{4}-\d{2}-\d{2}$/.test(s)) return s;
  // YYYY-MM-DD with extra time info
  if(/^\d{4}-\d{2}-\d{2}/.test(s)) return s.slice(0,10);
  // MM/DD/YYYY or M/D/YYYY (US format from Google Sheets)
  const us=/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/.exec(s);
  if(us) return us[3]+'-'+us[1].padStart(2,'0')+'-'+us[2].padStart(2,'0');
  // DD/MM/YYYY
  const eu=/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/.exec(s);
  if(eu) return eu[3]+'-'+eu[2].padStart(2,'0')+'-'+eu[1].padStart(2,'0');
  // Google Sheets serial number (days since 1899-12-30)
  const num=parseFloat(s);
  if(!isNaN(num)&&num>40000&&num<60000){
    const d=new Date((num-25569)*86400000);
    return d.toISOString().slice(0,10);
  }
  // Try Date parse
  const d=new Date(s);
  if(!isNaN(d.getTime())) return d.toISOString().slice(0,10);
  return s;
}

// Format date for chart X axis: "25/03" from "2026-03-25"
function fmtFechaCorta(f){
  if(!f) return '';
  const p=String(f).split('-');
  if(p.length>=3) return p[2]+'/'+p[1];
  return String(f).slice(-5);
}

function parseHistoryCSV(text){
  const lines = text.split('\n').map(l=>l.trim()).filter(l=>l);
  if(lines.length < 2) return [];
  
  const hdr = splitCSVLine(lines[0]).map(h=>h.replace(/"/g,'').trim());
  
  // Detect column positions
  const colFecha = hdr.findIndex(h=>h.toLowerCase().includes('fecha') || h.toLowerCase().includes('date'));
  if(colFecha === -1) return [];
  
  // Map mineral columns
  const mineralCols = {};
  const mineralNames = ['Oro','Plata','Platino','Paladio','Cobre','Aluminio','Níquel','Niquel','Zinc','Estaño','Plomo'];
  
  hdr.forEach((h, idx) => {
    if(idx === colFecha) return;
    const clean = h.normalize('NFD').replace(/[\u0300-\u036f]/g,'').trim();
    for(const mn of mineralNames){
      const mnClean = mn.normalize('NFD').replace(/[\u0300-\u036f]/g,'');
      if(clean.toLowerCase().includes(mnClean.toLowerCase())){
        mineralCols[mn === 'Níquel' ? 'Niquel' : mn] = idx;
        break;
      }
    }
  });
  
  const rows = [];
  for(let i=1; i<lines.length; i++){
    const cols = splitCSVLine(lines[i]);
    if(cols.length < 2) continue;
    
    let fechaRaw = (cols[colFecha]||'').replace(/"/g,'').trim();
    if(!fechaRaw) continue;
    // Normalize date to YYYY-MM-DD format
    const fecha = normalizeFecha(fechaRaw);
    if(!fecha) continue;
    
    const row = { fecha };
    for(const [mineral, colIdx] of Object.entries(mineralCols)){
      const val = parseNum(cols[colIdx]);
      if(!isNaN(val) && val > 0) row[mineral] = val;
    }
    
    if(Object.keys(row).length > 1) rows.push(row);
  }
  
  return rows.reverse(); // most recent first
}

// ================================================================
// RENDER HISTORY TABLE
// ================================================================
function renderHistory(){
  const filter = document.getElementById('histMineral').value;
  const empty = document.getElementById('histEmpty');
  const table = document.getElementById('histTable');
  const thead = document.getElementById('histThead');
  const tbody = document.getElementById('histTbody');
  const subtitle = document.getElementById('histSubtitle');
  
  if(!historyData || historyData.length === 0){
    empty.style.display = 'block';
    table.style.display = 'none';
    subtitle.textContent = 'Sin datos históricos disponibles';
    return;
  }
  
  empty.style.display = 'none';
  table.style.display = 'table';
  
  // Determine which minerals to show
  const allMinerals = ['Oro','Plata','Platino','Paladio','Cobre','Aluminio','Niquel','Zinc','Estaño','Plomo'];
  let minerals;
  
  if(filter === 'all'){
    minerals = allMinerals.filter(m => historyData.some(r => r[m]));
  } else {
    const found = M.find(m=>m.id===filter);
    if(found){
      const name = found.name === 'Níquel' ? 'Niquel' : found.name;
      minerals = [name];
    } else {
      minerals = allMinerals;
    }
  }
  
  subtitle.textContent = historyData.length + ' registros históricos — ' + minerals.length + ' minerales';
  
  // Build header
  let hdrHTML = '<tr><th style="text-align:left">Fecha</th>';
  minerals.forEach(m => {
    const sym = DB.find(d => d.name === m || d.name === 'Níquel' && m === 'Niquel');
    hdrHTML += `<th>${sym ? sym.sym : m}<br><span style="font-size:7px;opacity:.6">USD/kg</span></th>`;
  });
  hdrHTML += '</tr>';
  thead.innerHTML = hdrHTML;
  
  // Build rows
  const today = new Date().toISOString().slice(0,10);
  let bodyHTML = '';
  
  historyData.forEach(row => {
    const isToday = row.fecha && row.fecha.includes(today);
    bodyHTML += `<tr class="${isToday ? 'today' : ''}">`;
    bodyHTML += `<td style="white-space:nowrap">${row.fecha}</td>`;
    
    minerals.forEach(m => {
      const val = row[m];
      if(val != null && !isNaN(val)){
        bodyHTML += `<td>${fp(val)}</td>`;
      } else {
        bodyHTML += `<td style="color:var(--t3)">—</td>`;
      }
    });
    bodyHTML += '</tr>';
  });
  
  tbody.innerHTML = bodyHTML;
}

// ================================================================
// CSV PARSING (shared)
// ================================================================
function parseNum(s){
  if(typeof s==='number') return s; if(!s) return NaN;
  s=s.trim().replace(/"/g,'').replace(/[()]/g,'');
  if(s.includes(',')&&s.includes('.')){
    const lc=s.lastIndexOf(','), ld=s.lastIndexOf('.');
    if(ld>lc) s=s.replace(/,/g,'');
    else s=s.replace(/\./g,'').replace(',','.');
  } else if(s.includes(',')){
    const parts=s.split(',');
    if(parts.length===2&&parts[1].length<=2) s=s.replace(',','.');
    else s=s.replace(/,/g,'');
  }
  return parseFloat(s);
}

function splitCSVLine(line){
  const result=[]; let current='', inQuotes=false;
  for(let i=0;i<line.length;i++){
    const ch=line[i];
    if(ch==='"') inQuotes=!inQuotes;
    else if(ch===','&&!inQuotes){ result.push(current.trim()); current=''; }
    else current+=ch;
  }
  result.push(current.trim());
  return result;
}

function parseCSV(text){
  const lines=text.split('\n').map(l=>l.trim()).filter(l=>l);
  if(lines.length<4) return null;
  let hdrIdx=-1;
  for(let i=0;i<Math.min(lines.length,5);i++){
    const low=lines[i].toLowerCase();
    if(low.includes('mineral')&&(low.includes('usd')||low.includes('mbol')||low.includes('ultimo')||low.includes('ltimo'))){
      hdrIdx=i; break;
    }
  }
  if(hdrIdx===-1) return parseCSV_legacy(text);
  const hdr=splitCSVLine(lines[hdrIdx]).map(h=>h.replace(/"/g,'').trim().toLowerCase());
  const colMineral=hdr.findIndex(h=>h.includes('mineral'));
  const colSym=hdr.findIndex(h=>h.includes('mbol')||h.includes('sym'));
  let colUsdKg=hdr.findIndex(h=>h==='usd/kg'||h==='usd_kg');
  if(colUsdKg===-1) colUsdKg=hdr.findIndex(h=>h.includes('usd/kg')||h.includes('usd_kg'));
  if(colUsdKg===-1) colUsdKg=hdr.findIndex(h=>h.includes('usd')&&!h.includes('max')&&!h.includes('min')&&!h.includes('var')&&!h.includes('original'));
  if(colUsdKg===-1) colUsdKg=5;
  const colRaw=hdr.findIndex(h=>h.includes('ltimo')||h.includes('ultimo')||h.includes('raw'));
  const colFactor=hdr.findIndex(h=>h.includes('factor'));
  const prices={};
  for(let i=hdrIdx+1;i<lines.length;i++){
    const cols=splitCSVLine(lines[i]);
    if(cols.length<3) continue;
    const name=(cols[colMineral>=0?colMineral:0]||'').replace(/"/g,'').trim();
    if(!name||name.toLowerCase().includes('resumen')||name.toLowerCase().includes('total')||name.includes('MINERAL')) continue;
    let usdkg=parseNum(cols[colUsdKg]);
    if((isNaN(usdkg)||usdkg<=0)&&colRaw>=0&&colFactor>=0){
      const raw=parseNum(cols[colRaw]); const fac=parseNum(cols[colFactor]);
      if(!isNaN(raw)&&!isNaN(fac)&&raw>0&&fac>0) usdkg=raw*fac;
    }
    if(!isNaN(usdkg)&&usdkg>0){
      prices[name]=usdkg;
      const norm=name.normalize('NFD').replace(/[\u0300-\u036f]/g,'');
      if(norm!==name) prices[norm]=usdkg;
      if(colSym>=0){
        const sym=(cols[colSym]||'').replace(/"/g,'').trim();
        if(sym) prices[sym]=usdkg;
      }
    }
  }
  return Object.keys(prices).length>0?prices:null;
}

function parseCSV_legacy(text){
  const lines=text.split('\n').map(l=>l.trim()).filter(l=>l);
  if(lines.length<2) return null;
  const hdr=lines[0].split(',').map(h=>h.replace(/"/g,'').trim());
  let best=null, bestYear=0;
  for(let i=lines.length-1;i>=1;i--){
    const cols=lines[i].split(',').map(c=>c.replace(/"/g,'').trim());
    const yr=parseInt(cols[0]);
    if(!isNaN(yr)&&yr>1900&&yr>bestYear){bestYear=yr;best=cols;break}
  }
  if(!best) return null;
  const prices={};
  const nameMap={'oro':'Oro','plata':'Plata','cobre':'Cobre','aluminio':'Aluminio','niquel':'Niquel','zinc':'Zinc','estano':'Estaño','plomo':'Plomo','platino':'Platino','paladio':'Paladio'};
  for(let j=1;j<hdr.length;j++){
    const h=hdr[j].toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
    for(const[k,v]of Object.entries(nameMap)){if(h.includes(k)){if(j<best.length){const val=parseNum(best[j]);if(!isNaN(val)&&val>0)prices[v]=val;}break}}
  }
  return prices;
}

// ================================================================
// STATUS UI
// ================================================================
function updStatus(){
  const el=document.getElementById('sts'), tx=document.getElementById('stx'),
        bg=document.getElementById('bdg'), ss=document.getElementById('sS');
  el.className='sts M';
  if(src==='sheets'){
    el.classList.add('ok'); tx.textContent='CONECTADO';
    bg.className='badge ok M'; bg.textContent='🟢 Datos Reales';
    ss.textContent='Conectado'; ss.style.color='var(--grn)';
  } else {
    el.classList.add('sim'); tx.textContent='SIMULADO';
    bg.className='badge sim M'; bg.textContent='🟡 Simulado';
    ss.textContent='Datos Simulados'; ss.style.color='var(--gold)';
  }
}

// ================================================================
// CHART DATA FROM HISTORY (Google Sheets real data)
// ================================================================
// Map mineral name to id for chart lookup
const nameToId={'Oro':'gold','Plata':'silver','Platino':'plat','Paladio':'pall','Cobre':'copper','Aluminio':'alum','Niquel':'nickel','Níquel':'nickel','Zinc':'zinc','Estaño':'tin','Plomo':'lead'};
const idToName={'gold':'Oro','silver':'Plata','plat':'Platino','pall':'Paladio','copper':'Cobre','alum':'Aluminio','nickel':'Niquel','zinc':'Zinc','tin':'Estaño','lead':'Plomo'};

function getChartData(mineralId){
  const name=idToName[mineralId];
  if(!name||!historyData||historyData.length===0) return [];
  // historyData is newest-first from parseHistoryCSV, we need oldest-first for chart
  const sorted=[...historyData].reverse();
  const pts=[];
  sorted.forEach(row=>{
    const v=row[name];
    if(v&&v>0) pts.push({fecha:row.fecha, v:v});
  });
  // cRange=0 means show all, otherwise show last N days
  if(cRange>0&&pts.length>cRange) return pts.slice(-cRange);
  return pts;
}

function buildChartArrays(){
  M.forEach(m=>{
    const pts=getChartData(m.id);
    if(pts.length>0){
      // ✅ Solo usar el precio del historial como fallback si la hoja Datos NO está conectada
      // Si sheetsOK, el precio actual ya viene de la hoja "Datos" (último precio real del día)
      if(!sheetsOK){
        m.price=pts[pts.length-1].v;
        m.prev=pts.length>1?pts[pts.length-2].v:m.price;
        m.pct=m.prev>0?((m.price-m.prev)/m.prev)*100:0;
      } else {
        // Sheets OK: conservar m.price de la hoja Datos, pero usar historial para prev/pct si no hay
        if(!m.prev || m.prev === m.price){
          m.prev = pts.length>1 ? pts[pts.length-2].v : (pts[pts.length-1].v || m.price);
          if(m.prev && m.prev > 0 && m.prev !== m.price){
            m.pct = ((m.price - m.prev) / m.prev) * 100;
          }
        }
      }
      // High/Low SÍ vienen siempre del historial
      m.high=Math.max(...pts.map(p=>p.v));
      m.low=Math.min(...pts.map(p=>p.v));
    }
  });
}

// ================================================================
// CHART — renders real data from Google Sheets history
// ================================================================
function render(){
  const cv=document.getElementById('mc'),ct=cv.parentElement,dpr=devicePixelRatio||1,rc=ct.getBoundingClientRect();
  if(rc.width<10||rc.height<10)return;
  cv.width=rc.width*dpr;cv.height=rc.height*dpr;cv.style.width=rc.width+'px';cv.style.height=rc.height+'px';
  const ctx=cv.getContext('2d');ctx.scale(dpr,dpr);const W=rc.width,H=rc.height;
  const cs=getComputedStyle(document.body),C={g:cs.getPropertyValue('--grid').trim(),m:cs.getPropertyValue('--t3').trim(),bu:cs.getPropertyValue('--bull').trim(),bb:cs.getPropertyValue('--bullB').trim(),be:cs.getPropertyValue('--bear').trim(),beb:cs.getPropertyValue('--bearB').trim(),bl:cs.getPropertyValue('--blue').trim(),gn:cs.getPropertyValue('--grn').trim(),rd:cs.getPropertyValue('--red').trim(),bg:cs.getPropertyValue('--chart').trim()};
  ctx.fillStyle=C.bg;ctx.fillRect(0,0,W,H);if(!sel)return;
  const pts=getChartData(sel.id);
  if(pts.length<2){ctx.fillStyle=C.m;ctx.font='12px DM Sans';ctx.textAlign='center';ctx.fillText('Sin datos históricos suficientes',W/2,H/2);return;}
  cType==='candle'?drawCandles(ctx,W,H,pts,C):drawLine(ctx,W,H,pts,C);
}
function drawCandles(x,W,H,pts,C){
  const p={t:16,r:80,b:28,l:8},cw=W-p.l-p.r,ch=H-p.t-p.b;
  // Build candle data: each day = one candle, open=prev close, close=today price
  // ✅ High/Low deterministas (sin Math.random) — basados en el spread real entre open y close
  const candles=pts.map((pt,i)=>{
    const prev=i>0?pts[i-1].v:pt.v;
    const o=prev,cl=pt.v;
    const spread=Math.abs(cl-o)*0.3||pt.v*0.002;
    const h=Math.max(o,cl)+spread*0.5;
    const l=Math.min(o,cl)-spread*0.5;
    return {fecha:pt.fecha,o,h,l,c:cl};
  });
  let mn=1/0,mx=-1/0;candles.forEach(c=>{mn=Math.min(mn,c.l);mx=Math.max(mx,c.h)});
  const rng=mx-mn||1;mn-=rng*.06;mx+=rng*.06;const tot=mx-mn;
  const yS=v=>p.t+ch-((v-mn)/tot)*ch,gap=cw/candles.length,bw=Math.max(2,Math.min(gap*.65,20));
  // Grid + Y labels
  x.strokeStyle=C.g;x.lineWidth=.5;for(let i=0;i<=5;i++){const y=p.t+(ch/5)*i;x.beginPath();x.moveTo(p.l,y);x.lineTo(W-p.r,y);x.stroke();x.fillStyle=C.m;x.font='8px JetBrains Mono';x.textAlign='left';x.fillText(fp(mx-(tot/5)*i),W-p.r+4,y+3)}
  // Candles
  candles.forEach((c,i)=>{const cx=p.l+i*gap+gap/2,bl=c.c>=c.o,tp=yS(Math.max(c.o,c.c)),bt=yS(Math.min(c.o,c.c)),bH=Math.max(1,bt-tp);x.strokeStyle=bl?C.bu:C.be;x.lineWidth=1;x.beginPath();x.moveTo(cx,yS(c.h));x.lineTo(cx,yS(c.l));x.stroke();x.fillStyle=bl?C.bu:C.be;x.globalAlpha=.85;x.fillRect(cx-bw/2,tp,bw,bH);x.globalAlpha=1;x.strokeStyle=bl?C.bb:C.beb;x.lineWidth=.5;x.strokeRect(cx-bw/2,tp,bw,bH)});
  // Last price line
  const lc=candles[candles.length-1].c,yL=yS(lc);x.setLineDash([3,2]);x.strokeStyle=C.bl+'88';x.lineWidth=1;x.beginPath();x.moveTo(p.l,yL);x.lineTo(W-p.r,yL);x.stroke();x.setLineDash([]);
  x.fillStyle=C.bl;x.fillRect(W-p.r,yL-7,74,14);x.fillStyle='#fff';x.font='bold 8px JetBrains Mono';x.textAlign='left';x.fillText(fp(lc),W-p.r+3,yL+3);
  // X labels — real dates from Sheets
  x.fillStyle=C.m;x.font='7px JetBrains Mono';x.textAlign='center';
  const st=Math.max(1,Math.floor(candles.length/7));
  for(let i=0;i<candles.length;i+=st){
    x.fillText(fmtFechaCorta(candles[i].fecha),p.l+i*gap+gap/2,H-8);
  }
  // Crosshair
  if(hoverActive&&hoverX>=p.l&&hoverX<=W-p.r&&hoverY>=p.t&&hoverY<=p.t+ch){
    x.strokeStyle=C.m+'66';x.lineWidth=.5;x.setLineDash([3,3]);
    x.beginPath();x.moveTo(hoverX,p.t);x.lineTo(hoverX,p.t+ch);x.stroke();
    x.beginPath();x.moveTo(p.l,hoverY);x.lineTo(W-p.r,hoverY);x.stroke();x.setLineDash([]);
    const priceAtY=mn+((p.t+ch-hoverY)/ch)*tot;
    x.fillStyle=C.bl;x.fillRect(W-p.r,hoverY-7,74,14);
    x.fillStyle='#fff';x.font='bold 8px JetBrains Mono';x.textAlign='left';x.fillText(fp(priceAtY),W-p.r+3,hoverY+3);
    const ci=Math.floor((hoverX-p.l)/gap);
    if(ci>=0&&ci<candles.length){
      const tag=fp(candles[ci].c);const tw2=tag.length*5.5+12;const tx=Math.min(hoverX+10,W-p.r-tw2);
      x.fillStyle=C.bg;x.globalAlpha=.9;x.fillRect(tx,hoverY-22,tw2,16);x.globalAlpha=1;
      x.strokeStyle=C.bl+'55';x.lineWidth=.5;x.strokeRect(tx,hoverY-22,tw2,16);
      x.fillStyle='#fff';x.font='bold 9px JetBrains Mono';x.textAlign='left';x.fillText(tag,tx+6,hoverY-11);
    }
  }
}

function drawLine(x,W,H,pts,C){
  const p={t:16,r:80,b:28,l:8},cw=W-p.l-p.r,ch=H-p.t-p.b;
  let mn=1/0,mx=-1/0;pts.forEach(pt=>{mn=Math.min(mn,pt.v);mx=Math.max(mx,pt.v)});
  const rng=mx-mn||1;mn-=rng*.06;mx+=rng*.06;const tot=mx-mn;
  const xS=i=>p.l+(i/(pts.length-1))*cw, yS=v=>p.t+ch-((v-mn)/tot)*ch;
  // Grid
  x.strokeStyle=C.g;x.lineWidth=.5;for(let i=0;i<=5;i++){const y=p.t+(ch/5)*i;x.beginPath();x.moveTo(p.l,y);x.lineTo(W-p.r,y);x.stroke();x.fillStyle=C.m;x.font='8px JetBrains Mono';x.textAlign='left';x.fillText(fp(mx-(tot/5)*i),W-p.r+4,y+3)}
  // Area + Line
  const up=pts[pts.length-1].v>=pts[0].v, lc=up?C.gn:C.rd;
  const gr=x.createLinearGradient(0,p.t,0,p.t+ch);gr.addColorStop(0,lc+'22');gr.addColorStop(1,lc+'00');
  x.beginPath();x.moveTo(xS(0),yS(pts[0].v));pts.forEach((pt,i)=>x.lineTo(xS(i),yS(pt.v)));x.lineTo(xS(pts.length-1),p.t+ch);x.lineTo(xS(0),p.t+ch);x.closePath();x.fillStyle=gr;x.fill();
  x.beginPath();x.moveTo(xS(0),yS(pts[0].v));pts.forEach((pt,i)=>x.lineTo(xS(i),yS(pt.v)));x.strokeStyle=lc+'44';x.lineWidth=4;x.stroke();
  x.beginPath();x.moveTo(xS(0),yS(pts[0].v));pts.forEach((pt,i)=>x.lineTo(xS(i),yS(pt.v)));x.strokeStyle=lc;x.lineWidth=1.5;x.stroke();
  // Last price
  const lv=pts[pts.length-1].v,yL=yS(lv);x.setLineDash([3,2]);x.strokeStyle=C.bl+'88';x.lineWidth=1;x.beginPath();x.moveTo(p.l,yL);x.lineTo(W-p.r,yL);x.stroke();x.setLineDash([]);
  x.fillStyle=C.bl;x.fillRect(W-p.r,yL-7,74,14);x.fillStyle='#fff';x.font='bold 8px JetBrains Mono';x.textAlign='left';x.fillText(fp(lv),W-p.r+3,yL+3);
  x.beginPath();x.arc(xS(pts.length-1),yL,3,0,Math.PI*2);x.fillStyle=lc;x.fill();
  // X labels — real dates
  x.fillStyle=C.m;x.font='7px JetBrains Mono';x.textAlign='center';
  const st=Math.max(1,Math.floor(pts.length/7));
  for(let i=0;i<pts.length;i+=st){
    x.fillText(fmtFechaCorta(pts[i].fecha),xS(i),H-8);
  }
  // Crosshair
  if(hoverActive&&hoverX>=p.l&&hoverX<=W-p.r&&hoverY>=p.t&&hoverY<=p.t+ch){
    x.strokeStyle=C.m+'66';x.lineWidth=.5;x.setLineDash([3,3]);
    x.beginPath();x.moveTo(hoverX,p.t);x.lineTo(hoverX,p.t+ch);x.stroke();
    x.beginPath();x.moveTo(p.l,hoverY);x.lineTo(W-p.r,hoverY);x.stroke();x.setLineDash([]);
    const priceAtY=mn+((p.t+ch-hoverY)/ch)*tot;
    x.fillStyle=C.bl;x.fillRect(W-p.r,hoverY-7,74,14);
    x.fillStyle='#fff';x.font='bold 8px JetBrains Mono';x.textAlign='left';x.fillText(fp(priceAtY),W-p.r+3,hoverY+3);
    const ci=Math.round(((hoverX-p.l)/cw)*(pts.length-1));
    if(ci>=0&&ci<pts.length){
      const pv=pts[ci].v,py=yS(pv);
      x.beginPath();x.arc(hoverX,py,4,0,Math.PI*2);x.fillStyle=lc;x.fill();
      x.beginPath();x.arc(hoverX,py,2,0,Math.PI*2);x.fillStyle='#fff';x.fill();
      const tag=fp(pv);const tw2=tag.length*5.5+12;const tx=Math.min(hoverX+10,W-p.r-tw2);
      x.fillStyle=C.bg;x.globalAlpha=.9;x.fillRect(tx,py-22,tw2,16);x.globalAlpha=1;
      x.strokeStyle=C.bl+'55';x.lineWidth=.5;x.strokeRect(tx,py-22,tw2,16);
      x.fillStyle='#fff';x.font='bold 9px JetBrains Mono';x.textAlign='left';x.fillText(tag,tx+6,py-11);
    }
  }
}

// ================================================================
// RENDERS
// ================================================================
function gf(){return filter==='all'?M:M.filter(m=>m.cat===filter)}

window.selM = id => { sel=M.find(m=>m.id===id); updInfo(); render(); renderSum(); renderTbl(); };

function updClock(){
  const n=new Date();
  document.getElementById('clk').textContent=n.toLocaleDateString('es-VE',{day:'2-digit',month:'short',year:'numeric'});
}

function mainTick(){
  ticks++;
  document.getElementById('cnt').textContent='Ticks: '+ticks.toLocaleString('es-VE');
  updClock(); updInfo(); renderSum(); renderTbl();
}

function renderSum(){
  document.getElementById('sbar').innerHTML=gf().map(m=>{
    const d=m.pct>=0?'up':'dn', a=m.id===sel.id?'a':'';
    return`<div class="si ${a}" onclick="selM('${m.id}')"><div class="sn M">${m.sym} ${m.name}</div><div class="sp M">${fp(m.price)}</div><div class="sc M ${d}">${fpct(m.pct)}</div></div>`;
  }).join('');
}

function renderTbl(){
  const list=gf();
  document.getElementById('mcnt').textContent=list.length;
  document.getElementById('tb').innerHTML=list.map(m=>{
    const d=m.pct>=0?'up':'dn', a=m.id===sel.id?'a':'', fl=Math.abs(m.price-m.prev)>m.base*.0001?'pf':'';
    return`<tr class="${a}" onclick="selM('${m.id}')"><td><div class="mc"><div class="md" style="background:${m.color}"></div><div><span class="ms">${m.sym}</span><span class="mf">${m.name}</span></div></div></td><td class="${fl}">${fp(m.price)}</td><td><span class="cb ${d}">${fpct(m.pct)}</span></td><td style="font-size:8px;color:var(--t3)">${m.ex}</td></tr>`;
  }).join('');
}

function updInfo(){
  if(!sel) return;
  const m=sel;
  document.getElementById('cic').textContent=m.sym;
  document.getElementById('cic').style.cssText=`background:${m.color}18;color:${m.color};border:1px solid ${m.color}33;width:34px;height:34px;border-radius:7px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;font-family:'JetBrains Mono',monospace`;
  document.getElementById('cnm').textContent=m.name;
  document.getElementById('cun').textContent=`USD/kg — ${m.ex} | ${m.rawU} × ${fmtES(m.fac,2)}`;
  document.getElementById('cpx').textContent=fp(m.price);
  document.getElementById('cpx').style.color=m.pct>=0?'var(--grn)':'var(--red)';
  const ce=document.getElementById('ccx');
  ce.textContent=fpct(m.pct);
  ce.style.color=m.pct>=0?'var(--grn)':'var(--red)';
  document.getElementById('sH').textContent=fp(m.high);
  document.getElementById('sL').textContent=fp(m.low);
  const sv=document.getElementById('sV');sv.textContent=fpct(m.pct);sv.style.color=m.pct>=0?'var(--grn)':'var(--red)';
  const sp=document.getElementById('sP');sp.textContent=fp(m.prev);sp.style.color='var(--t1)';
}

// ================================================================
// EVENTS
// ================================================================
document.getElementById('thm').onclick=()=>{
  const b=document.body,c=b.getAttribute('data-theme'),n=c==='dark'?'light':'dark';
  b.setAttribute('data-theme',n);
  document.getElementById('ti').textContent=n==='dark'?'🌙':'☀️';
  document.getElementById('tl').textContent=n==='dark'?'Oscuro':'Claro';
  setTimeout(render,50);
  try{localStorage.setItem('mb-t',n)}catch(e){}
};
try{if(localStorage.getItem('mb-t')==='light'){document.body.setAttribute('data-theme','light');document.getElementById('ti').textContent='☀️';document.getElementById('tl').textContent='Claro'}}catch(e){}

document.querySelectorAll('.btn[data-f]').forEach(b=>b.onclick=function(){
  document.querySelectorAll('.btn[data-f]').forEach(x=>x.classList.remove('a'));
  this.classList.add('a'); filter=this.dataset.f; renderSum(); renderTbl();
});
document.querySelectorAll('.ccb[data-r]').forEach(b=>b.onclick=function(){
  document.querySelectorAll('.ccb').forEach(x=>x.classList.remove('a'));
  this.classList.add('a'); cRange=parseInt(this.dataset.r); render();
});

document.getElementById('tct').onclick=()=>{cType='candle';document.getElementById('tct').classList.add('a');document.getElementById('tln').classList.remove('a');render()};
document.getElementById('tln').onclick=()=>{cType='line';document.getElementById('tln').classList.add('a');document.getElementById('tct').classList.remove('a');render()};
window.onresize=render;

// Crosshair hover events
const mcv=document.getElementById('mc');
mcv.addEventListener('mousemove',e=>{
  const r=mcv.getBoundingClientRect();
  hoverX=e.clientX-r.left;hoverY=e.clientY-r.top;hoverActive=true;render();
});
mcv.addEventListener('mouseleave',()=>{hoverActive=false;render()});
mcv.addEventListener('touchmove',e=>{
  e.preventDefault();const t=e.touches[0],r=mcv.getBoundingClientRect();
  hoverX=t.clientX-r.left;hoverY=t.clientY-r.top;hoverActive=true;render();
},{passive:false});
mcv.addEventListener('touchend',()=>{hoverActive=false;render()});
mcv.style.cursor='crosshair';

init();
</script>
</body>
</html>

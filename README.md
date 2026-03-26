# ULD-Planner
For PMC planner
<!DOCTYPE html>

<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ULD 3D Cargo Planner</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Barlow:wght@300;400;600;700&display=swap');

:root {
–bg: #0a0c10;
–panel: #10141c;
–border: #1e2840;
–accent: #00d4ff;
–accent2: #ff6b35;
–accent3: #7fff00;
–warn: #ffcc00;
–text: #c8d8e8;
–dim: #4a5a6a;
–grid: #141824;
}

- { margin: 0; padding: 0; box-sizing: border-box; }

body {
background: var(–bg);
color: var(–text);
font-family: ‘Barlow’, sans-serif;
min-height: 100vh;
overflow-x: hidden;
}

header {
background: linear-gradient(90deg, var(–panel), #0d1220);
border-bottom: 1px solid var(–border);
padding: 14px 24px;
display: flex;
align-items: center;
gap: 16px;
position: sticky;
top: 0;
z-index: 100;
}

.logo-mark {
width: 36px; height: 36px;
border: 2px solid var(–accent);
display: grid;
grid-template-columns: 1fr 1fr;
gap: 2px;
padding: 4px;
transform: rotate(10deg);
flex-shrink: 0;
}
.logo-mark span { background: var(–accent); opacity: 0.6; }
.logo-mark span:first-child { opacity: 1; }

header h1 {
font-family: ‘Share Tech Mono’, monospace;
font-size: 1.2rem;
color: var(–accent);
letter-spacing: 2px;
}
header .sub {
font-size: 0.7rem;
color: var(–dim);
letter-spacing: 3px;
text-transform: uppercase;
margin-top: 2px;
}

.header-right {
margin-left: auto;
display: flex;
gap: 8px;
align-items: center;
}

.uld-selector {
background: var(–grid);
border: 1px solid var(–border);
color: var(–text);
padding: 6px 12px;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.8rem;
cursor: pointer;
outline: none;
}
.uld-selector:focus { border-color: var(–accent); }

.layout {
display: grid;
grid-template-columns: 285px 1fr 265px;
height: calc(100vh - 65px);
}

.panel {
background: var(–panel);
border-right: 1px solid var(–border);
overflow-y: auto;
}
.panel:last-child { border-right: none; border-left: 1px solid var(–border); }

.panel-header {
padding: 12px 16px;
border-bottom: 1px solid var(–border);
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.75rem;
color: var(–accent);
letter-spacing: 2px;
text-transform: uppercase;
background: var(–grid);
display: flex;
align-items: center;
gap: 8px;
}
.panel-header::before {
content: ‘’;
width: 8px; height: 8px;
background: var(–accent);
display: block;
clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
flex-shrink: 0;
}

.form-section {
padding: 14px 16px;
border-bottom: 1px solid var(–border);
}

.form-label {
font-size: 0.68rem;
color: var(–dim);
letter-spacing: 2px;
text-transform: uppercase;
margin-bottom: 5px;
font-family: ‘Share Tech Mono’, monospace;
}

.dim-inputs {
display: grid;
grid-template-columns: 1fr 1fr 1fr;
gap: 5px;
margin-bottom: 8px;
}
.dim-inputs input, .field-input {
background: var(–grid);
border: 1px solid var(–border);
color: var(–text);
padding: 7px 6px;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.85rem;
text-align: center;
outline: none;
width: 100%;
transition: border-color 0.2s;
}
.dim-inputs input:focus, .field-input:focus { border-color: var(–accent); }

.dim-labels {
display: grid;
grid-template-columns: 1fr 1fr 1fr;
gap: 5px;
margin-bottom: 6px;
}
.dim-labels span {
text-align: center;
font-size: 0.65rem;
color: var(–dim);
font-family: ‘Share Tech Mono’, monospace;
}

.item-name-input {
background: var(–grid);
border: 1px solid var(–border);
color: var(–text);
padding: 7px 10px;
font-size: 0.85rem;
outline: none;
width: 100%;
margin-bottom: 8px;
transition: border-color 0.2s;
}
.item-name-input:focus { border-color: var(–accent); }

.two-col {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 8px;
margin-bottom: 10px;
}
.field-wrap { display: flex; flex-direction: column; gap: 4px; }

.color-row {
display: flex;
gap: 8px;
align-items: center;
margin-bottom: 12px;
}
.color-row input[type=color] {
width: 32px; height: 32px;
border: 1px solid var(–border);
background: none;
cursor: pointer;
padding: 2px;
}
.color-row span { font-size: 0.75rem; color: var(–dim); }

.btn {
display: block;
width: 100%;
padding: 9px;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.8rem;
letter-spacing: 2px;
text-transform: uppercase;
cursor: pointer;
transition: all 0.2s;
border: none;
outline: none;
}
.btn-primary { background: var(–accent); color: var(–bg); font-weight: 700; }
.btn-primary:hover { background: #33ddff; }
.btn-danger { background: transparent; color: #ff4444; border: 1px solid #ff4444; margin-top: 6px; }
.btn-danger:hover { background: #ff444422; }
.btn-pack { background: var(–accent3); color: var(–bg); font-weight: 700; font-size: 0.85rem; }
.btn-pack:hover { background: #aaff00; }

.item-list { padding: 8px; }

.item-card {
background: var(–grid);
border: 1px solid var(–border);
border-left: 3px solid var(–accent);
padding: 9px 10px;
margin-bottom: 5px;
display: flex;
align-items: center;
gap: 8px;
transition: border-color 0.2s, background 0.2s;
}
.item-card:hover { border-color: var(–accent); background: #14192a; }

.item-color-dot { width: 12px; height: 12px; border-radius: 2px; flex-shrink: 0; }

.item-info { flex: 1; min-width: 0; }
.item-info .item-name-text {
font-size: 0.82rem;
color: var(–text);
font-weight: 600;
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
.item-info .item-dims {
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.65rem;
color: var(–dim);
margin-top: 2px;
}
.item-info .item-wt {
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.65rem;
color: var(–accent2);
margin-top: 1px;
}

.item-qty-badge {
background: var(–border);
color: var(–dim);
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.72rem;
padding: 2px 7px;
border-radius: 2px;
flex-shrink: 0;
}

.item-del-btn {
background: none;
border: none;
color: var(–dim);
cursor: pointer;
font-size: 1rem;
padding: 2px 4px;
transition: color 0.2s;
}
.item-del-btn:hover { color: #ff4444; }

/* CANVAS */
.canvas-area {
background: var(–bg);
position: relative;
overflow: hidden;
display: flex;
flex-direction: column;
}

.canvas-toolbar {
padding: 8px 16px;
background: var(–panel);
border-bottom: 1px solid var(–border);
display: flex;
align-items: center;
gap: 10px;
flex-wrap: wrap;
}

.view-btn {
background: var(–grid);
border: 1px solid var(–border);
color: var(–dim);
padding: 5px 12px;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.72rem;
cursor: pointer;
letter-spacing: 1px;
transition: all 0.2s;
}
.view-btn:hover, .view-btn.active {
background: var(–accent);
color: var(–bg);
border-color: var(–accent);
}

.toolbar-info {
margin-left: auto;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.72rem;
color: var(–dim);
}
.toolbar-info span { color: var(–accent); margin-left: 4px; }

canvas { flex: 1; cursor: grab; display: block; }
canvas:active { cursor: grabbing; }

.empty-state {
position: absolute;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
gap: 16px;
pointer-events: none;
}
.empty-icon {
width: 80px; height: 80px;
border: 2px dashed var(–border);
display: flex;
align-items: center;
justify-content: center;
font-size: 2rem;
opacity: 0.4;
animation: pulse 2s infinite;
}
@keyframes pulse { 0%,100%{opacity:0.3} 50%{opacity:0.6} }
.empty-text {
font-size: 0.82rem;
color: var(–dim);
letter-spacing: 2px;
text-transform: uppercase;
font-family: ‘Share Tech Mono’, monospace;
text-align: center;
opacity: 0.6;
}

/* STATS */
.stats-section {
padding: 14px 16px;
border-bottom: 1px solid var(–border);
}
.stat-row {
display: flex;
justify-content: space-between;
align-items: baseline;
margin-bottom: 10px;
}
.stat-label { font-size: 0.7rem; color: var(–dim); letter-spacing: 1px; text-transform: uppercase; }
.stat-value { font-family: ‘Share Tech Mono’, monospace; font-size: 0.95rem; color: var(–accent); }
.stat-value.good { color: var(–accent3); }
.stat-value.warn { color: var(–accent2); }

.util-bar-wrap { margin-bottom: 12px; }
.util-bar-bg {
height: 6px;
background: var(–grid);
border: 1px solid var(–border);
margin-top: 6px;
overflow: hidden;
}
.util-bar-fill {
height: 100%;
background: linear-gradient(90deg, var(–accent), var(–accent3));
transition: width 0.6s cubic-bezier(0.4,0,0.2,1);
width: 0%;
}

/* Weight distribution bar */
.weight-dist-wrap { margin-bottom: 10px; }
.weight-dist-bar {
height: 20px;
display: flex;
margin-top: 6px;
border: 1px solid var(–border);
overflow: hidden;
min-width: 1px;
}
.wdb-bottom { background: #ff6b35cc; transition: flex 0.5s; }
.wdb-mid    { background: #ffcc0099; transition: flex 0.5s; }
.wdb-top    { background: #7fff0066; transition: flex 0.5s; }

.wt-legend {
display: flex;
gap: 10px;
margin-top: 5px;
flex-wrap: wrap;
}
.wt-legend-item {
display: flex;
align-items: center;
gap: 4px;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.62rem;
color: var(–dim);
}
.wt-dot { width: 8px; height: 8px; border-radius: 1px; }

/* Violation badge */
.violation-badge {
background: #ff444418;
border: 1px solid #ff4444;
color: #ff8888;
font-family: ‘Share Tech Mono’, monospace;
font-size: 0.68rem;
padding: 6px 10px;
margin: 8px 16px;
display: none;
letter-spacing: 1px;
}
.violation-badge.show { display: block; }

.packed-list { padding: 8px; }
.packed-item {
display: flex;
align-items: center;
gap: 8px;
padding: 7px 10px;
background: var(–grid);
border: 1px solid var(–border);
margin-bottom: 4px;
font-size: 0.75rem;
}
.packed-item .p-dot { width: 10px; height: 10px; border-radius: 1px; flex-shrink: 0; }
.packed-item .p-name { flex: 1; color: var(–text); }
.packed-item .p-wt { font-family: ‘Share Tech Mono’, monospace; color: var(–accent2); font-size: 0.65rem; margin-right: 4px; }
.packed-item .p-count { font-family: ‘Share Tech Mono’, monospace; color: var(–dim); font-size: 0.68rem; }

.uld-info {
padding: 10px 16px;
border-bottom: 1px solid var(–border);
background: var(–grid);
}
.uld-info .uld-label { font-size: 0.62rem; color: var(–dim); letter-spacing: 2px; t

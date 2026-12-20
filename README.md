[index.html](https://github.com/user-attachments/files/36624473/index.html)
# ailtonfilho00-ops.github.io
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PlantãoUTI</title>
<meta name="claude:search" content="Aplicativo de passagem de plantão para UTI que funciona no aparelho, sem servidor. O usuário cadastra leitos e preenche abas de identificação, dispositivos, infusões com cálculo de dose, analgesia, ventilação e gasometria, infecção, nutrição em kcal e proteína por kg, laboratório, escalas e metas. Fotos ou PDFs de exames são transcritos para uma tabela com gráfico evolutivo, e tudo vira um documento final de passagem de plantão. Visual em verde-azulado com abas em pílula, parecido com um prontuário eletrônico.">
<meta name="theme-color" content="#1f6b70">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icons/icon-192.png">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<style>
:root{color-scheme:light;--bg:#edf2f2;--card:#fff;--ink:#132729;--mute:#56696b;--line:#d3dfdf;--field:#fff;--teal:#1f6b70;--teal-d:#16555a;--teal-s:#e2f0ef;--bar:#1f6b70;--on:#fff;--red:#c9362f;--red-s:#fde9e7;--green:#23864a;--orange:#d9820d;--blue:#2556b0;--blue-s:#e6eefc;--series:#1f6b70;--shadow:0 1px 2px rgba(10,40,42,.06),0 6px 20px rgba(10,40,42,.06)}
@media (prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0c1516;--card:#142122;--ink:#e1eded;--mute:#94a9ab;--line:#2a3d3e;--field:#0f1b1c;--teal:#5ab9be;--teal-d:#86d3d6;--teal-s:#17302f;--bar:#15474b;--on:#04201f;--red:#ff7f76;--red-s:#3a1917;--green:#57c97f;--orange:#f2ad4c;--blue:#86abff;--blue-s:#182640;--series:#5ab9be;--shadow:none}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0c1516;--card:#142122;--ink:#e1eded;--mute:#94a9ab;--line:#2a3d3e;--field:#0f1b1c;--teal:#5ab9be;--teal-d:#86d3d6;--teal-s:#17302f;--bar:#15474b;--on:#04201f;--red:#ff7f76;--red-s:#3a1917;--green:#57c97f;--orange:#f2ad4c;--blue:#86abff;--blue-s:#182640;--series:#5ab9be;--shadow:none}
*{box-sizing:border-box;min-width:0}
html{-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;overflow-x:clip}
button,input,select,textarea{font:inherit;color:inherit}
h1,h2,h3,h4,h5{margin:0;line-height:1.2}
.ic{width:20px;height:20px;flex:none;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.vh{position:absolute;width:1px;height:1px;opacity:0;overflow:hidden;clip:rect(0 0 0 0)}
:focus-visible{outline:3px solid var(--teal);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="i-plus" viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></symbol>
  <symbol id="i-trash" viewBox="0 0 24 24"><path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13M10 11v6M14 11v6"/></symbol>
  <symbol id="i-check" viewBox="0 0 24 24"><path d="M5 12.5l4.5 4.5L19 7.5"/></symbol>
  <symbol id="i-circle" viewBox="0 0 24 24"><circle cx="12" cy="12" r="7.5"/></symbol>
  <symbol id="i-camera" viewBox="0 0 24 24"><path d="M4 8h3l2-3h6l2 3h3v11H4z"/><circle cx="12" cy="13" r="3.5"/></symbol>
  <symbol id="i-image" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="16" rx="2"/><circle cx="9" cy="10" r="2"/><path d="M21 16l-5-5-9 9"/></symbol>
  <symbol id="i-file" viewBox="0 0 24 24"><path d="M14 3H6v18h12V7z"/><path d="M14 3v4h4M9 12h6M9 16h6"/></symbol>
  <symbol id="i-clip" viewBox="0 0 24 24"><path d="M9 4h6v3H9zM7 5.5H5V21h14V5.5h-2M8.5 12h7M8.5 16h5"/></symbol>
  <symbol id="i-download" viewBox="0 0 24 24"><path d="M12 4v11M7 10l5 5 5-5M5 20h14"/></symbol>
  <symbol id="i-share" viewBox="0 0 24 24"><circle cx="18" cy="5.5" r="2.5"/><circle cx="6" cy="12" r="2.5"/><circle cx="18" cy="18.5" r="2.5"/><path d="M8.2 10.8l7.6-4.1M8.2 13.2l7.6 4.1"/></symbol>
  <symbol id="i-copy" viewBox="0 0 24 24"><rect x="8" y="8" width="12" height="12" rx="2"/><path d="M16 8V4H4v12h4"/></symbol>
  <symbol id="i-refresh" viewBox="0 0 24 24"><path d="M20 12a8 8 0 1 1-2.4-5.7M20 4v5h-5"/></symbol>
  <symbol id="i-table" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="1.5"/><path d="M3 10h18M9 10v9M15 10v9"/></symbol>
  <symbol id="i-chart" viewBox="0 0 24 24"><path d="M4 4v16h16M7.5 15l3.5-4 3 2.5 5-6.5"/></symbol>
  <symbol id="i-pump" viewBox="0 0 24 24"><rect x="7" y="3" width="10" height="12" rx="3"/><path d="M12 15v6M9.5 8h5M9.5 11h5"/></symbol>
  <symbol id="i-pill" viewBox="0 0 24 24"><path d="M10.5 20.5a5 5 0 0 1-7-7l6-6a5 5 0 0 1 7 7zM8.5 8.5l7 7"/></symbol>
  <symbol id="i-flask" viewBox="0 0 24 24"><path d="M9 3h6M10 3v6L5 19a1.5 1.5 0 0 0 1.3 2h11.4a1.5 1.5 0 0 0 1.3-2L14 9V3M7.5 15h9"/></symbol>
  <symbol id="i-brain" viewBox="0 0 24 24"><path d="M12 5.5A3 3 0 0 0 6.5 6 3 3 0 0 0 4 10.5a3 3 0 0 0 1 4.5 3 3 0 0 0 4 3.5 2.5 2.5 0 0 0 3 .5zM12 5.5A3 3 0 0 1 17.5 6 3 3 0 0 1 20 10.5a3 3 0 0 1-1 4.5 3 3 0 0 1-4 3.5 2.5 2.5 0 0 1-3 .5"/></symbol>
  <symbol id="i-pulse" viewBox="0 0 24 24"><path d="M3 12h4l3-7 4 14 3-7h4"/></symbol>
  <symbol id="i-moon" viewBox="0 0 24 24"><path d="M20 14.5A8 8 0 1 1 9.5 4a6.5 6.5 0 0 0 10.5 10.5z"/></symbol>
  <symbol id="i-face" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M9 10h.01M15 10h.01M8.5 15.5c2-1.3 5-1.3 7 0"/></symbol>
  <symbol id="i-archive" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="5" rx="1"/><path d="M5 9v11h14V9M10 13h4"/></symbol>
  <symbol id="i-dots" viewBox="0 0 24 24"><path d="M5 12h.01M12 12h.01M19 12h.01" stroke-width="3.2"/></symbol>
  <symbol id="i-x" viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18"/></symbol>
  <symbol id="i-left" viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7"/></symbol>
  <symbol id="i-right" viewBox="0 0 24 24"><path d="M9 5l7 7-7 7"/></symbol>
  <symbol id="i-search" viewBox="0 0 24 24"><circle cx="11" cy="11" r="6.5"/><path d="M20 20l-4.2-4.2"/></symbol>
  <symbol id="i-eye" viewBox="0 0 24 24"><path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3"/></symbol>
  <symbol id="i-off" viewBox="0 0 24 24"><path d="M3 3l18 18M8.5 16.5a5 5 0 0 1 7 0M5 12.5a10 10 0 0 1 4-2.4M15 10.1a10 10 0 0 1 4 2.4M2 8.8a15 15 0 0 1 4-2.6M12 20h.01"/></symbol>
  <symbol id="i-logo" viewBox="0 0 24 24"><rect x="2.5" y="2.5" width="19" height="19" rx="5"/><path d="M5 13h3.5l2-4.5 3 8 2-3.5H19"/></symbol>
</svg>

<style>
.top{position:sticky;top:0;z-index:20;background:var(--bar);color:#fff;padding:calc(10px + env(safe-area-inset-top)) max(16px,env(safe-area-inset-right)) 10px max(16px,env(safe-area-inset-left));display:flex;align-items:center;gap:10px}
.brand{display:flex;align-items:center;gap:10px;font-size:20px;font-weight:750;letter-spacing:-.01em}
.brand .ic{width:28px;height:28px}
.top .sp{flex:1}
.net{font-size:13px;font-weight:600;background:rgba(255,255,255,.16);padding:4px 10px;border-radius:999px;display:inline-flex;gap:6px;align-items:center}
.net[hidden]{display:none}
.top .icon-btn{color:#fff}
.banner{background:var(--red);color:#fff;text-align:center;font-weight:700;font-size:14px;padding:7px 16px}
.page{max-width:1120px;margin:0 auto;padding:18px max(16px,env(safe-area-inset-left)) 40px}
</style>
<header class="top"><div class="brand"><svg class="ic" viewBox="0 0 24 24" aria-hidden="true"><use href="#i-logo"/></svg>PlantãoUTI</div><span class="sp"></span>
  <span class="net" data-net hidden><svg class="ic" viewBox="0 0 24 24" aria-hidden="true"><use href="#i-off"/></svg>Off-line</span>
  <claude-share style="--claude-color:#fff;--claude-background:rgba(255,255,255,.14)"></claude-share>
  <button type="button" class="icon-btn" data-act="menu" aria-label="Menu e backup"><svg class="ic" viewBox="0 0 24 24" aria-hidden="true"><use href="#i-dots"/></svg></button></header>
<div class="banner">Não digite o nome completo do paciente.</div>

<style>
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:var(--shadow)}
.controls{display:grid;gap:14px}
.row{display:flex;gap:10px;align-items:center}.row.wrap{flex-wrap:wrap}.row .sp,.sp{flex:1}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:44px;padding:9px 16px;border-radius:12px;border:1px solid var(--teal);background:var(--teal);color:var(--on);font-weight:650;cursor:pointer;text-decoration:none}
.btn:hover{background:var(--teal-d);border-color:var(--teal-d)}
.btn.ghost{background:var(--card);color:var(--teal)}.btn.ghost:hover{background:var(--teal-s)}
.btn.sm{min-height:36px;padding:6px 12px;font-size:14px;border-radius:10px}
.btn.block{width:100%}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn.danger{background:var(--red);border-color:var(--red);color:#fff}
.icon-btn{display:inline-grid;place-items:center;width:44px;height:44px;border:0;background:transparent;border-radius:10px;cursor:pointer;color:var(--mute)}
.icon-btn:hover{background:var(--teal-s);color:var(--teal)}
.icon-btn.sm{width:34px;height:34px}.icon-btn.sm .ic{width:17px;height:17px}
.fld{display:grid;gap:5px;align-content:start}
.fld>label,.lbl{font-size:14px;font-weight:650;color:var(--mute)}
input[type=text],input[type=date],input[type=time],input:not([type]),select,textarea{width:100%;min-height:44px;padding:9px 12px;border:1px solid var(--line);border-radius:10px;background:var(--field);font-size:16px}
textarea{resize:vertical;line-height:1.45}
input:focus,select:focus,textarea:focus{outline:2px solid var(--teal);outline-offset:0;border-color:var(--teal)}
.hint,.small{font-size:13.5px}.muted{color:var(--mute)}
.note{font-size:13.5px;color:var(--mute);margin:10px 0}.note.strong{font-weight:650}.center{text-align:center}
.grid2,.grid3{display:grid;gap:14px 16px;grid-template-columns:repeat(2,minmax(0,1fr))}.grid3{grid-template-columns:repeat(3,minmax(0,1fr))}
.grid2 .wide,.grid3 .wide{grid-column:1/-1}.mt{margin-top:16px}.grid2.al-top{align-items:start}
@media(max-width:640px){.grid2,.grid3{grid-template-columns:minmax(0,1fr)}}
.beds{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(min(100%,270px),1fr));margin-top:16px}
.bed{position:relative;display:flex;background:var(--card);border:1px solid var(--line);border-radius:14px;box-shadow:var(--shadow)}
.bed-open{flex:1;text-align:left;border:0;background:none;padding:14px 4px 14px 16px;cursor:pointer;display:grid;gap:4px;border-radius:14px}
.bed-h{display:flex;gap:10px;align-items:center}.bed-h b{font-size:19px}
.bed-id{margin:0;font-weight:600}.bed-dx{margin:0;color:var(--mute);font-size:14px;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.flags{display:flex;flex-wrap:wrap;gap:6px;margin-top:4px}.flags span{font-size:12.5px;font-weight:650;padding:2px 8px;border-radius:999px;background:var(--teal-s);color:var(--teal-d)}
.flags .w{background:var(--red-s);color:var(--red)}.flags .p{background:var(--blue-s);color:var(--blue)}
.empty-main{text-align:center;padding:40px 16px;color:var(--mute)}
.st{display:inline-flex;align-items:center;font-size:12.5px;font-weight:700;padding:3px 10px;border-radius:999px;color:#fff;white-space:nowrap}
.st.st-estavel{background:var(--green)}.st.st-vigilancia{background:var(--orange)}.st.st-instavel{background:var(--red)}
</style>
<main class="page" id="main" aria-live="polite"><p class="empty-main">Carregando…</p></main>

<style>
.ov{position:fixed;inset:0;z-index:40;background:rgba(6,22,24,.55);display:flex;align-items:center;justify-content:center;padding:16px}
.ov[hidden]{display:none}
.modal{background:var(--card);color:var(--ink);width:min(1000px,100%);height:min(94vh,980px);border-radius:18px;display:flex;flex-direction:column;overflow:hidden;box-shadow:0 20px 60px rgba(0,0,0,.25)}
.modal.sm{width:min(560px,100%);height:auto;max-height:92vh}
.m-head{display:flex;align-items:flex-start;gap:10px;padding:16px 18px 6px}
.m-head h2{font-size:24px;font-weight:780}.m-head .sp{flex:1}
.saved{font-size:13px;color:var(--mute)}.saved.err{color:var(--red);font-weight:650}
.tabs{display:flex;flex-wrap:wrap;gap:4px 2px;padding:6px 14px 10px;border-bottom:1px solid var(--line)}
.tabs button{border:0;background:none;padding:8px 13px;border-radius:999px;font-size:14.5px;color:var(--mute);cursor:pointer;white-space:nowrap;min-height:38px}
.tabs button:hover{color:var(--teal);background:var(--teal-s)}
.tabs button[aria-selected=true]{background:var(--teal);color:var(--on);font-weight:700}
.m-body{flex:1;overflow:auto;padding:18px 20px 24px;overscroll-behavior:contain}
.m-foot{padding:8px 18px calc(14px + env(safe-area-inset-bottom));border-top:1px solid var(--line)}
.m-foot .note{margin:0 0 8px}
@media(max-width:760px){.ov.bed-ov{padding:0}.ov.bed-ov .modal{width:100%;height:100%;max-height:none;border-radius:0}
  .ov.bed-ov .m-head{padding-top:calc(12px + env(safe-area-inset-top))}
  .tabs{flex-wrap:nowrap;overflow-x:auto;scroll-snap-type:x proximity;scrollbar-width:none;padding:4px 10px 8px}.tabs::-webkit-scrollbar{display:none}.tabs button{scroll-snap-align:start;flex:none}
  .m-body{padding:14px 14px 22px}}
.sec-h{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin:22px 0 12px}
.m-body>.sec-h:first-child,.m-body>.resumo-top:first-child{margin-top:0}
.sec-h h3{font-size:20px;font-weight:760;display:flex;gap:8px;align-items:center;margin-right:auto}
.sub{font-size:16px;font-weight:720;margin:20px 0 10px;display:flex;align-items:center;gap:8px}
.mini-h{font-size:15px;margin:20px 0 8px;color:var(--mute)}
.inc{display:inline-flex;align-items:center;gap:7px;font-size:13px;color:var(--mute);cursor:pointer;width:max-content;min-height:30px}
.inc input,.tog input,.ck input,.bck input{appearance:none;-webkit-appearance:none;width:20px;height:20px;margin:0;border:2px solid var(--line);border-radius:50%;background:var(--field) center/14px no-repeat;cursor:pointer;flex:none}
.inc input:checked,.tog input:checked,.ck input:checked,.bck input:checked{background-color:var(--teal);border-color:var(--teal);background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='white' stroke-width='3.4' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M5 12.5l4.5 4.5L19 7.5'/%3E%3C/svg%3E")}
.inc.mini{font-size:11.5px;gap:4px}.inc.mini input{width:17px;height:17px;background-size:11px}
.tog{display:flex;align-items:center;gap:10px;font-size:15px;margin:10px 0;cursor:pointer}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:40px;padding:7px 14px;border-radius:999px;border:1px solid var(--line);background:var(--field);cursor:pointer;font-size:15px;line-height:1.2}
.chip:hover{border-color:var(--teal)}
.chip[aria-pressed=true]{background:var(--teal);border-color:var(--teal);color:var(--on);font-weight:650}
.chips.sm .chip{min-height:36px;padding:6px 12px;font-size:14px}
.chips.seg{display:grid;grid-auto-flow:column;grid-auto-columns:minmax(0,1fr)}.chips.seg .chip{border-radius:10px}
.chips.list{display:grid;gap:6px}.chips.list .chip{border-radius:10px;text-align:left}
.chips.eva{display:grid;grid-template-columns:repeat(11,minmax(0,1fr));gap:4px}.chips.eva .chip{padding:8px 0;border-radius:8px}
.chips.opt3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr))}.chips.opt3 .chip{border-radius:10px;text-align:left}
@media(max-width:640px){.chips.opt3{grid-template-columns:minmax(0,1fr)}.chips.seg{grid-auto-flow:row}}
.status-seg{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-bottom:16px}
.status-seg .st{border:2px solid currentColor;background:var(--field);min-height:48px;justify-content:center;text-align:center;white-space:normal;line-height:1.2;font-size:15px;border-radius:12px;cursor:pointer;padding:4px 6px}
.status-seg .st-estavel{color:var(--green)}.status-seg .st-vigilancia{color:var(--orange)}.status-seg .st-instavel{color:var(--red)}
.status-seg .st[aria-pressed=true]{color:#fff}.status-seg .st-estavel[aria-pressed=true]{background:var(--green);border-color:var(--green)}.status-seg .st-vigilancia[aria-pressed=true]{background:var(--orange);border-color:var(--orange)}.status-seg .st-instavel[aria-pressed=true]{background:var(--red);border-color:var(--red)}
.stepper{display:flex;gap:6px}.stepper input{flex:1}
.stp{width:44px;min-height:44px;flex:none;border:1px solid var(--line);background:var(--field);border-radius:10px;font-size:20px;cursor:pointer;color:var(--teal)}
.stp:hover{background:var(--teal-s)}
.calc{font-size:14.5px;color:var(--teal-d)}.calc:empty{display:none}
.warn-t{color:var(--red);font-weight:650}
.ro{margin:0;min-height:44px;display:flex;align-items:center;font-weight:650}
.m-body .card{margin:10px 0}.card.soft{background:var(--teal-s);border-color:transparent;box-shadow:none}
.form-card{display:grid;gap:12px}
.dev-h{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:8px}.dev-h b{font-size:16px}
.pill{font-size:12.5px;font-weight:700;padding:2px 9px;border-radius:999px;background:var(--teal-s);color:var(--teal-d)}
.empty{color:var(--mute);font-size:14.5px;margin:8px 0}
.prev-row{display:flex;flex-wrap:wrap;gap:6px 12px;align-items:center;padding:8px 0;border-bottom:1px solid var(--line)}.prev-row>span:first-child{flex:1 1 220px}
.det{margin:16px 0;border:1px solid var(--line);border-radius:12px;padding:10px 14px}.det summary{cursor:pointer;font-weight:700;min-height:30px}
.det.sm{margin:6px 0;padding:6px 10px}.det.sm summary{font-weight:600;font-size:14px}
.recon{display:grid;gap:8px}
.recon-h,.recon-r{display:grid;grid-template-columns:1.3fr 1.3fr 1.6fr 44px;gap:8px;align-items:center}
.recon-h{font-size:13px;font-weight:700;color:var(--mute)}
@media(max-width:700px){.recon-h{display:none}.recon-r{grid-template-columns:1fr 1fr;padding-bottom:10px;border-bottom:1px solid var(--line)}.recon-r .chips{grid-column:1/2}}
.inf-top{display:flex;gap:14px;align-items:end;flex-wrap:wrap}.inf-top .fld{width:200px}
.calc-row{display:flex;gap:12px;align-items:flex-start;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--line);flex-wrap:wrap}.calc-row p{margin:3px 0 0}.calc-row>div{flex:1 1 260px}
.kpis{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0}
.kpi{background:var(--teal-s);border-radius:12px;padding:8px 12px;min-width:92px;display:grid}.kpi b{font-size:20px;color:var(--ink);line-height:1.15}.kpi span{font-size:12.5px;color:var(--mute)}
.kpis.big .kpi b{font-size:26px}
.card.total{border:2px solid var(--teal)}
.bar{margin:10px 0}.bar-l{display:flex;justify-content:space-between;font-size:14px}.bar-t{position:relative;height:10px;background:var(--line);border-radius:6px;margin-top:4px}.bar-t i{position:absolute;inset:0 auto 0 0;background:var(--teal);border-radius:6px}.bar-t em{position:absolute;top:-4px;bottom:-4px;width:2px;background:var(--ink)}
.nutri-mini .kpis{margin:0}
</style>
<div class="ov bed-ov" id="ov-bed" hidden></div>
<div class="ov" id="ov-sheet" hidden></div>
<div class="ov" id="ov-dlg" hidden></div>

<style>
.resumo-top{margin-bottom:8px}.resumo-id{margin:0;font-size:17px}.resumo-dx{margin:4px 0 0;color:var(--mute)}
.tiles{display:grid;gap:10px;grid-template-columns:repeat(auto-fill,minmax(min(100%,230px),1fr));margin-top:14px}
.tile{text-align:left;background:var(--field);border:1px solid var(--line);border-radius:14px;padding:12px 14px;cursor:pointer;display:grid;gap:6px;align-content:start}
.tile:hover{border-color:var(--teal)}.tile.warn{border-color:var(--orange);box-shadow:inset 0 0 0 1px var(--orange)}
.tile-t{font-size:13px;font-weight:750;color:var(--teal-d)}.tile-b{display:grid;gap:3px;font-size:14.5px}.tl{display:block}
.fill-list{display:flex;flex-wrap:wrap;gap:6px}.fill{display:inline-flex;align-items:center;gap:6px;border:1px solid var(--line);background:var(--field);border-radius:999px;padding:6px 12px;font-size:14px;cursor:pointer;color:var(--mute)}
.fill.on{color:var(--teal-d);border-color:var(--teal)}.fill .ic{width:16px;height:16px}
.view-tg{display:inline-flex;border:1px solid var(--line);border-radius:12px;padding:3px;gap:3px;margin:12px 0 10px;background:var(--field)}
.view-tg button{display:inline-flex;align-items:center;gap:6px;border:0;background:none;padding:8px 14px;border-radius:9px;cursor:pointer;font-weight:600;color:var(--mute);min-height:40px}
.view-tg button[aria-pressed=true]{background:var(--teal);color:var(--on)}
.espelho{border:1px solid var(--line);border-radius:12px;padding:12px;background:var(--field)}
.esp-h{display:grid;justify-items:center;text-align:center;gap:2px;margin-bottom:10px}.esp-h b{font-size:14px}.esp-h b+b{color:var(--teal-d)}.esp-h span{font-size:13px;color:var(--mute)}
.tbl-wrap{overflow-x:auto;-webkit-overflow-scrolling:touch}
table.lab{border-collapse:separate;border-spacing:0;font-size:14px}
table.lab th,table.lab td{border-bottom:1px solid var(--line);padding:5px 6px;vertical-align:middle;text-align:left}
table.lab thead th{vertical-align:bottom;font-size:13px}
table.lab th.stk{position:sticky;left:0;z-index:1;background:var(--field);min-width:168px;max-width:200px;border-right:1px solid var(--line)}
table.lab thead input{display:block;min-height:34px;padding:3px 6px;font-size:14px;width:122px;margin-top:3px}
.colh{display:flex;align-items:center;justify-content:space-between;gap:4px;font-weight:700}.colh .ic{width:14px;height:14px}
.rowh{display:flex;justify-content:space-between;align-items:center;gap:4px}.rowh>span:first-child{display:grid}.rowh small{font-weight:400;color:var(--mute);font-size:11.5px}
.rowa{display:flex;align-items:center}
input.lv{width:96px;min-height:38px;padding:5px 8px;text-align:right;font-variant-numeric:tabular-nums}
.lv.hi{color:var(--red);font-weight:750;background:var(--red-s)}.lv.lo{color:var(--blue);font-weight:750;background:var(--blue-s)}
.legend .lv{padding:1px 6px;border-radius:6px}
.chart-ctl{display:grid;gap:10px;margin-bottom:10px}
.charts{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(min(100%,380px),1fr))}
.chart{margin:0;border:1px solid var(--line);border-radius:14px;padding:10px 10px 4px;background:var(--field)}
.chart figcaption{display:flex;gap:8px;align-items:baseline;flex-wrap:wrap;padding:0 4px 4px}.chart figcaption b{font-size:16px}
.lastv{font-weight:800;font-size:18px;font-variant-numeric:tabular-nums}.lastv.hi{color:var(--red)}.lastv.lo{color:var(--blue)}
.plot{position:relative}.plot svg{display:block;width:100%;touch-action:pan-y}
.refband{fill:var(--teal);opacity:.11}.grid{stroke:var(--line);stroke-width:1}.base{stroke:var(--mute);stroke-width:1}
.axis{font-size:11px;fill:var(--mute);font-variant-numeric:tabular-nums}
.line{fill:none;stroke:var(--series);stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
.pt{fill:var(--series);stroke:var(--field);stroke-width:2}.pt.hi{fill:var(--red)}.pt.lo{fill:var(--blue)}
.vlabel{font-size:12px;font-weight:750;fill:var(--ink)}
.cross{stroke:var(--mute);stroke-dasharray:3 3}.hl{fill:none;stroke:var(--series);stroke-width:2}
.tip{position:absolute;pointer-events:none;background:var(--ink);color:var(--card);border-radius:8px;padding:5px 9px;font-size:12.5px;display:grid;white-space:nowrap;z-index:2}
.tip[hidden]{display:none}
.cap-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin:12px 0}
@media(max-width:640px){.cap-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
.cap-btn{position:relative;display:grid;justify-items:center;gap:6px;padding:16px 8px;border:1.5px dashed var(--teal);border-radius:14px;background:var(--teal-s);color:var(--teal-d);font-weight:700;cursor:pointer;text-align:center;font-size:15px}
.cap-btn .ic{width:28px;height:28px}.cap-btn:hover{border-style:solid}
.cap-btn:focus-within{outline:3px solid var(--teal);outline-offset:2px}
.ocr-status:empty{display:none}.ocr-status{margin:8px 0}
.prog{display:grid;gap:6px;padding:12px 14px;border-radius:12px;background:var(--teal-s)}.prog progress{width:100%;height:10px;accent-color:var(--teal)}
.review{border:2px solid var(--teal)}
table.rv{border-collapse:collapse;width:100%;font-size:14.5px}table.rv th{font-size:13px;color:var(--mute);text-align:left;padding:6px}table.rv td{padding:6px;border-top:1px solid var(--line);vertical-align:middle}
table.rv input[type=text]{width:110px;min-height:40px}table.rv select{min-height:40px;width:auto;max-width:180px}
table.rv tr.flag td{background:var(--red-s)}
table.rv input[type=checkbox]{width:22px;height:22px;accent-color:var(--teal)}
.ocr-text{white-space:pre-wrap;font-size:12.5px;max-height:260px;overflow:auto;background:var(--bg);padding:10px;border-radius:8px}
.thumbs{display:grid;gap:10px;grid-template-columns:repeat(auto-fill,minmax(min(100%,170px),1fr))}
.thumb{border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--field);display:grid}
.th-img{border:0;padding:0;height:110px;background:var(--bg);display:grid;place-items:center;cursor:pointer;color:var(--mute)}.th-img img{width:100%;height:110px;object-fit:cover;object-position:top}
.th-t{padding:8px 10px 0;display:grid;font-size:13px}.th-t b{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.th-t span{color:var(--mute)}
.th-a{display:flex;justify-content:space-between;align-items:center;padding:4px 6px 6px 10px}
.scale .dev-h .ic{width:26px;height:26px;color:var(--teal)}.scale .dev-h p{margin:0}
.badge{font-size:13px;font-weight:750;padding:4px 10px;border-radius:999px}.badge.good{background:var(--teal-s);color:var(--green)}.badge.bad{background:var(--red-s);color:var(--red)}.badge.mid{background:var(--bg);color:var(--mute)}
.metas{display:grid;gap:2px}.meta-r{display:grid;grid-template-columns:minmax(0,1fr) 260px;gap:10px;align-items:center;padding:6px 0;border-bottom:1px solid var(--line)}
@media(max-width:640px){.meta-r{grid-template-columns:minmax(0,1fr)}}
.acao{display:grid;grid-template-columns:32px minmax(0,2fr) minmax(0,1fr) 44px;gap:8px;align-items:center;margin:6px 0}.acao.done input[type=text]{text-decoration:line-through;color:var(--mute)}
@media(max-width:640px){.acao{grid-template-columns:32px minmax(0,1fr) 44px}.acao input+input{grid-column:2}}
.ck{display:grid;place-items:center}
.doc{background:#fff;color:#152325;border:1px solid var(--line);border-radius:12px;padding:18px 20px;margin-top:12px;font-size:14.5px;color-scheme:light}
.doc-bed+.doc-bed{margin-top:22px;padding-top:18px;border-top:2px solid #1f6b70}
.doc-bed header{display:flex;gap:10px;align-items:center;margin-bottom:8px}.doc-bed header b{font-size:19px}
.doc section{margin:10px 0}.doc h5{font-size:13px;font-weight:800;color:#1f6b70;border-bottom:1px solid #d3dfdf;padding-bottom:3px;margin-bottom:4px}
.doc p{margin:1px 0;white-space:pre-wrap}.doc .pend h5{background:#2556b0;color:#fff;border:0;padding:4px 8px;border-radius:4px}
.doc .muted{color:#56696b}
.bed-checks{display:grid;gap:6px;margin:4px 0 14px}.bck{display:flex;align-items:center;gap:10px;padding:8px 10px;border:1px solid var(--line);border-radius:12px;cursor:pointer}.bck b{font-size:16px}
.sheet-list{display:grid;gap:2px;margin-top:8px}
.sl-item{display:flex;align-items:center;gap:10px;width:100%;text-align:left;border:0;border-bottom:1px solid var(--line);background:none;padding:11px 6px;cursor:pointer;border-radius:8px}
.sl-item:hover{background:var(--teal-s)}.sl-item>span{flex:1;display:grid}.sl-item small{color:var(--mute);font-size:13px}
.sl-g{font-size:13px;font-weight:800;color:var(--teal-d);margin:14px 6px 2px}
.search{position:relative}.search .ic{position:absolute;left:12px;top:12px;color:var(--mute)}.search input{padding-left:40px}
.viewer img{max-width:100%;border-radius:8px}.viewer canvas{max-width:100%;border:1px solid var(--line);border-radius:8px;margin-bottom:8px}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom));transform:translateX(-50%);z-index:60;background:var(--ink);color:var(--card);padding:12px 16px;border-radius:12px;display:flex;gap:14px;align-items:center;max-width:min(92vw,520px);box-shadow:0 10px 30px rgba(0,0,0,.25);font-size:15px}
.toast button{background:none;border:0;color:var(--teal-s);font-weight:800;cursor:pointer;min-height:36px}
.dlg{background:var(--card);border-radius:16px;padding:20px;width:min(420px,100%);display:grid;gap:14px}.dlg p{margin:0}
</style>

<script defer src="js/data.js"></script>
<script defer src="js/core.js"></script>
<script defer src="js/tabs-a.js"></script>
<script defer src="js/tabs-b.js"></script>
<script defer src="js/tabs-c.js"></script>
<script defer src="js/handoff.js"></script>
<script defer src="js/chart.js"></script>
<script defer src="js/ocr.js"></script>
<script defer src="js/pdfx.js"></script>
<script defer src="js/main.js"></script>
</body>
</html>

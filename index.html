<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#F7F8FA">
<title>SEISMIC LAB · 3D 지진 시뮬레이터</title>
<style>
:root {
  color-scheme: light;
  --bg: #F7F8FA;
  --panel: #FFFFFF;
  --line: #dce3e7;
  --text: #263238;
  --muted: #52636e;
  --subtle: #849099;
  --accent: #168C8C;
  --active: #116e70;
  --accent-bg: #DCEFEF;
  --before: #a94e29;
  --after: #087d83;
  --mono: "Cascadia Mono", Consolas, ui-monospace, monospace;
  --shadow: 0 2px 8px #26323809;
  --header-height: 66px;
}
* { box-sizing: border-box; }
[hidden] { display: none !important; }
body { margin: 0; background: var(--bg); color: var(--text); font: 14px/1.45 "Segoe UI", "Malgun Gothic", sans-serif; }
svg { width: 17px; height: 17px; fill: none; stroke: currentColor; stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; flex: none; }
button, input, select { font: inherit; }
button { color: inherit; cursor: pointer; }
button:disabled, input:disabled { cursor: default; opacity: .47; }
button:focus-visible, select:focus-visible, input:focus-visible, canvas:focus-visible, summary:focus-visible, a:focus-visible, .hint:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }
.topbar { height: var(--header-height); display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 0 max(22px,calc((100% - 1760px)/2 + 22px)); background: var(--panel); border-bottom: 1px solid var(--line); }
.brand { display: inline-flex; align-items: center; gap: 11px; color: inherit; text-decoration: none; }
.brand-mark { display: grid; place-items: center; width: 39px; height: 39px; border-radius: 8px; color: white; background: var(--active); }
.brand-mark svg { width: 23px; height: 23px; }
.brand b { display: block; font: 800 20px/1 var(--mono); letter-spacing: -.05em; white-space: nowrap; }
.brand em { color: var(--active); font-style: normal; }
.brand small { display: block; margin-top: 4px; color: var(--muted); font-size: 11px; }
.top-actions { display: flex; gap: 7px; }
.top-actions .quiet { min-height: 34px; padding: 5px 11px; }
.quiet, .primary, .mode { display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 31px; padding: 4px 9px; border: 1px solid var(--line); border-radius: 6px; color: var(--muted); background: white; font-size: 12px; font-weight: 650; white-space: nowrap; }
.quiet:hover, .mode:hover { background: #f1f5f6; }
.quiet svg, .mode svg, .primary svg { width: 15px; height: 15px; }
.quiet.active, .quiet[aria-expanded=true], .mode[aria-pressed=true] { background: var(--accent-bg); border-color: #b9d8da; color: var(--active); }
.primary { border-color: var(--active); background: var(--active); color: white; }
.primary:hover { background: #0a5d60; }
.icon-button { width: 33px; padding: 4px; }
.workspace { max-width: 1760px; margin: auto; padding: 17px 22px 18px; height: calc(100svh - var(--header-height)); min-height: 580px; display: grid; grid-template-columns: minmax(0,1fr); gap: 14px; }
.workspace.drawer-open { grid-template-columns: minmax(0,1fr) clamp(320px,27vw,390px); }
.panel { min-width: 0; min-height: 0; border: 1px solid var(--line); border-radius: 11px; background: var(--panel); box-shadow: var(--shadow); }
.viewer { display: grid; grid-template-rows: auto minmax(0,1fr) auto auto; overflow: hidden; }
.viewer:has(#member-info:not([hidden])) { grid-template-rows: auto minmax(0,1fr) auto auto auto; }
.viewbar { min-height: 56px; padding: 9px 15px; display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
h1, h2, h3 { margin: 0; line-height: 1.25; letter-spacing: -.02em; }
h1 { display: flex; align-items: center; gap: 7px; margin-right: 5px; font-size: 15px; white-space: nowrap; }
h1 svg { color: var(--accent); }
.modebar, .camera-tools { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; }
.camera-tools { margin-left: auto; }
.mode { min-height: 29px; }
.views { display: inline-flex; align-items: center; border: 1px solid var(--line); border-radius: 6px; }
.views button { min-width: 26px; min-height: 28px; padding: 1px 7px; border: 0; color: var(--muted); background: white; font-size: 11px; }
.views button:first-child { border-radius: 5px 0 0 5px; }
.views button:last-child { border-radius: 0 5px 5px 0; }
.views button + button { border-left: 1px solid var(--line); }
.views button:hover { background: #f1f5f6; }
.views button[aria-pressed=true] { font-weight: 700; color: var(--active); background: var(--accent-bg); }
select { max-width: 100%; min-height: 31px; border: 1px solid #ced9df; padding: 4px 7px; border-radius: 6px; color: var(--text); background: white; font-size: 12px; }
.stage { min-width: 0; min-height: 0; position: relative; isolation: isolate; overflow: hidden; background: #eef2f4; border-block: 1px solid #e2e8eb; }
.stage canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; cursor: grab; touch-action: pan-y; }
.stage canvas:active { cursor: grabbing; }
.stage canvas:focus-visible { outline-offset: -4px; }
.model-labels { position: absolute; top: 14px; inset-inline: 0; display: grid; grid-template-columns: 1fr 1fr; pointer-events: none; }
.model-labels.single { grid-template-columns: 1fr; }
.model-labels.single .baseline { display: none; }
.model-labels > div { justify-self: center; min-width: 136px; max-width: calc(100% - 12px); padding: 6px 10px; text-align: center; border: 1px solid #dbe4e8; border-radius: 7px; background: #fffffff0; color: var(--muted); }
.model-labels b, .model-labels small, .model-labels span { display: block; }
.model-labels b { color: var(--text); font-size: 12px; }
.model-labels small, .model-labels span { font-size: 11px; font-variant-numeric: tabular-nums; }
.model-labels i { display: inline-block; width: 7px; height: 7px; border-radius: 50%; margin-right: 6px; vertical-align: 1px; background: var(--before); }
.model-labels .applied i { background: var(--after); }
.stress-jump { max-width: 100%; pointer-events: auto; color: #59386c; background: #f4edf7; border: 1px solid #ddcbe5; border-radius: 4px; padding: 2px 4px; margin-top: 3px; font-size: 10px; }
.encoding { display: flex; flex-wrap: wrap; min-height: 38px; align-items: center; gap: 5px 14px; padding: 5px 14px; border-bottom: 1px solid #e2e8eb; color: var(--muted); font-size: 11px; }
.view-status { display: flex; align-items: center; gap: 5px; margin-right: auto; }
#model-meta { font-variant-numeric: tabular-nums; }
.guide { display: inline-grid; place-items: center; padding: 2px; border: 0; background: white; color: var(--subtle); border-radius: 4px; }
.guide:hover, .guide:focus-visible { color: var(--active); }
.guide svg { width: 15px; height: 15px; }
#force-key, .legend { display: flex; align-items: center; gap: 7px; white-space: nowrap; }
#force-key { gap: 12px; }
#force-key b { color: #3c5461; }
.legend { gap: 4px; }
#scale-label { font-weight: 700; margin-right: 2px; }
.legend i { width: 12px; height: 6px; border-radius: 2px; }
.legend i:nth-of-type(1) { background: #2676c6; }
.legend i:nth-of-type(2) { background: #11834f; }
.legend i:nth-of-type(3) { background: #b98d09; }
.legend i:nth-of-type(4) { background: #c96317; }
.legend i:nth-of-type(5) { background: #ba3940; }
#response-metric { min-height: 24px; padding: 1px 4px; font-size: 10px; }
.playbar { min-height: 55px; padding: 9px 14px; display: grid; grid-template-columns: auto minmax(0,1fr) auto auto; align-items: center; gap: 9px; }
.play-actions, .scrubber { display: flex; align-items: center; gap: 7px; }
.play-actions .primary { min-width: 123px; }
.scrubber input { flex: 1; min-width: 28px; }
.playbar output, #speed { color: var(--muted); font: 11px var(--mono); white-space: nowrap; }
#speed { width: auto; }
input[type=range] { appearance: none; display: block; width: 100%; height: 4px; margin: 12px 0 7px; border-radius: 10px; background: linear-gradient(to right, var(--accent) var(--fill,0%), #dbe3e8 var(--fill,0%)); cursor: pointer; }
.scrubber input { margin: 0; }
input[type=range]::-webkit-slider-thumb { appearance: none; border: 2px solid white; width: 14px; height: 14px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 0 1px var(--accent); }
input[type=range]::-moz-range-thumb { border: 2px solid white; width: 11px; height: 11px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 0 1px var(--accent); }
.drawer { display: flex; flex-direction: column; overflow: hidden; }
.drawer-head { min-height: 56px; display: flex; align-items: center; justify-content: space-between; gap: 9px; padding: 10px 15px; border-bottom: 1px solid var(--line); }
.drawer-head h2 { font-size: 16px; }
.drawer-head h2:focus { outline: none; }
.drawer-body { min-height: 0; overflow: auto; padding: 16px; }
.story-section { margin-top: 14px; padding-top: 12px; border-top: 1px solid var(--line); }
.story-head { display: flex; gap: 8px; align-items: center; margin-bottom: 6px; }
.story-head h3 { margin-right: auto; font-size: 14px; }
.story-head label, .story-table caption { color: var(--muted); font-size: 12px; }
.story-table caption { padding: 4px 0; text-align: left; }
.story-table td { white-space: nowrap; font-variant-numeric: tabular-nums; }
.quake-pga { display: block; margin: 14px 0 8px; padding: 8px 10px; border-radius: 6px; color: var(--active); background: var(--accent-bg); font-weight: 650; }
.wave-figure, .report-charts figure { min-width: 0; margin: 10px 0; }
.wave-figure figcaption { display: flex; justify-content: space-between; gap: 4px; font-size: 11px; }
.wave-figure output { color: var(--active); font-variant-numeric: tabular-nums; }
#wave-plot { display: block; width: 100%; height: 145px; }
.quick-results { min-width: 0; padding: 6px 14px; border-top: 1px solid var(--line); display: flex; align-items: center; gap: 10px; }
.quick-results p { margin: 0; color: var(--muted); font-size: 11px; }
#quick-comparison { display: grid; grid-template-columns: repeat(5, minmax(0,1fr)); flex: 1; gap: 5px; min-width: 0; }
#quick-comparison dl { margin: 0; padding: 4px 6px; border: 1px solid var(--line); border-radius: 5px; background: var(--bg); }
#quick-comparison dt { font-size: 11px; font-weight: 700; line-height: 1.25; }
#quick-comparison dd { display: flex; flex-wrap: wrap; gap: 2px 5px; margin: 2px 0 0; color: var(--muted); font-size: 10px; }
#quick-comparison dd span { white-space: nowrap; }
#quick-comparison b { font-variant-numeric: tabular-nums; }
#quick-comparison dd span:first-child b { color: var(--before); }
#quick-comparison dd span:nth-child(2) b { color: var(--after); }
#quick-comparison .quick-delta { font-weight: 600; font-variant-numeric: tabular-nums; }
.report-charts { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 12px; }
.report-charts figcaption { font-size: 11px; font-weight: 700; }
.report-charts .chart-wrap { height: 175px; margin-top: 4px; }
.field, .range-row label { color: var(--muted); font-size: 12px; }
.field { display: block; margin-bottom: 5px; }
.settings select, #chart-kind { width: 100%; }
.range-row { margin: 0 0 22px; }
.settings select + div { margin-top: 18px; }
.range-row > div { display: flex; justify-content: space-between; align-items: center; gap: 5px; }
.range-row output { border-radius: 4px; padding: 2px 6px; white-space: nowrap; color: var(--active); background: var(--accent-bg); font: 700 12px/1.35 var(--mono); }
.setting-name { display: flex; align-items: center; gap: 5px; }
.hint { position: relative; display: inline-grid; place-items: center; width: 14px; height: 14px; color: #4b646f; border: 1px solid #d2dde1; border-radius: 50%; background: #f2f6f7; font: 700 10px/1 var(--mono); cursor: help; }
.hint span { pointer-events: none; visibility: hidden; position: absolute; left: -42px; top: 17px; z-index: 3; width: 155px; padding: 6px 8px; color: white; background: #324751; border-radius: 5px; font: 11px/1.45 "Segoe UI", "Malgun Gothic", sans-serif; }
.hint:hover span, .hint:focus span { visibility: visible; }
.section-title { margin: 23px 0 10px; padding-top: 14px; border-top: 1px solid var(--line); font-size: 13px; }
.tech { display: flex; justify-content: space-between; align-items: center; position: relative; min-height: 47px; gap: 8px; padding: 6px 9px; border-radius: 6px; border: 1px solid #e0e8eb; background: var(--bg); cursor: pointer; }
.tech + .tech { margin-top: 6px; }
.tech:has(input:checked) { background: #edf7f7; border-color: #c7dedf; }
.tech b, .tech small { display: block; }
.tech b { font-size: 12px; }
.tech small { color: var(--muted); font-size: 11px; }
.tech input { position: absolute; opacity: 0; right: 10px; }
.switch { flex: none; width: 30px; height: 17px; padding: 2px; border-radius: 20px; background: #aab9c1; }
.switch:after { content: ""; display: block; width: 13px; height: 13px; border-radius: 50%; background: white; transition: transform .14s; }
.tech input:checked + .switch { background: var(--accent); }
.tech input:checked + .switch:after { transform: translateX(13px); }
.tech input:focus-visible + .switch { outline: 2px solid var(--accent); outline-offset: 2px; }
.metrics { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 7px; }
.metric { position: relative; min-width: 0; min-height: 65px; padding: 6px 8px; border: 1px solid #e2e8eb; border-radius: 6px; background: var(--bg); }
.metric.baseline { background: #fff7f0; border-color: #f1e2d5; }
.metric.applied { background: #ecf7f6; border-color: #d9ebea; }
.metric.baseline, .metric.applied { padding-bottom: 16px; }
.metric > span { display: block; color: var(--muted); font-size: 11px; }
.metric strong { display: block; margin-top: 3px; white-space: nowrap; font: 700 20px/1.05 var(--mono); letter-spacing: -.055em; }
.metric small { color: var(--muted); font-size: 10px; }
.metric strong small { letter-spacing: 0; }
.metric.baseline strong, .current-base { color: var(--before); }
.metric.applied strong, .current-design, #reduction { color: var(--after); }
.peak-link { position: absolute; right: 5px; bottom: 4px; border: 1px solid #dce4e8; border-radius: 4px; background: white; font-size: 10px; }
.metric.periods b, .current b { font: 700 11px var(--mono); }
.delta-mm { display: block; margin-top: 4px; color: var(--muted); font: 10px/1.2 "Segoe UI", "Malgun Gothic", sans-serif; letter-spacing: 0; }
.safety-section { margin-top: 13px; padding-top: 12px; border-top: 1px solid var(--line); }
.safety-section h3 { font-size: 13px; }
.safety-section h3 small { color: var(--muted); font-size: 10px; font-weight: 500; }
.safety-pair { display: flex; flex-wrap: wrap; gap: 5px 8px; margin: 7px 0; color: var(--muted); font-size: 11px; }
.safety-pair > div { display: inline-flex; align-items: center; gap: 5px; }
.safety, .model-labels .safety { display: inline-block; padding: 1px 5px; border-radius: 4px; color: #176342; background: #e4f3eb; font-size: 10px; font-weight: 700; }
.model-labels .safety { margin-top: 3px; }
.safety[data-level="1"] { color: #6d5300; background: #fff1bf; }
.safety[data-level="2"] { color: #894011; background: #ffeadb; }
.safety[data-level="3"] { color: #9b2135; background: #fce5e9; }
.analysis-actions { display: flex; flex-wrap: wrap; gap: 5px; margin-bottom: 7px; }
.analysis-actions .quiet { min-height: 27px; padding-inline: 6px; font-size: 11px; }
.comparison-scroll { overflow-x: auto; }
.comparison { font-size: 10px; }
.comparison th, .comparison td { padding: 5px 4px; }
.comparison td:not(:last-child) { white-space: nowrap; }
.comparison th { color: var(--muted); font-weight: 650; }
#damage-key { display: inline-flex; align-items: center; gap: 4px; white-space: nowrap; }
#damage-key i { width: 8px; height: 8px; border-radius: 2px; background: #b18603; }
#damage-key i:nth-child(2) { background: #cb5a14; margin-left: 3px; }
#damage-key i:nth-child(3) { background: #aa2639; margin-left: 3px; }
#member-info { padding: 5px 14px; background: #f2f7f7; border-bottom: 1px solid var(--line); font-size: 11px; white-space: pre-line; }
.analysis-strip { margin-top: 9px; display: flex; justify-content: space-between; gap: 5px; align-items: baseline; color: var(--muted); font-size: 11px; }
.current { display: flex; flex-wrap: wrap; align-items: baseline; column-gap: 5px; }
#analysis-duration { white-space: nowrap; }
.graph-section { padding-top: 14px; margin-top: 13px; border-top: 1px solid var(--line); }
.chart-wrap { height: 224px; margin-top: 11px; }
.chart-wrap canvas { width: 100%; height: 100%; display: block; }
.has-results { cursor: crosshair; }
.analysis-note { padding: 1px 0 7px; color: var(--muted); font-size: 11px; }
.data { color: var(--muted); font-size: 11px; }
.data summary { cursor: pointer; }
.data > div { max-height: 180px; margin-top: 6px; overflow: auto; }
table { width: 100%; border-collapse: collapse; text-align: right; font-variant-numeric: tabular-nums; }
caption, th:first-child, td:first-child { text-align: left; }
th, td { padding: 4px 5px; border-bottom: 1px solid var(--line); }
dialog { width: min(640px, calc(100% - 24px)); max-height: 90svh; color: var(--text); background: white; border: 1px solid var(--line); border-radius: 11px; padding: 20px; }
dialog::backdrop { background: #26323870; }
dialog .close { float: right; }
dialog h2 { font-size: 18px; }
dialog p, dialog dd { color: var(--muted); }
dialog dt { font-weight: 750; margin-top: 10px; }
dialog dd { margin: 2px 0 0; }
.results-dialog { width: min(755px, calc(100% - 24px)); }
.result-buildings { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 10px; margin: 10px 0; }
.result-buildings section { min-width: 0; border: 1px solid var(--line); border-radius: 7px; overflow: hidden; font-size: 11px; padding: 8px; }
.result-buildings h3 { padding-bottom: 5px; font-size: 13px; }
.result-buildings canvas { display: block; width: 100%; height: clamp(125px,28vh,235px); margin-bottom: 5px; background: #eef2f4; border-radius: 4px; }
.result-buildings p { margin: 5px 0; }
.result-buildings ul { padding-left: 16px; margin: 5px 0 0; }
.results-dialog .comparison { font-size: 12px; }
#result-explanation { margin: 8px 0; font-size: 12px; }
.formula { padding: 8px; background: #edf5f5; border-radius: 5px; font: 15px var(--mono); color: var(--active); }
@media (max-width: 940px) {
  .workspace.drawer-open { grid-template-columns: minmax(0,1fr); }
  .drawer { position: fixed; inset: var(--header-height) 0 0 auto; width: min(100%, 390px); z-index: 3; border-radius: 0; box-shadow: -12px 0 36px #26323825; }
}
@media (max-width: 640px) {
  .quick-results { flex-wrap: wrap; padding-inline: 8px; }
  #quick-comparison { flex-basis: 100%; grid-template-columns: repeat(2,minmax(0,1fr)); }
  .report-charts { grid-template-columns: 1fr; gap: 0; }
  :root { --header-height: 104px; }
  .topbar { align-items: start; flex-direction: column; justify-content: center; padding: 8px 11px; gap: 7px; }
  .brand-mark { width: 33px; height: 33px; }
  .brand b { font-size: 18px; }
  .top-actions { width: 100%; }
  .top-actions .quiet { flex: 1; min-width: 0; min-height: 31px; padding-inline: 4px; }
  .workspace { height: auto; min-height: 0; padding: 10px; }
  .viewer { grid-template-rows: auto minmax(355px, 1fr) auto auto; }
  .viewbar { gap: 7px; padding: 8px 9px; }
  h1 { width: 100%; }
  .camera-tools { margin-left: 0; }
  .mode, .camera-tools select { min-height: 28px; font-size: 11px; }
  .model-labels { top: 9px; }
  .model-labels > div { min-width: 0; padding: 3px 7px; }
  .model-labels b, .model-labels small, .model-labels span { font-size: 10px; }
  .encoding { padding-inline: 8px; gap: 4px 8px; }
  .view-status { width: 100%; justify-content: space-between; }
  #force-key { gap: 6px; }
  .playbar { grid-template-columns: minmax(0,1fr) auto auto; padding: 8px; gap: 7px; }
  .scrubber { grid-column: 1 / -1; grid-row: 1; min-height: 26px; }
  .play-actions .primary { min-width: 0; padding-inline: 5px; }
  .playbar .quiet, .playbar .primary { font-size: 11px; }
  #speed { min-width: 46px; padding-inline: 2px; }
  .drawer { width: 100%; }
  .drawer-body { padding: 13px; }
  .results-dialog { padding: 12px; }
  .results-dialog .comparison { font-size: 10px; }
}

</style>



</head>
<body>
<svg hidden xmlns="http://www.w3.org/2000/svg"><defs>
<symbol id="icon-pulse" viewBox="0 0 24 24"><path d="M2 12h5l3-8 4 16 3-8h5"/></symbol>
<symbol id="icon-building" viewBox="0 0 24 24"><path d="M5 21V3h11v18M2 21h20M16 10h4v11M9 7h3m-3 4h3m-3 4h3m-3 4h3"/></symbol>
<symbol id="icon-cube" viewBox="0 0 24 24"><path d="m12 2 9 5v10l-9 5-9-5V7l9-5Zm0 10 9-5M3 7l9 5v10"/></symbol>
<symbol id="icon-chart" viewBox="0 0 24 24"><path d="M3 3v18h18M6 15l5-5 4 3 6-7"/></symbol>
<symbol id="icon-info" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 11v6m0-10v1"/></symbol>
<symbol id="icon-play" viewBox="0 0 24 24"><path d="m8 5 12 7-12 7Z"/></symbol>
<symbol id="icon-pause" viewBox="0 0 24 24"><path d="M9 5v14m6-14v14"/></symbol>
<symbol id="icon-reset" viewBox="0 0 24 24"><path d="M3 12a9 9 0 1 1 2.6 6.4M3 5v7h7"/></symbol>
<symbol id="icon-compare" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M12 5v14"/></symbol>
</defs></svg>
<header class="topbar">
  <a class="brand" href="index.html" aria-label="SEISMIC LAB 홈"><span class="brand-mark"><svg><use href="#icon-pulse"/></svg></span><span><b>SEISMIC <em>LAB</em></b><small>지진에 따른 건축 구조 반응 시뮬레이션</small></span></a>
  <nav class="top-actions" aria-label="실험 설정 및 분석">
    <button class="quiet" data-open="building" aria-controls="drawer" aria-expanded="false"><svg><use href="#icon-building"/></svg>건물 설정</button>
    <button class="quiet" data-open="quake" aria-controls="drawer" aria-expanded="false"><svg><use href="#icon-pulse"/></svg>지진 설정</button>
    <button class="quiet" data-open="analysis" aria-controls="drawer" aria-expanded="false"><svg><use href="#icon-chart"/></svg>구조 분석</button>
  </nav>
</header>
<main class="workspace">
  <section class="panel viewer" aria-labelledby="viewer-heading">
    <div class="viewbar">
      <h1 id="viewer-heading"><svg><use href="#icon-cube"/></svg>3D 구조 비교</h1>
      <div class="modebar" aria-label="시각화 모드">
        <button id="normal" class="mode" aria-pressed="true">일반</button>
        <button id="forces" class="mode" aria-pressed="false">힘의 전달</button>
        <button id="response" class="mode" aria-pressed="false">구조 반응</button>
        <button id="frame" class="mode" aria-pressed="false">골조 보기</button>
      </div>
      <div class="camera-tools">
        <div class="views" aria-label="카메라 방향"><button data-view="iso" aria-pressed="true">사선</button><button data-view="front" aria-pressed="false">정면</button><button data-view="side" aria-pressed="false">측면</button></div>
        <div class="views" aria-label="카메라 확대와 축소"><button id="zoom-out" aria-label="축소">−</button><button id="zoom-in" aria-label="확대">+</button></div>
        <select id="deform" aria-label="변형 표시 배율"><option value="1">실제 1×</option><option value="3">변형 확대 3×</option><option value="6">변형 확대 6×</option><option value="enlarged" selected>변형 확대 · 자동</option></select>
        <button id="compare" class="quiet active" aria-pressed="true" aria-label="전후 비교" title="전후 비교"><svg><use href="#icon-compare"/></svg></button>
      </div>
    </div>
    <div class="stage" id="stage">
      <canvas id="scene" aria-label="회전 가능한 3D 건물 비교. 방향키로 회전할 수 있습니다." tabindex="0"></canvas>
      <div class="model-labels" id="model-labels">
        <div class="baseline"><b><i></i>설계 미적용</b><span id="live-before"></span><small id="reaction-before"></small><span id="safety-before" class="safety" hidden></span><button class="stress-jump" id="stress-before" type="button" hidden></button></div>
        <div class="applied"><b><i></i>설계 적용</b><span id="live-after"></span><small id="reaction-after"></small><span id="safety-after" class="safety" hidden></span><button class="stress-jump" id="stress-after" type="button" hidden></button></div>
      </div>
    </div>
    <div class="encoding">
      <div class="view-status"><span id="model-meta"></span><button id="guide" class="guide" title="모델 안내" aria-label="모델 안내"><svg><use href="#icon-info"/></svg></button></div>
      <div id="force-key" hidden><span><b>➜</b> 층 관성력</span><span><b>⇢</b> 층·기초 전단력</span><span><b>▸</b> 전달 경로</span></div>
      <div class="legend" id="response-key" hidden><span id="scale-label">힘 크기</span><span>작음</span><i></i><i></i><i></i><i></i><i></i><span>큼</span></div>
      <select id="response-metric" aria-label="구조 반응 지표" hidden><option value="drift">층간변위비</option><option value="stress">등가 응력 (추정)</option></select>
      <span id="damage-key" hidden><i></i> 초기 손상 <i></i> 심각 <i></i> 기능 상실</span>
    </div>
    <output id="member-info" role="status" hidden></output>
    <div class="playbar" aria-label="시뮬레이션 제어">
      <div class="play-actions">
        <button id="play" class="primary"><svg><use href="#icon-play"/></svg><span>시뮬레이션 시작</span></button>
        <button id="restart" class="quiet icon-button" title="재생 위치 초기화" aria-label="재생 위치 초기화"><svg><use href="#icon-reset"/></svg></button>
      </div>
      <div class="scrubber"><input id="timeline" type="range" min="0" step="any" value="0" aria-label="재생 위치" disabled><output id="time" for="timeline"></output></div>
      <select id="speed" aria-label="재생 속도" title="재생 속도"><option value="0.25">0.25×</option><option value="0.5">0.5×</option><option value="1" selected>1×</option><option value="1.5">1.5×</option><option value="2">2×</option></select>
      <button id="peak" class="quiet" title="비교 중인 건물의 최상층 최대 변위 발생 시점으로 이동" disabled>최대 변위 시점</button>
    </div>
    <section class="quick-results" aria-label="시뮬레이션 핵심 결과">
      <p id="quick-status" role="status">시뮬레이션 대기 중</p>
      <div id="quick-comparison" hidden></div>
      <button id="quick-report" class="quiet" hidden>요약 보고서</button>
    </section>
  </section>

  <aside class="panel drawer" id="drawer" aria-labelledby="drawer-heading" hidden>
    <div class="drawer-head"><h2 id="drawer-heading" tabindex="-1"></h2><button id="close-drawer" class="quiet icon-button" aria-label="패널 닫기">✕</button></div>
    <div class="drawer-body">
      <section class="settings" data-panel="building" hidden>
        <div class="field setting-name"><label for="type">건물 유형</label><span class="hint" tabindex="0" aria-describedby="type-help">?<span id="type-help" role="tooltip">유형마다 외관, 층 높이, 대표 질량과 강성이 다릅니다.</span></span></div>
        <select id="type" aria-describedby="type-help"><option value="office">현대식 유리 오피스</option><option value="apartment">공동주택 아파트</option><option value="steel">철골 구조 건물</option></select>
        <div id="building-ranges"></div>
        <h3 class="section-title">내진 설계 기술</h3>
        <label class="tech"><span><b>내진 보강 · 가새</b><small>가새가 횡력을 나누어 층 강성 증가</small></span><input type="checkbox" id="brace" checked><span class="switch"></span></label>
        <label class="tech"><span><b>면진 설계 · 면진 받침</b><small>기초에 질량과 유연한 면진층 추가</small></span><input type="checkbox" id="isolation"><span class="switch"></span></label>
        <label class="tech"><span><b>제진 설계 · 댐퍼</b><small>층간 감쇠를 높여 진동 에너지 소산</small></span><input type="checkbox" id="damper"><span class="switch"></span></label>
      </section>
      <section class="settings" data-panel="quake" hidden>
        <label for="experiment" class="field">기본 실험 조건</label>
        <select id="experiment"><option value="custom">직접 설정</option><option value="default" selected>기본 · 내진 보강</option><option value="low">6층 · 약한 지진</option><option value="high">18층 · 강한 지진</option><option value="isolation">면진 비교</option><option value="damper">제진 비교</option><option value="control">미적용 대조 실험</option></select>
        <div id="quake-ranges"></div>
        <output id="quake-pga" class="quake-pga"></output>
        <figure class="wave-figure">
          <figcaption>지반 가속도 이력 <output id="quake-current"></output></figcaption>
          <canvas id="wave-plot" tabindex="0" aria-label="지반 가속도 이력. 재생을 시작한 뒤 그래프를 클릭해 시간 이동"></canvas>
        </figure>
        <button id="reset" class="quiet reset" type="button"><svg><use href="#icon-reset"/></svg>기본 지진 설정</button>
      </section>
      <section class="analysis" data-panel="analysis" hidden>
        <div class="metrics" aria-label="계산 결과 요약">
          <div class="metric baseline"><span>최상층 최대 · 미적용</span><strong id="peak-before"></strong><button id="floor-before" class="peak-link" aria-label="미적용 최상층의 최대 변위 시점" disabled>—</button></div>
          <div class="metric applied"><span>최상층 최대 · 적용</span><strong id="peak-after"></strong><button id="floor-after" class="peak-link" aria-label="적용 최상층의 최대 변위 시점" disabled>—</button></div>
          <div class="metric"><span>최대 변위 감소율</span><strong id="reduction"></strong></div>
          <div class="metric periods"><span>1차 고유주기</span><small>미적용</small> <b id="period-base"></b><br><small>적용</small> <b id="period-after"></b></div>
        </div>
        <div class="analysis-strip"><div class="current"><span>현재 최상층</span><span class="current-base">미적용 <b id="current-before">—</b></span><span class="current-design">적용 <b id="current-after">—</b></span><small>mm</small></div><span id="analysis-duration"></span></div>
        <section class="safety-section" aria-labelledby="safety-heading">
          <h3 id="safety-heading">구조 안전 상태 <small>교육용</small></h3>
          <div id="live-safety" class="safety-pair"></div>
          <div class="analysis-actions"><button id="damage-view" class="quiet" aria-pressed="false" disabled>손상 보기</button><button id="collapse-seek" class="quiet" hidden>위험 시점</button><button id="collapse-play" class="quiet" disabled>붕괴 과정 재생</button><button id="results-open" class="quiet" disabled>최종 결과</button></div>
          <div id="comparison-table"></div>
        </section>
        <section class="story-section" aria-labelledby="story-heading">
          <div class="story-head"><h3 id="story-heading">층별 응답</h3><label for="story-floor">선택 층</label><select id="story-floor"></select></div>
          <div id="story-response"></div>
        </section>
        <div class="graph-section">
          <label for="chart-kind" class="field">분석 항목</label>
          <select id="chart-kind"><option value="">그래프 선택</option><option value="time">시간별 최상층 변위</option><option value="floors">층별 최대 변위</option><option value="drift">층별 최대 층간 변위비</option><option value="shear">층별 힘 전달 · 전단력</option><option value="design">내진 기술별 최대 변위</option></select>
          <div id="graph-content" hidden>
            <div class="chart-wrap"><canvas id="plot" tabindex="0"></canvas></div>
            <div class="analysis-note" id="analysis-note"></div>
            <details class="data"><summary>그래프 데이터 보기</summary><div id="data-table"></div></details>
          </div>
        </div>
      </section>
    </div>
  </aside>
</main>

<dialog id="results-dialog" class="results-dialog" aria-labelledby="results-heading">
  <form method="dialog"><button class="quiet close" aria-label="최종 결과 닫기">✕</button></form>
  <h2 id="results-heading">최종 비교 결과</h2>
  <p>동일한 지진 입력 · 등가 손상 및 붕괴 재현은 교육용입니다.</p>
  <div class="result-buildings">
    <section><h3>설계 미적용</h3><canvas id="result-scene-before" role="img" aria-label="미적용 건물의 최종 모델"></canvas><div id="result-before"></div></section>
    <section><h3>설계 적용</h3><canvas id="result-scene-after" role="img" aria-label="적용 건물의 최종 모델"></canvas><div id="result-after"></div></section>
  </div>
  <div id="result-comparison"></div>
  <div class="report-charts">
    <figure><figcaption>시간별 최상층 변위</figcaption><div class="chart-wrap"><canvas id="report-time" role="img" aria-label="시간별 최상층 변위"></canvas></div></figure>
    <figure><figcaption>층별 최대 층간 변위비</figcaption><div class="chart-wrap"><canvas id="report-drift" role="img" aria-label="층별 최대 층간 변위비"></canvas></div></figure>
  </div>
  <p id="result-explanation"></p>
  <button id="export-csv" class="quiet" type="button">결과 CSV 저장</button>
  <button id="result-replay" class="quiet"><svg><use href="#icon-play"/></svg>붕괴 과정 재생</button>
</dialog>
<dialog id="guide-dialog">
  <form method="dialog"><button class="quiet close" aria-label="안내 닫기">✕</button></form>
  <h2>계산 모델과 읽는 법</h2>
  <p>12층 유리 오피스의 기본 층고는 3.7 m, 층당 질량은 185 t, 초기 골조 층 강성은 170 MN/m입니다. 각 층에 수평 자유도 하나를 둡니다. Newmark 평균가속도법(β = ¼, γ = ½)과 Newton 반복으로 1/120초마다 평형을 풉니다.</p>
  <div class="formula">M ü + C u̇ + R(u, 이력) = −M 1 a<sub>g</sub>(t)</div>
  <dl>
    <dt>입력파와 실험 보고서</dt><dd>지진 설정의 가속도 이력에서 두 모델에 동일하게 적용한 합성 지진파를 볼 수 있습니다. 층 전단력 그래프의 부호는 힘의 방향을 나타내며, 층간 변위비는 위아래 층의 상대 변위를 모델 층고로 나눈 값입니다. 설계 미적용 값이 표시 정밀도에서 0이거나 지표가 층 번호인 경우 변화율은 ‘-’로 표시합니다.</dd>
    <dt>항복, 손상과 지지력 상실</dt><dd>유리 오피스의 대표 골조와 가새는 각각 층간변위비 0.9%, 1.2%에서 처음 항복합니다. 항복 후 접선 강성은 손상 전 탄성 강성의 6%로 두고, 반복 변형으로 누적되는 손상에 따라 양쪽 강성을 낮춥니다. 상부 중량과 층 높이로 근사한 P–Δ 효과도 복원력에 반영합니다. 항복 또는 손상 시작을 주의, 부재군 손상 0.5 이상을 위험, 기둥 손상 0.85 이상 또는 안정 여유 감소를 붕괴 위험으로 표시합니다. 기둥의 모델 한계 도달 또는 층 잔존 탄성 강성이 상부 중량/층고 이하가 되면 해석을 종료합니다. 손상 지수는 최대 부재군 손상 65%와 평균 손상 35%를 합친 상대 점수입니다.</dd>
    <dt>계산과 붕괴 연출의 범위</dt><dd>변위와 응력의 최댓값은 해석이 유효한 구간에서 집계합니다. 지지력을 잃으면 층별 바닥판과 외벽, 골조가 차례로 내려앉는 교육용 연출이 시작됩니다. 지진 입력이 먼저 끝나면 타임라인을 연장해 연출을 마칩니다. 연장 구간의 수치와 그래프는 입력 종료 시점에 머뭅니다. 건물 유형별 변형 한계 구분은 <a href="https://www.fema.gov/sites/default/files/documents/fema_hazus-earthquake-model-technical-manual-5-1.pdf#page=116">FEMA Hazus 기술 문서</a>를 참고했으며, 붕괴 후 형상은 이 앱의 시각화 가정입니다.</dd>
    <dt>힘의 전달</dt><dd>실선 화살표는 층 관성력 <b>−m(ü + a<sub>g</sub>)</b>, 점선은 층·기초 전단력의 수평 성분입니다. 전단력은 골조와 가새의 이력 복원력, 층간 감쇠력, P–Δ 효과를 합산합니다. 삼각형은 힘이 상부에서 기초로 전달되는 경로를 표시합니다. 힘 색상은 두 건물의 유효 해석 구간에서 종류별 최댓값을 기준으로 정합니다.</dd>
    <dt>구조 반응</dt><dd>등가 응력은 경로별 수평 전단력의 절댓값을 가정한 유효 면적으로 나눈 교육용 추정치입니다. 참조 면적은 골조 2.0, 가새 0.6, 댐퍼 0.4, 기초 3.0, 면진 받침 1.2 m²입니다. 보라색 마름모는 각 건물에서 가장 큰 추정 응력이 발생하는 위치를 표시합니다. 모델 위의 최대 응력 버튼으로 해당 시간에 이동할 수 있습니다. 층간변형률을 선택하면 층 사이의 변위 차이를 층 높이로 나눈 값을 볼 수 있습니다.</dd>
    <dt>모델의 한계</dt><dd>같은 층의 보와 기둥은 골조 경로 하나로 모델링합니다. 등가 응력은 경로 단위이며 개별 부재의 실제 응력, 강도 또는 안전성을 나타내지 않습니다. 기초 화살표는 최하부 연결부가 지반에 가하는 힘입니다.</dd>
    <dt>지반과 건물의 움직임</dt><dd>기본 입력은 16초의 합성 지진파입니다. 두 진동 성분을 섞고 감쇠 포락선을 적용한 뒤, 입력 종료 시 지반의 속도와 변위가 0에 가까워지도록 보정합니다. 초기 진폭과 강도 배율을 곱한 값이 최대 지반 가속도(PGA)입니다. 변형 확대는 화면의 변위에만 적용되며 두 건물은 같은 배율을 사용합니다.</dd>
  </dl>
  <p>초기 층 강성은 균일하며 한 방향 지진 입력을 사용합니다. 실제 건물의 안전성은 재료와 접합부, 기초, 지반 조건 등을 포함한 전문 구조 해석으로 판단해야 합니다.</p>
</dialog>
<script>
(() => {
  'use strict';

  const dt = 1 / 120;
  // Effective areas for educational equivalent shear stress, in m².
  const referenceAreas = { frame: 2, brace: 0.6, damper: 0.4, foundation: 3, bearing: 1.2 };
  const gravity = 9.80665;
  const types = {
    office: { name: '유리 오피스', floorHeight: 3.7, mass: 185000, stiffness: 170e6 },
    apartment: { name: '공동주택', floorHeight: 3.1, mass: 220000, stiffness: 245e6 },
    steel: { name: '철골 구조', floorHeight: 3.9, mass: 145000, stiffness: 112e6 }
  };
  // Illustrative drift ratios [damage onset, loss of the modeled member function].
  // These presets describe equivalent paths, not code acceptance criteria.
  const damageProfiles = {
    office: { beam: [0.012, 0.049], column: [0.017, 0.066], brace: [0.009, 0.043] },
    apartment: { beam: [0.009, 0.039], column: [0.013, 0.053], brace: [0.008, 0.039] },
    steel: { beam: [0.015, 0.061], column: [0.020, 0.082], brace: [0.011, 0.048] }
  };
  const damageMembers = ['beam', 'column', 'brace'];
  const yieldDrifts = { office: [0.009, 0.012], apartment: [0.006, 0.010], steel: [0.011, 0.014] };
  const hardening = 0.06;

  function assessStory(story, drift, profile, hasBrace) {
    for (const member of damageMembers) {
      if (member === 'brace' && !hasBrace) continue;
      const [onset, limit] = profile[member];
      const excursion = Math.max(0, Math.abs(drift) - onset);
      const prior = Math.max(0, Math.abs(story.drift) - onset);
      // Only increasing excursion consumes the cyclic allowance.
      story.cycles[member] += Math.max(0, excursion - prior);
      const demand = (excursion + 0.12 * story.cycles[member]) / (limit - onset);
      story[member] = Math.min(1, Math.max(story[member], demand));
    }
    story.drift = drift;
  }

  // Each storey connector contributes [s, -s; -s, s] at its endpoints.
  function assemble(connectors) {
    return {
      diag: connectors.map((value, index) => value + (connectors[index + 1] ?? 0)),
      off: connectors.slice(1).map(value => -value)
    };
  }

  function multiply(matrix, vector, index) {
    return matrix.diag[index] * vector[index]
      + (matrix.off[index - 1] ?? 0) * (vector[index - 1] ?? 0)
      + (matrix.off[index] ?? 0) * (vector[index + 1] ?? 0);
  }

  function factor(diag, off) {
    const pivot = diag.slice();
    const lower = off.map((value, index) => {
      const ratio = value / pivot[index];
      pivot[index + 1] -= ratio * value;
      return ratio;
    });
    return { pivot, lower };
  }

  function solve({ pivot, lower }, rhs, result) {
    for (let i = 1; i < rhs.length; i++) rhs[i] -= lower[i - 1] * rhs[i - 1];
    result[rhs.length - 1] = rhs[rhs.length - 1] / pivot[rhs.length - 1];
    for (let i = rhs.length - 2; i >= 0; i--) {
      result[i] = rhs[i] / pivot[i] - lower[i] * result[i + 1];
    }
  }

  function fundamentalPeriod(mass, stiffness) {
    const diag = stiffness.diag.map((value, i) => value / mass[i]);
    const off = stiffness.off.map((value, i) => value / Math.sqrt(mass[i] * mass[i + 1]));
    let low = 0;
    let high = Math.min(...diag);
    // A negative LDLᵀ pivot means the test value has crossed an eigenvalue.
    for (let step = 0; step < 52; step++) {
      const test = (low + high) / 2;
      let pivot = diag[0] - test;
      let negative = pivot <= 0;
      for (let i = 1; i < diag.length && !negative; i++) {
        pivot = diag[i] - test - off[i - 1] ** 2 / pivot;
        negative = pivot <= 0;
      }
      if (negative) high = test;
      else low = test;
    }
    return 2 * Math.PI / Math.sqrt((high + low) / 2);
  }

  function groundMotion(settings) {
    const count = Math.round(settings.duration / dt);
    const envelope = Float64Array.from({ length: count + 1 }, (_, i) => Math.sin(Math.PI * i / count) ** 1.4);
    const tilt = envelope.map((value, i) => value * (2 * i / count - 1));
    const samples = Float64Array.from({ length: count + 1 }, (_, i) => {
      const time = i * dt;
      const phase = 2 * Math.PI * time / settings.period;
      return envelope[i] * (Math.sin(phase) + 0.27 * Math.sin(phase * 1.71 + 0.8));
    });
    // Remove residual velocity and displacement using two smooth correction modes.
    const original = groundDisplacements(samples);
    const meanMode = groundDisplacements(envelope);
    const tiltMode = groundDisplacements(tilt);
    const meanWeight = original.velocity / meanMode.velocity;
    const tiltWeight = (original.values[count] - meanWeight * meanMode.values[count]) / tiltMode.values[count];
    for (let i = 0; i <= count; i++) samples[i] -= meanWeight * envelope[i] + tiltWeight * tilt[i];
    const peak = samples.reduce((max, value) => Math.max(max, Math.abs(value)), 0);
    const scale = settings.amplitude * gravity * (settings.intensity / 5) / peak;
    return samples.map(value => value * scale);
  }

  function simulate(settings, technology, ground) {
    const type = types[settings.type];
    const profile = damageProfiles[settings.type];
    const { brace, isolation, damper } = technology;
    const offset = Number(Boolean(isolation));
    const supportArea = isolation ? referenceAreas.bearing : referenceAreas.foundation;
    const n = settings.floors + offset;
    const mass = Array.from({ length: n }, () => type.mass);
    const k = type.stiffness * settings.stiffness / 100;
    const braceFraction = brace ? 1.5 : 0;
    const deviceDamping = damper ? 2.6e6 : 0;
    const frameSprings = Array.from({ length: n }, () => k);
    const braceSprings = Array.from({ length: n }, (_, i) => i < offset ? 0 : k * braceFraction);
    const dampers = Array.from({ length: n }, () => k * 0.024 + deviceDamping);
    const geometric = mass.map((_, i) => i < offset ? 0 : (n - i) * type.mass * gravity / type.floorHeight);
    const frameYield = yieldDrifts[settings.type][0] * type.floorHeight;
    const braceYield = yieldDrifts[settings.type][1] * type.floorHeight;
    if (isolation) {
      mass[0] = type.mass * 0.8;
      const totalMass = mass.reduce((sum, value) => sum + value, 0);
      const targetFrequency = 2 * Math.PI / 2.9;
      frameSprings[0] = totalMass * targetFrequency ** 2;
      dampers[0] = 2 * 0.12 * targetFrequency * totalMass;
    }
    const damping = assemble(dampers);
    const period = fundamentalPeriod(mass, assemble(frameSprings.map((value, i) => value + braceSprings[i] - geometric[i])));
    const u = new Float64Array(n);
    const v = new Float64Array(n);
    const a = new Float64Array(n);
    const next = new Float64Array(n);
    const correction = new Float64Array(n);
    const up = new Float64Array(n);
    const vp = new Float64Array(n);
    const rhs = new Float64Array(n);
    const series = new Float32Array(ground.length * n);
    const inertia = new Float32Array(series.length);
    const shear = new Float32Array(series.length);
    const braceForce = new Float32Array(series.length);
    const damperForce = new Float32Array(series.length);
    const acceleration = new Float32Array(series.length);
    const driftRatio = new Float32Array(series.length);
    const accelerationPeaks = new Float64Array(settings.floors);
    const shearPeaks = new Float64Array(settings.floors);
    const driftPeaks = new Float64Array(settings.floors);
    const framePlastic = new Float64Array(n);
    const bracePlastic = new Float64Array(n);
    const nextFramePlastic = new Float64Array(n);
    const nextBracePlastic = new Float64Array(n);
    const tangents = new Float64Array(n);
    const storyForces = new Float64Array(n);
    const storyBraceForces = new Float64Array(n);
    const yielded = new Uint8Array(ground.length * settings.floors);
    let numericStop = false;
    const peaks = new Float64Array(settings.floors);
    const peakTimes = new Float64Array(settings.floors);
    const stories = Array.from({ length: settings.floors }, () => ({
      beam: 0, column: 0, brace: 0, drift: 0, cycles: { beam: 0, column: 0, brace: 0 }
    }));
    const damage = Object.fromEntries(damageMembers.map(member => [member, new Float32Array(ground.length * settings.floors)]));
    const safety = new Uint8Array(ground.length);
    const damageIndex = new Float32Array(ground.length);
    let collapse = null;
    let count = ground.length;
    let driftFloor = 0;
    let driftTime = 0;
    let driftPeak = 0;
    let inertiaPeak = 0;
    let shearPeak = 0;
    let baseShearPeak = 0;
    let pathPeak = 0;
    let peakStress = { value: 0, time: 0, floor: -1, path: 'support' };
    function recordStress(value, step, floor, path) {
      const stress = pathStress(path, value, supportArea);
      if (stress > peakStress.value) peakStress = { value: stress, time: step * dt, floor, path };
    }

    // Bilinear response: elastic hardening spring in parallel with an elastic-plastic spring.
    function springResponse(i, drift, stiffness, limit, plastic, tentative) {
      const elasticTrial = drift - plastic[i];
      const elastic = Math.max(-limit, Math.min(limit, elasticTrial));
      tentative[i] = drift - elastic;
      const flowing = Math.abs(elasticTrial) > limit;
      tangents[i] += stiffness * (flowing ? hardening : 1);
      return stiffness * (hardening * drift + (1 - hardening) * elastic);
    }

    // Average-acceleration Newmark. Hold damage fixed while solving step equilibrium.
    const gamma = 0.5;
    const beta = 0.25;
    const displacementFactor = beta * dt ** 2;
    const velocityFactor = gamma * dt;
    for (let i = 0; i < n; i++) a[i] = -ground[0];
    for (let step = 1; step < ground.length; step++) {
      for (let i = 0; i < n; i++) {
        up[i] = u[i] + dt * v[i] + (0.5 - beta) * dt ** 2 * a[i];
        vp[i] = v[i] + (1 - gamma) * dt * a[i];
        next[i] = a[i];
      }
      let converged = false;
      for (let iteration = 0; iteration < 18; iteration++) {
        for (let i = 0; i < n; i++) {
          const drift = up[i] - (up[i - 1] ?? 0) + displacementFactor * (next[i] - (next[i - 1] ?? 0));
          tangents[i] = -geometric[i];
          const frameForce = springResponse(i, drift, frameSprings[i], i < offset ? Infinity : frameYield, framePlastic, nextFramePlastic);
          const braceForce = springResponse(i, drift, braceSprings[i], braceYield, bracePlastic, nextBracePlastic);
          storyBraceForces[i] = braceForce;
          storyForces[i] = frameForce + braceForce - geometric[i] * drift;
        }
        let error = 0;
        for (let i = 0; i < n; i++) {
          const dampingForce = multiply(damping, vp, i) + velocityFactor * multiply(damping, next, i);
          rhs[i] = -mass[i] * (ground[step] + next[i]) - dampingForce - storyForces[i] + (storyForces[i + 1] ?? 0);
          error = Math.max(error, Math.abs(rhs[i]) / mass[i]);
        }
        if (error < 1e-8) {
          converged = true;
          break;
        }
        const tangent = assemble(tangents);
        const matrix = factor(
          mass.map((value, i) => value + velocityFactor * damping.diag[i] + displacementFactor * tangent.diag[i]),
          tangent.off.map((value, i) => velocityFactor * damping.off[i] + displacementFactor * value)
        );
        solve(matrix, rhs, correction);
        for (let i = 0; i < n; i++) next[i] += correction[i];
      }
      if (!converged) {
        numericStop = true;
        count = step;
        break;
      }
      for (let i = 0; i < n; i++) {
        u[i] = up[i] + displacementFactor * next[i];
        v[i] = vp[i] + velocityFactor * next[i];
        a[i] = next[i];
        series[step * n + i] = u[i];
        if (i >= offset) {
          if (Math.abs(u[i]) > peaks[i - offset]) {
            peaks[i - offset] = Math.abs(u[i]);
            peakTimes[i - offset] = step * dt;
          }
          const drift = Math.abs(u[i] - (u[i - 1] ?? 0)) / type.floorHeight;
          if (drift > driftPeak) {
            driftPeak = drift;
            driftFloor = i - offset;
            driftTime = step * dt;
          }
        }
      }
      for (let i = 0; i < n; i++) {
        const index = step * n + i;
        acceleration[index] = a[i] + ground[step];
        inertia[index] = -mass[i] * acceleration[index];
        const driftVelocity = v[i] - (v[i - 1] ?? 0);
        shear[index] = storyForces[i] + dampers[i] * driftVelocity;
        if (i >= offset) {
          const floor = i - offset;
          const drift = Math.abs(u[i] - (u[i - 1] ?? 0)) / type.floorHeight;
          driftRatio[index] = drift;
          driftPeaks[floor] = Math.max(driftPeaks[floor], drift);
          accelerationPeaks[floor] = Math.max(accelerationPeaks[floor], Math.abs(acceleration[index]));
          shearPeaks[floor] = Math.max(shearPeaks[floor], Math.abs(shear[index]));
          const yieldIndex = step * settings.floors + floor;
          const frameFlowed = Math.abs(nextFramePlastic[i] - framePlastic[i]) > 1e-9;
          const braceFlowed = brace && Math.abs(nextBracePlastic[i] - bracePlastic[i]) > 1e-9;
          yielded[yieldIndex] = yielded[yieldIndex - settings.floors] | Number(frameFlowed) | (Number(braceFlowed) << 1);
          braceForce[index] = storyBraceForces[i];
          damperForce[index] = deviceDamping * driftVelocity;
          inertiaPeak = Math.max(inertiaPeak, Math.abs(inertia[index]));
        }
        shearPeak = Math.max(shearPeak, Math.abs(shear[index]));
        const frameForce = shear[index] - braceForce[index] - damperForce[index];
        pathPeak = Math.max(pathPeak, Math.abs(braceForce[index]), Math.abs(damperForce[index]), Math.abs(frameForce));
        if (i === 0) {
          baseShearPeak = Math.max(baseShearPeak, Math.abs(shear[index]));
          recordStress(shear[index], step, -1, 'support');
        }
        if (i >= offset) {
          recordStress(frameForce, step, i - offset, 'frame');
          if (brace) recordStress(braceForce[index], step, i - offset, 'brace');
          if (damper) recordStress(damperForce[index], step, i - offset, 'damper');
        }
      }
      framePlastic.set(nextFramePlastic);
      bracePlastic.set(nextBracePlastic);
      let worst = 0;
      let total = 0;
      let level = 0;
      for (let floor = 0; floor < settings.floors; floor++) {
        const i = floor + offset;
        const story = stories[floor];
        assessStory(story, (u[i] - (u[i - 1] ?? 0)) / type.floorHeight, profile, brace);
        for (const member of damageMembers) {
          damage[member][step * settings.floors + floor] = story[member];
          total += story[member];
          worst = Math.max(worst, story[member]);
        }
        const frameRetained = Math.max(0.035, (1 - 0.96 * story.column) * (1 - 0.55 * story.beam));
        braceSprings[i] = k * braceFraction * (1 - 0.97 * story.brace);
        frameSprings[i] = k * frameRetained;
        const margin = frameSprings[i] + braceSprings[i] - geometric[i];
        const lost = margin <= 0 || story.column >= 0.999;
        if (lost && !collapse) {
          collapse = { time: step * dt, floor, direction: Math.sign(story.drift) || 1,
            cause: story.column >= 0.999 ? 'column' : 'stability' };
        }
        if (lost || story.column >= 0.85 || margin < 0.12 * k) level = 3;
        else if (Math.max(story.column, story.beam, story.brace) >= 0.5) level = Math.max(level, 2);
        else if (story.column > 0 || story.beam > 0 || story.brace > 0 || yielded[step * settings.floors + floor]) level = Math.max(level, 1);
      }
      safety[step] = Math.max(safety[step - 1], level);
      damageIndex[step] = 100 * (0.65 * worst + 0.35 * total / (settings.floors * (brace ? 3 : 2)));
      if (collapse) {
        count = step + 1;
        break;
      }
    }
    const peakFloor = peaks.indexOf(Math.max(...peaks));
    return { n, offset, period, peaks, peakTimes, peakFloor, series, driftPeak, driftFloor, driftTime, inertia, shear,
      braceForce, damperForce, pathPeak, inertiaPeak, shearPeak, baseShearPeak, peakStress, supportArea, count,
      acceleration, driftRatio, driftPeaks, accelerationPeaks, shearPeaks, yielded, numericStop,
      floors: settings.floors, brace, damage, damageIndex, safety, collapse, endTime: (count - 1) * dt };
  }

  function sample(values, count, stride, time, index = 0) {
    if (index < 0) return 0;
    if (time >= (count - 1) * dt) return values[(count - 1) * stride + index];
    const step = Math.max(0, Math.min(count - 1, time / dt));
    const low = Math.floor(step);
    const high = Math.min(low + 1, count - 1);
    const ratio = step - low;
    return values[low * stride + index] * (1 - ratio) + values[high * stride + index] * ratio;
  }

  function displacement(result, time, index) {
    return sample(result.series, result.count, result.n, time, index);
  }

  function force(result, kind, time, index) {
    return sample(result[kind], result.count, result.n, time, index);
  }

  function damageAt(result, member, floor, time) {
    return sample(result.damage[member], result.count, result.floors, time, floor);
  }

  function safetyAt(result, time) {
    const step = Math.min(result.count - 1, Math.max(0, Math.floor(time / dt + 1e-8)));
    return { level: result.safety[step], index: result.damageIndex[step] };
  }

  function yieldAt(result, floor, time) {
    const step = Math.min(result.count - 1, Math.max(0, Math.floor(time / dt + 1e-8)));
    return result.yielded[step * result.floors + floor];
  }

  function pathStress(path, pathForce, supportArea) {
    const area = path === 'support' ? supportArea : referenceAreas[path];
    return Math.abs(pathForce) / area / 1e6;
  }

  function groundDisplacements(acceleration) {
    const values = new Float64Array(acceleration.length);
    let velocity = 0;
    let peak = 0;
    for (let i = 1; i < values.length; i++) {
      const nextVelocity = velocity + dt * (acceleration[i - 1] + acceleration[i]) / 2;
      values[i] = values[i - 1] + dt * (velocity + nextVelocity) / 2;
      velocity = nextVelocity;
      peak = Math.max(peak, Math.abs(values[i]));
    }
    return { values, peak, velocity };
  }

  const api = { types, damageProfiles, damageMembers, damageAt, safetyAt, yieldAt, gravity, dt, groundMotion, groundDisplacements,
    simulate, displacement, force, pathStress, sample };
  if (typeof module === 'object') module.exports = api;
  else window.SeismicPhysics = api;
})();

</script>
<script>
(() => {
  'use strict';
  const colors = ['#2676c6', '#11834f', '#b98d09', '#c96317', '#ba3940'];
  const hitRegions = new WeakMap();

  function hitTest(canvas, x, y) {
    let closest = null;
    let distance = 7;
    for (const region of hitRegions.get(canvas) ?? []) {
      const [[ax, ay], [bx, by]] = region.points;
      const dx = bx - ax;
      const dy = by - ay;
      const along = Math.max(0, Math.min(1, ((x - ax) * dx + (y - ay) * dy) / (dx * dx + dy * dy || 1)));
      const gap = Math.hypot(x - ax - along * dx, y - ay - along * dy);
      if (gap <= distance) {
        closest = region;
        distance = gap;
      }
    }
    return closest;
  }
  const camera = { yaw: -0.59, tilt: 0.36, zoom: 1 };
  const views = { iso: [-0.59, 0.36], front: [0, 0.08], side: [-Math.PI / 2, 0.08] };
  const palette = {
    office: { x: 3.7, z: 3.0, glass: ['#9caeb8', '#a8bac4', '#bccad1', '#8fa3af'], metal: '#5e6970', spandrel: '#d9dee1', bays: 7 },
    apartment: { x: 4.4, z: 2.8, glass: ['#a0aeb5', '#8b9aa2', '#b4c0c5', '#acadb0'], metal: '#70787a', spandrel: '#d9dbda', bays: 6 },
    steel: { x: 4.0, z: 3.1, glass: ['#a1abb2'], metal: '#59646d', spandrel: '#a4adb4', bays: 4 }
  };

  function canvasContext(canvas) {
    const { width, height } = canvas.getBoundingClientRect();
    const scale = Math.min(2, window.devicePixelRatio || 1);
    const pixelsWide = Math.round(width * scale);
    const pixelsHigh = Math.round(height * scale);
    if (canvas.width !== pixelsWide || canvas.height !== pixelsHigh) {
      canvas.width = pixelsWide;
      canvas.height = pixelsHigh;
    }
    const ctx = canvas.getContext('2d');
    ctx.setTransform(scale, 0, 0, scale, 0, 0);
    ctx.clearRect(0, 0, width, height);
    return { ctx, width, height };
  }

  function polygon(ctx, points, fill, stroke, weight = 1) {
    ctx.beginPath();
    points.forEach(([x, y], i) => i ? ctx.lineTo(x, y) : ctx.moveTo(x, y));
    ctx.closePath();
    if (fill) { ctx.fillStyle = fill; ctx.fill(); }
    if (stroke) { ctx.lineWidth = weight; ctx.strokeStyle = stroke; ctx.stroke(); }
  }

  function line(ctx, a, b, stroke, weight = 1) {
    ctx.beginPath();
    ctx.moveTo(a[0], a[1]);
    ctx.lineTo(b[0], b[1]);
    ctx.strokeStyle = stroke;
    ctx.lineWidth = weight;
    ctx.stroke();
  }

  function grade(value, peak) {
    return colors[Math.min(4, Math.floor(5 * Math.abs(value) / (peak || 1)))];
  }

  function arrow(ctx, origin, axis, value, peak, limit, dashed) {
    const ratio = Math.min(1, Math.abs(value) / (peak || 1));
    if (ratio < 0.012) return;
    const length = Math.sign(value) * (4 + ratio * limit);
    const tip = origin.map((position, i) => position + axis[i] * length / 2);
    const tail = origin.map((position, i) => position - axis[i] * length / 2);
    const sign = Math.sign(value);
    const head = Math.min(6, Math.abs(length) * 0.58);
    const joint = tip.map((position, i) => position - axis[i] * sign * head);
    const color = grade(value, peak);
    line(ctx, tail, tip, '#f9fcfce8', 4);
    if (dashed) ctx.setLineDash([3, 2]);
    line(ctx, tail, tip, color, 1.7);
    ctx.setLineDash([]);
    polygon(ctx, [tip, [joint[0] - axis[1] * head * 0.46, joint[1] + axis[0] * head * 0.46],
      [joint[0] + axis[1] * head * 0.46, joint[1] - axis[0] * head * 0.46]], color);
  }

  function flowMarker(ctx, points, phase, color) {
    const lengths = points.slice(1).map(([x, y], i) => Math.hypot(x - points[i][0], y - points[i][1]));
    let remaining = lengths.reduce((total, length) => total + length, 0) * (phase - Math.floor(phase));
    for (let i = 0; i < lengths.length; i++) {
      const length = lengths[i];
      if (remaining > length) { remaining -= length; continue; }
      if (length < 0.5) return;
      const [x, y] = points[i];
      const axis = points[i + 1].map((position, index) => (position - points[i][index]) / length);
      const tip = [x + axis[0] * remaining, y + axis[1] * remaining];
      const tail = [tip[0] - 6 * axis[0], tip[1] - 6 * axis[1]];
      polygon(ctx, [tip, [tail[0] - axis[1] * 2.8, tail[1] + axis[0] * 2.8],
        [tail[0] + axis[1] * 2.8, tail[1] - axis[0] * 2.8]], color, '#f8fbfc', 0.8);
      return;
    }
  }

  function deformationScale(state) {
    if (state.deform !== 'enlarged') return Number(state.deform);
    const { before, after, settings, groundDisp } = state;
    const floorHeight = window.SeismicPhysics.types[settings.type].floorHeight;
    const travel = Math.max(...before.peaks, ...after.peaks) + groundDisp.peak;
    return Math.max(1, Math.min(18, Math.floor(18 * floorHeight / Math.max(0.01, travel)) / 10));
  }

  const collapseDuration = 3.2;
  const collapseParts = {
    slab: [0.21, 0.24, false], facade: [0.10, 0.08, true], window: [0.22, 0.12, true],
    beam: [0.25, 0.19, true], column: [0, 0.15, true], brace: [0.16, 0.22, true],
    damper: [0.23, 0.25, true], roof: [0.22, 0.32, false], equipment: [0.34, 0.4, false]
  };

  function collapseElapsed(result, time) {
    return result.collapse ? Math.max(0, Math.min(collapseDuration, time - result.collapse.time)) : 0;
  }

  function smooth(value) {
    const fraction = Math.min(1, Math.max(0, value));
    return fraction * fraction * (3 - 2 * fraction);
  }

  function debrisProjection(project, elapsed, loss, floor, floors, ground, footprint, kind, face = 0, piece = 0) {
    const [delay, height, folds] = collapseParts[kind];
    const distance = Math.abs(floor - loss.floor) / floors;
    const begins = 0.31 + 0.74 * distance + delay + (floor < loss.floor ? 0.23 : 0) + (piece % 3) * 0.045;
    const fall = smooth((elapsed - begins) / (collapseDuration - begins));
    const buckle = smooth(elapsed / 0.48) * (1 - fall);
    const phase = (floor + 1) * 2.39996 + face * 1.53 + delay * 7 + piece * 0.73;
    const plate = kind === 'roof' || kind === 'slab';
    const finalAngle = Math.sin(phase) * (plate ? 0.22 : 0.095);
    const spread = plate ? 0.54 : 0.36;
    const axisX = face >= 2;
    const turn = axisX ? face === 2 ? -1 : 1 : face === 0 ? -1 : 1;
    const originY = 0.48 + floor + (folds ? 0.46 : 0);
    return (x, y, z) => {
      const relativeX = x - ground;
      const rise = y - originY;
      const folded = folds ? rise * 0.85 * turn : 0;
      const targetX = 0.84 * relativeX + spread * Math.sin(phase) - finalAngle * z + (axisX ? folded : 0);
      const targetZ = 0.87 * z + spread * Math.cos(phase) + finalAngle * relativeX + (axisX ? 0 : folded);
      const pileHeight = 0.48 + height + 0.19 * (floor / floors) + Math.sin(phase) * 0.045;
      const targetY = pileHeight + (folds ? 0.12 : 0.28) * rise
        + (plate ? 0.055 : 0.025) * (relativeX * Math.sin(phase) + z * Math.cos(phase));
      const buckleOffset = loss.direction * buckle * Math.min(0.6, Math.max(0, y - loss.floor - 0.48) * 0.075);
      const restX = Math.max(-footprint.x - 0.64, Math.min(footprint.x + 0.64, targetX));
      const restZ = Math.max(-footprint.z - 0.64, Math.min(footprint.z + 0.64, targetZ));
      const restY = Math.max(0.38, Math.min(0.70 + Math.min(0.41, floors * 0.026), targetY));
      return project(ground + relativeX + (restX - relativeX) * fall + buckleOffset,
        y + (restY - y) * fall, z + (restZ - z) * fall);
    };
  }

  function render(canvas, state) {
    const { ctx, width, height } = canvasContext(canvas);
    const { settings, before, after, time, compare, frame, response, responseMetric, forces, groundDisp, ready, selectedFloor, inspectFloor,
      damageView, selectedMember, resultSide } = state;
    const view = resultSide ? { yaw: views.iso[0], tilt: views.iso[1], zoom: 1 } : camera;
    const { floors, type } = settings;
    const mat = palette[type];
    const typeInfo = window.SeismicPhysics.types[type];
    const { displacement: real, force, pathStress, sample, damageAt, yieldAt } = window.SeismicPhysics;
    const hits = [];
    hitRegions.set(canvas, hits);
    const canInspect = ready && !resultSide && (damageView || forces || response || frame);
    const widest = compare ? width / 2 : width;
    const sceneHeight = height * (resultSide ? 0.81 : 1) - (resultSide ? 4 : 145);
    const size = Math.min(widest / (mat.x * 2 + 6.3), sceneHeight / (floors * Math.cos(view.tilt) + 4.9)) * view.zoom;
    const baseY = height / 2 + (resultSide ? 0 : 19) + size * floors * Math.cos(view.tilt) / 2;
    const sin = Math.sin(view.yaw);
    const cos = Math.cos(view.yaw);
    const tilt = Math.sin(view.tilt);
    const up = Math.cos(view.tilt);
    const commonPeak = Math.max(before.driftPeak, after.driftPeak);
    const shearPeak = Math.max(before.shearPeak, after.shearPeak);
    const inertiaPeak = Math.max(before.inertiaPeak, after.inertiaPeak);
    const pathPeak = Math.max(before.pathPeak, after.pathPeak);
    const stressPeak = Math.max(before.peakStress.value, after.peakStress.value);
    const stressMode = ready && response && responseMetric === 'stress';
    const motion = deformationScale(state) / typeInfo.floorHeight;
    const depth = (x, z) => x * sin + z * cos;
    const axisLength = Math.hypot(cos, sin * tilt);
    const forceAxis = [cos / axisLength, sin * tilt / axisLength];
    const stageEdge = height - 36;

    if (compare) {
      ctx.setLineDash([4, 6]);
      line(ctx, [width / 2, 12], [width / 2, stageEdge], '#c2cdd4', 1);
      ctx.setLineDash([]);
    }

    function drawBuilding(result, technology, center, key, accent) {
      ctx.save();
      ctx.beginPath();
      ctx.rect(center - widest / 2 + 1, 0, widest - 2, height - 3);
      ctx.clip();
      const loss = result.collapse;
      const showForces = forces && time <= result.endTime + 1e-8;
      const elapsed = resultSide && loss ? collapseDuration : collapseElapsed(result, time);
      const disassembling = elapsed > 0.31;
      const groundTime = loss && !resultSide ? Math.min(time, loss.time + collapseDuration) : time;
      const ground = sample(groundDisp.values, groundDisp.values.length, 1, groundTime) * motion;
      const surfaces = [];
      function project(x, y, z) {
        const projected = [center + size * (x * cos - z * sin), baseY + size * (-y * up + depth(x, z) * tilt)];
        if (disassembling) projected.push(depth(x, z) * up + y * tilt);
        return projected;
      }
      const pose = (kind, floor, face, piece) => elapsed
        ? debrisProjection(project, elapsed, loss, floor, floors, ground, mat, kind, face, piece) : project;
      function drawSurface(points, fill, stroke, weight) {
        if (!disassembling || points[0].length < 3) { polygon(ctx, points, fill, stroke, weight); return; }
        const order = points.reduce((sum, point) => sum + point[2], 0) / points.length;
        surfaces.push({ order, paint: () => polygon(ctx, points, fill, stroke, weight) });
      }
      function drawEdge(a, b, color, weight, dashed = false) {
        const paint = () => {
          if (dashed) ctx.setLineDash([4, 2]);
          line(ctx, a, b, color, weight);
          if (dashed) ctx.setLineDash([]);
        };
        if (!disassembling) paint();
        else surfaces.push({ order: (a[2] + b[2]) / 2 + 0.014, paint });
      }

      for (let i = -12; i <= 12; i++) {
        const coordinate = i * 1.25;
        line(ctx, project(coordinate + ground, -0.64, -15), project(coordinate + ground, -0.64, 15), i ? '#c8d3db' : '#aebec9', 0.6);
        line(ctx, project(-15 + ground, -0.64, coordinate), project(15 + ground, -0.64, coordinate), i ? '#c8d3db' : '#aebec9', 0.6);
      }
      const faces = [
        { points: [[-1, 1], [1, 1]], near: cos, dark: 0 },
        { points: [[1, -1], [-1, -1]], near: -cos, dark: 0 },
        { points: [[1, 1], [1, -1]], near: sin, dark: 1 },
        { points: [[-1, -1], [-1, 1]], near: -sin, dark: 1 }
      ];
      function shell(x, z, y, height, shift, topColor, wallColor, edge, centerZ = 0, projectShell = project) {
        for (const face of faces) {
          if (face.near <= 0.001) continue;
          const [[ax, az], [bx, bz]] = face.points;
          drawSurface([
            projectShell(ax * x + shift, y, az * z + centerZ),
            projectShell(bx * x + shift, y, bz * z + centerZ),
            projectShell(bx * x + shift, y + height, bz * z + centerZ),
            projectShell(ax * x + shift, y + height, az * z + centerZ)
          ], face.dark ? '#68727a' : wallColor, edge, 0.75);
        }
        drawSurface([[-1, -1], [1, -1], [1, 1], [-1, 1]].map(
          ([px, pz]) => projectShell(px * x + shift, y + height, pz * z + centerZ)
        ), topColor, edge, 0.85);
      }

      shell(mat.x + 0.85, mat.z + 0.85, -0.62, 0.38, ground, '#818c93', '#58646d', '#525d64');
      const base = 0.48;
      const baseShift = result.offset ? real(result, time, 0) * motion : 0;
      const reaction = force(result, 'shear', time, 0);
      function pathColor(path, value, drift, neutral) {
        if (stressMode) return grade(pathStress(path, value, result.supportArea), stressPeak);
        if (ready && response && path !== 'support') return grade(drift, commonPeak);
        return showForces && Math.abs(value) > pathPeak * 0.012 ? grade(value, pathPeak) : neutral;
      }
      const supportColor = pathColor('support', reaction, 0, '#67737a');
      const supportHot = stressMode && result.peakStress.path === 'support';
      if (result.offset) {
        for (const z of [-mat.z * 0.78, mat.z * 0.78]) {
          for (const x of [-mat.x * 0.78, 0, mat.x * 0.78]) {
            for (let layer = 0; layer < 5; layer++) {
              shell(0.39, 0.34, -0.2 + layer * 0.12, 0.073, ground + x + baseShift * layer / 4,
                layer % 2 ? '#a1a9ad' : supportColor, supportColor, supportHot ? '#6c3d80' : supportColor, z);
            }
          }
        }
      } else {
        shell(mat.x * 0.86, mat.z * 0.86, -0.24, 0.60, ground, '#AEB8BF', supportColor, supportHot ? '#6c3d80' : supportColor);
      }
      shell(mat.x + 0.26, mat.z + 0.26, base - 0.12, 0.18, baseShift + ground, '#aab3b9', '#626f78', '#66737c');

      const open = frame || type === 'steel';
      const arrows = [];
      const markers = [];
      let stressMarker = null;
      const routes = [];
      const dominant = Math.max(...faces.map(face => face.near));
      for (let floor = 0; floor < floors; floor++) {
        const index = floor + result.offset;
        const previous = real(result, time, index - 1);
        const current = real(result, time, index);
        const y = base + floor;
        const drift = Math.abs(current - previous) / typeInfo.floorHeight;
        const storyShear = force(result, 'shear', time, index);
        const braceForce = force(result, 'braceForce', time, index);
        const damperForce = force(result, 'damperForce', time, index);
        const frameForce = storyShear - braceForce - damperForce;
        const member = pathColor('frame', frameForce, drift, mat.metal);
        const damages = ready ? {
          beam: damageAt(result, 'beam', floor, time),
          column: damageAt(result, 'column', floor, time),
          brace: damageAt(result, 'brace', floor, time)
        } : null;
        function memberLine(name, a, b, color, weight) {
          const intensity = damages?.[name] ?? 0;
          const failureZone = loss && time >= loss.time && loss.floor === floor && name === 'column';
          const selected = selectedMember?.key === key && selectedMember.floor === floor && selectedMember.member === name;
          const yielded = response && Boolean(yieldAt(result, floor, time) & (name === 'brace' ? 2 : 1));
          if (selected) drawEdge(a, b, '#fff', weight + 3);
          if (failureZone || intensity >= 0.999) {
            color = '#aa2639';
          } else if (intensity >= 0.5) color = '#cb5a14';
          else if (intensity > 0) color = '#b18603';
          else if (yielded) color = '#98701b';
          drawEdge(a, b, color, (intensity > 0 || selected || failureZone || yielded) ? Math.max(2, weight) + 0.6 : weight,
            failureZone || intensity >= 0.999);
          if (canInspect) hits.push({ key, floor, member: name, points: [a, b] });
        }
        const phase = time * 2.8 - (floors - floor - 1) * 0.15;
        const highlight = !elapsed && !resultSide && (floor === (selectedFloor?.floor ?? inspectFloor) || (response && floor === result.driftFloor));
        const hotPath = !elapsed && stressMode && floor === result.peakStress.floor ? result.peakStress.path : '';
        if (disassembling) {
          for (let section = 0; section < 4; section++) {
            const x = section % 2 ? 0.49 : -0.49;
            const z = section < 2 ? 0.49 : -0.49;
            shell(mat.x * 0.49, mat.z * 0.49, y, 0.08, previous * motion + ground + x * mat.x,
              section % 2 ? '#a5afb5' : '#b8c0c4', '#73818a', '#79868e', z * mat.z, pose('slab', floor, section));
          }
        }
        if (open) {
          if (!disassembling) shell(mat.x, mat.z, y, 0.08, previous * motion + ground, '#b1b9beac', '#818e96', '#8a979f');
          // Interior columns remain visible when the facade is removed.
          for (const x of [-mat.x * 0.42, mat.x * 0.42]) {
            for (const z of [-mat.z * 0.37, mat.z * 0.37]) {
              const pillar = pose('column', floor, z < 0 ? 0 : 2);
              memberLine('column', pillar(x + previous * motion + ground, y, z),
                pillar(x + current * motion + ground, y + 1, z), member, 1.8);
            }
          }
        }
        for (const [faceIndex, face] of faces.entries()) {
          if (!disassembling && face.near <= 0.001) continue;
          const [[ax, az], [bx, bz]] = face.points;
          const projectParts = {
            facade: pose('facade', floor, faceIndex), window: pose('window', floor, faceIndex), beam: pose('beam', floor, faceIndex),
            column: pose('column', floor, faceIndex), brace: pose('brace', floor, faceIndex), damper: pose('damper', floor, faceIndex)
          };
          function point(u, v, extension = 0, kind = 'facade', projectPiece = projectParts[kind]) {
            const x = (ax + (bx - ax) * u) * mat.x + (ax + bx) * extension / 2;
            const z = (az + (bz - az) * u) * mat.z + (az + bz) * extension / 2;
            return projectPiece(x + (previous + (current - previous) * v) * motion + ground, y + v, z);
          }
          function patch(u, v, right, top, fill, border, extension = 0, kind = 'facade', projectPiece = projectParts[kind]) {
            drawSurface([point(u, v, extension, kind, projectPiece), point(right, v, extension, kind, projectPiece),
              point(right, top, extension, kind, projectPiece), point(u, top, extension, kind, projectPiece)], fill, border, 0.55);
          }
          const bays = mat.bays - face.dark;
          if (!open) {
            const wallColor = face.dark ? '#8e9aa1' : '#AEB8BF';
            if (!disassembling) patch(0, 0, 1, 1, wallColor, '#78858D');
            for (let bay = 0; bay < bays; bay++) {
              const left = bay / bays;
              const right = (bay + 1) / bays;
              const windowColor = mat.glass[(floor * 11 + bay * 7 + (floor + bay) % 3) % mat.glass.length];
              const inset = type === 'apartment' ? 0.022 : 0.005;
              const windowPose = disassembling ? pose('window', floor, faceIndex, bay) : projectParts.window;
              if (disassembling) patch(left, 0, right, 1, wallColor, '#78858D', 0, 'facade', pose('facade', floor, faceIndex, bay));
              patch(left + inset, 0.16, right - inset, 0.91, windowColor, '#758691', elapsed ? 0.025 : 0, 'window', windowPose);
              if (type === 'office') {
                const glazingDepth = elapsed ? 0.03 : 0;
                patch(left + inset, 0.51, right - inset, 0.88, '#ecf5fa30', undefined, glazingDepth, 'window', windowPose);
                drawEdge(point(left + inset, 0.47, glazingDepth, 'window', windowPose),
                  point(right - inset, 0.47, glazingDepth, 'window', windowPose), '#edf5f66e', 0.52);
              } else if (face.dark === 0 && bay % 2 === 0) {
                patch(left, 0.11, right, 0.21, '#c0c3c3', '#686f71', 0.35);
                patch(left, 0.23, right, 0.45, '#afc0c990', '#788992', 0.35);
              }
            }
            if (face.dark && !disassembling) patch(0, 0, 1, 1, '#26364046');
          } else {
            patch(0, 0.02, 1, 0.14, '#89949b', '#5c6870');
          }
          patch(0, 0.89, 1, 1, mat.spandrel, '#78858d77', 0.08);
          if (member !== mat.metal || canInspect || damageView || elapsed)
            memberLine('beam', point(0, 0.93, 0, 'beam'), point(1, 0.93, 0, 'beam'), member, hotPath === 'frame' ? 3.2 : 2.1);
          if (!elapsed && (damages?.column ?? 0) >= 0.5) {
            patch(0, 0.02, 1, 0.94, '#e7564a23', '#9f273c');
            for (const u of [0.04, 0.5, 0.96]) {
              const [x, y] = point(u, 0.93);
              polygon(ctx, [[x, y - 4], [x + 4, y], [x, y + 4], [x - 4, y]], '#fff3ec', '#a42a3f');
            }
          }
          for (let column = 0; column <= (open ? bays : 2); column++) {
            const u = column / (open ? bays : 2);
            memberLine('column', point(u, 0, 0, 'column'), point(u, 1, 0, 'column'), member, hotPath === 'frame' ? 3 : open ? 2.4 : member === mat.metal ? 1.1 : 1.65);
          }
          if (technology.brace) {
            const from = face.dark ? 0.25 : 0.07;
            const to = face.dark ? 0.75 : 0.29;
            const braceColor = pathColor('brace', braceForce, drift, '#49555e');
            for (const [start, end] of [[from, to], [to, from]]) {
              const a = point(start, 0.08, 0.12, 'brace');
              const b = point(end, 0.92, 0.12, 'brace');
              drawEdge(a, b, '#f4f6f7', 3.4);
              memberLine('brace', a, b, braceColor, hotPath === 'brace' ? 3.4 : 2);
            }
            if (showForces && face.near === dominant && Math.abs(braceForce) > pathPeak * 0.045) {
              const [bottom, top] = braceForce > 0 ? [to, from] : [from, to];
              routes.push([[point(top, 0.92, 0.12), point(bottom, 0.08, 0.12)], phase + 0.35, grade(braceForce, pathPeak)]);
            }
          }
          if (technology.damper) {
            const damperColor = pathColor('damper', damperForce, drift, '#48545c');
            const a = point(0.58, 0.09, 0.16, 'damper');
            const b = point(0.9, 0.91, 0.16, 'damper');
            drawEdge(a, b, '#f8fafb', 3);
            drawEdge(a, b, damperColor, 1.7);
            drawEdge(point(0.68, 0.35, 0.17, 'damper'), point(0.8, 0.66, 0.17, 'damper'), damperColor, hotPath === 'damper' ? 6 : 4.6);
            if (showForces && face.near === dominant && Math.abs(damperForce) > pathPeak * 0.045) {
              routes.push([[point(0.9, 0.91, 0.16), point(0.58, 0.09, 0.16)], phase + 0.5, grade(damperForce, pathPeak)]);
            }
          }
          if (showForces && face.near === dominant && Math.abs(frameForce) > pathPeak * 0.045) {
            const towardRight = frameForce * forceAxis[0] >= 0;
            const firstIsRight = point(0, 1)[0] > point(1, 1)[0];
            const corner = towardRight === firstIsRight ? 0 : 1;
            routes.push([[point(0.5, 0.93), point(corner, 0.93), point(corner, 0.04)], phase, grade(frameForce, pathPeak)]);
          }
          if (hotPath && face.near === dominant) {
            const [u, v] = hotPath === 'brace' ? [face.dark ? 0.5 : 0.18, 0.5]
              : hotPath === 'damper' ? [0.74, 0.5] : [0.5, 0.93];
            stressMarker = point(u, v, 0.16);
          }
          if (highlight) {
            const a = point(0, 0.99);
            const b = point(1, 0.99);
            line(ctx, a, b, '#ffffff', 3.8);
            line(ctx, a, b, accent, 2);
            if (face.near === dominant) markers.push([a[0] < b[0] ? a : b, floor]);
          }
        }
        if (showForces) {
          const sensor = project(current * motion + ground, y + 0.87, 0);
          const shearSensor = project((previous + current) * motion / 2 + ground, y + 0.45, 0);
          const footprint = size * (Math.abs(cos) * mat.x + Math.abs(sin) * mat.z);
          const spacing = Math.min(widest / 2 - 14, footprint + 17);
          arrows.push([[sensor[0] - spacing, sensor[1]], force(result, 'inertia', time, index), inertiaPeak, false]);
          arrows.push([[shearSensor[0] + spacing, shearSensor[1]], storyShear, shearPeak, true]);
        }
      }
      const roofShift = real(result, time, result.n - 1) * motion + ground;
      const roof = floors + base;
      const roofX = mat.x + 0.1;
      const roofZ = mat.z + 0.1;
      if (disassembling) {
        for (let section = 0; section < 4; section++) {
          const x = (section % 2 ? 0.5 : -0.5) * roofX;
          const z = (section < 2 ? 0.5 : -0.5) * roofZ;
          shell(roofX / 2, roofZ / 2, roof - 0.04, 0.15, roofShift + x,
            section % 2 ? '#b1bac0' : '#c7cdd1', '#79858d', '#65737b', z, pose('roof', floors, section));
        }
      } else {
        shell(roofX, roofZ, roof - 0.04, 0.15, roofShift, '#c7cdd1', '#79858d', '#65737b', 0, pose('roof', floors));
      }
      shell(mat.x * 0.43, mat.z * 0.48, roof + 0.11, 0.44, roofShift - mat.x * 0.13, '#d9dee1', '#929ea6', '#7b8991', 0, pose('equipment', floors));
      if (type === 'office') {
        for (const x of [0.15, 0.47]) {
          shell(mat.x * 0.12, mat.z * 0.15, roof + 0.11, 0.3, roofShift + mat.x * x, '#cdd4d8', '#8d9aa2', '#82929b', mat.z * 0.53, pose('equipment', floors));
        }
      }
      surfaces.sort((a, b) => a.order - b.order);
      for (const surface of surfaces) surface.paint();
      ctx.font = '10px monospace';
      ctx.fillStyle = '#495c69';
      const location = project(mat.x + 0.1 + roofShift, roof + 0.11, mat.z + 0.1);
      if (!ready && view.zoom === 1 && widest > 250) {
        line(ctx, location, [location[0] + 15, location[1] - 8], '#8396a1', 0.65);
        ctx.fillText(floors + 'F', location[0] + 18, location[1] - 8);
      }
      if (showForces) {
        const limit = Math.min(44, widest * 0.13);
        for (const [origin, value, peak, dashed] of arrows) {
          const margin = Math.min(28, 5 + limit / 2);
          origin[0] = Math.min(center + widest / 2 - margin, Math.max(center - widest / 2 + margin, origin[0]));
          arrow(ctx, origin, forceAxis, value, peak, limit, dashed);
        }
        const baseArrow = project(ground, -0.5, 0);
        arrow(ctx, [baseArrow[0], Math.min(stageEdge - 5, baseArrow[1] + 14)], forceAxis, reaction, shearPeak, limit * 1.25, true);
        if (Math.abs(reaction) > pathPeak * 0.045) {
          routes.push([[project(ground + baseShift, base, mat.z), project(ground, -0.24, mat.z)], time * 2.8, grade(reaction, pathPeak)]);
        }
        for (const [path, phase, color] of routes) flowMarker(ctx, path, phase, color);
      }
      if (supportHot && !elapsed) stressMarker = project(ground + baseShift / 2, 0.04, mat.z);
      if (stressMarker) {
        const [x, y] = stressMarker;
        polygon(ctx, [[x, y - 7], [x + 7, y], [x, y + 7], [x - 7, y]], '#f9f2fd', '#6c3d80', 2);
      }
      for (const [position, floor] of markers) {
        const label = (floor === result.peakFloor ? '◆ ' : '• ') + (floor + 1) + '층';
        ctx.font = 'bold 10px "Segoe UI", sans-serif';
        const labelWidth = ctx.measureText(label).width + 8;
        const x = Math.max(center - widest / 2 + 5, Math.min(center + widest / 2 - labelWidth - 5, position[0] - labelWidth - 5));
        const y = Math.max(67, Math.min(stageEdge - 15, position[1] - 8));
        line(ctx, position, [x + labelWidth, y + 7], accent, 1);
        ctx.fillStyle = '#fff';
        ctx.fillRect(x, y, labelWidth, 15);
        ctx.fillStyle = accent;
        ctx.fillText(label, x + 4, y + 11);
      }
      ctx.restore();
    }

    if (compare || resultSide === 'before') drawBuilding(before, {}, compare ? width / 4 : width / 2, 'before', '#a64b24');
    if (resultSide !== 'before') drawBuilding(after, settings, compare ? width * 0.75 : width / 2, 'after', '#08717c');
  }

  window.SeismicModel = { camera, views, render, canvasContext, deformationScale, hitTest, collapseDuration, collapseElapsed };
})();

</script>
<script>
(() => {
  'use strict';
  const physics = window.SeismicPhysics;
  const model = window.SeismicModel;
  const $ = id => document.getElementById(id);
  const canvas = $('scene');
  const plot = $('plot');
  const wavePlot = $('wave-plot');
  const drawer = $('drawer');
  const workspace = document.querySelector('.workspace');
  const viewer = document.querySelector('.viewer');
  const overlay = matchMedia('(max-width: 940px)');
  const panelButtons = [...document.querySelectorAll('[data-open]')];
  const panels = [...document.querySelectorAll('[data-panel]')];
  const panelTitles = { building: '건물 설정', quake: '지진 설정', analysis: '구조 분석' };
  const afterColor = '#087e8a';
  const beforeColor = '#b85127';
  const ranges = [
    ['building-ranges', 'floors', '건물 층수', 3, 20, 1, 12, '층', 0],
    ['building-ranges', 'stiffness', '구조 강성', 50, 180, 5, 100, '%', 0],
    ['quake-ranges', 'amplitude', '가속도 진폭', 0.03, 0.65, 0.01, 0.22, 'g', 2],
    ['quake-ranges', 'period', '지진파 주기', 0.25, 3.5, 0.05, 1.65, 's', 2],
    ['quake-ranges', 'duration', '지속 시간', 4, 32, 1, 16, 's', 0],
    ['quake-ranges', 'intensity', '지진 강도', 1, 10, 1, 5, '/ 10', 0]
  ];
  const technologies = ['brace', 'isolation', 'damper'];
  const memberNames = { beam: '보', column: '기둥', brace: '가새', frame: '골조', damper: '댐퍼' };
  const safetyNames = ['정상', '주의', '위험', '붕괴 위험'];
  const help = {
    floors: '층수를 바꾸면 모델의 높이와 운동을 계산하는 층의 수가 함께 바뀝니다.',
    stiffness: '건물 유형의 기본 층 강성에 곱하는 비율입니다.',
    amplitude: '강도 배율을 적용하기 전의 최대 지반 가속도입니다. 1 g는 약 9.81 m/s²입니다.',
    period: '합성 지진파의 주된 진동이 한 번 반복되는 시간입니다.',
    duration: '같은 지진 입력을 두 건물에 적용하는 시간입니다.',
    intensity: '입력 가속도를 조절하는 실험용 척도입니다. 5에서 진폭을 그대로 사용합니다.'
  };
  const chartNames = { time: '최상층 시간별 수평 변위', floors: '층별 최대 수평 변위', drift: '층별 최대 층간 변위비',
    shear: '층별 전단력 · 현재 시점', design: '설계 기술별 최상층 최대 변위' };
  const storyCharts = {
    floors: { label: '변위 (mm)', peaks: 'peaks', series: 'series', factor: 1000 },
    drift: { label: '층간 변위비 (%)', peaks: 'driftPeaks', series: 'driftRatio', factor: 100 },
    shear: { label: '현재 전단력 (kN)', peaks: 'shearPeaks', series: 'shear', factor: 0.001 }
  };
  const experiments = {
    default: {}, low: { floors: 6, amplitude: 0.1, intensity: 3 },
    high: { floors: 18, amplitude: 0.45, intensity: 8 },
    isolation: { brace: false, isolation: true },
    damper: { brace: false, damper: true },
    control: { brace: false }
  };
  const state = { time: 0, compare: true, frame: false, response: false, forces: false, running: false, ready: false,
    deform: 'enlarged', speed: 1, selectedFloor: null, inspectFloor: null, responseMetric: 'drift', chart: '', panel: '',
    damageView: false, collapseReplay: false, selectedMember: null, completed: false };
  let request = 0;
  let previousFrame = 0;
  let activePointer = null;
  let tableDirty = true;

  function fill(input) {
    const ratio = (Number(input.value) - Number(input.min)) / (Number(input.max) - Number(input.min));
    input.style.setProperty('--fill', (100 * ratio) + '%');
  }

  function syncRange(input, unit, digits) {
    $(input.id + '-value').value = Number(input.value).toFixed(digits) + ' ' + unit;
    fill(input);
  }

  for (const [target, id, label, min, max, step, value, unit, digits] of ranges) {
    const row = document.createElement('div');
    row.className = 'range-row';
    row.innerHTML = `<div><span class="setting-name"><label for="${id}">${label}</label><span class="hint" tabindex="0" aria-describedby="${id}-help">?<span id="${id}-help" role="tooltip">${help[id]}</span></span></span><output id="${id}-value" for="${id}"></output></div><input type="range" id="${id}" min="${min}" max="${max}" step="${step}" value="${value}" aria-describedby="${id}-help">`;
    $(target).append(row);
    const input = $(id);
    input.addEventListener('input', () => { syncRange(input, unit, digits); changeSettings(); });
    syncRange(input, unit, digits);
  }

  function format(value, digits = 1) {
    const rounded = Number(value.toFixed(digits));
    return rounded.toFixed(digits).replace('-', '−');
  }

  function badge(result, time) {
    const { level } = physics.safetyAt(result, time);
    const lost = result.collapse && time >= result.collapse.time;
    const stopped = result.numericStop && time >= result.endTime;
    return '<span class="safety" data-level="' + level + '">' + (lost ? '붕괴 위험 · 지지력 상실' : stopped ? '수치 해석 중단' : safetyNames[level]) + '</span>';
  }

  function changeRate(before, after, digits) {
    return Math.abs(before) < 0.5 * 10 ** -digits ? null : 100 * (after - before) / Math.abs(before);
  }

  function deltaText(before, after, unit, digits = 1, ordinal = false) {
    const delta = after - before;
    const changed = Math.abs(delta) >= 0.5 * 10 ** -digits;
    const direction = ordinal ? (delta < 0 ? '아래' : '위') : (delta < 0 ? '감소' : '증가');
    const ratio = ordinal ? null : changeRate(before, after, digits);
    const difference = changed ? format(Math.abs(delta), digits) + ' ' + unit + ' ' + direction : '차이 0 ' + unit;
    return difference + ' (' + (ratio === null ? '-' : format(Math.abs(ratio)) + '%') + ')';
  }

  function comparisonRows() {
    const { before, after } = state;
    const beforeIndex = physics.safetyAt(before, before.endTime).index;
    const afterIndex = physics.safetyAt(after, after.endTime).index;
    return [
      ['최상층 최대 변위', before.peaks.at(-1) * 1000, after.peaks.at(-1) * 1000, 'mm', 'mm', 1],
      ['최대 층간 변위비', before.driftPeak * 100, after.driftPeak * 100, '%', '%p', 2],
      ['최대 변위비 발생 층', before.driftFloor + 1, after.driftFloor + 1, '층', '층', 0, true],
      ['최대 기초 전단력', before.baseShearPeak / 1000, after.baseShearPeak / 1000, 'kN', 'kN', 0],
      ['최종 손상 지수', beforeIndex, afterIndex, '점', '점', 1],
      ['최대 층 가속도', Math.max(...before.accelerationPeaks) / physics.gravity, Math.max(...after.accelerationPeaks) / physics.gravity, 'g', 'g', 2],
      ['최대 등가 응력', before.peakStress.value, after.peakStress.value, 'MPa', 'MPa', 2]
    ];
  }

  function comparisonMarkup(includeRoof = true) {
    if (!state.ready) return '';
    const values = comparisonRows().slice(includeRoof ? 0 : 1).map(([label, first, second, unit, diffUnit, digits, ordinal]) =>
      '<tr><th scope="row">' + label + '</th><td>' + format(first, digits) + ' ' + unit + '</td><td>'
      + format(second, digits) + ' ' + unit + '</td><td>' + deltaText(first, second, diffUnit, digits, ordinal) + '</td></tr>');
    return '<div class="comparison-scroll"><table class="comparison"><thead><tr><th scope="col">지표</th><th scope="col">미적용</th>'
      + '<th scope="col">적용</th><th scope="col">변화량</th></tr></thead><tbody>' + values.join('') + '</tbody></table></div>';
  }

  function renderQuickResults() {
    const complete = state.completed;
    $('quick-status').textContent = complete ? '' : state.ready ? '재생을 마치면 핵심 결과가 표시됩니다.' : '시뮬레이션 대기 중';
    $('quick-status').hidden = complete;
    $('quick-report').hidden = !complete;
    const comparison = $('quick-comparison');
    comparison.hidden = !complete;
    comparison.innerHTML = complete ? comparisonRows().slice(0, 5).map(([label, before, after, unit, diffUnit, digits, ordinal]) =>
      '<dl><dt>' + label + '</dt><dd><span>미적용 <b>' + format(before, digits) + '</b></span><span>적용 <b>'
      + format(after, digits) + '</b></span><small>' + unit + '</small></dd><dd class="quick-delta">'
      + deltaText(before, after, diffUnit, digits, ordinal) + '</dd></dl>').join('') : '';
  }

  function updateSummary() {
    const { before, after, ready, settings } = state;
    const reference = before.peaks.at(-1);
    const applied = after.peaks.at(-1);
    const rate = changeRate(reference * 1000, applied * 1000, 1);
    const reduction = rate === null ? null : -rate;
    for (const [key, result] of [['before', before], ['after', after]]) {
      $('peak-' + key).innerHTML = ready ? format(result.peaks.at(-1) * 1000) + ' <small>mm</small>' : '—';
      const button = $('floor-' + key);
      button.textContent = ready ? result.floors + '층 ↗' : '—';
      button.disabled = !ready;
    }
    $('period-base').textContent = ready ? format(before.period, 2) + ' s' : '—';
    $('period-after').textContent = ready ? format(after.period, 2) + ' s' : '—';
    $('reduction').innerHTML = ready ? (reduction === null ? '-' : format(reduction) + ' <small>%</small>') + '<span class="delta-mm">'
      + deltaText(reference * 1000, applied * 1000, 'mm').split(' (')[0] + '</span>' : '—';
    $('reduction').style.color = ready && reduction < -0.05 ? beforeColor : '';
    $('analysis-duration').textContent = '지진 ' + settings.duration + ' s';
    $('timeline').disabled = !ready;
    $('peak').disabled = !ready;
    $('damage-view').disabled = !ready;
    const hasLoss = Boolean(before.collapse || after.collapse);
    $('collapse-play').disabled = !ready || !hasLoss;
    $('collapse-seek').hidden = !ready || !hasLoss;
    $('result-replay').hidden = !hasLoss;
    $('results-open').disabled = !state.completed;
    $('comparison-table').innerHTML = comparisonMarkup(false);
    plot.classList.toggle('has-results', ready && state.chart !== 'design');
    renderQuickResults();
  }

  function changeSettings() {
    $('experiment').value = 'custom';
    recalculate();
  }

  function recalculate() {
    state.time = 0;
    state.completed = false;
    state.damageView = false;
    state.collapseReplay = false;
    state.selectedMember = null;
    state.selectedFloor = null;
    state.inspectFloor = null;
    pause();
    const settings = { type: $('type').value };
    for (const [, id] of ranges) settings[id] = Number($(id).value);
    for (const id of technologies) settings[id] = $(id).checked;
    const ground = physics.groundMotion(settings);
    state.ground = ground;
    state.pga = ground.reduce((peak, acceleration) => Math.max(peak, Math.abs(acceleration)), 0) / physics.gravity;
    state.groundDisp = physics.groundDisplacements(ground);
    state.settings = settings;
    state.before = physics.simulate(settings, {}, ground);
    state.after = physics.simulate(settings, settings, ground);
    state.ready = false;
    $('quake-pga').value = 'PGA ' + format(state.pga, 3) + ' g · 지속 시간 ' + format(settings.duration, 0) + ' s';
    $('story-floor').innerHTML = Array.from({ length: settings.floors }, (_, i) =>
      '<option value="' + i + '">' + (i + 1) + '층</option>').reverse().join('');
    state.variants = null;
    const lastCollapse = Math.max(state.before.collapse?.time ?? -Infinity, state.after.collapse?.time ?? -Infinity);
    state.playbackEnd = Math.max(settings.duration, lastCollapse + model.collapseDuration);
    $('timeline').max = state.playbackEnd;
    tableDirty = true;
    updateSummary();
    render();
  }

  function renderStory() {
    if (!state.ready) {
      $('story-response').textContent = '시뮬레이션 대기 중';
      return;
    }
    const { before, after, selectedFloor, inspectFloor } = state;
    const time = Math.min(state.time, state.settings.duration);
    const floor = selectedFloor?.floor ?? inspectFloor ?? before.floors - 1;
    $('story-floor').value = floor;
    const values = [before, after].map(result => {
      const dof = floor + result.offset;
      const ended = time > result.endTime + 1e-8;
      const value = (current, peak, digits) => (ended ? '—' : format(current, digits)) + ' / ' + format(peak, digits);
      const yieldMask = physics.yieldAt(result, floor, time);
      return [
        value(physics.displacement(result, time, dof) * 1000, result.peaks[floor] * 1000, 1),
        value(physics.force(result, 'driftRatio', time, dof) * 100, result.driftPeaks[floor] * 100, 2),
        value(physics.force(result, 'acceleration', time, dof) / physics.gravity, result.accelerationPeaks[floor] / physics.gravity, 3),
        value(physics.force(result, 'shear', time, dof) / 1000, result.shearPeaks[floor] / 1000, 0),
        ['탄성 범위', '골조 항복', '가새 항복', '골조·가새 항복'][yieldMask]
      ];
    });
    const names = ['변위 (mm)', '층간변위비 (%)', '절대 가속도 (g)', '층 전단력 (kN)', '항복 이력'];
    $('story-response').innerHTML = '<div class="comparison-scroll"><table class="comparison story-table"><caption>현재값 / 절대 최댓값</caption>'
      + '<thead><tr><th scope="col">지표</th><th scope="col">미적용</th><th scope="col">적용</th></tr></thead><tbody>'
      + names.map((name, i) => '<tr><th scope="row">' + name + '</th><td>' + values[0][i] + '</td><td>' + values[1][i] + '</td></tr>').join('')
      + '</tbody></table></div>';
  }

  function chartBounds(width, height) {
    return { left: width < 350 ? 43 : 53, right: width - 12, top: 25, bottom: height - 28 };
  }

  function designVariants() {
    const { settings, ground, before, after } = state;
    state.variants ??= [
      ['미적용', before],
      ['내진', physics.simulate(settings, { brace: true }, ground)],
      ['면진', physics.simulate(settings, { isolation: true }, ground)],
      ['제진', physics.simulate(settings, { damper: true }, ground)],
      ['현재 조합', after]
    ];
    return state.variants;
  }

  function diamond(ctx, x, y, color, radius = 4) {
    ctx.beginPath();
    ctx.moveTo(x, y - radius);
    ctx.lineTo(x + radius, y);
    ctx.lineTo(x, y + radius);
    ctx.lineTo(x - radius, y);
    ctx.closePath();
    ctx.fillStyle = color;
    ctx.fill();
    ctx.strokeStyle = '#fff';
    ctx.lineWidth = 1;
    ctx.stroke();
  }

  function drawWave() {
    const { ctx, width, height } = model.canvasContext(wavePlot);
    if (width < 100 || height < 55) return;
    const { left, right, top, bottom } = chartBounds(width, height);
    const { settings, pga, ground } = state;
    const time = Math.min(state.time, settings.duration);
    const limit = Math.max(0.01, pga);
    const x = seconds => left + (right - left) * seconds / settings.duration;
    const y = acceleration => bottom - (bottom - top) * (acceleration / limit + 1) / 2;
    ctx.font = '11px "Segoe UI", sans-serif';
    ctx.fillStyle = '#445a67';
    ctx.textAlign = 'right';
    for (const level of [-limit, 0, limit]) {
      ctx.beginPath();
      ctx.moveTo(left, y(level));
      ctx.lineTo(right, y(level));
      ctx.strokeStyle = level === 0 ? '#a0b1bb' : '#e0e8ed';
      ctx.stroke();
      ctx.fillText(format(level, 2), left - 5, y(level) + 4);
    }
    ctx.textAlign = 'center';
    ctx.fillText('g', left - 13, 13);
    for (let i = 0; i <= 4; i++) {
      const seconds = i * settings.duration / 4;
      ctx.fillText(format(seconds, Number.isInteger(seconds) ? 0 : 1) + 's', x(seconds), bottom + 15);
    }
    ctx.beginPath();
    for (let step = 0; step < ground.length; step++) {
      const px = x(step * physics.dt);
      const py = y(ground[step] / physics.gravity);
      if (step) ctx.lineTo(px, py);
      else ctx.moveTo(px, py);
    }
    ctx.strokeStyle = afterColor;
    ctx.lineWidth = 1.25;
    ctx.stroke();
    const current = physics.sample(ground, ground.length, 1, time) / physics.gravity;
    ctx.beginPath();
    ctx.moveTo(x(time), top);
    ctx.lineTo(x(time), bottom);
    ctx.strokeStyle = '#526471';
    ctx.stroke();
    diamond(ctx, x(time), y(current), afterColor);
  }

  function drawChart(canvas, chart, displayTime = Math.min(state.time, state.settings.duration)) {
    const { ctx, width, height } = model.canvasContext(canvas);
    if (width < 120 || height < 60) return;
    const { before, after, settings } = state;
    const { left, right, top, bottom } = chartBounds(width, height);
    if (!state.ready) {
      ctx.strokeStyle = '#e4ebef';
      ctx.setLineDash([4, 4]);
      ctx.strokeRect(left, top, right - left, bottom - top);
      ctx.setLineDash([]);
      ctx.font = '11px "Segoe UI", sans-serif';
      ctx.fillStyle = '#506672';
      ctx.textAlign = 'center';
      ctx.fillText('시뮬레이션 시작 후 표시', (left + right) / 2, (top + bottom) / 2 + 4);
      return;
    }
    const variants = chart === 'design' ? designVariants() : [];
    const story = storyCharts[chart];
    const graphWidth = right - left;
    const graphHeight = bottom - top;
    const peak = chart === 'design' ? Math.max(...variants.map(([, result]) => result.peaks.at(-1))) * 1000
      : story ? Math.max(...before[story.peaks], ...after[story.peaks]) * story.factor
        : Math.max(before.peaks.at(-1), after.peaks.at(-1)) * 1000;
    const magnitude = Math.max(chart === 'drift' ? 0.01 : 1, peak);
    const stepPower = 10 ** Math.floor(Math.log10(magnitude / 2));
    const tickStep = [1, 2, 2.5, 5, 10].map(value => value * stepPower).find(value => value >= magnitude / 2);
    const max = tickStep * 2;
    const min = chart === 'time' || chart === 'shear' ? -max : 0;
    const x = ratio => left + graphWidth * ratio;
    const y = value => bottom - graphHeight * (value - min) / (max - min);
    const text = (content, px, py, align = 'left', color = '#445a67') => {
      ctx.textAlign = align;
      ctx.fillStyle = color;
      ctx.fillText(content, px, py);
    };
    ctx.font = '11px "Segoe UI", sans-serif';
    text(story?.label ?? '변위 (mm)', 4, 14);
    for (let tick = min; tick <= max + 0.000001; tick += tickStep) {
      ctx.strokeStyle = tick === 0 ? '#a0b1bb' : '#e0e8ed';
      ctx.beginPath();
      ctx.moveTo(left, y(tick));
      ctx.lineTo(right, y(tick));
      ctx.stroke();
      text(format(tick, Number.isInteger(tick) ? 0 : Math.abs(tickStep) < 0.1 ? 3 : 1), left - 7, y(tick) + 4, 'right');
    }
    const legend = (label, color, pos) => {
      ctx.fillStyle = color;
      ctx.fillRect(pos, 9, 12, 3);
      text(label, pos + 17, 14);
    };
    if (chart !== 'design') {
      legend('미적용', beforeColor, right - 121);
      legend('적용', afterColor, right - 59);
    }
    if (chart === 'time') {
      const ticks = width < 480 ? 4 : 8;
      for (let tick = 0; tick <= ticks; tick++) {
        const ratio = tick / ticks;
        ctx.strokeStyle = '#e2e9ee';
        ctx.beginPath();
        ctx.moveTo(x(ratio), top);
        ctx.lineTo(x(ratio), bottom);
        ctx.stroke();
        const seconds = settings.duration * ratio;
        text(format(seconds, Number.isInteger(seconds) ? 0 : 1) + 's', x(ratio), bottom + 14, 'center');
      }
      for (const [result, color] of [[before, beforeColor], [after, afterColor]]) {
        ctx.beginPath();
        const points = Math.min(result.count - 1, Math.ceil(graphWidth * 1.3));
        for (let i = 0; i <= points; i++) {
          const sampleTime = i / Math.max(1, points) * result.endTime;
          const value = physics.displacement(result, sampleTime, result.n - 1);
          const px = x(sampleTime / settings.duration);
          if (i) ctx.lineTo(px, y(value * 1000));
          else ctx.moveTo(px, y(value * 1000));
        }
        ctx.strokeStyle = color;
        ctx.lineWidth = 1.45;
        ctx.stroke();
        if (result.collapse) {
          const endX = x(result.endTime / settings.duration);
          const endY = y(physics.displacement(result, result.endTime, result.n - 1) * 1000);
          ctx.strokeStyle = color;
          ctx.beginPath();
          ctx.moveTo(endX - 4, endY - 4);
          ctx.lineTo(endX + 4, endY + 4);
          ctx.moveTo(endX + 4, endY - 4);
          ctx.lineTo(endX - 4, endY + 4);
          ctx.stroke();
        }
      }
      const cursor = x(displayTime / settings.duration);
      ctx.beginPath();
      ctx.moveTo(cursor, top);
      ctx.lineTo(cursor, bottom);
      ctx.strokeStyle = '#526471';
      ctx.lineWidth = 1;
      ctx.stroke();
      for (const [result, color] of [[before, beforeColor], [after, afterColor]]) {
        const peakTime = result.peakTimes.at(-1);
        const roof = result.n - 1;
        diamond(ctx, x(peakTime / settings.duration), y(physics.displacement(result, peakTime, roof) * 1000), color);
        if (displayTime <= result.endTime + 1e-8) {
          ctx.beginPath();
          ctx.arc(cursor, y(physics.displacement(result, displayTime, roof) * 1000), 2.5, 0, Math.PI * 2);
          ctx.fillStyle = color;
          ctx.fill();
        }
      }
      return;
    }

    const columns = story ? settings.floors : variants.length;
    const groupWidth = graphWidth / columns;
    for (let i = 0; i < columns; i++) {
      const center = x((i + 0.5) / columns);
      if (story) {
        const barWidth = Math.min(17, groupWidth * 0.33);
        const highlighted = canvas === plot && (state.selectedFloor?.floor ?? state.inspectFloor) === i;
        if (highlighted) {
          ctx.fillStyle = '#dcefee';
          ctx.fillRect(center - groupWidth / 2, top, groupWidth, graphHeight);
        }
        for (const [result, color, barX] of [[before, beforeColor, center - barWidth - 1], [after, afterColor, center + 1]]) {
          const active = displayTime <= result.endTime + 1e-8;
          const current = active ? physics.force(result, story.series, displayTime, i + result.offset) * story.factor : null;
          const value = chart === 'shear' ? current : result[story.peaks][i] * story.factor;
          if (value === null) continue;
          const baseline = y(0);
          const barY = y(value);
          ctx.fillStyle = color;
          ctx.globalAlpha = chart === 'shear' ? 1 : 0.72;
          ctx.fillRect(barX, Math.min(barY, baseline), barWidth, Math.max(1, Math.abs(barY - baseline)));
          ctx.globalAlpha = 1;
          const centerX = barX + barWidth / 2;
          if (chart !== 'shear' && current !== null) diamond(ctx, centerX, y(Math.abs(current)), color, 3);
          const maxFloor = chart === 'drift' ? result.driftFloor : result.peakFloor;
          if (chart !== 'shear' && i === maxFloor) diamond(ctx, centerX, barY, color, 4);
        }
        const stride = Math.max(1, Math.ceil(23 / groupWidth));
        if (i === columns - 1 || (i % stride === 0 && (columns - 1 - i >= stride))) {
          text((i + 1) + 'F', center, bottom + 14, 'center');
        }
      } else {
        const [label, result] = variants[i];
        const value = result.peaks.at(-1) * 1000;
        const stressY = y(value);
        const barWidth = Math.min(64, groupWidth * 0.5);
        ctx.fillStyle = [beforeColor, '#5978a4', '#558277', '#766898', afterColor][i];
        ctx.fillRect(center - barWidth / 2, stressY, barWidth, bottom - stressY);
        text(format(value), center, stressY - 6, 'center', '#22363f');
        text(label, center, bottom + 16, 'center');
      }
    }
  }

  function renderTable() {
    if (!tableDirty || !document.querySelector('.data').open) return;
    if (!state.ready) {
      $('data-table').textContent = '시뮬레이션 시작 후 계산 데이터가 표시됩니다.';
      return;
    }
    const { chart, before, after, settings } = state;
    const displacement = (result, time) => time > result.endTime + 1e-8 ? '해석 종료' : format(physics.displacement(result, time, result.n - 1) * 1000);
    let rows;
    let headings;
    if (chart === 'time') {
      headings = ['시간 (s)', '미적용 (mm)', '적용 (mm)'];
      rows = Array.from({ length: settings.duration * 2 + 1 }, (_, i) => {
        const time = i / 2;
        return [time.toFixed(1), displacement(before, time), displacement(after, time)];
      });
    } else if (chart === 'floors') {
      headings = ['층', '미적용 · 변위 @ 시점', '적용 · 변위 @ 시점'];
      rows = Array.from({ length: settings.floors }, (_, i) => [
        (i + 1) + '층', format(before.peaks[i] * 1000) + ' mm @ ' + format(before.peakTimes[i], 2) + ' s',
        format(after.peaks[i] * 1000) + ' mm @ ' + format(after.peakTimes[i], 2) + ' s'
      ]).reverse();
    } else if (storyCharts[chart]) {
      const metric = storyCharts[chart];
      const time = Math.min(state.time, state.settings.duration);
      const current = (result, floor) => time > result.endTime + 1e-8 ? '해석 종료'
        : format(physics.force(result, metric.series, time, floor + result.offset) * metric.factor, 2);
      headings = chart === 'shear' ? ['층', '미적용 (kN)', '적용 (kN)'] : ['층', '미적용 (%)', '적용 (%)'];
      rows = Array.from({ length: settings.floors }, (_, floor) => [
        (floor + 1) + '층',
        chart === 'shear' ? current(before, floor) : format(before.driftPeaks[floor] * 100, 2),
        chart === 'shear' ? current(after, floor) : format(after.driftPeaks[floor] * 100, 2)
      ]).reverse();
    } else {
      headings = ['설계', '최대 변위 (mm)', '1차 주기 (s)'];
      rows = designVariants().map(([label, result]) => [label, format(result.peaks.at(-1) * 1000), format(result.period, 2)]);
    }
    const cell = (tag, values) => values.map(value => '<' + tag + '>' + value + '</' + tag + '>').join('');
    $('data-table').innerHTML = '<table><caption>' + chartNames[chart] + '</caption><thead><tr>' + cell('th', headings)
      + '</tr></thead><tbody>' + rows.map(row => '<tr>' + cell('td', row) + '</tr>').join('') + '</tbody></table>';
    tableDirty = false;
  }

  function render() {
    model.render(canvas, state);
    const { before, after, settings, ready, selectedFloor } = state;
    const time = Math.min(state.time, settings.duration);
    for (const [suffix, result] of [['before', before], ['after', after]]) {
      const ended = time > result.endTime + 1e-8;
      const current = physics.displacement(result, time, result.n - 1);
      $('current-' + suffix).textContent = ready && !ended ? format(current * 1000) : '—';
      const floor = selectedFloor?.floor ?? state.inspectFloor ?? result.floors - 1;
      const observed = physics.displacement(result, time, floor + result.offset);
      $('live-' + suffix).textContent = !ready ? '시뮬레이션 대기 중' : ended ? (result.collapse ? (result.collapse.floor + 1) + '층 지지력 상실' : '수치 해석 중단')
        : (floor + 1) + '층 ' + format(observed * 1000) + ' mm';
      const reaction = physics.force(result, 'shear', time, 0);
      const drift = physics.force(result, 'driftRatio', time, floor + result.offset);
      $('reaction-' + suffix).textContent = ready && !ended
        ? (state.response ? '층간변위비 ' + format(drift * 100, 2) + '%' : '기초 전단 ' + format(reaction / 1000) + ' kN') : '';
      const stateLabel = $('safety-' + suffix);
      stateLabel.hidden = !ready;
      stateLabel.dataset.level = physics.safetyAt(result, time).level;
      stateLabel.title = '교육용 모델 상태';
      stateLabel.textContent = ended && result.numericStop ? '수치 해석 중단' : safetyNames[stateLabel.dataset.level];
      if (ready && result.collapse && state.time >= result.collapse.time) {
        const settles = model.collapseElapsed(result, state.time) >= model.collapseDuration - 1e-8;
        stateLabel.textContent = settles ? '붕괴 재현 완료' : '붕괴 재현 중';
      }
      const peakStress = result.peakStress;
      const stressButton = $('stress-' + suffix);
      stressButton.hidden = !ready || !state.response || state.responseMetric !== 'stress';
      if (!stressButton.hidden) {
        const location = peakStress.floor < 0 ? (result.offset ? '면진 받침' : '기초')
          : (peakStress.floor + 1) + '층 ' + memberNames[peakStress.path];
        stressButton.textContent = '◇ 최대 ' + location + ' · ' + format(peakStress.value, 2) + ' MPa';
        stressButton.title = '최대 등가 응력 발생 시점으로 이동';
      }
    }
    const scale = model.deformationScale(state);
    $('model-meta').textContent = physics.types[settings.type].name + ' · ' + settings.floors
      + '층 · 변형 ' + (Number.isInteger(scale) ? scale : scale.toFixed(1)) + '×'
      + (state.collapseReplay || (ready && (model.collapseElapsed(before, state.time) || model.collapseElapsed(after, state.time)))
        ? ' · 교육용 붕괴 재현' : '');
    $('damage-view').setAttribute('aria-pressed', state.damageView);
    $('collapse-play').textContent = state.collapseReplay ? '붕괴 재현 종료' : '붕괴 과정 재생';
    $('damage-key').hidden = !state.damageView;
    $('member-info').hidden = !state.selectedMember;
    if (!$('member-info').hidden) {
      const { key, floor, member } = state.selectedMember;
      const result = state[key];
      const dof = floor + result.offset;
      const value = physics.damageAt(result, member, floor, time);
      const status = value >= 0.999 ? '기능 상실' : value >= 0.5 ? '심각한 손상' : value > 0 ? '초기 손상' : '손상 없음';
      const drift = Math.abs(physics.force(result, 'driftRatio', time, dof));
      const braceForce = physics.force(result, 'braceForce', time, dof);
      const frameForce = physics.force(result, 'shear', time, dof) - braceForce - physics.force(result, 'damperForce', time, dof);
      const shear = member === 'brace' ? braceForce : frameForce;
      const [onset, limit] = physics.damageProfiles[settings.type][member];
      const cause = value === 0 ? '이 시점까지 변위비가 손상 시작 기준 이내'
        : drift > onset ? '층간 변위비가 손상 시작 기준을 초과해 변형 이력이 누적됨'
          : '앞선 재생 구간에서 기준을 초과한 변형 이력이 남아 있음';
      const stamp = time > result.endTime + 1e-8 ? ' · 해석 종료 직전 값' : '';
      $('member-info').value = (key === 'before' ? '미적용' : '적용') + ' · ' + (floor + 1) + '층 '
        + memberNames[member] + ' 부재군 · ' + status + ' · ' + format(value * 100) + '점' + stamp + '\n'
        + '경로 전단력 ' + format(shear / 1000) + ' kN · 층간 변위비 ' + format(drift * 100, 2) + '%'
        + ' · 손상 시작 ' + format(onset * 100, 2) + '% / 변형 한계 ' + format(limit * 100, 2) + '%\n' + cause;
    }
    if (state.panel === 'analysis') {
      $('live-safety').innerHTML = ready ? '<div>미적용 ' + badge(before, time) + '</div><div>적용 ' + badge(after, time)
        + '</div>' : '시뮬레이션 시작 후 표시';
      renderStory();
    }
    const floor = selectedFloor?.floor ?? state.inspectFloor;
    const chartHint = state.chart === 'shear' ? '부호는 전달 방향 · 해석 종료 뒤 막대 숨김'
      : storyCharts[state.chart] ? '막대는 최대값 · 마름모는 현재 크기' : '그래프 클릭으로 시점 이동 · ×는 해석 종료';
    $('analysis-note').textContent = (floor === null ? '' : (floor + 1) + '층 · ') + format(time, 2) + ' s · ' + chartHint;
    $('timeline').value = state.time;
    fill($('timeline'));
    $('time').value = format(state.time, 2) + 's / ' + format(state.playbackEnd, 2) + 's';
    $('timeline').setAttribute('aria-valuetext', format(state.time, 2) + '초' + (state.time > settings.duration ? ' · 붕괴 연출' : ''));
    const groundAcceleration = physics.sample(state.ground, state.ground.length, 1, time) / physics.gravity;
    $('quake-current').value = format(time, 2) + ' s · ' + format(groundAcceleration, 3) + ' g';
    if (state.panel === 'quake') drawWave();
    if (state.panel === 'analysis' && state.chart) {
      drawChart(plot, state.chart);
      if (state.chart === 'shear') tableDirty = true;
      renderTable();
    }
  }

  function buttonLabel() {
    const label = state.running ? '일시 정지'
      : state.time >= (state.playbackEnd ?? Infinity) ? '다시 재생'
        : state.time > 0 ? '이어서 재생' : '시뮬레이션 시작';
    $('play').querySelector('span').textContent = label;
    $('play').querySelector('use').setAttribute('href', state.running ? '#icon-pause' : '#icon-play');
  }

  function pause() {
    state.running = false;
    cancelAnimationFrame(request);
    buttonLabel();
  }

  function tick(now) {
    if (!state.running) return;
    state.time = Math.min(state.playbackEnd, state.time + state.speed * (now - previousFrame) / 1000);
    previousFrame = now;
    if (state.time >= state.playbackEnd) {
      complete();
      return;
    }
    render();
    if (state.running) request = requestAnimationFrame(tick);
  }

  function reportCanvases() {
    if (!$('results-dialog').open) return;
    for (const key of ['before', 'after']) {
      model.render($('result-scene-' + key), {
        ...state, time: state.settings.duration, compare: false, resultSide: key,
        damageView: true, forces: false, response: false,
        selectedFloor: null, selectedMember: null
      });
    }
    drawChart($('report-time'), 'time', state.settings.duration);
    drawChart($('report-drift'), 'drift', state.settings.duration);
  }

  function exportCsv() {
    if (!state.completed) return;
    const { before, after, ground, settings, pga } = state;
    const rows = [['구분', '항목', '단위', '시간 (s)', '층', '설계 미적용', '설계 적용', '적용 − 미적용', '변화율 (%)', '공통 입력']];
    const number = value => Number(value.toPrecision(9));
    const config = [['건물 유형', '', physics.types[settings.type].name], ['층수', '층', settings.floors],
      ['구조 강성', '%', settings.stiffness], ['가속도 진폭', 'g', settings.amplitude], ['진동 주기', 's', settings.period],
      ['지속 시간', 's', settings.duration], ['지진 강도', '', settings.intensity], ['PGA', 'g', number(pga)],
      ...technologies.map((key, index) => [['내진 보강', '면진 설계', '제진 설계'][index], '', settings[key] ? '적용' : '미적용'])];
    for (const [name, unit, value] of config) rows.push(['설정', name, unit, '', '', '', '', '', '', value]);
    for (const [label, a, b, unit, , digits, ordinal] of comparisonRows()) {
      const rate = ordinal ? null : changeRate(a, b, digits);
      rows.push(['요약', label, unit, '', '', number(a), number(b), number(b - a), rate === null ? '-' : number(rate), '']);
    }
    rows.push(['요약', '유효 해석 종료 시간', 's', '', '', number(before.endTime), number(after.endTime)]);
    for (const chart of Object.values(storyCharts)) {
      const name = { peaks: '최대 변위', driftPeaks: '최대 층간 변위비', shearPeaks: '최대 절대 전단력' }[chart.peaks];
      const unit = { peaks: 'mm', driftPeaks: '%', shearPeaks: 'kN' }[chart.peaks];
      for (let floor = 0; floor < settings.floors; floor++) {
        rows.push(['층별', name, unit, '', floor + 1, number(before[chart.peaks][floor] * chart.factor),
          number(after[chart.peaks][floor] * chart.factor)]);
      }
    }
    for (let step = 0; step < ground.length; step++) {
      const time = number(step * physics.dt);
      const roof = result => step < result.count ? number(result.series[step * result.n + result.n - 1] * 1000) : '';
      rows.push(['시간 이력', '지반 가속도', 'g', time, '', '', '', '', '', number(ground[step] / physics.gravity)]);
      rows.push(['시간 이력', '최상층 변위', 'mm', time, settings.floors, roof(before), roof(after)]);
    }
    const csv = rows.map(row => Array.from({ length: 10 }, (_, i) => {
      const cell = String(row[i] ?? '');
      return /[",\r\n]/.test(cell) ? '"' + cell.replaceAll('"', '""') + '"' : cell;
    }).join(',')).join('\r\n');
    const url = URL.createObjectURL(new Blob(['\uFEFF', csv], { type: 'text/csv;charset=utf-8' }));
    const link = document.createElement('a');
    link.href = url;
    link.download = 'SEISMIC-LAB-실험-결과.csv';
    link.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  }

  function openReport() {
    if (!state.completed || $('results-dialog').open) return;
    const { before, after } = state;
    for (const [key, result] of [['before', before], ['after', after]]) {
      const damageList = physics.damageMembers.filter(member => member !== 'brace' || result.brace).map(member => {
        const affected = Array.from({ length: result.floors }, (_, i) => i)
          .filter(i => physics.damageAt(result, member, i, result.endTime) > 0);
        return '<li>' + memberNames[member] + ' · ' + (affected.length ? affected.map(i => i + 1).join(', ') + '층' : '손상 없음') + '</li>';
      }).join('');
      const ending = result.collapse ? (result.collapse.floor + 1) + '층 ' + (result.collapse.cause === 'column' ? '기둥 기능 상실' : '층 안정 여유 상실')
        + ' · ' + format(result.collapse.time, 2) + ' s' : result.numericStop ? '수치 해석 중단' : '입력 종료까지 지지력 유지';
      $('result-' + key).innerHTML = badge(result, result.endTime) + '<p>' + ending + '</p><p>최상층 '
        + format(result.peaks.at(-1) * 1000) + ' mm · 층간 변위비 ' + format(result.driftPeak * 100, 2) + '%</p><ul>'
        + damageList + '</ul>';
    }
    $('result-comparison').innerHTML = comparisonMarkup();
    const peakChange = deltaText(before.peaks.at(-1) * 1000, after.peaks.at(-1) * 1000, 'mm');
    const indexChange = deltaText(physics.safetyAt(before, before.endTime).index, physics.safetyAt(after, after.endTime).index, '점');
    const stops = Number(Boolean(before.collapse || before.numericStop)) + Number(Boolean(after.collapse || after.numericStop));
    $('result-explanation').textContent = '최상층 변위 ' + peakChange + ' · 손상 지수 ' + indexChange
      + (stops ? '. 해석이 중단된 모델 ' + stops + '동은 종료 시점까지의 계산값을 사용했습니다.'
        : '. 두 모델 모두 지진 입력이 끝날 때까지의 계산값을 사용했습니다.');
    $('results-dialog').showModal();
    reportCanvases();
  }

  function complete() {
    pause();
    state.completed = true;
    $('results-open').disabled = false;
    renderQuickResults();
    render();
  }

  function start() {
    if (state.time >= state.playbackEnd) state.time = 0;
    state.selectedFloor = null;
    if (!state.ready) {
      state.ready = true;
      tableDirty = true;
      updateSummary();
      render();
    }
    state.running = true;
    previousFrame = performance.now();
    buttonLabel();
    request = requestAnimationFrame(tick);
  }
  $('play').addEventListener('click', () => state.running ? pause() : start());
  $('restart').addEventListener('click', () => {
    state.collapseReplay = false;
    seek(0);
  });
  function seek(time, selectedFloor = null) {
    if (!state.ready) return;
    state.time = Math.max(0, Math.min(state.playbackEnd, time));
    state.selectedFloor = selectedFloor;
    if (state.time === state.playbackEnd) {
      complete();
      return;
    }
    pause();
    render();
  }
  function seekFloor(key, floor) {
    if (key === 'before' && !state.compare) setComparison(true);
    state.inspectFloor = floor;
    seek(state[key].peakTimes[floor], { key, floor });
  }
  $('peak').addEventListener('click', () => {
    const { before, after, compare } = state;
    const key = compare && before.peaks.at(-1) >= after.peaks.at(-1) ? 'before' : 'after';
    seekFloor(key, state[key].floors - 1);
  });
  for (const key of ['before', 'after']) {
    $('floor-' + key).addEventListener('click', () => {
      seekFloor(key, state[key].floors - 1);
      revealScene();
    });
    $('stress-' + key).addEventListener('click', () => seek(state[key].peakStress.time));
  }
  $('reset').addEventListener('click', () => {
    for (const [target, id, , , , , value, unit, digits] of ranges) {
      if (target !== 'quake-ranges') continue;
      const input = $(id);
      input.value = value;
      syncRange(input, unit, digits);
    }
    changeSettings();
  });
  $('experiment').addEventListener('change', event => {
    const preset = experiments[event.target.value];
    if (!preset) return;
    $('type').value = 'office';
    for (const [, id, , , , , value, unit, digits] of ranges) {
      const input = $(id);
      input.value = preset[id] ?? value;
      syncRange(input, unit, digits);
    }
    for (const id of technologies) $(id).checked = preset[id] ?? (id === 'brace');
    recalculate();
  });
  function selectStory(floor) {
    state.selectedFloor = null;
    state.inspectFloor = floor;
    render();
  }
  $('story-floor').addEventListener('change', event => selectStory(Number(event.target.value)));
  $('timeline').addEventListener('input', event => seek(Number(event.target.value)));
  $('speed').addEventListener('change', event => { state.speed = Number(event.target.value); });
  $('deform').addEventListener('change', event => {
    state.deform = event.target.value;
    render();
  });
  $('damage-view').addEventListener('click', () => {
    state.damageView = !state.damageView;
    state.selectedMember = null;
    render();
    if (state.damageView) revealScene();
  });
  function replayCollapse() {
    const firstLoss = Math.min(state.before.collapse?.time ?? Infinity, state.after.collapse?.time ?? Infinity);
    if (!Number.isFinite(firstLoss)) return;
    pause();
    if ($('results-dialog').open) $('results-dialog').close();
    if (state.panel) showPanel('');
    state.collapseReplay = true;
    state.damageView = true;
    state.selectedMember = null;
    setComparison(true);
    state.time = Math.max(0, firstLoss - 2);
    render();
    start();
  }
  $('collapse-seek').addEventListener('click', () => {
    const key = (state.before.collapse?.time ?? Infinity) <= (state.after.collapse?.time ?? Infinity) ? 'before' : 'after';
    const { time, floor } = state[key].collapse;
    if (key === 'before' && !state.compare) setComparison(true);
    seek(time, { key, floor, event: 'loss' });
    revealScene();
  });
  $('collapse-play').addEventListener('click', () => {
    if (!state.collapseReplay) { replayCollapse(); return; }
    state.collapseReplay = false;
    seek(0);
  });
  $('result-replay').addEventListener('click', replayCollapse);
  $('results-open').addEventListener('click', openReport);
  $('quick-report').addEventListener('click', openReport);
  $('export-csv').addEventListener('click', exportCsv);
  function setComparison(compare) {
    state.compare = compare;
    if (!compare && state.selectedFloor?.key === 'before') state.selectedFloor = null;
    $('compare').setAttribute('aria-pressed', compare);
    $('compare').classList.toggle('active', compare);
    $('model-labels').classList.toggle('single', !compare);
  }
  $('compare').addEventListener('click', () => {
    setComparison(!state.compare);
    render();
  });
  const modes = ['forces', 'response', 'frame'];
  function updateModes() {
    for (const id of modes) $(id).setAttribute('aria-pressed', state[id]);
    $('normal').setAttribute('aria-pressed', modes.every(id => !state[id]));
    $('force-key').hidden = !state.forces;
    $('response-key').hidden = !state.response && !state.forces;
    $('response-metric').hidden = !state.response;
    $('scale-label').textContent = state.response ? (state.responseMetric === 'stress' ? '등가 응력' : '층간변위비') : '힘 크기';
    render();
  }
  $('normal').addEventListener('click', () => {
    for (const id of modes) state[id] = false;
    state.collapseReplay = false;
    state.damageView = false;
    state.selectedMember = null;
    updateModes();
  });
  for (const id of modes) {
    $(id).addEventListener('click', () => {
      for (const mode of modes) state[mode] = mode === id;
      updateModes();
    });
  }
  $('response-metric').addEventListener('change', event => {
    state.responseMetric = event.target.value;
    updateModes();
  });
  for (const id of ['type', ...technologies]) $(id).addEventListener('change', changeSettings);

  const camera = model.camera;
  const viewButtons = [...document.querySelectorAll('[data-view]')];
  function selectView(view) {
    for (const button of viewButtons) button.setAttribute('aria-pressed', button.dataset.view === view);
    if (view) [camera.yaw, camera.tilt] = model.views[view];
    render();
  }
  function zoom(multiplier) {
    camera.zoom = Math.max(0.6, Math.min(1.65, camera.zoom * multiplier));
    render();
  }
  for (const button of viewButtons) button.addEventListener('click', () => selectView(button.dataset.view));
  $('zoom-in').addEventListener('click', () => zoom(1.14));
  $('zoom-out').addEventListener('click', () => zoom(1 / 1.14));
  canvas.addEventListener('wheel', event => {
    event.preventDefault();
    zoom(event.deltaY < 0 ? 1.08 : 1 / 1.08);
  }, { passive: false });
  canvas.addEventListener('pointerdown', event => {
    if (activePointer || event.button !== 0) return;
    activePointer = { id: event.pointerId, x: event.clientX, y: event.clientY, startX: event.clientX, startY: event.clientY, dragged: false };
    canvas.setPointerCapture(event.pointerId);
  });
  canvas.addEventListener('pointermove', event => {
    if (event.pointerId !== activePointer?.id) return;
    activePointer.dragged ||= Math.hypot(event.clientX - activePointer.startX, event.clientY - activePointer.startY) > 3;
    if (!activePointer.dragged) return;
    camera.yaw += (event.clientX - activePointer.x) * 0.012;
    camera.tilt = Math.max(0.035, Math.min(0.8, camera.tilt + (event.clientY - activePointer.y) * 0.008));
    Object.assign(activePointer, { x: event.clientX, y: event.clientY });
    selectView(null);
  });
  canvas.addEventListener('pointerup', event => {
    if (event.pointerId !== activePointer?.id || activePointer.dragged || !state.ready) return;
    const rect = canvas.getBoundingClientRect();
    const hit = model.hitTest(canvas, event.clientX - rect.left, event.clientY - rect.top);
    state.selectedMember = hit;
    if (hit) pause();
    render();
  });
  canvas.addEventListener('lostpointercapture', event => {
    if (event.pointerId === activePointer?.id) activePointer = null;
  });
  canvas.addEventListener('keydown', event => {
    const increments = { ArrowLeft: [-0.12, 0], ArrowRight: [0.12, 0], ArrowUp: [0, 0.06], ArrowDown: [0, -0.06] };
    const change = increments[event.key];
    if (!change) return;
    event.preventDefault();
    camera.yaw += change[0];
    camera.tilt = Math.max(0.035, Math.min(0.8, camera.tilt + change[1]));
    selectView(null);
  });

  plot.addEventListener('click', event => {
    const { chart } = state;
    if (!state.ready || !chart || chart === 'design') return;
    const rect = plot.getBoundingClientRect();
    const { left, right, top, bottom } = chartBounds(rect.width, rect.height);
    const x = event.clientX - rect.left;
    const y = event.clientY - rect.top;
    if (x < left || x > right || y < top - 5 || y > bottom + 16) return;
    const ratio = (x - left) / (right - left);
    if (chart === 'time') {
      seek(ratio * state.settings.duration);
    } else {
      const position = Math.min(state.settings.floors - 1e-6, ratio * state.settings.floors);
      const floor = Math.floor(position);
      if (chart === 'floors') seekFloor(position - floor < 0.5 ? 'before' : 'after', floor);
      else selectStory(floor);
    }
    revealScene();
  });
  plot.addEventListener('keydown', event => {
    const { chart } = state;
    if (!state.ready || !chart || chart === 'design') return;
    const direction = { ArrowLeft: -1, ArrowRight: 1 }[event.key];
    if (chart === 'time' && (direction || event.key === 'Home' || event.key === 'End')) {
      event.preventDefault();
      seek(event.key === 'Home' ? 0 : event.key === 'End' ? state.settings.duration : state.time + direction * 0.25);
    } else if (storyCharts[chart] && (direction || event.key === 'ArrowUp' || event.key === 'ArrowDown')) {
      event.preventDefault();
      const current = state.selectedFloor ?? { key: 'before', floor: state.inspectFloor ?? (direction === 1 ? -1 : 0) };
      const floor = Math.max(0, Math.min(state.settings.floors - 1, current.floor + (direction ?? 0)));
      const key = event.key === 'ArrowUp' ? 'before' : event.key === 'ArrowDown' ? 'after' : current.key;
      if (chart === 'floors') seekFloor(key, floor);
      else selectStory(floor);
    }
  });

  wavePlot.addEventListener('click', event => {
    const rect = wavePlot.getBoundingClientRect();
    const { left, right, top, bottom } = chartBounds(rect.width, rect.height);
    const x = event.clientX - rect.left;
    const y = event.clientY - rect.top;
    if (x >= left && x <= right && y >= top && y <= bottom) seek(state.settings.duration * (x - left) / (right - left));
  });
  wavePlot.addEventListener('keydown', event => {
    const direction = { ArrowLeft: -1, ArrowRight: 1 }[event.key];
    if (!state.ready || !direction) return;
    event.preventDefault();
    seek(state.time + direction * 0.25);
  });

  function syncDrawer() {
    viewer.inert = overlay.matches && Boolean(state.panel);
  }

  function showPanel(name) {
    const previous = state.panel;
    state.panel = name;
    drawer.hidden = !name;
    workspace.classList.toggle('drawer-open', Boolean(name));
    for (const section of panels) section.hidden = section.dataset.panel !== name;
    for (const button of panelButtons) button.setAttribute('aria-expanded', button.dataset.open === name);
    syncDrawer();
    if (name) {
      $('drawer-heading').textContent = panelTitles[name];
      drawer.querySelector('.drawer-body').scrollTop = 0;
      $('drawer-heading').focus();
    } else {
      panelButtons.find(button => button.dataset.open === previous)?.focus();
    }
    render();
  }

  function revealScene() {
    if (!overlay.matches) return;
    showPanel('');
    canvas.focus({ preventScroll: true });
    viewer.scrollIntoView({ block: 'nearest' });
  }

  overlay.addEventListener('change', syncDrawer);
  for (const button of panelButtons) {
    button.addEventListener('click', () => showPanel(state.panel === button.dataset.open ? '' : button.dataset.open));
  }
  $('close-drawer').addEventListener('click', () => showPanel(''));
  document.addEventListener('keydown', event => {
    if (event.key === 'Escape' && state.panel && !$('guide-dialog').open) showPanel('');
  });

  $('chart-kind').addEventListener('change', event => {
    state.chart = event.target.value;
    $('graph-content').hidden = !state.chart;
    if (state.chart) {
      plot.setAttribute('aria-label', chartNames[state.chart]);
      plot.classList.toggle('has-results', state.ready && state.chart !== 'design');
    }
    tableDirty = true;
    render();
  });
  document.querySelector('.data').addEventListener('toggle', renderTable);
  $('guide').addEventListener('click', () => $('guide-dialog').showModal());
  $('guide-dialog').addEventListener('click', event => {
    if (event.target === $('guide-dialog')) {
      const rect = event.target.getBoundingClientRect();
      if (event.clientX < rect.left || event.clientX > rect.right || event.clientY < rect.top || event.clientY > rect.bottom) event.target.close();
    }
  });
  recalculate();
  const observer = new ResizeObserver(render);
  observer.observe($('stage'));
  observer.observe(plot);
  observer.observe(wavePlot);
  new ResizeObserver(reportCanvases).observe($('results-dialog'));
})();

</script>
</body>
</html>

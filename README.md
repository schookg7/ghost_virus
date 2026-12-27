<!doctype html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GHOST VIRUS — Visual Simulation</title>
<style>
  * { box-sizing: border-box; }
  html, body { margin:0; min-height:100%; background:#050505; color:#00ff72; font-family:Consolas,monospace; }
  body { min-height:100vh; overflow:hidden; }
  .scanlines { position:fixed; inset:0; pointer-events:none; z-index:5;
    background:repeating-linear-gradient(to bottom, transparent 0 3px, rgba(0,0,0,.24) 4px 5px); }
  .screen { min-height:100vh; display:flex; align-items:center; justify-content:center; padding:24px; }
  .panel { width:min(900px,100%); border:1px solid #00ff72; padding:clamp(18px,4vw,38px);
    box-shadow:0 0 24px rgba(0,255,114,.18); background:rgba(0,10,5,.88); }
  .top { display:flex; justify-content:space-between; gap:12px; flex-wrap:wrap; color:#8affb7; font-size:13px; }
  h1 { color:#ff3030; text-align:center; letter-spacing:.12em; font-size:clamp(28px,7vw,58px); text-shadow:0 0 18px #f00; margin:30px 0 8px; }
  .sub { text-align:center; color:#fff; margin-bottom:30px; }
  pre { white-space:pre-wrap; overflow-wrap:anywhere; color:#00ff72; font-size:clamp(12px,2.5vw,16px); line-height:1.55; min-height:190px; }
  .bar { height:13px; border:1px solid #00ff72; padding:2px; margin:18px 0; }
  .fill { height:100%; width:0%; background:#00ff72; box-shadow:0 0 12px #00ff72; transition:width .25s; }
  .warning { color:#ff4242; text-align:center; font-weight:bold; animation:blink 1s steps(2,end) infinite; }
  button { display:block; margin:24px auto 0; background:transparent; color:#00ff72; border:1px solid #00ff72;
    padding:12px 22px; font:inherit; cursor:pointer; }
  button:hover { background:#00ff72; color:#001b0b; }
  .foot { color:#aaa; text-align:center; font-size:12px; margin-top:22px; }
  @keyframes blink { 50% { opacity:.35; } }
  @media (prefers-reduced-motion: reduce) { *,*::before,*::after { animation:none!important; transition:none!important; } }
</style>
</head>
<body>
<div class="screen">
  <main class="panel">
    <div class="top"><span>GHOST://SIMULATION</span><span id="clock">00:00:00</span></div>
    <h1>GHOST VIRUS</h1>
    <div class="sub">VISUAL SYSTEM SIMULATION</div>
    <div class="warning">⚠ DEMO MODE — NO DEVICE IS INFECTED ⚠</div>
    <pre id="log">> Waiting for user interaction...</pre>
    <div class="bar"><div class="fill" id="fill"></div></div>
    <div id="status">STATUS: STANDBY</div>
    <button id="start">START SIMULATION</button>
    <div class="foot">Це лише анімація в браузері. Вона не сканує пристрій і не змінює файли.</div>
  </main>
</div>
<div class="scanlines"></div>
<script>
const log = document.getElementById('log');
const fill = document.getElementById('fill');
const status = document.getElementById('status');
const start = document.getElementById('start');
const lines = [
  "> Initializing GHOST interface...",
  "> Loading visual modules... OK",
  "> Checking demo environment... SAFE",
  "> Simulating memory scan...",
  "> Simulating network scan...",
  "> No real files or network activity.",
  "> Rendering warning sequence...",
  "> GHOST PROTOCOL: VISUAL MODE",
  "> SIMULATION COMPLETE."
];
function tickClock() {
  document.getElementById('clock').textContent = new Date().toLocaleTimeString('uk-UA');
}
setInterval(tickClock, 1000); tickClock();
let running = false;
start.addEventListener('click', () => {
  if (running) return;
  running = true; start.disabled = true; start.textContent = 'SIMULATION RUNNING...';
  log.textContent = '';
  status.textContent = 'STATUS: INITIALIZING';
  let i = 0;
  const timer = setInterval(() => {
    if (i < lines.length) {
      log.textContent += lines[i++] + '\n';
      fill.style.width = Math.round(i / lines.length * 100) + '%';
      status.textContent = 'STATUS: ' + Math.round(i / lines.length * 100) + '%';
    } else {
      clearInterval(timer);
      status.textContent = 'STATUS: COMPLETE — DEMO ONLY';
      start.disabled = false; start.textContent = 'RUN AGAIN'; running = false;
    }
  }, 850);
});
</script>
</body>
</html>

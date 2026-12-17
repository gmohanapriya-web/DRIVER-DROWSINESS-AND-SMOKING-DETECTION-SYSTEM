# DRIVER-DROWSINESS-AND-SMOKING-DETECTION-SYSTEM
AI – BASED DRIVER DROWSINESS AND SMOKING DETECTION SYSTEM FOR ENHANCED ROAD SAFETY
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Driver Monitor PRO - Drowsiness, Yawning, Distraction & Smoking Detection</title>
<style>
  :root { --bg:#0b1220; --card:#131c2e; --line:#22304a; --text:#e6edf7; --muted:#8ea0bd; --ok:#22c55e; --warn:#f59e0b; --bad:#ef4444; --accent:#3b82f6; }
  * { box-sizing:border-box; }
  body { margin:0; background:var(--bg); color:var(--text); font-family:system-ui,-apple-system,Segoe UI,Arial,sans-serif; }
  header { display:flex; align-items:center; justify-content:space-between; gap:12px; padding:12px 18px; background:#060b14; border-bottom:1px solid var(--line); flex-wrap:wrap; }
  header h1 { margin:0; font-size:18px; }
  header span { color:var(--muted); font-size:12px; }
  .grid { display:grid; grid-template-columns:minmax(0,1.6fr) minmax(300px,1fr); gap:14px; padding:14px; }
  @media (max-width:900px){ .grid { grid-template-columns:1fr; } }
  .stage { position:relative; background:#000; border-radius:12px; overflow:hidden; border:3px solid var(--line); }
  .stage.alert { border-color:var(--bad); animation:pulse .5s infinite alternate; }
  @keyframes pulse { from { box-shadow:0 0 0 0 rgba(239,68,68,0); } to { box-shadow:0 0 28px 5px rgba(239,68,68,.85); } }
  video { display:none; }
  canvas#out { width:100%; display:block; background:#000; }
  #banner { position:absolute; top:12px; left:0; right:0; text-align:center; font-weight:800; font-size:clamp(18px,3.2vw,30px); color:#fff; text-shadow:0 2px 10px #000; pointer-events:none; padding:0 10px; }
  #stateBadge { position:absolute; left:12px; bottom:12px; padding:5px 12px; border-radius:99px; font-weight:700; font-size:13px; background:rgba(15,23,42,.85); border:1px solid var(--line); }
  .controls { display:flex; gap:8px; flex-wrap:wrap; margin-top:10px; }
  button { background:var(--accent); color:#fff; border:0; padding:10px 16px; border-radius:8px; font-size:14px; font-weight:600; cursor:pointer; }
  button.sec { background:#25324c; }
  button:hover { filter:brightness(1.12); }
  button:disabled { opacity:.55; cursor:default; }
  #msg { margin-top:8px; color:var(--warn); font-size:14px; min-height:18px; }
  #help { margin-top:8px; background:var(--card); border:1px solid var(--line); border-radius:10px; padding:12px 14px; font-size:13px; color:var(--muted); line-height:1.5; }
  #help b { color:var(--text); }
  code { background:#0b1220; padding:1px 6px; border-radius:4px; color:#93c5fd; }
  aside { display:flex; flex-direction:column; gap:12px; }
  .card { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:12px 14px; }
  .card h3 { margin:0 0 8px; font-size:12px; color:var(--muted); text-transform:uppercase; letter-spacing:.06em; }
  .gauge { height:16px; background:#0b1220; border-radius:99px; overflow:hidden; border:1px solid var(--line); }
  #gaugeFill { height:100%; width:0%; background:var(--ok); transition:width .25s, background .25s; }
  .score { display:flex; justify-content:space-between; align-items:baseline; margin-bottom:6px; }
  #scoreNum { font-size:30px; font-weight:800; }
  .metrics { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
  .m { background:#0b1220; border:1px solid var(--line); border-radius:8px; padding:8px 10px; }
  .m small { display:block; color:var(--muted); font-size:11px; }
  .m b { font-size:17px; }
  label.sl { display:block; font-size:12px; color:var(--muted); margin-top:8px; }
  input[type=range] { width:100%; }
  .tg { display:flex; align-items:center; gap:8px; font-size:13px; margin-top:7px; }
  #log { max-height:150px; overflow:auto; font-size:12px; color:var(--muted); }
  #log div { padding:3px 0; border-bottom:1px solid var(--line); }
  #log .bad { color:#fca5a5; } #log .warn { color:#fcd34d; } #log .info { color:#93c5fd; }
  canvas#chart { width:100%; height:80px; display:block; background:#0b1220; border-radius:8px; border:1px solid var(--line); }

  .advanced-card { position:relative; }
  .risk-grid,.analytics-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:7px; }
  .risk-box,.analytics-grid>div { background:#0b1220; border:1px solid var(--line); border-radius:8px; padding:8px; text-align:center; }
  .risk-box small,.analytics-grid small { display:block; color:var(--muted); font-size:10px; }
  .risk-box b,.analytics-grid b { display:block; margin-top:3px; font-size:15px; }
  .mini-status { display:flex; justify-content:space-between; gap:6px; margin-top:8px; font-size:11px; color:var(--muted); }
  .mini-status b { color:var(--text); }
  .attention-row { display:flex; justify-content:space-between; padding:7px 0; border-bottom:1px solid var(--line); font-size:12px; }
  .attention-row:last-child { border-bottom:0; }
  .progress-label { display:flex; justify-content:space-between; margin:9px 0 5px; color:var(--muted); font-size:11px; }
  #breakFill { height:100%; width:0%; background:var(--accent); transition:width .3s; }
  .mini-controls { margin-top:10px; }
  #evidence { width:100%; display:block; background:#000; border:1px solid var(--line); border-radius:8px; }
  #evidenceText { margin-top:7px; font-size:11px; color:var(--muted); }
  @media(max-width:420px){ .risk-grid,.analytics-grid{grid-template-columns:1fr 1fr;} }
</style>
</head>
<body>
<header>
  <h1>Driver Monitor PRO</h1>
  <span>Real-time drowsiness &bull; yawning &bull; distraction &bull; smoking gesture &mdash; runs fully in your browser, nothing is uploaded</span>
</header>

<div class="grid">
  <section>
    <div class="stage" id="stage">
      <video id="video" playsinline muted></video>
      <canvas id="out" width="640" height="480"></canvas>
      <div id="banner"></div>
      <div id="stateBadge">Not started</div>
    </div>
    <div class="controls">
      <button id="btnStart">Start Camera</button>
      <button id="btnCal" class="sec" disabled>Recalibrate</button>
      <button id="btnFull" class="sec">Fullscreen</button>
      <button id="btnCsv" class="sec">Export log (CSV)</button>
    </div>
    <div id="msg"></div>
    <div id="help" hidden>
      <b>Camera blocked? Try this:</b><br>
      1. Click the camera / lock icon left of the address bar, set <b>Camera = Allow</b>, then press F5.<br>
      2. Open this file in <b>Chrome or Edge</b> (not inside WhatsApp, an email preview or a code editor).<br>
      3. Windows: Settings &rarr; Privacy &amp; security &rarr; Camera &rarr; allow apps and desktop apps.<br>
      4. Close Zoom / Teams / other tabs that use the camera.<br>
      5. Still stuck? In this folder run <code>python -m http.server 8000</code> and open <code>http://localhost:8000/driver_monitor_pro.html</code>
    </div>
  </section>

  <aside>
    <div class="card">
      <h3>Fatigue score</h3>
      <div class="score"><span id="scoreNum">0</span><span id="scoreLabel" style="color:var(--muted)">Waiting for camera</span></div>
      <div class="gauge"><div id="gaugeFill"></div></div>
    </div>

    <div class="card">
      <h3>Live metrics</h3>
      <div class="metrics">
        <div class="m"><small>Eye openness (EAR)</small><b id="mEar">-</b></div>
        <div class="m"><small>Mouth openness (MAR)</small><b id="mMar">-</b></div>
        <div class="m"><small>Eyes closed for</small><b id="mClosed">0.0 s</b></div>
        <div class="m"><small>PERCLOS (60 s)</small><b id="mPerclos">0%</b></div>
        <div class="m"><small>Blinks / min</small><b id="mBlink">0</b></div>
        <div class="m"><small>Yawns (last 5 min)</small><b id="mYawn">0</b></div>
        <div class="m"><small>Smoking gesture</small><b id="mSmoke">None</b></div>
        <div class="m"><small>Speed (FPS)</small><b id="mFps">-</b></div>
      </div>
    </div>

    <div class="card">
      <h3>Eye openness graph</h3>
      <canvas id="chart" width="320" height="80"></canvas>
    </div>


    <div class="card advanced-card">
      <h3>AI Safety Dashboard</h3>
      <div class="risk-grid">
        <div class="risk-box"><small>Safety</small><b id="safetyScore">100%</b></div>
        <div class="risk-box"><small>Attention</small><b id="attentionScore">100%</b></div>
        <div class="risk-box"><small>Drowsiness</small><b id="drowsyScore">0%</b></div>
        <div class="risk-box"><small>Distraction</small><b id="distractionScore">0%</b></div>
        <div class="risk-box"><small>Smoking</small><b id="smokingScore">0%</b></div>
        <div class="risk-box"><small>Drive time</small><b id="driveTime">00:00</b></div>
      </div>
      <div class="mini-status">
        <span>Camera <b id="cameraStatus">OFF</b></span>
        <span>AI <b id="aiStatus">WAITING</b></span>
        <span>FPS <b id="dashFps">-</b></span>
      </div>
    </div>

    <div class="card advanced-card">
      <h3>Driver Attention</h3>
      <div class="attention-row"><span>Facing forward</span><b id="attentionState">Waiting</b></div>
      <div class="attention-row"><span>Phone / object risk</span><b id="phoneRisk">Not detected</b></div>
      <div class="attention-row"><span>Face presence</span><b id="faceState">Not detected</b></div>
      <div class="attention-row"><span>Light condition</span><b id="lightState">Checking</b></div>
    </div>

    <div class="card advanced-card">
      <h3>Session Analytics</h3>
      <div class="analytics-grid">
        <div><small>Critical alerts</small><b id="criticalCount">0</b></div>
        <div><small>Distraction events</small><b id="distractionCount">0</b></div>
        <div><small>Smoking events</small><b id="smokingCount">0</b></div>
        <div><small>Yawns</small><b id="yawnCount">0</b></div>
        <div><small>Longest eyes closed</small><b id="maxClosed">0.0 s</b></div>
        <div><small>Break status</small><b id="breakStatus">Not due</b></div>
      </div>
      <div class="progress-label"><span>Break reminder</span><span id="breakPercent">0%</span></div>
      <div class="gauge"><div id="breakFill"></div></div>
    </div>

    <div class="card advanced-card">
      <h3>Detection Controls</h3>
      <div class="tg"><input type="checkbox" id="tPhone" checked><label for="tPhone">Phone / object distraction heuristic</label></div>
      <div class="tg"><input type="checkbox" id="tBreak" checked><label for="tBreak">Break reminder</label></div>
      <label class="sl">Break reminder after: <b id="vBreak">45</b> min</label>
      <input type="range" id="rBreak" min="10" max="180" step="5" value="45">
      <div class="tg"><input type="checkbox" id="tEvidence" checked><label for="tEvidence">Capture critical-event evidence frame</label></div>
      <div class="controls mini-controls">
        <button id="btnReset" class="sec">Reset Session</button>
        <button id="btnReport" class="sec">Session Report</button>
      </div>
    </div>

    <div class="card">
      <h3>Settings</h3>
      <label class="sl">Eye-closed threshold (EAR): <b id="vEar">0.21</b> <span style="opacity:.7">(auto-set by calibration)</span></label>
      <input type="range" id="rEar" min="0.10" max="0.35" step="0.01" value="0.21">
      <label class="sl">Drowsy alert after: <b id="vClosed">1.5</b> s eyes closed</label>
      <input type="range" id="rClosed" min="0.5" max="4" step="0.1" value="1.5">
      <label class="sl">Smoking alert after: <b id="vSmoke">2.5</b> s hand at mouth</label>
      <input type="range" id="rSmoke" min="1" max="6" step="0.5" value="2.5">
      <div class="tg"><input type="checkbox" id="tSound" checked><label for="tSound">Beep alarm</label></div>
      <div class="tg"><input type="checkbox" id="tVoice"><label for="tVoice">Voice warning</label></div>
      <div class="tg"><input type="checkbox" id="tHead" checked><label for="tHead">Head-position / look-away alerts</label></div>
      <div class="tg"><input type="checkbox" id="tSmoke" checked><label for="tSmoke">Smoking detection (turn off for max speed)</label></div>
    </div>

    <div class="card">
      <h3>Event log &nbsp;<span id="sessTime" style="text-transform:none;letter-spacing:0"></span></h3>
      <div id="log"><div>No events yet</div></div>
    </div>
    <div class="card advanced-card">
      <h3>Evidence Frame</h3>
      <canvas id="evidence" width="320" height="240"></canvas>
      <div id="evidenceText">No critical event captured.</div>
    </div>
  </aside>
</div>

<script>
"use strict";
const $ = id => document.getElementById(id);

// ------------------------------ Constants ------------------------------ //
const LEFT_EYE  = [362, 385, 387, 263, 373, 380];
const RIGHT_EYE = [33, 160, 158, 133, 153, 144];
const MOUTH_TOP = 13, MOUTH_BOTTOM = 14, MOUTH_LEFT = 78, MOUTH_RIGHT = 308;
const CHEEK_L = 234, CHEEK_R = 454, NOSE = 1, FOREHEAD = 10, CHIN = 152;
const MAR_THRESHOLD = 0.60, YAWN_SECONDS = 1.2;
const YAW_DEV = 0.17, PITCH_DEV = 0.10;      // head-pose deviation from calibrated baseline
const HANDS_EVERY_N = 3;                     // run hand model on every 3rd frame (big speed-up)
const CALIB_MS = 3000;

const cfg = { ear: 0.21, closedSec: 1.5, smokeSec: 2.5, sound: true, voice: false, smokeOn: true, headOn: true };
const base = { yaw: 0.5, pitch: 0.5 };

// ------------------------------ UI bindings ---------------------------- //
[["rEar","vEar","ear"],["rClosed","vClosed","closedSec"],["rSmoke","vSmoke","smokeSec"]].forEach(([r,v,k]) => {
  $(r).addEventListener("input", () => { cfg[k] = parseFloat($(r).value); $(v).textContent = cfg[k]; });
});
[["tSound","sound"],["tVoice","voice"],["tHead","headOn"],["tSmoke","smokeOn"]].forEach(([id,k]) => {
  $(id).addEventListener("change", () => { cfg[k] = $(id).checked; if (k === "smokeOn" && !cfg.smokeOn) handRes = null; });
});
$("btnFull").addEventListener("click", () => {
  const s = $("stage");
  if (document.fullscreenElement) document.exitFullscreen(); else if (s.requestFullscreen) s.requestFullscreen();
});

// ------------------------------ Helpers -------------------------------- //
const dist = (a, b) => Math.hypot(a.x - b.x, a.y - b.y);
const eyeAR = p => (dist(p[1], p[5]) + dist(p[2], p[4])) / (2 * dist(p[0], p[3]) + 1e-6);
const median = a => { const s = [...a].sort((x, y) => x - y); return s[Math.floor(s.length / 2)]; };
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));

class Timer {
  constructor() { this.t0 = null; }
  update(cond, now) { if (cond) { if (this.t0 === null) this.t0 = now; return (now - this.t0) / 1000; } this.t0 = null; return 0; }
  reset() { this.t0 = null; }
}
const eyeT = new Timer(), yawnT = new Timer(), smokeT = new Timer(), awayT = new Timer(), pitchT = new Timer();

// ------------------------------ Alerts --------------------------------- //
let audioCtx = null, lastBeep = 0, lastVoice = 0;
function beep(freq) {
  const now = performance.now();
  if (!cfg.sound || !audioCtx || now - lastBeep < 2500) return;
  lastBeep = now;
  const o = audioCtx.createOscillator(), g = audioCtx.createGain();
  o.type = "square"; o.frequency.value = freq || 900; g.gain.value = 0.15;
  o.connect(g); g.connect(audioCtx.destination);
  o.start(); o.stop(audioCtx.currentTime + 0.55);
}
function speak(text) {
  const now = performance.now();
  if (!cfg.voice || !("speechSynthesis" in window) || now - lastVoice < 6000) return;
  lastVoice = now;
  speechSynthesis.speak(new SpeechSynthesisUtterance(text));
}

const events = [];              // {time, type, detail} for CSV
const activeEv = {};
const sessionStart = Date.now();
function addLog(type, text) {
  events.push({ time: new Date().toISOString(), type, detail: text });
  const log = $("log");
  if (log.firstChild && log.firstChild.textContent === "No events yet") log.innerHTML = "";
  const d = document.createElement("div");
  d.className = type;
  d.textContent = new Date().toLocaleTimeString() + " - " + text;
  log.prepend(d);
  while (log.children.length > 60) log.removeChild(log.lastChild);
}
function edge(key, type, text, on) {
  if (on && !activeEv[key]) { activeEv[key] = true; addLog(type, text); }
  else if (!on) activeEv[key] = false;
}
$("btnCsv").addEventListener("click", () => {
  const rows = ["time,type,detail"].concat(events.map(e => `${e.time},${e.type},"${e.detail.replace(/"/g, '""')}"`));
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([rows.join("\n")], { type: "text/csv" }));
  a.download = "driver_monitor_log.csv"; a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 2000);
});

// ------------------------------ Calibration ---------------------------- //
const calib = { active: false, t0: 0, ear: [], yaw: [], pitch: [] };
function startCalibration() {
  calib.active = true; calib.t0 = performance.now(); calib.ear = []; calib.yaw = []; calib.pitch = [];
  [eyeT, yawnT, smokeT, awayT, pitchT].forEach(t => t.reset());
}
function finishCalibration() {
  calib.active = false;
  if (calib.ear.length < 15) { addLog("warn", "Calibration failed (face not visible). Using default settings."); return; }
  const e = median(calib.ear);
  cfg.ear = clamp(+(e * 0.72).toFixed(2), 0.12, 0.30);
  $("rEar").value = cfg.ear; $("vEar").textContent = cfg.ear;
  base.yaw = median(calib.yaw); base.pitch = median(calib.pitch);
  addLog("info", `Calibrated: your open-eye EAR = ${e.toFixed(2)}, closed threshold set to ${cfg.ear}`);
}
$("btnCal").addEventListener("click", startCalibration);

// ------------------------------ Models --------------------------------- //
let faceRes = null, handRes = null, faceLandmarker = null, handLandmarker = null, lastTs = 0;
const VISION_URL = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";
const FACE_MODEL = "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task";
const HAND_MODEL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";

async function loadModels() {
  const vision = await import(VISION_URL + "/vision_bundle.mjs");
  const fileset = await vision.FilesetResolver.forVisionTasks(VISION_URL + "/wasm");
  const make = async delegate => {
    faceLandmarker = await vision.FaceLandmarker.createFromOptions(fileset, {
      baseOptions: { modelAssetPath: FACE_MODEL, delegate }, runningMode: "VIDEO", numFaces: 1,
      minFaceDetectionConfidence: 0.5, minTrackingConfidence: 0.5
    });
    handLandmarker = await vision.HandLandmarker.createFromOptions(fileset, {
      baseOptions: { modelAssetPath: HAND_MODEL, delegate }, runningMode: "VIDEO", numHands: 2,
      minHandDetectionConfidence: 0.6, minTrackingConfidence: 0.5
    });
  };
  try { await make("GPU"); }
  catch (e) { console.warn("GPU not available, using CPU", e); await make("CPU"); }
}

// ------------------------------ Rolling stats -------------------------- //
const perclosBuf = [];          // {t, c}
let closeStart = null;
const blinks = [];              // timestamps
const yawnsTs = [];             // timestamps of yawns
const puffs = [];               // timestamps of hand-to-mouth episodes
let handStart = null, smokeUntil = 0, yawningPrev = false;
const earHist = [];
const chart = $("chart"), cctx = chart.getContext("2d");
const canvas = $("out"), ctx = canvas.getContext("2d"), video = $("video");

function drawChart() {
  const w = chart.width, h = chart.height;
  cctx.clearRect(0, 0, w, h);
  const y = v => h - clamp(v / 0.5, 0, 1) * (h - 6) - 3;
  cctx.strokeStyle = "#ef4444"; cctx.setLineDash([4, 4]); cctx.beginPath();
  cctx.moveTo(0, y(cfg.ear)); cctx.lineTo(w, y(cfg.ear)); cctx.stroke(); cctx.setLineDash([]);
  cctx.strokeStyle = "#22c55e"; cctx.lineWidth = 2; cctx.beginPath();
  earHist.forEach((v, i) => { const x = i * (w / 300); i ? cctx.lineTo(x, y(v)) : cctx.moveTo(x, y(v)); });
  cctx.stroke(); cctx.lineWidth = 1;
}

// ------------------------------ Main frame ----------------------------- //
let frameNo = 0, fpsCount = 0, fpsT0 = performance.now();
let closedFor = 0;                 // shared with the dashboard code
let live = { faceFound:false, lookAway:false, headPos:false, drowsy:false, smoking:false, score:0, handAtMouth:false };

function processFrame() {
  const now = performance.now();
  const W = canvas.width, H = canvas.height;

  ctx.save();
  ctx.translate(W, 0); ctx.scale(-1, 1);
  ctx.drawImage(video, 0, 0, W, H);

  let faceFound = false, earV = 0, marV = 0;
  let drowsy = false, yawning = false, lookAway = false, headPos = false;
  let mouth = null, faceW = 1, yawR = 0.5, pitchR = 0.5;

  if (faceRes && faceRes.multiFaceLandmarks && faceRes.multiFaceLandmarks.length) {
    faceFound = true;
    const lm = faceRes.multiFaceLandmarks[0];
    const pt = i => ({ x: lm[i].x * W, y: lm[i].y * H });
    const L = LEFT_EYE.map(pt), R = RIGHT_EYE.map(pt);
    earV = (eyeAR(L) + eyeAR(R)) / 2;
    const top = pt(MOUTH_TOP), bot = pt(MOUTH_BOTTOM), ml = pt(MOUTH_LEFT), mr = pt(MOUTH_RIGHT);
    marV = dist(top, bot) / (dist(ml, mr) + 1e-6);
    mouth = { x: (ml.x + mr.x) / 2, y: (top.y + bot.y) / 2 };
    faceW = dist(pt(CHEEK_L), pt(CHEEK_R));
    yawR = (lm[NOSE].x - lm[CHEEK_L].x) / (lm[CHEEK_R].x - lm[CHEEK_L].x + 1e-6);
    pitchR = (lm[NOSE].y - lm[FOREHEAD].y) / (lm[CHIN].y - lm[FOREHEAD].y + 1e-6);

    ctx.lineWidth = 2;
    [L, R].forEach(e => {
      ctx.strokeStyle = earV < cfg.ear ? "#ef4444" : "#22c55e";
      ctx.beginPath(); e.forEach((p, i) => i ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)); ctx.closePath(); ctx.stroke();
    });
    ctx.strokeStyle = marV > MAR_THRESHOLD ? "#f59e0b" : "#38bdf8";
    ctx.beginPath(); ctx.moveTo(ml.x, ml.y); ctx.lineTo(top.x, top.y); ctx.lineTo(mr.x, mr.y); ctx.lineTo(bot.x, bot.y); ctx.closePath(); ctx.stroke();
  }

  // Hand landmarks (only drawn fingertips to stay light)
  let handAtMouth = false;
  if (cfg.smokeOn && handRes && handRes.multiHandLandmarks) {
    handRes.multiHandLandmarks.forEach(h => {
      ctx.fillStyle = "#f59e0b";
      [4, 8, 12].forEach(i => { ctx.beginPath(); ctx.arc(h[i].x * W, h[i].y * H, 5, 0, 6.3); ctx.fill(); });
      if (mouth) [4, 8, 12].forEach(i => { if (dist({ x: h[i].x * W, y: h[i].y * H }, mouth) < 0.28 * faceW) handAtMouth = true; });
    });
  }
  ctx.restore();

  // -------- Calibration phase --------
  if (calib.active) {
    const el = now - calib.t0;
    if (faceFound) { calib.ear.push(earV); calib.yaw.push(yawR); calib.pitch.push(pitchR); }
    $("banner").textContent = `Calibrating... look straight, eyes open (${Math.max(0, Math.ceil((CALIB_MS - el) / 1000))})`;
    $("banner").style.color = "#93c5fd";
    $("stage").classList.remove("alert");
    if (el >= CALIB_MS) finishCalibration();
    updateFps(); return;
  }

  // -------- Detection logic --------
  const closedNow = faceFound && earV < cfg.ear;
  closedFor = eyeT.update(closedNow, now);
  drowsy = closedFor >= cfg.closedSec;

  // blinks + PERCLOS
  if (faceFound) {
    if (closedNow && closeStart === null) closeStart = now;
    if (!closedNow && closeStart !== null) { const d = now - closeStart; if (d > 50 && d < 600) blinks.push(now); closeStart = null; }
    perclosBuf.push({ t: now, c: closedNow ? 1 : 0 });
  }
  while (perclosBuf.length && perclosBuf[0].t < now - 60000) perclosBuf.shift();
  while (blinks.length && blinks[0] < now - 60000) blinks.shift();
  while (yawnsTs.length && yawnsTs[0] < now - 300000) yawnsTs.shift();
  while (puffs.length && puffs[0] < now - 45000) puffs.shift();
  const perclos = perclosBuf.length ? perclosBuf.reduce((s, x) => s + x.c, 0) / perclosBuf.length : 0;

  // yawning
  yawning = yawnT.update(faceFound && marV > MAR_THRESHOLD, now) >= YAWN_SECONDS;
  if (yawning && !yawningPrev) yawnsTs.push(now);
  yawningPrev = yawning;

  // head pose
  if (cfg.headOn && faceFound) {
    lookAway = awayT.update(Math.abs(yawR - base.yaw) > YAW_DEV, now) >= 2.0;
    headPos  = pitchT.update(Math.abs(pitchR - base.pitch) > PITCH_DEV, now) >= 1.5;
  } else { awayT.reset(); pitchT.reset(); }

  // smoking gesture: long hold OR repeated hand-to-mouth "puffs"
  const hold = smokeT.update(handAtMouth, now);
  if (handAtMouth && handStart === null) handStart = now;
  if (!handAtMouth && handStart !== null) { if (now - handStart >= 800) puffs.push(now); handStart = null; }
  if (now > smokeUntil && cfg.smokeOn && (hold >= cfg.smokeSec || puffs.length >= 3)) { smokeUntil = now + 6000; puffs.length = 0; }
  const smoking = cfg.smokeOn && now < smokeUntil;

  // -------- Fatigue score (0-100) --------
  let score = Math.min(50, perclos / 0.20 * 50) + Math.min(30, yawnsTs.length * 10) + Math.min(20, closedFor / cfg.closedSec * 20);
  if (!faceFound) score = 0;
  score = Math.round(clamp(score, 0, 100));

  // -------- Alerts / UI --------
  const alerts = [];
  if (drowsy) alerts.push("DROWSINESS ALERT! WAKE UP!");
  if (smoking) alerts.push("SMOKING DETECTED!");
  if (lookAway) alerts.push("EYES ON THE ROAD!");
  if (headPos) alerts.push("HEAD POSITION WARNING");
  if (score >= 70 && !drowsy) alerts.push("HIGH FATIGUE - TAKE A BREAK");
  const critical = drowsy || smoking || lookAway || headPos || score >= 70;

  $("stage").classList.toggle("alert", critical);
  $("banner").textContent = alerts[0] || (yawning ? "Yawning detected" : "");
  $("banner").style.color = critical ? "#fff" : "#fbbf24";
  if (drowsy) { beep(900); speak("Warning. You are drowsy. Wake up."); }
  else if (smoking) { beep(600); speak("Smoking detected."); }
  else if (lookAway || headPos) { beep(700); speak("Keep your eyes on the road."); }
  else if (score >= 70) { beep(500); speak("You are very tired. Please take a break."); }

  edge("drowsy", "bad", "Drowsiness alert (eyes closed too long)", drowsy);
  edge("smoke", "bad", "Smoking gesture detected", smoking);
  edge("away", "warn", "Driver looking away from the road", lookAway);
  edge("head", "warn", "Abnormal head position", headPos);
  edge("yawn", "warn", "Yawn detected", yawning);
  edge("fatigue", "bad", "High fatigue score (" + score + ")", score >= 70);

  const badge = $("stateBadge");
  if (!faceFound) { badge.textContent = "No face detected"; badge.style.color = "#fcd34d"; }
  else if (drowsy) { badge.textContent = "DROWSY"; badge.style.color = "#fca5a5"; }
  else if (smoking) { badge.textContent = "SMOKING"; badge.style.color = "#fca5a5"; }
  else if (lookAway || headPos) { badge.textContent = "DISTRACTED"; badge.style.color = "#fcd34d"; }
  else if (score >= 30) { badge.textContent = "TIRED"; badge.style.color = "#fcd34d"; }
  else { badge.textContent = "ALERT & AWAKE"; badge.style.color = "#86efac"; }

  live = { faceFound, lookAway, headPos, drowsy, smoking, score, handAtMouth };
  $("scoreNum").textContent = score;
  $("scoreLabel").textContent = score >= 70 ? "Fatigued - stop and rest" : score >= 30 ? "Getting tired" : "Alert";
  $("gaugeFill").style.width = score + "%";
  $("gaugeFill").style.background = score >= 70 ? "var(--bad)" : score >= 30 ? "var(--warn)" : "var(--ok)";

  $("mEar").textContent = faceFound ? earV.toFixed(2) : "-";
  $("mMar").textContent = faceFound ? marV.toFixed(2) : "-";
  $("mClosed").textContent = closedFor.toFixed(1) + " s";
  $("mPerclos").textContent = Math.round(perclos * 100) + "%";
  $("mBlink").textContent = blinks.length;
  $("mYawn").textContent = yawnsTs.length;
  $("mSmoke").textContent = smoking ? "DETECTED" : (handAtMouth ? "Hand at mouth" : (cfg.smokeOn ? "None" : "Off"));
  $("sessTime").textContent = "session " + Math.floor((Date.now() - sessionStart) / 60000) + " min";

  earHist.push(faceFound ? earV : 0); if (earHist.length > 300) earHist.shift();
  if (frameNo % 4 === 0) drawChart();
  updateFps();
}

function updateFps() {
  fpsCount++;
  const t = performance.now();
  if (t - fpsT0 >= 1000) { $("mFps").textContent = fpsCount; fpsCount = 0; fpsT0 = t; }
}

// ------------------------------ Loop ----------------------------------- //
function tick() {
  if (video.readyState < 2) return;
  frameNo++;
  const ts = Math.max(performance.now(), lastTs + 1); lastTs = ts;
  try {
    const fr = faceLandmarker.detectForVideo(video, ts);
    faceRes = { multiFaceLandmarks: fr.faceLandmarks || [] };
    if (cfg.smokeOn && frameNo % HANDS_EVERY_N === 0) {
      const hr = handLandmarker.detectForVideo(video, ts);
      handRes = { multiHandLandmarks: hr.landmarks || [] };
    }
    processFrame();
  } catch (e) { console.error(e); }
}
function schedule() {
  const next = () => { tick(); schedule(); };
  if ("requestVideoFrameCallback" in video) video.requestVideoFrameCallback(next);
  else requestAnimationFrame(next);
}

// ------------------------------ Start ---------------------------------- //
const msg = $("msg");
function camError(e) {
  let t = "Camera error (" + e.name + "). ";
  if (e.name === "NotAllowedError") t += "Permission is blocked - see the steps below.";
  else if (e.name === "NotFoundError") t += "No camera was found on this device.";
  else if (e.name === "NotReadableError") t += "Another app is using the camera. Close Zoom/Teams and retry.";
  else t += e.message;
  msg.textContent = t; $("help").hidden = false;
  $("btnStart").disabled = false; $("btnStart").textContent = "Start Camera";
}

$("btnStart").addEventListener("click", async () => {
  msg.textContent = ""; $("help").hidden = true;
  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    msg.textContent = "This page cannot access the camera in this mode."; $("help").hidden = false; return;
  }
  $("btnStart").disabled = true; $("btnStart").textContent = "Starting...";
  try {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { width: { ideal: 640 }, height: { ideal: 480 }, frameRate: { ideal: 30 }, facingMode: "user" }, audio: false
    });
    video.srcObject = stream;
    await video.play();
    canvas.width = video.videoWidth || 640; canvas.height = video.videoHeight || 480;

    msg.textContent = "Loading AI models (first start takes a few seconds)...";
    try { await loadModels(); }
    catch (err) {
      msg.textContent = "Could not load the AI models (" + (err.message || err) + "). Check your internet connection and reload.";
      $("btnStart").disabled = false; $("btnStart").textContent = "Start Camera";
      return;
    }
    msg.textContent = "";

    $("btnStart").textContent = "Running"; $("btnCal").disabled = false;
    advanced.startedAt = Date.now();
    addLog("info", "Monitoring started");
    startCalibration();           // auto-calibrate for the first 3 seconds
    schedule();
  } catch (e) { camError(e); }
});

// ------------------------------ Advanced features ------------------------- //
const advanced = {
  phoneOn: true, breakOn: true, evidenceOn: true, breakMin: 45,
  maxClosed: 0, critical: 0, distraction: 0, smoking: 0,
  startedAt: null, lastEventSnapshot: 0
};

$("tPhone").addEventListener("change", () => advanced.phoneOn = $("tPhone").checked);
$("tBreak").addEventListener("change", () => advanced.breakOn = $("tBreak").checked);
$("tEvidence").addEventListener("change", () => advanced.evidenceOn = $("tEvidence").checked);
$("rBreak").addEventListener("input", () => {
  advanced.breakMin = +$("rBreak").value;
  $("vBreak").textContent = advanced.breakMin;
});

function fmtTime(sec) {
  sec = Math.max(0, Math.floor(sec));
  const h = Math.floor(sec / 3600), m = Math.floor((sec % 3600) / 60), s = sec % 60;
  return h ? `${String(h).padStart(2,"0")}:${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`
           : `${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
}

function captureEvidence(reason) {
  if (!advanced.evidenceOn || performance.now() - advanced.lastEventSnapshot < 4000) return;
  advanced.lastEventSnapshot = performance.now();
  const ec = $("evidence"), ex = ec.getContext("2d");
  ex.clearRect(0,0,ec.width,ec.height);
  ex.drawImage(canvas,0,0,ec.width,ec.height);
  $("evidenceText").textContent = new Date().toLocaleTimeString() + " — " + reason;
}

function advancedEventCounter(key, active) {
  if (!activeEv[key] && active) {
    if (key === "drowsy" || key === "smoke" || key === "away" || key === "head" || key === "fatigue") advanced.critical++;
    if (key === "away" || key === "head") advanced.distraction++;
    if (key === "smoke") advanced.smoking++;
  }
}

const originalEdge = edge;
edge = function(key, type, text, on) {
  advancedEventCounter(key, on);
  originalEdge(key, type, text, on);
  if (on && (type === "bad" || type === "warn")) captureEvidence(text);
};

function updateAdvancedUI(now, faceFound, lookAway, headPos, drowsy, smoking, score, handAtMouth) {
  const elapsed = advanced.startedAt ? (Date.now() - advanced.startedAt) / 1000 : 0;
  $("driveTime").textContent = fmtTime(elapsed);
  $("cameraStatus").textContent = video.srcObject ? "ON" : "OFF";
  $("aiStatus").textContent = faceLandmarker ? "READY" : "WAITING";
  $("dashFps").textContent = $("mFps").textContent;

  const dScore = clamp(Math.round(score),0,100);
  const disScore = clamp(Math.round((lookAway ? 75 : 0) + (headPos ? 25 : 0)),0,100);
  const smScore = smoking ? 100 : handAtMouth ? 45 : 0;
  const attention = clamp(100 - Math.max(dScore, disScore, smScore),0,100);
  const safety = clamp(Math.round((attention * .55) + ((100-dScore) * .30) + ((100-smScore) * .15)),0,100);

  $("safetyScore").textContent = safety + "%";
  $("attentionScore").textContent = attention + "%";
  $("drowsyScore").textContent = dScore + "%";
  $("distractionScore").textContent = disScore + "%";
  $("smokingScore").textContent = smScore + "%";

  $("attentionState").textContent = !faceFound ? "No driver face" :
    lookAway ? "Looking away" : headPos ? "Head misaligned" : "Facing forward";
  $("phoneRisk").textContent = advanced.phoneOn && handAtMouth ? "Possible object/phone" : "Not detected";
  $("faceState").textContent = faceFound ? "Driver detected" : "Absent";
  $("lightState").textContent = faceFound ? "Sufficient" : "Check camera";

  $("criticalCount").textContent = advanced.critical;
  $("distractionCount").textContent = advanced.distraction;
  $("smokingCount").textContent = advanced.smoking;
  $("yawnCount").textContent = yawnsTs.length;
  advanced.maxClosed = Math.max(advanced.maxClosed, closedFor);
  $("maxClosed").textContent = advanced.maxClosed.toFixed(1) + " s";
  const breakPct = advanced.breakOn ? clamp(elapsed / (advanced.breakMin*60) * 100,0,100) : 0;
  $("breakPercent").textContent = Math.round(breakPct) + "%";
  $("breakFill").style.width = breakPct + "%";
  $("breakStatus").textContent = !advanced.breakOn ? "Off" :
    breakPct >= 100 ? "BREAK DUE" : Math.ceil(advanced.breakMin - elapsed/60) + " min left";
  if (advanced.breakOn && elapsed >= advanced.breakMin*60 && !activeEv.break) {
    activeEv.break = true;
    addLog("warn","Driving break reminder — please stop safely and rest.");
    beep(450); speak("You have been driving for a long time. Please take a break.");
  }
}
function resetAdvancedSession() {
  advanced.critical = advanced.distraction = advanced.smoking = advanced.maxClosed = 0;
  advanced.startedAt = Date.now();
  activeEv.break = false;
  $("log").innerHTML = "<div>No events yet</div>";
  $("evidenceText").textContent = "No critical event captured.";
  const ex = $("evidence").getContext("2d"); ex.clearRect(0,0,$("evidence").width,$("evidence").height);
  events.length = 0;
  [eyeT,yawnT,smokeT,awayT,pitchT].forEach(t=>t.reset());
  perclosBuf.length = blinks.length = yawnsTs.length = puffs.length = 0;
  smokeUntil = 0; closeStart = null; handStart = null;
}
$("btnReset").addEventListener("click", resetAdvancedSession);
$("btnReport").addEventListener("click", () => {
  const elapsed = advanced.startedAt ? (Date.now()-advanced.startedAt)/1000 : 0;
  const report = [
    "DRIVER MONITOR PRO — SESSION REPORT",
    "Generated: " + new Date().toLocaleString(),
    "Driving time: " + fmtTime(elapsed),
    "Critical alerts: " + advanced.critical,
    "Distraction events: " + advanced.distraction,
    "Smoking events: " + advanced.smoking,
    "Yawns: " + yawnsTs.length,
    "Longest eyes closed: " + advanced.maxClosed.toFixed(1) + " s",
    "Final fatigue score: " + $("scoreNum").textContent,
    "PERCLOS: " + $("mPerclos").textContent,
    "",
    "Note: AI detections are heuristics and should not replace safe driving decisions."
  ].join("\n");
  const a=document.createElement("a");
  a.href=URL.createObjectURL(new Blob([report],{type:"text/plain"}));
  a.download="driver_monitor_session_report.txt"; a.click();
  setTimeout(()=>URL.revokeObjectURL(a.href),2000);
});
const oldProcessFrame = processFrame;
processFrame = function() {
  oldProcessFrame();
  updateAdvancedUI(performance.now(), live.faceFound, live.lookAway, live.headPos,
    live.drowsy, live.smoking, live.score, live.handAtMouth);
};
</script>
</body>
</html>

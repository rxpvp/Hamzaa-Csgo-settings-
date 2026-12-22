
<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HAMZAA — PLAYER PROFILE</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
 --bg:#080607;--surface:#120b0c;--card:#160d0f;
 --line:rgba(255,255,255,.075);--text:#f5eeee;
 --muted:#927d80;--green:#ff3030;--green2:#c51626;
 --radius:16px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:100px}
body{background:var(--bg);color:var(--text);font-family:'Space Grotesk',sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;z-index:-1;background:radial-gradient(ellipse at 15% 5%,#ff30300b,transparent 35%),radial-gradient(ellipse at 85% 50%,#ff303008,transparent 35%)}
a{text-decoration:none;color:inherit}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
::selection{background:var(--green);color:white}
.wrap{width:min(1160px,calc(100% - 44px));margin:auto}

/* LOADER */
.loader{position:fixed;inset:0;background:#080607;z-index:100;display:grid;place-items:center;transition:opacity .7s,visibility .7s}
.loader.hide{opacity:0;visibility:hidden}
.loader-content{text-align:center}
.loader-logo{font-size:35px;font-weight:700;letter-spacing:-2px}
.loader-logo span{color:var(--green)}
.loader-line{width:180px;height:2px;background:#302020;margin:22px auto;overflow:hidden}
.loader-line:after{content:"";display:block;width:40%;height:100%;background:var(--green);animation:load 1s ease-in-out infinite}
.loader-label{font:9px 'DM Mono';color:var(--muted);letter-spacing:3px}
@keyframes load{from{transform:translateX(-100%)}to{transform:translateX(300%)}}

.cursor-glow{position:fixed;width:350px;height:350px;border-radius:50%;background:radial-gradient(circle,#ff30300b,transparent 68%);pointer-events:none;transform:translate(-50%,-50%);z-index:-1}

/* NAVIGATION */
header{position:sticky;top:0;z-index:30;background:#080607e8;backdrop-filter:blur(20px);border-bottom:1px solid var(--line)}
nav{width:min(1160px,calc(100% - 44px));height:76px;margin:auto;display:flex;align-items:center;justify-content:space-between;gap:20px}
.logo{font-size:21px;font-weight:700;letter-spacing:-1px}
.logo span{color:var(--green)}
.nav-links{display:flex;gap:28px}
.nav-links a{color:var(--muted);font:10px 'DM Mono';transition:color .25s}
.nav-links a:hover,.nav-links a.active{color:var(--green)}
.nav-status{font:9px 'DM Mono';color:var(--green);display:flex;align-items:center;gap:9px}
.online-dot{width:7px;height:7px;background:var(--green);border-radius:50%;box-shadow:0 0 12px #ff3030;animation:pulse 2s infinite}
@keyframes pulse{50%{opacity:.35;box-shadow:0 0 2px #ff3030}}

.btn{border:1px solid var(--line);background:#ffffff05;color:var(--text);padding:12px 16px;border-radius:8px;font:10px 'DM Mono';transition:.25s}
.btn:hover{border-color:var(--green);color:var(--green);transform:translateY(-2px);background:#ff30300c}
.btn.primary{background:var(--green);color:white;border-color:var(--green);box-shadow:0 0 20px #ff303025}
.btn.primary:hover{background:#ff5050;color:white;box-shadow:0 8px 30px #ff303050}

/* HERO */
.hero{min-height:570px;padding:105px 0 75px;display:flex;flex-direction:column;justify-content:center;border-bottom:1px solid var(--line);position:relative}
.hero-top{display:flex;align-items:center;gap:12px}
.tag{font:9px 'DM Mono';color:var(--green);border:1px solid #ff303035;padding:8px 11px;border-radius:4px;background:#ff303008;letter-spacing:1px}
.hero h1{font-size:clamp(85px,15vw,165px);letter-spacing:-.105em;line-height:.9;margin:35px 0 30px;font-weight:700}
.hero h1 span{color:transparent;-webkit-text-stroke:1px #ff55557a}
.hero-bottom{display:flex;justify-content:space-between;align-items:end;gap:30px;flex-wrap:wrap}
.hero-desc{max-width:390px;color:var(--muted);font-size:14px;line-height:1.9}
.hero-meta{display:flex;gap:35px}
.meta small{font:9px 'DM Mono';color:var(--muted)}
.meta strong{display:block;margin-top:8px;font-size:12px}
.hero-actions{display:flex;gap:10px;margin-top:30px;flex-wrap:wrap}
.hero-watermark{position:absolute;right:0;top:90px;font:10px 'DM Mono';color:#ffffff19;writing-mode:vertical-rl;letter-spacing:4px}

/* STATS */
.stats{display:grid;grid-template-columns:repeat(4,1fr);border-bottom:1px solid var(--line)}
.stat{padding:27px 24px;border-right:1px solid var(--line)}
.stat:last-child{border:0}
.stat small{font:9px 'DM Mono';color:var(--muted);letter-spacing:1px}
.stat strong{display:block;font-size:32px;margin-top:9px;letter-spacing:-1px}
.stat em{font:10px 'DM Mono';font-style:normal;color:var(--green)}

section{padding:90px 0;border-bottom:1px solid var(--line)}
.section-head{display:flex;justify-content:space-between;align-items:end;margin-bottom:30px;gap:20px}
.section-index{font:10px 'DM Mono';color:var(--green)}
.section-head h2{font-size:34px;letter-spacing:-1.5px;margin-top:10px}
.section-head p{font:9px 'DM Mono';color:var(--muted)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.card{background:linear-gradient(145deg,#1b1012,#10090b);border:1px solid var(--line);border-radius:var(--radius);padding:25px;transition:border-color .3s,transform .3s}
.card:hover{border-color:#ff303042;transform:translateY(-3px)}
.card-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}
.card-head h3{font-size:13px;font-weight:600}
.card-head span{font:9px 'DM Mono';color:var(--muted)}
.row{min-height:55px;display:flex;justify-content:space-between;align-items:center;gap:12px;border-bottom:1px solid var(--line)}
.row:last-child{border:0}
.row label{font-size:12px;color:#c2b2b4}
.value{font:11px 'DM Mono';color:var(--text)}
.copy{color:var(--green);font:9px 'DM Mono';padding:8px 11px;background:#ff303008;border:1px solid #ff303030;border-radius:5px;transition:.2s}
.copy:hover{background:var(--green);color:white}

.control{margin:17px 0}
.control label{display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-bottom:10px}
input[type=range]{width:100%;accent-color:var(--green)}
input[type=number],input[type=text],select,textarea{width:100%;padding:12px;border:1px solid var(--line);background:#090607;color:var(--text);border-radius:7px;outline:none}
input:focus,select:focus,textarea:focus{border-color:var(--green)}
select option{background:#160d0f}
.color-options{display:flex;gap:10px;flex-wrap:wrap}
.color{width:25px;height:25px;border-radius:50%;border:2px solid #ffffff30;transition:.2s}
.color:hover{transform:scale(1.2)}
.color.selected{outline:2px solid var(--green);outline-offset:3px}

/* CROSSHAIR */
.aim-preview{height:260px;position:relative;display:grid;place-items:center;overflow:hidden;border-radius:10px;background-color:#171013;background-image:linear-gradient(#ffffff09 1px,transparent 1px),linear-gradient(90deg,#ffffff09 1px,transparent 1px);background-size:25px 25px}
.aim-preview:before{content:"LIVE PREVIEW";position:absolute;top:15px;left:15px;font:9px 'DM Mono';color:#a18b8f}
#crosshairPreview{position:relative;width:100px;height:100px;--crosshair-color:#ff3030;--crosshair-length:12px;--crosshair-thickness:2px;--crosshair-gap:5px;--crosshair-dot:0px;--crosshair-outline:0px;filter:drop-shadow(0 0 3px var(--crosshair-color))}
#crosshairPreview .arm{position:absolute;background:var(--crosshair-color);box-shadow:0 0 0 var(--crosshair-outline) #000}
#crosshairPreview .top,#crosshairPreview .bottom{width:var(--crosshair-thickness);height:var(--crosshair-length);left:50%;transform:translateX(-50%)}
#crosshairPreview .top{bottom:calc(50% + var(--crosshair-gap))}
#crosshairPreview .bottom{top:calc(50% + var(--crosshair-gap))}
#crosshairPreview .left,#crosshairPreview .right{height:var(--crosshair-thickness);width:var(--crosshair-length);top:50%;transform:translateY(-50%)}
#crosshairPreview .left{right:calc(50% + var(--crosshair-gap))}
#crosshairPreview .right{left:calc(50% + var(--crosshair-gap))}
#crosshairPreview .center-dot{position:absolute;width:var(--crosshair-dot);height:var(--crosshair-dot);background:var(--crosshair-color);border-radius:50%;top:50%;left:50%;transform:translate(-50%,-50%)}
.code-output{margin-top:17px;padding:14px;border:1px solid var(--line);background:#090607;border-radius:7px}
.code-output small{font:9px 'DM Mono';color:var(--muted)}
.code-line{display:flex;align-items:center;gap:8px;margin-top:9px}
.code-line textarea{font:10px 'DM Mono';min-width:0;min-height:190px;resize:vertical;line-height:1.7}
.code-help{font-size:10px;color:var(--muted);line-height:1.7;margin-top:12px}
.preset-row{display:flex;gap:8px;flex-wrap:wrap;margin-top:15px}
.big-result{font-size:48px;color:var(--green);font-weight:700;letter-spacing:-2px;margin:12px 0}
.result-label{font:9px 'DM Mono';color:var(--muted);letter-spacing:1px}
.calculator-info{font-size:11px;color:var(--muted);line-height:1.8}
.reaction-area{height:245px;border:1px solid var(--line);border-radius:12px;background:#171013;display:grid;place-items:center;text-align:center;transition:background .2s}
.reaction-area.wait{background:#7d3030}
.reaction-area.go{background:#286d3d}
.reaction-area p{font-size:13px;margin-bottom:17px}
.reaction-area button{min-width:145px}
.command{display:flex;justify-content:space-between;align-items:center;gap:15px;padding:15px 0;border-bottom:1px solid var(--line)}
.command:last-child{border:0}
.command code{font:11px 'DM Mono';color:#e0d1d3;overflow-wrap:anywhere}
.command small{display:block;font:9px 'DM Mono';color:var(--muted);margin-bottom:6px}
.hardware-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:13px}
.hardware-item{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:23px;transition:.3s}
.hardware-item:hover{transform:translateY(-4px);border-color:#ff303050}
.hardware-item small{font:9px 'DM Mono';color:var(--muted)}
.hardware-item strong{display:block;margin-top:15px;font-size:13px}
footer{padding:40px 0;display:flex;justify-content:space-between;flex-wrap:wrap;gap:20px;color:var(--muted);font:9px 'DM Mono'}
footer strong{font:700 19px 'Space Grotesk';color:var(--text)}
footer strong span{color:var(--green)}
.toast{position:fixed;bottom:25px;right:25px;z-index:95;padding:14px 19px;border:1px solid #ff303040;border-radius:8px;background:#1a0d10;color:#ff5555;font:10px 'DM Mono';opacity:0;transform:translateY(12px);transition:.3s;pointer-events:none}
.toast.show{opacity:1;transform:translateY(0)}
.reveal{opacity:0;transform:translateY(25px);transition:opacity .7s,transform .7s}
.reveal.visible{opacity:1;transform:translateY(0)}

/* SNOW */
#snow-container{position:fixed;inset:0;pointer-events:none;z-index:80;overflow:hidden}
.snowflake{position:absolute;top:-25px;color:#fff;opacity:.8;text-shadow:0 0 8px #ff3030;animation:snowfall linear infinite}
@keyframes snowfall{
 0%{transform:translate3d(0,-10px,0) rotate(0deg)}
 100%{transform:translate3d(80px,110vh,0) rotate(360deg)}
}

@media(max-width:750px){
 .wrap,nav{width:calc(100% - 32px)}
 nav{height:auto;min-height:70px;flex-wrap:wrap;padding:16px 0}
 .nav-links{order:3;width:100%;gap:18px;overflow-x:auto;padding:8px 0}
 .nav-status{font-size:8px}
 .hero{min-height:480px;padding:75px 0}
 .hero h1{letter-spacing:-.08em}
 .hero-meta{gap:20px;flex-wrap:wrap}
 .stats{grid-template-columns:1fr 1fr}
 .stat:nth-child(2){border-right:0}
 .stat:nth-child(-n+2){border-bottom:1px solid var(--line)}
 .grid{grid-template-columns:1fr}
 .hardware-grid{grid-template-columns:1fr 1fr}
 section{padding:65px 0}
 .section-head h2{font-size:27px}
 .section-head p{display:none}
}
@media(max-width:400px){.hero h1{font-size:78px}.stat{padding:20px 14px}.hardware-item{padding:17px}}
</style>
</head>
<body>

<div class="loader" id="loader">
 <div class="loader-content">
  <div class="loader-logo">HAMZAA<span>.</span></div>
  <div class="loader-line"></div>
  <div class="loader-label">LOADING PLAYER PROFILE</div>
 </div>
</div>

<div class="cursor-glow" id="glow"></div>
<div id="snow-container"></div>

<header>
<nav>
 <a href="#" class="logo">HAMZAA<span>.</span></a>
 <div class="nav-links">
  <a href="#mouse">MOUSE</a><a href="#aim-section">AIM</a>
  <a href="#calculator">DPI</a><a href="#trainer">TRAINER</a>
  <a href="#commands">COMMANDS</a><a href="#setup">SETUP</a>
 </div>
 <div class="nav-status"><i class="online-dot"></i> ONLINE</div>
</nav>
</header>

<main class="wrap">
<div class="hero">
 <div class="hero-top"><span class="tag">PLAYER PROFILE / 001</span><span class="tag">CS2</span></div>
 <h1>HAM<span>ZAA</span></h1>
 <div class="hero-bottom">
  <p class="hero-desc">Personal Counter-Strike 2 player archive. My settings, equipment and tools. Everything in one place.</p>
  <div class="hero-meta">
   <div class="meta"><small>GAME</small><strong>COUNTER-STRIKE 2</strong></div>
   <div class="meta"><small>REGION</small><strong>EUROPE</strong></div>
   <div class="meta"><small>SEASON</small><strong>2026</strong></div>
  </div>
 </div>
 <div class="hero-actions">
  <a href="#mouse" class="btn primary">EXPLORE PROFILE ↗</a>
  <button class="btn" onclick="copyAll()">COPY ALL SETTINGS</button>
 </div>
 <div class="hero-watermark">HAMZAA / PLAYER ARCHIVE</div>
</div>

<div class="stats">
 <div class="stat"><small>MOUSE DPI</small><strong id="statDpi">800</strong></div>
 <div class="stat"><small>SENSITIVITY</small><strong id="statSens">1.25</strong></div>
 <div class="stat"><small>EFFECTIVE DPI</small><strong id="statEdpi">1000</strong></div>
 <div class="stat"><small>POLLING RATE</small><strong>1000 <em>HZ</em></strong></div>
</div>

<section id="mouse" class="reveal">
 <div class="section-head"><div><div class="section-index">01 / CONTROL</div><h2>Mouse settings</h2></div><p>INPUT CONFIGURATION</p></div>
 <div class="grid">
  <div class="card">
   <div class="card-head"><h3>Main configuration</h3><span>01 — 02</span></div>
   <div class="row"><label>DPI</label><button class="copy" onclick="copyText('800')">800 / COPY</button></div>
   <div class="row"><label>Sensitivity</label><button class="copy" onclick="copyText('1.25')">1.25 / COPY</button></div>
   <div class="row"><label>eDPI</label><span class="value">1000</span></div>
   <div class="row"><label>Polling rate</label><span class="value">1000 HZ</span></div>
  </div>
  <div class="card">
   <div class="card-head"><h3>Additional settings</h3><span>02 — 02</span></div>
   <div class="row"><label>Zoom sensitivity</label><span class="value">1.00</span></div>
   <div class="row"><label>Windows speed</label><span class="value">6 / 11</span></div>
   <div class="row"><label>Raw input</label><span class="value">ON</span></div>
   <div class="row"><label>Mouse acceleration</label><span class="value">OFF</span></div>
  </div>
 </div>
</section>

<section id="aim-section" class="reveal">
 <div class="section-head"><div><div class="section-index">02 / PRECISION</div><h2>Crosshair studio</h2></div><p>BUILD YOUR OWN CROSSHAIR</p></div>
 <div class="grid">
  <div class="card">
   <div class="card-head"><h3>Customize</h3><span>LIVE EDITOR</span></div>
   <div class="control">
    <label>Crosshair style <span id="styleVal">Classic Static</span></label>
    <select id="style" onchange="updateAim()">
     <option value="4">Classic Static</option>
     <option value="5">Classic Dynamic</option>
     <option value="2">Classic Static (Legacy)</option>
     <option value="3">Classic Dynamic (Legacy)</option>
    </select>
   </div>
   <div class="control">
    <label>Length <span id="lengthVal">12</span></label>
    <input id="length" type="range" min="0" max="20" step=".5" value="12" oninput="updateAim()">
   </div>
   <div class="control">
    <label>Gap <span id="gapVal">-3</span></label>
    <input id="gap" type="range" min="-10" max="10" step=".5" value="-3" oninput="updateAim()">
   </div>
   <div class="control">
    <label>Thickness <span id="thickVal">2</span></label>
    <input id="thickness" type="range" min=".5" max="5" step=".5" value="2" oninput="updateAim()">
   </div>
   <div class="control">
    <label>Center dot <span id="dotVal">OFF</span></label>
    <select id="dotSize" onchange="updateAim()">
     <option value="0">OFF</option><option value="1">Small</option><option value="2">Medium</option><option value="3">Large</option>
    </select>
   </div>
   <div class="control">
    <label>Outline <span id="outlineVal">ON</span></label>
    <select id="outline" onchange="updateAim()">
     <option value="0">OFF</option><option value="1" selected>ON</option>
    </select>
   </div>
   <div class="control">
    <label>Crosshair color</label>
    <div class="color-options">
     <button class="color selected" aria-label="Red" style="background:#ff3030" onclick="setColor('#ff3030',this)"></button>
     <button class="color" aria-label="Green" style="background:#00ff00" onclick="setColor('#00ff00',this)"></button>
     <button class="color" aria-label="Cyan" style="background:#00ffff" onclick="setColor('#00ffff',this)"></button>
     <button class="color" aria-label="White" style="background:#ffffff" onclick="setColor('#ffffff',this)"></button>
     <button class="color" aria-label="Pink" style="background:#ff55cc" onclick="setColor('#ff55cc',this)"></button>
    </div>
   </div>
   <div class="preset-row">
    <button class="btn" onclick="preset('small')">SMALL</button>
    <button class="btn" onclick="preset('classic')">CLASSIC</button>
    <button class="btn" onclick="preset('dot')">DOT</button>
    <button class="btn" onclick="preset('pro')">PRO STYLE</button>
   </div>
   <div class="hero-actions">
    <button class="btn" onclick="resetAim()">RESET</button>
    <button class="btn primary" onclick="generateCommands()">GENERATE COMMANDS ↗</button>
   </div>
  </div>

  <div class="card">
   <div class="card-head"><h3>Crosshair preview</h3><span>LIVE / 001</span></div>
   <div class="aim-preview">
    <div id="crosshairPreview">
     <span class="arm top"></span><span class="arm bottom"></span>
     <span class="arm left"></span><span class="arm right"></span>
     <span class="center-dot"></span>
    </div>
   </div>
   <div class="code-output">
    <small>CS2 CONSOLE COMMANDS</small>
    <div class="code-line">
     <textarea id="commandOutput" readonly placeholder="Generate commands..."></textarea>
     <button class="copy" onclick="copyCommands()">COPY</button>
    </div>
    <p class="code-help" id="codeStatus">Generate your commands, copy them and paste them into the CS2 console.</p>
   </div>
   <p class="code-help">Open the CS2 console, paste the commands and press Enter. These are console commands, not a share code.</p>
  </div>
 </div>
</section>

<section id="calculator" class="reveal">
 <div class="section-head"><div><div class="section-index">03 / CALCULATOR</div><h2>DPI calculator</h2></div><p>FIND YOUR PERFECT EDPI</p></div>
 <div class="grid">
  <div class="card">
   <div class="card-head"><h3>Input values</h3><span>LIVE CALCULATION</span></div>
   <div class="control"><label>DPI</label><input id="dpi" type="number" value="800" min="1" oninput="calculate()"></div>
   <div class="control"><label>In-game sensitivity</label><input id="sens" type="number" value="1.25" min="0.01" step=".01" oninput="calculate()"></div>
   <button class="btn" onclick="resetCalc()">RESET VALUES</button>
  </div>
  <div class="card">
   <div class="card-head"><h3>Your result</h3><span>CALCULATED</span></div>
   <div class="result-label">EFFECTIVE DPI</div><div class="big-result" id="edpi">1000</div>
   <p class="calculator-info">eDPI is calculated by multiplying your DPI with your in-game sensitivity.</p>
   <div class="row"><label>Formula</label><span class="value">DPI × SENS</span></div>
   <div class="row"><label>Your eDPI</label><span class="value" id="formula">800 × 1.25</span></div>
  </div>
 </div>
</section>

<section id="trainer" class="reveal">
 <div class="section-head"><div><div class="section-index">04 / REFLEX</div><h2>Reaction trainer</h2></div><p>TEST YOUR REFLEXES</p></div>
 <div class="grid">
  <div class="reaction-area" id="reactionArea"><div><p id="reactionText">Ready to test your reaction?</p><button class="btn primary" id="reactionButton" onclick="reactionClick()">START TEST</button></div></div>
  <div class="card">
   <div class="card-head"><h3>Your results</h3><span>REACTION STATS</span></div>
   <div class="result-label">LAST REACTION</div><div class="big-result" id="reactionResult">---</div>
   <div class="row"><label>Personal best</label><span class="value" id="bestResult">---</span></div>
   <div class="row"><label>Attempts</label><span class="value" id="attempts">0</span></div>
   <p class="calculator-info" style="margin-top:15px">Wait until the box turns green. Click as quickly as possible.</p>
  </div>
 </div>
</section>

<section id="commands" class="reveal">
 <div class="section-head"><div><div class="section-index">05 / CONSOLE</div><h2>Command library</h2></div><p>QUICK COPY COMMANDS</p></div>
 <div class="card">
  <div class="command"><div><small>VIEWMODEL</small><code>viewmodel_fov 68</code></div><button class="copy" onclick="copyText('viewmodel_fov 68')">COPY ↗</button></div>
  <div class="command"><div><small>FPS DISPLAY</small><code>cl_showfps 1</code></div><button class="copy" onclick="copyText('cl_showfps 1')">COPY ↗</button></div>
  <div class="command"><div><small>FPS LIMIT</small><code>fps_max 0</code></div><button class="copy" onclick="copyText('fps_max 0')">COPY ↗</button></div>
  <div class="command"><div><small>VOLUME</small><code>volume 0.5</code></div><button class="copy" onclick="copyText('volume 0.5')">COPY ↗</button></div>
  <div class="command"><div><small>CROSSHAIR RECOIL</small><code>cl_crosshair_recoil 0</code></div><button class="copy" onclick="copyText('cl_crosshair_recoil 0')">COPY ↗</button></div>
  <div class="command"><div><small>RADAR</small><code>cl_radar_scale 0.4</code></div><button class="copy" onclick="copyText('cl_radar_scale 0.4')">COPY ↗</button></div>
 </div>
</section>

<section id="setup" class="reveal">
 <div class="section-head"><div><div class="section-index">06 / EQUIPMENT</div><h2>My setup</h2></div><p>HARDWARE CONFIGURATION</p></div>
 <div class="hardware-grid">
  <div class="hardware-item"><small>MOTHERBOARD</small><strong>B550 Aorus Pro V2</strong></div>
  <div class="hardware-item"><small>MONITOR</small><strong>75 Hz</strong></div>
  <div class="hardware-item"><small>NATIVE RESOLUTION</small><strong>1920 × 1080</strong></div>
  <div class="hardware-item"><small>VIEWMODEL FOV</small><strong>68</strong></div>
 </div>
</section>

<footer><strong>HAMZAA<span>.</span></strong><span>PERSONAL PLAYER ARCHIVE</span><span>© 2026 / COUNTER-STRIKE 2</span></footer>
</main>

<div class="toast" id="toast">COPIED SUCCESSFULLY ✓</div>

<script>
const $=id=>document.getElementById(id);

window.addEventListener('load',()=>{
 setTimeout(()=>$('loader').classList.add('hide'),800);
});

/* SNOW GENERATOR */
const snowContainer=$('snow-container');
for(let i=0;i<65;i++){
 const snow=document.createElement('span');
 snow.className='snowflake';
 snow.textContent=Math.random()>.5?'❄':'•';
 snow.style.left=Math.random()*100+'%';
 snow.style.fontSize=(7+Math.random()*12)+'px';
 snow.style.animationDuration=(7+Math.random()*12)+'s';
 snow.style.animationDelay=(-Math.random()*15)+'s';
 snow.style.opacity=(.25+Math.random()*.65);
 snowContainer.appendChild(snow);
}

const glow=$('glow');
document.addEventListener('mousemove',e=>{
 glow.style.left=e.clientX+'px';
 glow.style.top=e.clientY+'px';
});

const observer=new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   entry.target.classList.add('visible');
   observer.unobserve(entry.target);
  }
 });
},{threshold:.12});
document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));

const navLinks=document.querySelectorAll('.nav-links a');
const navObserver=new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   navLinks.forEach(link=>{
    link.classList.toggle('active',link.getAttribute('href')==='#'+entry.target.id);
   });
  }
 });
},{rootMargin:'-25% 0px -65% 0px'});
document.querySelectorAll('main section').forEach(s=>navObserver.observe(s));

let toastTimer;
function toast(message='COPIED SUCCESSFULLY ✓'){
 $('toast').textContent=message;
 $('toast').classList.add('show');
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>$('toast').classList.remove('show'),1800);
}

function copyText(value){
 if(!value)return;
 if(navigator.clipboard&&window.isSecureContext){
  navigator.clipboard.writeText(value).then(()=>toast()).catch(()=>fallback(value));
 }else fallback(value);
}
function fallback(value){
 const area=document.createElement('textarea');
 area.value=value;
 document.body.appendChild(area);
 area.select();
 try{document.execCommand('copy');toast()}
 catch(e){alert('Copy failed')}
 area.remove();
}
function copyAll(){
 copyText('HAMZAA CS2 SETTINGS\nDPI: '+$('dpi').value+'\nSensitivity: '+$('sens').value+'\neDPI: '+(Number($('dpi').value)*Number($('sens').value))+'\nPolling rate: 1000 Hz\nViewmodel FOV: 68');
}
window.copyText=copyText;
window.copyAll=copyAll;

/* CROSSHAIR */
let aimColor='#ff3030';

function getAim(){
 return {
  style:Number($('style').value),
  length:Number($('length').value),
  gap:Number($('gap').value),
  thickness:Number($('thickness').value),
  dot:Number($('dotSize').value),
  outline:Number($('outline').value)
 };
}

function updateAim(){
 const c=getAim();
 const preview=$('crosshairPreview');

 $('lengthVal').textContent=c.length;
 $('gapVal').textContent=c.gap;
 $('thickVal').textContent=c.thickness;
 $('dotVal').textContent=c.dot===0?'OFF':c.dot;
 $('outlineVal').textContent=c.outline?'ON':'OFF';

 const styleNames={2:'Classic Static (Legacy)',3:'Classic Dynamic (Legacy)',4:'Classic Static',5:'Classic Dynamic'};
 $('styleVal').textContent=styleNames[c.style];

 const gapPixels=Math.max(0,8+c.gap*2);
 const lengthPixels=c.length*2.2;
 const thicknessPixels=Math.max(1,c.thickness*1.5);

 preview.style.setProperty('--crosshair-color',aimColor);
 preview.style.setProperty('--crosshair-length',lengthPixels+'px');
 preview.style.setProperty('--crosshair-gap',gapPixels+'px');
 preview.style.setProperty('--crosshair-thickness',thicknessPixels+'px');
 preview.style.setProperty('--crosshair-dot',(c.dot*2)+'px');
 preview.style.setProperty('--crosshair-outline',c.outline?'1px':'0px');

 generateCommands(false);
}
window.updateAim=updateAim;

function setColor(value,button){
 aimColor=value;
 document.querySelectorAll('.color').forEach(el=>el.classList.remove('selected'));
 button.classList.add('selected');
 updateAim();
}
window.setColor=setColor;

function preset(name){
 const presets={
  small:{style:4,length:3,gap:-3,thickness:1,dot:0,color:'#00ff00',outline:0},
  classic:{style:4,length:5,gap:-2,thickness:1,dot:0,color:'#00ff00',outline:0},
  dot:{style:4,length:0,gap:0,thickness:1,dot:2,color:'#ffffff',outline:0},
  pro:{style:4,length:4,gap:-3,thickness:1,dot:0,color:'#00ff00',outline:1}
 };
 const p=presets[name];
 if(!p)return;
 $('style').value=p.style;
 $('length').value=p.length;
 $('gap').value=p.gap;
 $('thickness').value=p.thickness;
 $('dotSize').value=p.dot;
 $('outline').value=p.outline;
 aimColor=p.color;
 document.querySelectorAll('.color').forEach(el=>{
  el.classList.toggle('selected',el.style.backgroundColor===hexToRgb(p.color));
 });
 updateAim();
}
window.preset=preset;

function hexToRgb(hex){
 const n=hex.replace('#','');
 return `rgb(${parseInt(n.slice(0,2),16)}, ${parseInt(n.slice(2,4),16)}, ${parseInt(n.slice(4,6),16)})`;
}

function resetAim(){
 $('style').value=4;
 $('length').value=12;
 $('gap').value=-3;
 $('thickness').value=2;
 $('dotSize').value=0;
 $('outline').value=1;
 aimColor='#ff3030';
 document.querySelectorAll('.color').forEach((el,i)=>el.classList.toggle('selected',i===0));
 updateAim();
}
window.resetAim=resetAim;

/* CS2 COMMAND GENERATOR */
function generateCommands(showToast=true){
 const c=getAim();
 const rgb=aimColor.match(/[a-f\d]{2}/gi).map(v=>parseInt(v,16));
 const commands=[
  `cl_crosshairstyle ${c.style}`,
  `cl_crosshairsize ${c.length}`,
  `cl_crosshairthickness ${c.thickness}`,
  `cl_crosshairdot ${c.dot>0?1:0}`,
  `cl_crosshair_drawoutline ${c.outline}`,
  `cl_crosshair_outlinethickness 1`,
  `cl_crosshaircolor_r ${rgb[0]}`,
  `cl_crosshaircolor_g ${rgb[1]}`,
  `cl_crosshaircolor_b ${rgb[2]}`,
  `cl_crosshairalpha 255`
 ];
 $('commandOutput').value=commands.join('\n');
 $('codeStatus').textContent='Commands generated. Copy and paste them into the CS2 console.';
 if(showToast)toast('COMMANDS GENERATED ✓');
}
window.generateCommands=generateCommands;

function copyCommands(){
 generateCommands(false);
 copyText($('commandOutput').value);
}
window.copyCommands=copyCommands;

/* DPI CALCULATOR */
function calculate(){
 const dpi=Math.max(0,Number($('dpi').value)||0);
 const sens=Math.max(0,Number($('sens').value)||0);
 const edpi=Math.round(dpi*sens*100)/100;
 $('edpi').textContent=edpi;
 $('statDpi').textContent=dpi;
 $('statSens').textContent=sens;
 $('statEdpi').textContent=edpi;
 $('formula').textContent=dpi+' × '+sens;
}
window.calculate=calculate;

function resetCalc(){
 $('dpi').value=800;
 $('sens').value=1.25;
 calculate();
}
window.resetCalc=resetCalc;

/* REACTION TRAINER */
let reactionState='idle',reactionStart=0,reactionTimer=null,best=null,attempts=0;

function reactionClick(){
 const area=$('reactionArea');
 const text=$('reactionText');
 const button=$('reactionButton');

 if(reactionState==='idle'){
  reactionState='waiting';
  area.className='reaction-area wait';
  text.textContent='WAIT FOR GREEN...';
  button.textContent='WAIT';

  reactionTimer=setTimeout(()=>{
   reactionState='go';
   area.className='reaction-area go';
   text.textContent='CLICK NOW!';
   button.textContent='CLICK!';
   reactionStart=performance.now();
  },1200+Math.random()*2800);

 }else if(reactionState==='waiting'){
  clearTimeout(reactionTimer);
  reactionState='idle';
  area.className='reaction-area';
  text.textContent='Too early! Try again.';
  button.textContent='TRY AGAIN';

 }else if(reactionState==='go'){
  const time=Math.round(performance.now()-reactionStart);
  attempts++;
  if(best===null||time<best)best=time;
  $('reactionResult').textContent=time+' ms';
  $('bestResult').textContent=best+' ms';
  $('attempts').textContent=attempts;
  reactionState='idle';
  area.className='reaction-area';
  text.textContent='Nice! Try again.';
  button.textContent='TRY AGAIN';
 }
}
window.reactionClick=reactionClick;

/* START */
updateAim();
calculate();
</script>
</body>
</html>

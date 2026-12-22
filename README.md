<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WILLI | CS2 SETTINGS</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080808;color:white;font-family:Arial,sans-serif}
header{padding:25px 8%;border-bottom:1px solid #222;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:27px;font-weight:900;letter-spacing:3px}
.logo span,h1 span{color:#e32636}
nav a{color:#aaa;text-decoration:none;margin-left:20px;font-size:13px}
nav a:hover{color:#e32636}
.hero{text-align:center;padding:100px 20px 55px}
.tag{color:#ff5968;border:1px solid #66232a;padding:9px 16px;border-radius:20px;font-size:11px;letter-spacing:2px}
h1{font-size:65px;margin:25px 0 15px}
.hero p{color:#999}
.stats,.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}
.stats{grid-template-columns:repeat(4,1fr);max-width:1000px;margin:20px auto 60px;padding:0 20px}
.stat,.card{background:#141414;border:1px solid #292929;border-radius:12px;padding:22px}
.stat small{color:#888;display:block;margin-bottom:12px}
.stat strong{font-size:25px}
section{max-width:1000px;margin:50px auto;padding:0 20px}
h2{font-size:27px}
h3{margin-top:0}
.grid{margin-top:20px}
.setting{display:flex;justify-content:space-between;align-items:center;padding:14px 0;border-bottom:1px solid #292929;gap:10px}
.setting span{color:#aaa;font-size:14px}
code{background:#252525;padding:7px;border-radius:5px}
button{background:#321217;color:#ff6572;border:1px solid #702832;padding:8px 12px;border-radius:6px;cursor:pointer}
button:hover{background:#541b24}
footer{text-align:center;padding:35px;color:#666;border-top:1px solid #222;margin-top:70px}
@media(max-width:650px){h1{font-size:42px}.stats{grid-template-columns:repeat(2,1fr)}.grid{grid-template-columns:1fr}nav a{margin-left:8px;font-size:11px}}
</style>
</head>
<body>

<header>
<div class="logo">WILLI<span>.</span></div>
<nav>
<a href="#mouse">MOUSE</a>
<a href="#crosshair">CROSSHAIR</a>
<a href="#video">VIDEO</a>
<a href="#hardware">HARDWARE</a>
</nav>
</header>

<div class="hero">
<div class="tag">COUNTER-STRIKE 2</div>
<h1>MY <span>CS2</span> SETTINGS</h1>
<p>All my Counter-Strike 2 settings in one place.</p>
</div>

<div class="stats">
<div class="stat"><small>DPI</small><strong>800</strong></div>
<div class="stat"><small>SENSITIVITY</small><strong>1.25</strong></div>
<div class="stat"><small>eDPI</small><strong>1000</strong></div>
<div class="stat"><small>POLLING RATE</small><strong>1000 Hz</strong></div>
</div>

<section id="mouse">
<h2>01 / MOUSE SETTINGS</h2>
<div class="grid">
<div class="card">
<h3>Mouse</h3>
<div class="setting"><span>DPI</span><button onclick="copy('800')">800 · COPY</button></div>
<div class="setting"><span>Sensitivity</span><button onclick="copy('1.25')">1.25 · COPY</button></div>
<div class="setting"><span>eDPI</span><button onclick="copy('1000')">1000 · COPY</button></div>
<div class="setting"><span>Polling Rate</span><button onclick="copy('1000 Hz')">1000 Hz · COPY</button></div>
</div>
<div class="card">
<h3>More settings</h3>
<div class="setting"><span>Zoom sensitivity</span><code>Not set</code></div>
<div class="setting"><span>Windows speed</span><code>Not set</code></div>
</div>
</div>
</section>

<section id="crosshair">
<h2>02 / CROSSHAIR</h2>
<div class="grid">
<div class="card">
<h3>Crosshair settings</h3>
<div class="setting"><span>Style</span><code>Static</code></div>
<div class="setting"><span>Color</span><code>Green</code></div>
<div class="setting"><span>Crosshair code</span><button onclick="copy('INDSÆT_DIN_KODE')">COPY CODE</button></div>
</div>
<div class="card">
<h3>Crosshair preview</h3>
<div style="height:130px;background:#222;display:grid;place-items:center;border-radius:8px">
<div style="width:5px;height:5px;background:#70ff70"></div>
</div>
</div>
</div>
</section>

<section id="video">
<h2>03 / VIDEO SETTINGS</h2>
<div class="grid">
<div class="card">
<h3>Display</h3>
<div class="setting"><span>Resolution</span><code>1280x960</code></div>
<div class="setting"><span>Aspect ratio</span><code>4:3</code></div>
<div class="setting"><span>Refresh rate</span><code>75 Hz</code></div>
</div>
<div class="card">
<h3>Graphics</h3>
<div class="setting"><span>Shadow quality</span><code>Not set</code></div>
<div class="setting"><span>Texture detail</span><code>Not set</code></div>
</div>
</div>
</section>

<section id="hardware">
<h2>04 / HARDWARE</h2>
<div class="grid">
<div class="card">
<h3>PC Setup</h3>
<div class="setting"><span>Motherboard</span><code>B550 Aorus Pro V2</code></div>
<div class="setting"><span>Monitor</span><code>75 Hz</code></div>
</div>
<div class="card">
<h3>Viewmodel</h3>
<div class="setting"><span>FOV</span><button onclick="copy('viewmodel_fov 68')">68 · COPY CMD</button></div>
</div>
</div>
</section>

<footer>WILLI © 2026 · ALL RIGHTS RESERVED</footer>

<script>
function copy(value){
navigator.clipboard.writeText(value);
alert("Copied!");
}
</script>

</body>
</html>

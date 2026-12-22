
<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HAMZAA | ESPORTS</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;600;700;800;900&family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box;margin:0;padding:0}

:root{
--red:#ed263c;
--bg:#080809;
--card:#111114;
--border:#252529;
}

html{scroll-behavior:smooth}

body{
background:var(--bg);
color:white;
font-family:Inter,Arial,sans-serif;
overflow-x:hidden;
}

body:before{
content:"";
position:fixed;
inset:0;
pointer-events:none;
z-index:-1;
background:
radial-gradient(ellipse at 50% 5%,#8d101b22,transparent 45%),
radial-gradient(ellipse at 100% 60%,#ed263c0a,transparent 35%);
}

header{
height:80px;
padding:0 8%;
display:flex;
align-items:center;
justify-content:space-between;
border-bottom:1px solid var(--border);
background:#080809ed;
backdrop-filter:blur(15px);
position:sticky;
top:0;
z-index:100;
}

.logo{
font-family:Orbitron;
font-size:25px;
font-weight:900;
letter-spacing:3px;
}

.logo span{color:var(--red)}

nav{
display:flex;
gap:27px;
}

nav a{
color:#888;
text-decoration:none;
font-size:10px;
font-weight:800;
letter-spacing:1.5px;
transition:.3s;
}

nav a:hover{color:var(--red)}

.online{
font-size:10px;
color:#aaa;
letter-spacing:1px;
}

.online i{
display:inline-block;
height:7px;
width:7px;
background:#35e68b;
border-radius:50%;
margin-right:8px;
box-shadow:0 0 12px #35e68b;
}

.hero{
min-height:570px;
position:relative;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:80px 20px;
overflow:hidden;
border-bottom:1px solid #202024;
}

.hero:before{
content:"";
position:absolute;
width:650px;
height:650px;
border-radius:50%;
background:#ed263c0b;
filter:blur(90px);
}

.hero:after{
content:"";
position:absolute;
width:1px;
height:100%;
background:linear-gradient(transparent,#ed263c55,transparent);
left:50%;
top:0;
opacity:.35;
}

.hero-content{
position:relative;
z-index:2;
animation:appear 1s ease;
}

@keyframes appear{
from{opacity:0;transform:translateY(25px)}
to{opacity:1;transform:translateY(0)}
}

.tag{
display:inline-block;
padding:10px 18px;
border:1px solid #70232e;
background:#ed263c0d;
color:#ff6473;
font-size:10px;
letter-spacing:3px;
font-weight:800;
}

.hero h1{
font-family:Orbitron;
font-size:clamp(65px,12vw,125px);
font-weight:900;
letter-spacing:-7px;
margin:30px 0 18px;
line-height:1;
}

.hero h1 span{
color:var(--red);
text-shadow:0 0 25px #ed263c77,0 0 70px #ed263c33;
}

.hero-sub{
font-size:12px;
color:#888;
letter-spacing:3px;
font-weight:700;
}

.hero-desc{
max-width:480px;
margin:22px auto 0;
color:#777;
font-size:13px;
line-height:1.9;
}

.buttons{
display:flex;
justify-content:center;
gap:13px;
margin-top:32px;
flex-wrap:wrap;
}

.btn{
padding:15px 25px;
text-decoration:none;
font-size:10px;
font-weight:900;
letter-spacing:1.5px;
transition:.3s;
}

.btn-red{
background:var(--red);
color:white;
box-shadow:0 0 25px #ed263c22;
}

.btn-red:hover{
transform:translateY(-4px);
box-shadow:0 0 35px #ed263c77;
}

.btn-outline{
border:1px solid #444;
color:white;
}

.btn-outline:hover{
border-color:var(--red);
color:var(--red);
transform:translateY(-4px);
}

.line{
width:60px;
height:2px;
background:var(--red);
margin:35px auto 0;
box-shadow:0 0 15px var(--red);
}

.stats{
max-width:1050px;
margin:-1px auto 0;
display:grid;
grid-template-columns:repeat(4,1fr);
border:1px solid var(--border);
background:#101012;
}

.stat{
padding:28px 15px;
text-align:center;
border-right:1px solid var(--border);
transition:.3s;
}

.stat:last-child{border:0}

.stat:hover{
background:#1b1114;
}

.stat small{
color:#777;
font-size:9px;
letter-spacing:2px;
font-weight:800;
}

.stat strong{
display:block;
font-family:Orbitron;
font-size:27px;
margin-top:13px;
}

.stat strong span{color:var(--red)}

section{
max-width:1050px;
margin:105px auto;
padding:0 20px;
scroll-margin-top:100px;
}

.heading{
display:flex;
align-items:center;
gap:18px;
}

.number{
font-family:Orbitron;
color:var(--red);
font-size:12px;
font-weight:800;
}

.heading h2{
font-family:Orbitron;
font-size:25px;
letter-spacing:1px;
}

.section-desc{
color:#777;
font-size:12px;
margin-top:13px;
}

.grid{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:17px;
margin-top:30px;
}

.card{
background:linear-gradient(145deg,#151518,#0e0e10);
border:1px solid #29292e;
padding:26px;
position:relative;
overflow:hidden;
transition:.3s;
}

.card:before{
content:"";
position:absolute;
height:2px;
width:0;
background:var(--red);
top:0;
left:0;
transition:.4s;
}

.card:hover{
transform:translateY(-5px);
border-color:#65232d;
}

.card:hover:before{width:100%}

.card h3{
font-family:Orbitron;
font-size:13px;
letter-spacing:1px;
margin-bottom:20px;
}

.setting{
display:flex;
justify-content:space-between;
align-items:center;
gap:10px;
padding:15px 0;
border-bottom:1px solid #26262a;
}

.setting:last-child{border:0}

.setting span{
color:#888;
font-size:12px;
}

.value{
color:white;
font-size:12px;
font-weight:800;
}

.copy{
background:#281015;
border:1px solid #68242e;
color:#ff6473;
padding:9px 12px;
font-size:9px;
font-weight:900;
cursor:pointer;
transition:.2s;
}

.copy:hover{
background:var(--red);
color:white;
}

.crosshair-area{
height:190px;
margin-top:15px;
background-color:#19191c;
background-image:
linear-gradient(#ffffff08 1px,transparent 1px),
linear-gradient(90deg,#ffffff08 1px,transparent 1px);
background-size:25px 25px;
display:grid;
place-items:center;
border:1px solid #303035;
}

.crosshair{
width:28px;
height:28px;
position:relative;
filter:drop-shadow(0 0 5px #55ff65);
}

.crosshair:before,.crosshair:after{
content:"";
position:absolute;
background:#55ff65;
}

.crosshair:before{
width:2px;
height:28px;
left:13px;
}

.crosshair:after{
width:28px;
height:2px;
top:13px;
}

.hardware{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:12px;
margin-top:30px;
}

.hardware-item{
background:#121215;
border:1px solid var(--border);
padding:23px;
transition:.3s;
}

.hardware-item:hover{
border-color:var(--red);
}

.hardware-item small{
color:#777;
font-size:9px;
letter-spacing:2px;
}

.hardware-item strong{
display:block;
font-size:13px;
margin-top:10px;
}

.setup-label{
display:inline-block;
margin-top:10px;
color:#ff6574;
font-size:9px;
letter-spacing:1px;
}

footer{
border-top:1px solid var(--border);
padding:40px 8%;
display:flex;
align-items:center;
justify-content:space-between;
gap:20px;
color:#666;
font-size:10px;
}

footer strong{
font-family:Orbitron;
font-size:20px;
color:white;
letter-spacing:2px;
}

footer strong span{color:var(--red)}

.toast{
position:fixed;
bottom:25px;
right:25px;
background:#151518;
border:1px solid var(--red);
padding:15px 22px;
color:white;
font-size:11px;
font-weight:800;
z-index:200;
opacity:0;
transform:translateY(20px);
transition:.3s;
pointer-events:none;
}

.toast.show{
opacity:1;
transform:translateY(0);
}

@media(max-width:700px){
header{padding:0 5%;height:70px}
nav{gap:10px}
nav a{font-size:8px}
.online{display:none}
.logo{font-size:20px}
.hero{min-height:500px}
.hero h1{font-size:65px;letter-spacing:-4px}
.stats{grid-template-columns:repeat(2,1fr)}
.stat:nth-child(2){border-right:0}
.stat:nth-child(1),.stat:nth-child(2){border-bottom:1px solid var(--border)}
.grid,.hardware{grid-template-columns:1fr}
section{margin:75px auto}
.heading h2{font-size:19px}
footer{flex-wrap:wrap}
}

@media(max-width:390px){
nav{gap:7px}
nav a{font-size:7px}
.logo{font-size:17px}
}
</style>
</head>

<body>

<header>
<div class="logo">HAMZAA<span>.</span></div>

<nav>
<a href="#mouse">MOUSE</a>
<a href="#crosshair">AIM</a>
<a href="#video">VIDEO</a>
<a href="#hardware">SETUP</a>
</nav>

<div class="online"><i></i> PLAYER PROFILE</div>
</header>

<div class="hero">
<div class="hero-content">

<div class="tag">INDEPENDENT ESPORTS PROFILE</div>

<h1>HAM<span>ZAA</span></h1>

<div class="hero-sub">COUNTER-STRIKE 2 / COMPETITIVE</div>

<p class="hero-desc">
Welcome to my personal CS2 profile.
Explore my competitive settings, crosshair, video configuration and hardware.
</p>

<div class="buttons">
<a href="#mouse" class="btn btn-red">EXPLORE SETTINGS ↗</a>
<a href="#crosshair" class="btn btn-outline">MY CROSSHAIR</a>
</div>

<div class="line"></div>

</div>
</div>

<div class="stats">

<div class="stat">
<small>MOUSE DPI</small>
<strong>800</strong>
</div>

<div class="stat">
<small>SENSITIVITY</small>
<strong>1.25</strong>
</div>

<div class="stat">
<small>EDPI</small>
<strong>1000</strong>
</div>

<div class="stat">
<small>POLLING RATE</small>
<strong>1000 <span>HZ</span></strong>
</div>

</div>

<section id="mouse">

<div class="heading">
<div class="number">01 /</div>
<h2>MOUSE SETTINGS</h2>
</div>

<p class="section-desc">My personal competitive mouse configuration.</p>

<div class="grid">

<div class="card">
<h3>01. MAIN CONFIGURATION</h3>

<div class="setting">
<span>DPI</span>
<button class="copy" onclick="copyText('800')">800 · COPY</button>
</div>

<div class="setting">
<span>Sensitivity</span>
<button class="copy" onclick="copyText('1.25')">1.25 · COPY</button>
</div>

<div class="setting">
<span>eDPI</span>
<button class="copy" onclick="copyText('1000')">1000 · COPY</button>
</div>

<div class="setting">
<span>Polling Rate</span>
<button class="copy" onclick="copyText('1000 Hz')">1000 HZ · COPY</button>
</div>
</div>

<div class="card">
<h3>02. EXTRA SETTINGS</h3>

<div class="setting">
<span>Zoom Sensitivity</span>
<strong class="value">1.00</strong>
</div>

<div class="setting">
<span>Windows Speed</span>
<strong class="value">6 / 11</strong>
</div>

<div class="setting">
<span>Raw Input</span>
<strong class="value">ON</strong>
</div>

<div class="setting">
<span>Mouse Acceleration</span>
<strong class="value">OFF</strong>
</div>
</div>

</div>
</section>

<section id="crosshair">

<div class="heading">
<div class="number">02 /</div>
<h2>CROSSHAIR</h2>
</div>

<p class="section-desc">My personal aiming configuration.</p>

<div class="grid">

<div class="card">
<h3>CROSSHAIR CONFIGURATION</h3>

<div class="setting">
<span>Style</span>
<strong class="value">STATIC</strong>
</div>

<div class="setting">
<span>Color</span>
<strong class="value">GREEN</strong>
</div>

<div class="setting">
<span>Dot</span>
<strong class="value">OFF</strong>
</div>

<div class="setting">
<span>Crosshair Code</span>
<button class="copy" onclick="copyText('INDSÆT_DIN_KODE')">COPY CODE</button>
</div>
</div>

<div class="card">
<h3>CROSSHAIR PREVIEW</h3>

<div class="crosshair-area">
<div class="crosshair"></div>
</div>
</div>

</div>
</section>

<section id="video">

<div class="heading">
<div class="number">03 /</div>
<h2>VIDEO SETTINGS</h2>
</div>

<p class="section-desc">Competitive display and graphics configuration.</p>

<div class="grid">

<div class="card">
<h3>DISPLAY CONFIGURATION</h3>

<div class="setting">
<span>Resolution</span>
<strong class="value">1280 x 960</strong>
</div>

<div class="setting">
<span>Aspect Ratio</span>
<strong class="value">4:3</strong>
</div>

<div class="setting">
<span>Refresh Rate</span>
<strong class="value">75 HZ</strong>
</div>

<div class="setting">
<span>Display Mode</span>
<strong class="value">FULLSCREEN</strong>
</div>
</div>

<div class="card">
<h3>GRAPHICS CONFIGURATION</h3>

<div class="setting">
<span>Shadow Quality</span>
<strong class="value">NOT SET</strong>
</div>

<div class="setting">
<span>Texture Detail</span>
<strong class="value">NOT SET</strong>
</div>

<div class="setting">
<span>Anti-Aliasing</span>
<strong class="value">NOT SET</strong>
</div>

<div class="setting">
<span>V-Sync</span>
<strong class="value">OFF</strong>
</div>
</div>

</div>
</section>

<section id="hardware">

<div class="heading">
<div class="number">04 /</div>
<h2>MY HARDWARE</h2>
</div>

<p class="section-desc">My gaming equipment and PC configuration.</p>

<div class="hardware">

<div class="hardware-item">
<small>MOTHERBOARD</small>
<strong>B550 Aorus Pro V2</strong>
<div class="setup-label">PC COMPONENT</div>
</div>

<div class="hardware-item">
<small>MONITOR</small>
<strong>75 Hz</strong>
<div class="setup-label">DISPLAY</div>
</div>

<div class="hardware-item">
<small>RESOLUTION</small>
<strong>1920 x 1080</strong>
<div class="setup-label">NATIVE RESOLUTION</div>
</div>

<div class="hardware-item">
<small>VIEWMODEL FOV</small>
<strong>68</strong>
<div class="setup-label">IN-GAME SETTING</div>
</div>

</div>

<div class="card" style="margin-top:18px">
<h3>VIEWMODEL COMMANDS</h3>

<div class="setting">
<span>Viewmodel FOV</span>
<button class="copy" onclick="copyText('viewmodel_fov 68')">COPY COMMAND</button>
</div>
</div>

</section>

<footer>
<strong>HAMZAA<span>.</span></strong>
<div>COUNTER-STRIKE 2 / ESPORTS PROFILE</div>
<div>© 2026 HAMZAA</div>
</footer>

<div class="toast" id="toast">✓ COPIED TO CLIPBOARD</div>

<script>
let toastTimer;

function copyText(value){
function success(){
const toast=document.getElementById("toast");
toast.classList.add("show");
clearTimeout(toastTimer);
toastTimer=setTimeout(()=>{
toast.classList.remove("show");
},2000);
}

if(navigator.clipboard && window.isSecureContext){
navigator.clipboard.writeText(value).then(success).catch(()=>{
fallbackCopy(value,success);
});
}else{
fallbackCopy(value,success);
}
}

function fallbackCopy(value,callback){
const input=document.createElement("textarea");
input.value=value;
input.style.position="fixed";
input.style.opacity="0";
document.body.appendChild(input);
input.select();

try{
document.execCommand("copy");
callback();
}catch(e){
alert("Kunne ikke kopiere. Prøv igen.");
}

input.remove();
}
</script>

</body>
</html>

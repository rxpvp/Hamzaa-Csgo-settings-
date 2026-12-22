
<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HAMZAA | CS2 PROFILE</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box;margin:0;padding:0}

html{scroll-behavior:smooth}

body{
background:#080809;
color:white;
font-family:Inter,Arial,sans-serif;
overflow-x:hidden;
}

:root{
--red:#ed263c;
--dark:#111114;
--border:#252529;
}

header{
height:85px;
padding:0 8%;
display:flex;
align-items:center;
justify-content:space-between;
border-bottom:1px solid #252529;
background:rgba(8,8,9,.95);
position:sticky;
top:0;
z-index:10;
backdrop-filter:blur(15px);
}

.logo{
font-family:Orbitron;
font-size:27px;
font-weight:900;
letter-spacing:3px;
}

.logo span{color:var(--red)}

nav{display:flex;gap:28px}

nav a{
text-decoration:none;
color:#aaa;
font-size:12px;
font-weight:700;
letter-spacing:1px;
transition:.3s;
}

nav a:hover{color:var(--red)}

.status{
font-size:11px;
color:#aaa;
letter-spacing:1px;
}

.status i{
display:inline-block;
height:7px;
width:7px;
background:#36e78b;
border-radius:50%;
margin-right:7px;
box-shadow:0 0 10px #36e78b;
}

.hero{
min-height:570px;
position:relative;
display:flex;
align-items:center;
padding:80px 10%;
background:
linear-gradient(90deg,#080809 5%,rgba(8,8,9,.93) 35%,rgba(8,8,9,.3) 100%),
linear-gradient(0deg,#080809,transparent 35%),
url("https://images.unsplash.com/photo-1542751371-adc38448a05e?w=1800") center/cover;
}

.hero-content{max-width:650px}

.tag{
display:inline-block;
color:#ff5264;
border:1px solid #75212c;
background:#35101666;
padding:9px 15px;
font-size:10px;
letter-spacing:3px;
font-weight:800;
}

.hero h1{
font-family:Orbitron;
font-size:clamp(55px,9vw,105px);
line-height:1;
margin:27px 0;
letter-spacing:-5px;
}

.hero h1 span{
color:var(--red);
text-shadow:0 0 35px #ed263c66;
}

.hero p{
color:#aaa;
font-size:14px;
line-height:1.9;
max-width:430px;
}

.hero-buttons{
display:flex;
gap:12px;
margin-top:30px;
flex-wrap:wrap;
}

.btn{
padding:14px 23px;
text-decoration:none;
font-size:11px;
font-weight:800;
letter-spacing:1px;
transition:.3s;
}

.primary{
background:var(--red);
color:white;
}

.primary:hover{
background:#ff4357;
box-shadow:0 0 25px #ed263c55;
transform:translateY(-3px);
}

.secondary{
border:1px solid #444;
color:white;
}

.secondary:hover{border-color:var(--red);color:var(--red)}

.stats{
max-width:1100px;
margin:-35px auto 80px;
position:relative;
display:grid;
grid-template-columns:repeat(4,1fr);
gap:12px;
padding:0 20px;
}

.stat{
background:#131316;
border:1px solid #29292e;
padding:25px;
transition:.3s;
}

.stat:hover{
border-color:var(--red);
transform:translateY(-5px);
}

.stat small{
color:#777;
font-size:10px;
letter-spacing:2px;
}

.stat strong{
display:block;
font-family:Orbitron;
font-size:27px;
margin-top:12px;
}

.stat strong span{color:var(--red)}

section{
max-width:1100px;
margin:100px auto;
padding:0 20px;
}

.section-label{
color:var(--red);
font-size:10px;
letter-spacing:3px;
font-weight:800;
margin-bottom:13px;
}

.section-title{
font-family:Orbitron;
font-size:29px;
margin-bottom:12px;
}

.section-desc{
font-size:13px;
color:#777;
}

.grid{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:18px;
margin-top:30px;
}

.card{
background:linear-gradient(145deg,#161619,#101012);
border:1px solid #29292e;
padding:27px;
border-radius:5px;
transition:.3s;
}

.card:hover{
border-color:#8e2733;
transform:translateY(-4px);
}

.card h3{
font-family:Orbitron;
font-size:15px;
margin-bottom:23px;
}

.setting{
display:flex;
align-items:center;
justify-content:space-between;
gap:10px;
padding:15px 0;
border-bottom:1px solid #29292e;
}

.setting:last-child{border:0}

.setting span{
color:#999;
font-size:13px;
}

.value{
font-size:12px;
font-weight:700;
color:white;
}

button{
background:#291015;
border:1px solid #70242e;
color:#ff6473;
padding:9px 13px;
font-size:10px;
font-weight:800;
cursor:pointer;
transition:.2s;
}

button:hover{
background:var(--red);
color:white;
}

.crosshair-area{
height:190px;
background:
linear-gradient(#ffffff08 1px,transparent 1px),
linear-gradient(90deg,#ffffff08 1px,transparent 1px),
#1a1a1d;
background-size:25px 25px;
display:grid;
place-items:center;
border:1px solid #303035;
margin-top:15px;
}

.crosshair{
width:30px;
height:30px;
position:relative;
}

.crosshair:before,.crosshair:after{
content:"";
position:absolute;
background:#55ff65;
box-shadow:0 0 8px #55ff65;
}

.crosshair:before{
width:2px;
height:30px;
left:14px;
}

.crosshair:after{
height:2px;
width:30px;
top:14px;
}

.gallery{
display:grid;
grid-template-columns:1.3fr 1fr;
gap:15px;
margin-top:30px;
}

.gallery img{
width:100%;
height:270px;
object-fit:cover;
filter:brightness(.7);
transition:.4s;
}

.gallery img:hover{
filter:brightness(1);
transform:scale(1.015);
}

.gallery-small{
display:grid;
gap:15px;
}

.gallery-small img{height:127px}

.hardware{
display:grid;
grid-template-columns:1fr 1fr;
gap:20px;
margin-top:30px;
}

.hardware-item{
padding:22px;
background:#131316;
border-left:2px solid var(--red);
}

.hardware-item small{
color:#777;
font-size:10px;
letter-spacing:2px;
}

.hardware-item strong{
display:block;
margin-top:9px;
font-size:14px;
}

footer{
margin-top:120px;
border-top:1px solid #252529;
padding:45px 8%;
display:flex;
justify-content:space-between;
align-items:center;
color:#666;
font-size:11px;
}

footer strong{
font-family:Orbitron;
color:white;
font-size:19px;
}

footer strong span{color:var(--red)}

@media(max-width:700px){
header{padding:0 5%;height:75px}
nav{gap:10px}
nav a{font-size:9px}
.status{display:none}
.hero{padding:90px 7%;min-height:500px}
.hero h1{font-size:58px}
.stats{grid-template-columns:repeat(2,1fr)}
.grid,.gallery,.hardware{grid-template-columns:1fr}
.gallery-small{grid-template-columns:1fr 1fr}
.gallery img{height:200px}
.gallery-small img{height:120px}
section{margin:75px auto}
footer{gap:20px;flex-wrap:wrap}
}

@media(max-width:400px){
nav a{font-size:8px}
.logo{font-size:21px}
}
</style>
</head>

<body>

<header>
<div class="logo">HAMZAA<span>.</span></div>

<nav>
<a href="#mouse">MOUSE</a>
<a href="#crosshair">CROSSHAIR</a>
<a href="#video">VIDEO</a>
<a href="#hardware">SETUP</a>
</nav>

<div class="status"><i></i> CS2 PLAYER</div>
</header>

<div class="hero">
<div class="hero-content">
<div class="tag">COUNTER-STRIKE 2 / PLAYER PROFILE</div>

<h1>HAM<span>ZAA</span></h1>

<p>
Welcome to my personal Counter-Strike 2 profile.
Here you can find all my settings, crosshair, video settings and hardware.
</p>

<div class="hero-buttons">
<a href="#mouse" class="btn primary">EXPLORE SETTINGS ↗</a>
<a href="#crosshair" class="btn secondary">MY CROSSHAIR</a>
</div>
</div>
</div>

<div class="stats">
<div class="stat">
<small>DPI</small>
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
<div class="section-label">01 / PERFORMANCE</div>
<div class="section-title">MOUSE SETTINGS</div>
<div class="section-desc">My personal mouse configuration.</div>

<div class="grid">
<div class="card">
<h3>01. MOUSE</h3>

<div class="setting">
<span>DPI</span>
<button onclick="copyText('800')">800 · COPY</button>
</div>

<div class="setting">
<span>Sensitivity</span>
<button onclick="copyText('1.25')">1.25 · COPY</button>
</div>

<div class="setting">
<span>eDPI</span>
<button onclick="copyText('1000')">1000 · COPY</button>
</div>

<div class="setting">
<span>Polling Rate</span>
<button onclick="copyText('1000 Hz')">1000 Hz · COPY</button>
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
<div class="section-label">02 / AIM CONFIGURATION</div>
<div class="section-title">MY CROSSHAIR</div>
<div class="section-desc">My personal aim setup.</div>

<div class="grid">
<div class="card">
<h3>CROSSHAIR SETTINGS</h3>

<div class="setting">
<span>Style</span>
<strong class="value">Static</strong>
</div>

<div class="setting">
<span>Color</span>
<strong class="value">Green</strong>
</div>

<div class="setting">
<span>Dot</span>
<strong class="value">OFF</strong>
</div>

<div class="setting">
<span>Crosshair Code</span>
<button onclick="copyText('INDSÆT_DIN_KODE')">COPY CODE</button>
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
<div class="section-label">03 / VISUAL EXPERIENCE</div>
<div class="section-title">VIDEO SETTINGS</div>
<div class="section-desc">My competitive graphics configuration.</div>

<div class="grid">
<div class="card">
<h3>DISPLAY SETTINGS</h3>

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
<strong class="value">75 Hz</strong>
</div>

<div class="setting">
<span>Display Mode</span>
<strong class="value">Fullscreen</strong>
</div>
</div>

<div class="card">
<h3>GRAPHICS SETTINGS</h3>

<div class="setting">
<span>Shadow Quality</span>
<strong class="value">Not set</strong>
</div>

<div class="setting">
<span>Texture Detail</span>
<strong class="value">Not set</strong>
</div>

<div class="setting">
<span>Anti-Aliasing</span>
<strong class="value">Not set</strong>
</div>

<div class="setting">
<span>V-Sync</span>
<strong class="value">OFF</strong>
</div>
</div>
</div>
</section>

<section>
<div class="section-label">04 / GAMING ENVIRONMENT</div>
<div class="section-title">MY SETUP</div>
<div class="section-desc">A look into my gaming environment.</div>

<div class="gallery">
<img src="https://images.unsplash.com/photo-1593305841991-05c297ba4575?w=1000" alt="Gaming setup">

<div class="gallery-small">
<img src="https://images.unsplash.com/photo-1547394765-185e1e68f34e?w=800" alt="Gaming keyboard">
<img src="https://images.unsplash.com/photo-1612287230202-1ff1d85d1bdf?w=800" alt="Gaming equipment">
</div>
</div>
</section>

<section id="hardware">
<div class="section-label">05 / HARDWARE</div>
<div class="section-title">MY HARDWARE</div>
<div class="section-desc">My PC specifications.</div>

<div class="hardware">
<div class="hardware-item">
<small>MOTHERBOARD</small>
<strong>B550 Aorus Pro V2</strong>
</div>

<div class="hardware-item">
<small>MONITOR</small>
<strong>75 Hz</strong>
</div>

<div class="hardware-item">
<small>RESOLUTION</small>
<strong>1920 x 1080</strong>
</div>

<div class="hardware-item">
<small>VIEWMODEL FOV</small>
<strong>68</strong>
</div>
</div>

<div class="card" style="margin-top:20px">
<h3>VIEWMODEL COMMANDS</h3>

<div class="setting">
<span>Viewmodel FOV</span>
<button onclick="copyText('viewmodel_fov 68')">COPY COMMAND</button>
</div>
</div>
</section>

<footer>
<strong>HAMZAA<span>.</span></strong>
<div>COUNTER-STRIKE 2 PLAYER PROFILE</div>
<div>© 2026 HAMZAA</div>
</footer>

<script>
function copyText(value){
if(navigator.clipboard && window.isSecureContext){
navigator.clipboard.writeText(value).then(()=>{
alert("Copied to clipboard!");
}).catch(()=>{
fallbackCopy(value);
});
}else{
fallbackCopy(value);
}
}

function fallbackCopy(value){
const input=document.createElement("textarea");
input.value=value;
document.body.appendChild(input);
input.select();
document.execCommand("copy");
input.remove();
alert("Copied to clipboard!");
}
</script>

</body>
</html>

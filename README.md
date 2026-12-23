
<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HAMZAA | CS2 PLAYER HUB</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root{
 --bg:#080607;--surface:#100b0d;--card:#160e10;--card2:#211115;
 --red:#ff3030;--text:#f5eeee;--muted:#927d80;
 --border:rgba(255,255,255,.075);--radius:16px;
}
*{box-sizing:border-box;scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:'Space Grotesk',sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;z-index:-2;pointer-events:none;background:radial-gradient(ellipse at 20% 0%,rgba(255,35,45,.12),transparent 40%),radial-gradient(ellipse at 90% 50%,rgba(160,10,30,.08),transparent 40%)}
#background{position:fixed;inset:0;z-index:-1;pointer-events:none;overflow:hidden}
.orb{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(255,30,45,.10),transparent 70%);filter:blur(35px);animation:float 15s ease-in-out infinite alternate}
.orb.one{top:5%;left:-180px}.orb.two{right:-180px;top:50%;animation-delay:-7s}
@keyframes float{to{transform:translate(100px,80px) scale(1.2)}}
#snow-container{position:fixed;inset:0;pointer-events:none;z-index:90;overflow:hidden}
.snowflake{position:absolute;top:-20px;color:white;opacity:.65;text-shadow:0 0 8px var(--red);animation:snowfall linear infinite}
@keyframes snowfall{to{transform:translate3d(60px,110vh,0) rotate(360deg)}}
button,input,select{font:inherit}button{cursor:pointer}a{color:inherit;text-decoration:none}
header{height:76px;padding:0 7%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--border);background:rgba(8,6,7,.88);backdrop-filter:blur(18px);position:sticky;top:0;z-index:50}
.logo{font-size:22px;font-weight:700;letter-spacing:2px}.logo span,footer strong span{color:var(--red)}
nav{display:flex;gap:15px;align-items:center}
nav a{font-size:10px;color:var(--muted);transition:.2s}nav a:hover{color:white}
.header-right{display:flex;align-items:center;gap:15px}
.clock{font-family:'DM Mono',monospace;font-size:12px;color:var(--red)}
.menu-btn{display:none;background:none;border:0;color:white;font-size:23px}
main{width:min(1200px,88%);margin:auto}
.hero{min-height:440px;display:flex;flex-direction:column;justify-content:center;padding:75px 0 55px}
.eyebrow{color:var(--red);font-family:'DM Mono',monospace;font-size:11px;letter-spacing:3px}
.hero h1{font-size:clamp(48px,9vw,100px);line-height:.95;letter-spacing:-5px;margin:22px 0}
.hero h1 span{color:var(--red);text-shadow:0 0 35px #ff303033}
.hero p{color:var(--muted);max-width:490px;line-height:1.8;font-size:14px}
.hero-buttons{display:flex;gap:12px;margin-top:25px;flex-wrap:wrap}
.btn{border:1px solid var(--border);border-radius:8px;padding:12px 19px;background:var(--card);color:white;font-size:12px;font-weight:700;transition:.25s}
.btn:hover{transform:translateY(-2px);border-color:var(--red)}
.btn.primary{background:var(--red);border-color:var(--red);box-shadow:0 0 20px #ff303033}
.btn.primary:hover{background:#ff5050}
.stats-strip{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin:10px 0 65px}
.stat-box,.card,.setup-item,.achievement{background:linear-gradient(145deg,var(--card),#100a0c);border:1px solid var(--border);border-radius:var(--radius)}
.stat-box{padding:19px}.stat-box small{display:block;color:var(--muted);font-size:10px;letter-spacing:1px;margin-bottom:9px}
.stat-box strong{font-size:24px}.stat-box strong span{color:var(--red)}
section{padding:25px 0 65px}
.section-head{display:flex;align-items:end;justify-content:space-between;margin-bottom:23px;gap:15px}
.section-head h2{font-size:27px;margin:7px 0 0}
.section-head p,.card p{color:var(--muted);font-size:12px;line-height:1.7}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.card{padding:21px;transition:.25s;min-width:0}
.card:hover{border-color:rgba(255,48,48,.35);transform:translateY(-2px)}
.card h3{margin:0 0 8px;font-size:16px}
.tag{color:var(--red);font-family:'DM Mono',monospace;font-size:10px;letter-spacing:1px}
.field{display:flex;flex-direction:column;gap:8px;margin:13px 0}
.field label{color:var(--muted);font-size:11px}
.field input,.field select{width:100%;padding:12px;border:1px solid var(--border);border-radius:8px;background:#0b0809;color:white;outline:none}
.field input:focus,.field select:focus{border-color:var(--red)}
.row-fields{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.output{background:#080607;border:1px solid var(--border);padding:14px;border-radius:8px;color:#ff7777;font-family:'DM Mono',monospace;font-size:11px;line-height:1.8;overflow-wrap:anywhere;margin:12px 0;white-space:pre-wrap}
.range{width:100%;accent-color:var(--red)}
.player-list{display:grid;grid-template-columns:repeat(5,1fr);gap:10px}
.player,.map-card,.weapon-card{padding:16px 10px;border:1px solid var(--border);background:var(--card);border-radius:11px;text-align:center;transition:.2s;color:white}
.player:hover,.player.active,.map-card:hover,.weapon-card:hover,.weapon-card.active{border-color:var(--red);background:#241013}
.player strong{display:block;font-size:13px;margin:8px 0 4px}.player small{color:var(--muted);font-size:10px}
.avatar{width:40px;height:40px;margin:auto;border-radius:50%;display:grid;place-items:center;background:#2b1115;color:var(--red);font-weight:700}
.weapon-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.weapon-card{cursor:pointer}.weapon-card .weapon-icon{font-size:27px;margin-bottom:8px}
.weapon-card strong{display:block;font-size:12px}.weapon-card small{color:var(--muted);font-size:10px}
.map-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.map-card{cursor:pointer;min-height:90px;display:flex;flex-direction:column;justify-content:center;gap:8px}
.map-card strong{font-size:15px}.map-card small{font-size:10px;color:var(--muted)}
.map-card.selected{border-color:var(--red);background:#241013}
.progress{height:6px;background:#292023;border-radius:10px;overflow:hidden;margin-top:12px}
.progress div{height:100%;width:0;background:var(--red);transition:.4s}
.aim-area{height:300px;background:#090708;border:1px solid var(--border);border-radius:12px;position:relative;overflow:hidden;cursor:crosshair}
.target{width:34px;height:34px;border-radius:50%;background:radial-gradient(circle,#fff 0 10%,#ff5555 12% 35%,#9d111d 37% 65%,#ff3030 67%);box-shadow:0 0 20px #ff303088;position:absolute;cursor:crosshair;display:none;border:0}
.aim-info{display:flex;gap:20px;flex-wrap:wrap;margin:15px 0;color:var(--muted);font-size:12px}
.aim-info strong{color:white}
.reaction-box{height:180px;border:1px solid var(--border);border-radius:12px;background:#211014;display:grid;place-items:center;text-align:center;cursor:pointer;padding:15px;transition:.2s}
.reaction-box.waiting{background:#30250c}.reaction-box.ready{background:#075c30}
.reaction-box h3{font-size:22px}.reaction-box p{color:white}
.setup-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.setup-item{padding:17px}.setup-item span{color:var(--muted);display:block;font-size:10px;margin-bottom:8px}
.setup-item strong{font-size:13px}
.achievement{display:flex;gap:13px;align-items:center;padding:14px;margin-bottom:9px}
.badge-icon{width:40px;height:40px;display:grid;place-items:center;border-radius:10px;background:#271014;font-size:18px}
.achievement small{display:block;color:var(--muted);margin-top:4px;font-size:10px}
.achievement.locked{opacity:.35}
.profile-preview{border:1px solid var(--border);background:linear-gradient(135deg,#1d0d11,#0c0809);border-radius:14px;padding:28px;text-align:center}
.profile-avatar{width:85px;height:85px;border-radius:50%;display:grid;place-items:center;background:var(--red);color:white;font-size:30px;font-weight:700;margin:0 auto 15px;box-shadow:0 0 35px #ff303044}
.profile-preview h3{font-size:24px;margin:5px}.profile-preview p{color:var(--muted)}
#musicPlayer{width:100%;margin-top:12px}.music-controls{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.match-row{display:grid;grid-template-columns:1fr 90px 90px 90px;gap:10px;padding:13px;border-bottom:1px solid var(--border);font-size:12px;align-items:center}
.match-row span{color:var(--muted)}
footer{border-top:1px solid var(--border);padding:30px 7%;display:flex;justify-content:space-between;color:var(--muted);font-size:11px}
.toast{position:fixed;bottom:25px;left:50%;transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#211014;border:1px solid var(--red);padding:12px 20px;border-radius:8px;font-size:12px;z-index:120;transition:.3s}
.toast.show{opacity:1;transform:translate(-50%,0)}

/* CHRISTMAS */
.christmas-card{background:linear-gradient(135deg,#171014,#251014);border:1px solid rgba(255,48,48,.3);border-radius:16px;padding:30px;text-align:center;margin:20px 0 45px;position:relative;overflow:hidden}
.christmas-card h2{font-size:clamp(25px,5vw,42px);margin:12px 0}
.christmas-card .countdown{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin:25px 0}
.countdown-item{background:#080607;border:1px solid var(--border);border-radius:10px;padding:15px 20px;min-width:85px}
.countdown-item strong{display:block;color:var(--red);font-family:'DM Mono',monospace;font-size:30px}
.countdown-item small{color:var(--muted);font-size:10px}
.christmas-message{color:#ff5555;font-size:clamp(25px,5vw,45px);font-weight:700;text-shadow:0 0 25px #ff303066}
.premier-rating{font-size:clamp(38px,7vw,65px);font-weight:700;color:var(--red);margin:15px 0}
.premier-history{max-height:260px;overflow-y:auto}
.premier-entry{display:flex;justify-content:space-between;gap:12px;padding:13px;border-bottom:1px solid var(--border);font-size:12px}
.premier-entry .positive{color:#38d98b}.premier-entry .negative{color:#ff5555}
.premier-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
@media(max-width:850px){
 nav{display:none;position:absolute;top:76px;left:0;right:0;padding:22px;background:#100b0d;flex-direction:column;border-bottom:1px solid var(--border)}
 nav.open{display:flex}.menu-btn{display:block}
 .grid{grid-template-columns:repeat(2,1fr)}
 .player-list{grid-template-columns:repeat(3,1fr)}
 .setup-grid{grid-template-columns:repeat(2,1fr)}
 .weapon-grid{grid-template-columns:repeat(3,1fr)}
}
@media(max-width:550px){
 main{width:91%}.hero h1{letter-spacing:-3px}
 .stats-strip{grid-template-columns:repeat(2,1fr)}
 .grid,.map-grid{grid-template-columns:1fr}
 .player-list{grid-template-columns:repeat(2,1fr)}
 .setup-grid{grid-template-columns:1fr}
 .weapon-grid{grid-template-columns:repeat(2,1fr)}
 .section-head h2{font-size:22px}.clock{display:none}
 footer{gap:15px;flex-direction:column}
 .match-row{grid-template-columns:1fr 55px 55px 55px;font-size:10px}
 .premier-stats{grid-template-columns:1fr}
 .countdown-item{min-width:65px;padding:12px}
 .countdown-item strong{font-size:23px}
}
</style>
</head>

<body>
<div id="background"><div class="orb one"></div><div class="orb two"></div></div>
<div id="snow-container"></div>

<header>
 <a href="#" class="logo">HAMZAA<span>.</span></a>
 <nav id="nav">
  <a href="#arsenal">ARSENAL</a>
  <a href="#maps">MAPS</a>
  <a href="#aim">AIM TRAINER</a>
  <a href="#reaction">REACTION</a>
  <a href="#premier">PREMIER</a>
  <a href="#stats">STATS</a>
  <a href="#setup">SETUP</a>
 </nav>
 <div class="header-right">
  <div class="clock" id="clock">00:00:00</div>
  <button class="menu-btn" onclick="toggleMenu()">☰</button>
 </div>
</header>

<main>
<div class="hero">
 <div class="eyebrow">PERSONAL CS2 PLAYER HUB / 2026</div>
 <h1>PLAY LIKE<br><span>HAMZAA.</span></h1>
 <p>Your personal Counter-Strike 2 dashboard. Weapons, maps, aim training, performance and everything about your setup.</p>
 <div class="hero-buttons">
  <a class="btn primary" href="#arsenal">EXPLORE ARSENAL</a>
  <a class="btn" href="#aim">START TRAINING</a>
 </div>
</div>

<!-- CHRISTMAS COUNTDOWN -->
<div class="christmas-card">
 <div class="eyebrow">SPECIAL EVENT / DECEMBER 24</div>
 <h2 id="christmasTitle">COUNTDOWN TO CHRISTMAS</h2>
 <div id="christmasCountdown" class="countdown">
  <div class="countdown-item"><strong id="christDays">00</strong><small>DAYS</small></div>
  <div class="countdown-item"><strong id="christHours">00</strong><small>HOURS</small></div>
  <div class="countdown-item"><strong id="christMinutes">00</strong><small>MINUTES</small></div>
  <div class="countdown-item"><strong id="christSeconds">00</strong><small>SECONDS</small></div>
 </div>
 <div id="christmasMessage" class="christmas-message" style="display:none">MERRY CHRISTMAS! 🎄</div>
 <p id="christmasSubtext">The Christmas event is coming. Get ready!</p>
</div>

<div class="stats-strip">
 <div class="stat-box"><small>PLAYER NAME</small><strong id="topName">HAMZAA</strong></div>
 <div class="stat-box"><small>HEADSHOT RATE</small><strong><span id="topHs">65</span>%</strong></div>
 <div class="stat-box"><small>K/D RATIO</small><strong id="topKd">1.45</strong></div>
 <div class="stat-box"><small>STATUS</small><strong><span>ONLINE</span></strong></div>
</div>

<section id="arsenal">
 <div class="section-head"><div><div class="eyebrow">YOUR WEAPON COLLECTION</div><h2>CS2 Arsenal</h2></div><p>Build your loadout</p></div>
 <div class="grid">
  <div class="card">
   <h3>Choose your weapon</h3><p>Select a weapon to add it to your personal loadout.</p>
   <div class="field"><label>WEAPON CATEGORY</label><select id="weaponCategory" onchange="renderWeapons()"><option value="rifles">Rifles</option><option value="snipers">Snipers</option><option value="smgs">SMGs</option><option value="pistols">Pistols</option></select></div>
   <div class="weapon-grid" id="weaponGrid"></div>
  </div>
  <div class="card"><div class="tag">YOUR CURRENT LOADOUT</div><h3 style="font-size:23px;margin-top:10px">My Loadout</h3><div class="output" id="loadoutOutput">No weapons selected yet.</div><button class="btn" onclick="clearLoadout()">CLEAR LOADOUT</button><p>Your loadout is saved in this browser.</p></div>
  <div class="card"><div class="tag">WEAPON OF THE DAY</div><h3 id="dailyWeapon" style="font-size:28px;margin-top:15px">AK-47</h3><p id="dailyWeaponText">Master your spray control and recoil.</p><button class="btn primary" onclick="randomWeapon()">RANDOM WEAPON</button></div>
 </div>
</section>

<section id="maps">
 <div class="section-head"><div><div class="eyebrow">FIND YOUR NEXT MATCH</div><h2>Map Selector</h2></div><p>Choose your battlefield</p></div>
 <div class="card"><div class="map-grid" id="mapGrid"></div><div class="output" id="mapResult">Choose a map or let us pick one for you.</div><button class="btn primary" onclick="randomMap()">RANDOM MAP</button> <button class="btn" onclick="clearMap()">CLEAR</button></div>
</section>

<section id="aim">
 <div class="section-head"><div><div class="eyebrow">IMPROVE YOUR AIM</div><h2>Aim Trainer</h2></div><p>Click the targets</p></div>
 <div class="card">
  <div class="aim-info"><span>SCORE: <strong id="aimScore">0</strong></span><span>TIME: <strong id="aimTime">30</strong>s</span><span>HITS: <strong id="aimHits">0</strong></span><span>BEST: <strong id="aimBest">0</strong></span></div>
  <div class="aim-area" id="aimArea"><button class="target" id="target" aria-label="Aim target" onclick="hitTarget(event)"></button></div>
  <div style="display:flex;gap:10px;margin-top:15px;flex-wrap:wrap"><button class="btn primary" id="aimStart" onclick="startAim()">START TRAINING</button><button class="btn" onclick="resetAim()">RESET</button></div>
 </div>
</section>

<section id="reaction">
 <div class="section-head"><div><div class="eyebrow">TEST YOUR REFLEXES</div><h2>Reaction Test</h2></div><p>How fast are you?</p></div>
 <div class="card">
  <div class="row-fields"><div class="stat-box"><small>LAST REACTION</small><strong id="reactionLast">-- ms</strong></div><div class="stat-box"><small>BEST REACTION</small><strong id="reactionBest">-- ms</strong></div></div>
  <div class="reaction-box" id="reactionBox" onclick="reactionClick()"><div><h3 id="reactionTitle">READY?</h3><p id="reactionText">Press START and wait for green.</p></div></div>
  <button class="btn primary" style="margin-top:14px" id="reactionStart" onclick="startReaction()">START TEST</button>
  <p>Wait until the box turns green, then click it as quickly as possible.</p>
 </div>
</section>

<section id="training">
 <div class="section-head"><div><div class="eyebrow">DAILY ROUTINE</div><h2>Training Center</h2></div><p>Build consistency</p></div>
 <div class="grid">
  <div class="card"><div class="tag">YOUR DAILY ROUTINE</div><h3>CS2 Practice Plan</h3>
   <div id="trainingTasks">
    <div class="field"><label><input type="checkbox" class="task"> 10 minutes aim training</label></div>
    <div class="field"><label><input type="checkbox" class="task"> 10 minutes recoil practice</label></div>
    <div class="field"><label><input type="checkbox" class="task"> Play 1 deathmatch</label></div>
    <div class="field"><label><input type="checkbox" class="task"> Practice movement</label></div>
    <div class="field"><label><input type="checkbox" class="task"> Review one demo</label></div>
   </div>
   <div class="progress"><div id="trainingProgress"></div></div><p id="trainingCount">0 / 5 completed</p><button class="btn" onclick="resetTraining()">RESET ROUTINE</button>
  </div>
  <div class="card"><div class="tag">PRACTICE TIP</div><h3 id="practiceTip">Focus on crosshair placement.</h3><p id="practiceDescription">Keep your crosshair at head height and pre-aim common angles.</p><button class="btn primary" onclick="newTip()">NEW TRAINING TIP</button></div>
  <div class="card"><div class="tag">SESSION PLANNER</div><h3>Practice Timer</h3><div class="field"><label>MINUTES</label><input id="timerMinutes" type="number" min="1" max="180" value="15"></div><h2 id="practiceTimer" style="font-size:35px;color:var(--red)">15:00</h2><button class="btn primary" onclick="startPracticeTimer()">START TIMER</button> <button class="btn" onclick="stopPracticeTimer()">STOP</button></div>
 </div>
</section>

<section id="matches">
 <div class="section-head"><div><div class="eyebrow">TRACK YOUR RESULTS</div><h2>Match Tracker</h2></div><p>Your personal match history</p></div>
 <div class="grid">
  <div class="card"><h3>Add a match</h3><div class="field"><label>MAP</label><select id="matchMap"><option>Mirage</option><option>Dust II</option><option>Inferno</option><option>Ancient</option><option>Overpass</option><option>Nuke</option><option>Anubis</option></select></div>
   <div class="row-fields"><div class="field"><label>KILLS</label><input id="matchKills" type="number" min="0" value="20"></div><div class="field"><label>DEATHS</label><input id="matchDeaths" type="number" min="0" value="15"></div></div>
   <div class="field"><label>RESULT</label><select id="matchResult"><option value="WIN">WIN</option><option value="LOSS">LOSS</option></select></div><button class="btn primary" onclick="addMatch()">SAVE MATCH</button>
  </div>
  <div class="card"><h3>Match overview</h3><div class="stat-box"><small>TOTAL MATCHES</small><strong id="matchTotal">0</strong></div><div class="row-fields" style="margin-top:12px"><div class="stat-box"><small>WINS</small><strong id="matchWins">0</strong></div><div class="stat-box"><small>LOSSES</small><strong id="matchLosses">0</strong></div></div><p id="matchWinrate">Win rate: 0%</p></div>
 </div>
 <div class="card" style="margin-top:14px"><h3>Recent matches</h3><div class="match-row"><strong>MAP</strong><strong>K/D</strong><strong>RESULT</strong><strong>DATE</strong></div><div id="matchHistory"><p>No matches saved yet.</p></div><button class="btn" onclick="clearMatches()">CLEAR HISTORY</button></div>
</section>

<!-- PREMIER TRACKER -->
<section id="premier">
 <div class="section-head"><div><div class="eyebrow">COUNTER-STRIKE 2 / PREMIER</div><h2>Premier Tracker</h2></div><p>Track your Premier rating</p></div>
 <div class="grid">
  <div class="card">
   <div class="tag">YOUR CURRENT PREMIER RATING</div>
   <div class="premier-rating" id="premierRating">0</div>
   <p>Enter your current Premier points below.</p>
   <div class="field"><label>CURRENT PREMIER POINTS</label><input type="number" id="premierInput" min="0" placeholder="Example: 15000"></div>
   <button class="btn primary" onclick="setPremierRating()">SAVE RATING</button>
  </div>
  <div class="card">
   <div class="tag">YOUR PREMIER PROGRESS</div>
   <div class="premier-stats">
    <div class="stat-box"><small>PEAK RATING</small><strong id="premierPeak">0</strong></div>
    <div class="stat-box"><small>POINTS GAINED</small><strong id="premierGained">0</strong></div>
    <div class="stat-box"><small>POINTS LOST</small><strong id="premierLost">0</strong></div>
   </div>
  </div>
 </div>
 <div class="grid" style="margin-top:14px">
  <div class="card">
   <div class="tag">UPDATE YOUR POINTS</div><h3>Record Premier Match</h3>
   <div class="field"><label>POINTS WON OR LOST</label><input type="number" id="premierChange" min="1" placeholder="Example: 350"></div>
   <div class="field"><label>RESULT</label><select id="premierResult"><option value="win">WIN / POINTS GAINED</option><option value="loss">LOSS / POINTS LOST</option></select></div>
   <button class="btn primary" onclick="addPremierMatch()">SAVE MATCH</button>
   <button class="btn" onclick="resetPremier()">RESET TRACKER</button>
  </div>
  <div class="card">
   <div class="tag">MATCH HISTORY</div><h3>Recent Premier Matches</h3>
   <div class="premier-history" id="premierHistory"><p>No Premier matches saved yet.</p></div>
  </div>
 </div>
</section>

<section id="pros">
 <div class="section-head"><div><div class="eyebrow">LEARN FROM THE BEST</div><h2>Pro Player Database</h2></div><p>Player profiles</p></div>
 <div class="player-list">
  <button class="player active" onclick="selectPro('donk',this)"><div class="avatar">D</div><strong>donk</strong><small>Spirit</small></button>
  <button class="player" onclick="selectPro('m0NESY',this)"><div class="avatar">M</div><strong>m0NESY</strong><small>Falcons</small></button>
  <button class="player" onclick="selectPro('s1mple',this)"><div class="avatar">S</div><strong>s1mple</strong><small>Player profile</small></button>
  <button class="player" onclick="selectPro('ZywOo',this)"><div class="avatar">Z</div><strong>ZywOo</strong><small>Vitality</small></button>
  <button class="player" onclick="selectPro('ropz',this)"><div class="avatar">R</div><strong>ropz</strong><small>Vitality</small></button>
 </div>
 <div class="card" style="margin-top:14px"><div class="tag">SELECTED PLAYER</div><h3 id="proName" style="font-size:25px;margin-top:8px">donk</h3><p id="proDescription">Professional CS2 player.</p></div>
</section>

<section id="stats">
 <div class="section-head"><div><div class="eyebrow">YOUR PERFORMANCE</div><h2>Player Stats</h2></div><p>Editable personal stats</p></div>
 <div class="grid">
  <div class="card"><h3>Update your stats</h3><div class="field"><label>PLAYER NAME</label><input id="statName" value="HAMZAA"></div><div class="field"><label>K/D RATIO</label><input id="statKd" type="number" step=".01" value="1.45"></div><div class="field"><label>HEADSHOT %</label><input id="statHs" type="number" min="0" max="100" value="65"></div><div class="field"><label>WIN RATE %</label><input id="statWin" type="number" min="0" max="100" value="58"></div><button class="btn primary" onclick="updateStats()">SAVE STATS</button></div>
  <div class="card"><h3>Performance overview</h3><div class="field"><label>K/D RATIO</label><strong id="showKd">1.45</strong><div class="progress"><div id="kdBar" style="width:72%"></div></div></div><div class="field"><label>HEADSHOT RATE</label><strong id="showHs">65%</strong><div class="progress"><div id="hsBar" style="width:65%"></div></div></div><div class="field"><label>WIN RATE</label><strong id="showWin">58%</strong><div class="progress"><div id="winBar" style="width:58%"></div></div></div></div>
 </div>
</section>

<section id="settings">
 <div class="section-head"><div><div class="eyebrow">OPTIMIZE YOUR GAME</div><h2>Mouse Settings</h2></div></div>
 <div class="grid">
  <div class="card"><h3>Sensitivity settings</h3><div class="field"><label>DPI</label><input id="dpi" type="number" value="800"></div><div class="field"><label>IN-GAME SENSITIVITY</label><input id="sens" type="number" step=".01" value="1.2"></div><div class="field"><label>ZOOM SENSITIVITY</label><input id="zoom" type="number" step=".01" value="1"></div><button class="btn primary" onclick="generateSettings()">GENERATE SETTINGS</button><div class="output" id="settingsOutput">Your settings will appear here.</div><button class="btn" onclick="copyText('settingsOutput')">COPY SETTINGS</button></div>
  <div class="card"><h3>eDPI Calculator</h3><p>Calculate your effective DPI.</p><div class="field"><label>DPI</label><input id="calcDpi" type="number" value="800" oninput="calculateEdpi()"></div><div class="field"><label>SENSITIVITY</label><input id="calcSens" type="number" step=".01" value="1.2" oninput="calculateEdpi()"></div><div class="tag">YOUR eDPI</div><h2 id="edpi" style="font-size:38px;color:var(--red)">960</h2></div>
 </div>
</section>

<section id="profile">
 <div class="section-head"><div><div class="eyebrow">MAKE IT YOURS</div><h2>Profile Customizer</h2></div></div>
 <div class="grid">
  <div class="card"><h3>Profile settings</h3><div class="field"><label>YOUR NAME</label><input id="profileName" value="HAMZAA" oninput="updateProfile()"></div><div class="field"><label>YOUR BIO</label><input id="profileBio" value="CS2 PLAYER | AIM FOR THE TOP" oninput="updateProfile()"></div><div class="field"><label>AVATAR INITIAL</label><input id="profileInitial" maxlength="2" value="H" oninput="updateProfile()"></div><div class="field"><label>ACCENT COLOR</label><select id="profileColor" onchange="updateProfile()"><option value="#ff3030">Red</option><option value="#a855f7">Purple</option><option value="#00c8ff">Blue</option><option value="#00d68f">Green</option><option value="#ff9d00">Orange</option></select></div></div>
  <div class="card"><h3>Live profile preview</h3><div class="profile-preview"><div class="profile-avatar" id="avatarPreview">H</div><h3 id="namePreview">HAMZAA</h3><p id="bioPreview">CS2 PLAYER | AIM FOR THE TOP</p><div class="tag">COUNTER-STRIKE 2</div></div></div>
 </div>
</section>

<section id="setup">
 <div class="section-head"><div><div class="eyebrow">YOUR HARDWARE</div><h2>My Setup</h2></div></div>
 <div class="card"><div class="row-fields"><div class="field"><label>MONITOR</label><input id="setupMonitor" value="Your monitor"></div><div class="field"><label>MOUSE</label><input id="setupMouse" value="Your mouse"></div><div class="field"><label>KEYBOARD</label><input id="setupKeyboard" value="Your keyboard"></div><div class="field"><label>HEADSET</label><input id="setupHeadset" value="Your headset"></div><div class="field"><label>GPU</label><input id="setupGpu" value="Your graphics card"></div><div class="field"><label>CPU</label><input id="setupCpu" value="Your processor"></div></div><button class="btn primary" onclick="saveSetup()">SAVE MY SETUP</button></div>
 <div class="setup-grid" id="setupDisplay" style="margin-top:14px"><div class="setup-item"><span>MONITOR</span><strong>Your monitor</strong></div><div class="setup-item"><span>MOUSE</span><strong>Your mouse</strong></div><div class="setup-item"><span>KEYBOARD</span><strong>Your keyboard</strong></div><div class="setup-item"><span>HEADSET</span><strong>Your headset</strong></div><div class="setup-item"><span>GPU</span><strong>Your graphics card</strong></div><div class="setup-item"><span>CPU</span><strong>Your processor</strong></div></div>
</section>

<section id="music">
 <div class="section-head"><div><div class="eyebrow">YOUR SOUNDTRACK</div><h2>Music Player</h2></div></div>
 <div class="card"><h3>Local music player</h3><p>Choose an audio file from your computer.</p><div class="field"><label>SELECT MUSIC FILE</label><input type="file" id="musicFile" accept="audio/*"></div><div class="music-controls"><button class="btn primary" onclick="loadMusic()">LOAD TRACK</button><button class="btn" onclick="document.getElementById('musicPlayer').play()">PLAY</button><button class="btn" onclick="document.getElementById('musicPlayer').pause()">PAUSE</button></div><audio id="musicPlayer" controls></audio><div class="tag" id="musicStatus" style="margin-top:12px">NO TRACK LOADED</div></div>
</section>

<section id="backgroundSettings">
 <div class="section-head"><div><div class="eyebrow">PERSONALIZE YOUR EXPERIENCE</div><h2>Background Effects</h2></div></div>
 <div class="card"><div class="row-fields"><div class="field"><label>SNOW EFFECT</label><select id="snowToggle" onchange="toggleSnow()"><option value="on">On</option><option value="off">Off</option></select></div><div class="field"><label>BACKGROUND ANIMATION</label><select id="orbToggle" onchange="toggleOrbs()"><option value="on">On</option><option value="off">Off</option></select></div></div><div class="field"><label>SNOW AMOUNT</label><input type="range" min="0" max="120" value="65" id="snowAmount" class="range" oninput="makeSnow(this.value)"></div><button class="btn" onclick="makeSnow(65)">RESET EFFECTS</button></div>
</section>

<section id="achievements">
 <div class="section-head"><div><div class="eyebrow">YOUR PROGRESS</div><h2>Achievements</h2></div><p id="achievementCount">0 / 7 unlocked</p></div>
 <div class="grid">
  <div>
   <div class="achievement locked" id="achFirst"><div class="badge-icon">🎯</div><div><strong>First Blood</strong><small>Hit your first aim target.</small></div></div>
   <div class="achievement locked" id="achTen"><div class="badge-icon">🔥</div><div><strong>Getting Warm</strong><small>Hit 10 targets in one session.</small></div></div>
   <div class="achievement locked" id="achTwenty"><div class="badge-icon">⚡</div><div><strong>Sharp Shooter</strong><small>Hit 20 targets in one session.</small></div></div>
   <div class="achievement locked" id="achReaction"><div class="badge-icon">⚡</div><div><strong>Fast Reflexes</strong><small>Get a reaction under 250 ms.</small></div></div>
  </div>
  <div>
   <div class="achievement locked" id="achSettings"><div class="badge-icon">⚙️</div><div><strong>Configurator</strong><small>Generate your first settings.</small></div></div>
   <div class="achievement locked" id="achProfile"><div class="badge-icon">👑</div><div><strong>Identity</strong><small>Customize your player profile.</small></div></div>
   <div class="achievement locked" id="achMatch"><div class="badge-icon">🏆</div><div><strong>First Match</strong><small>Save your first match.</small></div></div>
  </div>
 </div>
</section>

<section id="commands">
 <div class="section-head"><div><div class="eyebrow">CS2 CONSOLE</div><h2>Command Library</h2></div></div>
 <div class="grid">
  <div class="card"><h3>Show FPS</h3><p>Display your frames per second.</p><div class="output">cl_showfps 1</div><button class="btn" onclick="copyValue('cl_showfps 1')">COPY</button></div>
  <div class="card"><h3>Network graph</h3><p>Show network information.</p><div class="output">cq_netgraph 1</div><button class="btn" onclick="copyValue('cq_netgraph 1')">COPY</button></div>
  <div class="card"><h3>Practice mode</h3><p>Enable practice commands in a local server where permitted.</p><div class="output">sv_cheats 1</div><button class="btn" onclick="copyValue('sv_cheats 1')">COPY</button></div>
  <div class="card"><h3>Infinite ammo</h3><p>For local practice with cheats enabled.</p><div class="output">sv_infinite_ammo 1</div><button class="btn" onclick="copyValue('sv_infinite_ammo 1')">COPY</button></div>
  <div class="card"><h3>Show grenade trajectory</h3><p>For local practice.</p><div class="output">sv_grenade_trajectory_prac_pipreview 1</div><button class="btn" onclick="copyValue('sv_grenade_trajectory_prac_pipreview 1')">COPY</button></div>
  <div class="card"><h3>Restart round</h3><p>Restart a local practice round.</p><div class="output">mp_restartgame 1</div><button class="btn" onclick="copyValue('mp_restartgame 1')">COPY</button></div>
 </div>
</section>

<section id="liveclock">
 <div class="section-head"><div><div class="eyebrow">REAL TIME</div><h2>Live Clock</h2></div></div>
 <div class="card" style="text-align:center;padding:35px"><div class="tag">LOCAL TIME</div><div id="bigClock" style="font-size:clamp(40px,8vw,75px);font-weight:700;letter-spacing:3px;margin:12px">00:00:00</div><div id="clockDate" style="color:var(--muted)">Loading date...</div></div>
</section>
</main>

<footer><strong>HAMZAA<span>.</span></strong><span>COUNTER-STRIKE 2 PLAYER HUB</span><span>MADE FOR PERFORMANCE.</span></footer>
<div class="toast" id="toast">Copied!</div>

<script>
const $=id=>document.getElementById(id);
let toastTimer;

function showToast(message){
 $('toast').textContent=message;
 $('toast').classList.add('show');
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>$('toast').classList.remove('show'),2200);
}
function copyValue(value){
 if(navigator.clipboard&&window.isSecureContext){
  navigator.clipboard.writeText(value).then(()=>showToast('Copied!')).catch(()=>fallbackCopy(value));
 }else fallbackCopy(value);
}
function copyText(id){copyValue($(id).textContent)}
function fallbackCopy(value){
 const area=document.createElement('textarea');
 area.value=value;document.body.appendChild(area);area.select();
 try{document.execCommand('copy');showToast('Copied!')}catch(e){showToast('Copy failed')}
 area.remove();
}
function toggleMenu(){$('nav').classList.toggle('open')}
document.querySelectorAll('nav a').forEach(a=>a.addEventListener('click',()=>$('nav').classList.remove('open')));

// CLOCK
function updateClock(){
 const now=new Date();
 const time=now.toLocaleTimeString('da-DK',{hour12:false});
 $('clock').textContent=time;$('bigClock').textContent=time;
 $('clockDate').textContent=now.toLocaleDateString('da-DK',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
}
updateClock();setInterval(updateClock,1000);

// CHRISTMAS COUNTDOWN
function updateChristmas(){
 const now=new Date();
 let christmas=new Date(now.getFullYear(),11,24,0,0,0);

 if(now.getMonth()===11&&now.getDate()===24){
  $('christmasTitle').textContent='IT IS CHRISTMAS!';
  $('christmasCountdown').style.display='none';
  $('christmasMessage').style.display='block';
  $('christmasSubtext').textContent='Wishing everyone a Merry Christmas!';
  return;
 }
 if(now>christmas)christmas.setFullYear(christmas.getFullYear()+1);

 const diff=christmas-now;
 const days=Math.floor(diff/86400000);
 const hours=Math.floor((diff%86400000)/3600000);
 const minutes=Math.floor((diff%3600000)/60000);
 const seconds=Math.floor((diff%60000)/1000);

 $('christDays').textContent=String(days).padStart(2,'0');
 $('christHours').textContent=String(hours).padStart(2,'0');
 $('christMinutes').textContent=String(minutes).padStart(2,'0');
 $('christSeconds').textContent=String(seconds).padStart(2,'0');
}
updateChristmas();setInterval(updateChristmas,1000);

// SNOW
function makeSnow(amount){
 $('snow-container').innerHTML='';
 for(let i=0;i<Number(amount);i++){
  const s=document.createElement('span');
  s.className='snowflake';s.textContent='❄';
  s.style.left=Math.random()*100+'%';
  s.style.fontSize=(7+Math.random()*12)+'px';
  s.style.animationDuration=(9+Math.random()*13)+'s';
  s.style.animationDelay=(-Math.random()*20)+'s';
  $('snow-container').appendChild(s);
 }
}
makeSnow(65);
function toggleSnow(){$('snow-container').style.display=$('snowToggle').value==='on'?'block':'none'}
function toggleOrbs(){document.querySelectorAll('.orb').forEach(o=>o.style.display=$('orbToggle').value==='on'?'block':'none')}

// SAFE STORAGE
function readStorage(key,fallback){
 try{
  const value=localStorage.getItem(key);
  return value?JSON.parse(value):fallback;
 }catch(error){return fallback}
}

// ARSENAL
const weapons={
 rifles:[['AK-47','Rifle'],['M4A4','Rifle'],['M4A1-S','Rifle'],['Galil AR','Rifle'],['FAMAS','Rifle'],['AUG','Rifle'],['SG 553','Rifle']],
 snipers:[['AWP','Sniper'],['SSG 08','Sniper'],['SCAR-20','Auto Sniper'],['G3SG1','Auto Sniper']],
 smgs:[['MAC-10','SMG'],['MP9','SMG'],['MP7','SMG'],['MP5-SD','SMG'],['UMP-45','SMG'],['P90','SMG'],['PP-Bizon','SMG']],
 pistols:[['Glock-18','Pistol'],['USP-S','Pistol'],['P2000','Pistol'],['Desert Eagle','Pistol'],['Five-SeveN','Pistol'],['P250','Pistol'],['Tec-9','Pistol'],['CZ75-Auto','Pistol'],['Dual Berettas','Pistol']]
};
let loadout=readStorage('hamzaLoadout',[]);
if(!Array.isArray(loadout))loadout=[];
function renderWeapons(){
 $('weaponGrid').innerHTML='';
 weapons[$('weaponCategory').value].forEach(w=>{
  const b=document.createElement('button');
  b.className='weapon-card'+(loadout.includes(w[0])?' active':'');
  b.innerHTML='<div class="weapon-icon">🔫</div><strong>'+w[0]+'</strong><small>'+w[1]+'</small>';
  b.onclick=()=>toggleWeapon(w[0]);
  $('weaponGrid').appendChild(b);
 });
}
function toggleWeapon(name){
 loadout=loadout.includes(name)?loadout.filter(x=>x!==name):[...loadout,name];
 localStorage.setItem('hamzaLoadout',JSON.stringify(loadout));
 renderWeapons();renderLoadout();
}
function renderLoadout(){$('loadoutOutput').textContent=loadout.length?loadout.map((w,i)=>(i+1)+'. '+w).join('\n'):'No weapons selected yet.'}
function clearLoadout(){loadout=[];localStorage.removeItem('hamzaLoadout');renderWeapons();renderLoadout();showToast('Loadout cleared')}
const dailyWeapons=['AK-47','M4A1-S','AWP','Desert Eagle','MP9','USP-S','M4A4'];
function randomWeapon(){
 const w=dailyWeapons[Math.floor(Math.random()*dailyWeapons.length)];
 $('dailyWeapon').textContent=w;
 $('dailyWeaponText').textContent='Your next practice weapon: '+w+'. Spend time learning its spray and accuracy.';
}

// MAP PICKER
const maps=['Mirage','Dust II','Inferno','Ancient','Nuke','Overpass','Anubis'];
let selectedMap='';
function renderMaps(){
 $('mapGrid').innerHTML='';
 maps.forEach(m=>{
  const b=document.createElement('button');
  b.className='map-card'+(selectedMap===m?' selected':'');
  b.innerHTML='<strong>'+m+'</strong><small>COMPETITIVE MAP</small>';
  b.onclick=()=>chooseMap(m);
  $('mapGrid').appendChild(b);
 });
}
function chooseMap(m){selectedMap=m;renderMaps();$('mapResult').textContent='SELECTED MAP: '+m.toUpperCase()}
function randomMap(){chooseMap(maps[Math.floor(Math.random()*maps.length)]);$('mapResult').textContent='YOUR RANDOM MAP: '+selectedMap.toUpperCase()}
function clearMap(){selectedMap='';renderMaps();$('mapResult').textContent='Choose a map or let us pick one for you.'}

// AIM TRAINER
let aimScore=0,aimHits=0,aimTime=30,aimInterval=null,aimRunning=false;
let best=Number(localStorage.getItem('hamzaAimBest')||0);
$('aimBest').textContent=best;
function startAim(){
 if(aimRunning)return;
 resetAim();aimRunning=true;$('target').style.display='block';moveTarget();
 aimInterval=setInterval(()=>{
  aimTime--;$('aimTime').textContent=aimTime;
  if(aimTime<=0)endAim();
 },1000);
}
function moveTarget(){
 const area=$('aimArea'),t=$('target');
 t.style.left=Math.random()*Math.max(0,area.clientWidth-t.offsetWidth)+'px';
 t.style.top=Math.random()*Math.max(0,area.clientHeight-t.offsetHeight)+'px';
}
function hitTarget(e){
 e.stopPropagation();if(!aimRunning)return;
 aimScore++;aimHits++;
 $('aimScore').textContent=aimScore;$('aimHits').textContent=aimHits;
 moveTarget();checkAchievements();
}
function endAim(){
 clearInterval(aimInterval);aimRunning=false;$('target').style.display='none';
 $('aimStart').textContent='PLAY AGAIN';
 best=Math.max(best,aimScore);localStorage.setItem('hamzaAimBest',best);
 $('aimBest').textContent=best;showToast('Training complete! Score: '+aimScore);
}
function resetAim(){
 clearInterval(aimInterval);aimRunning=false;aimScore=0;aimHits=0;aimTime=30;
 $('aimScore').textContent='0';$('aimHits').textContent='0';$('aimTime').textContent='30';
 $('target').style.display='none';$('aimStart').textContent='START TRAINING';
}

// REACTION TEST
let reactionState='idle',reactionStartTime=0,reactionTimeout=null,reactionBest=Infinity;
function startReaction(){
 clearTimeout(reactionTimeout);reactionState='waiting';
 $('reactionBox').className='reaction-box waiting';
 $('reactionTitle').textContent='WAIT FOR GREEN';$('reactionText').textContent='Do not click too early...';
 $('reactionStart').disabled=true;
 reactionTimeout=setTimeout(()=>{
  reactionState='ready';reactionStartTime=performance.now();
  $('reactionBox').className='reaction-box ready';
  $('reactionTitle').textContent='CLICK NOW!';$('reactionText').textContent='GO GO GO!';
 },1000+Math.random()*3500);
}
function reactionClick(){
 if(reactionState==='waiting'){
  clearTimeout(reactionTimeout);reactionState='idle';
  $('reactionTitle').textContent='TOO EARLY!';$('reactionText').textContent='You clicked before green. Try again.';
  $('reactionBox').className='reaction-box';$('reactionStart').disabled=false;
 }else if(reactionState==='ready'){
  const ms=Math.round(performance.now()-reactionStartTime);
  $('reactionLast').textContent=ms+' ms';reactionBest=Math.min(reactionBest,ms);
  $('reactionBest').textContent=reactionBest+' ms';
  $('reactionTitle').textContent=ms+' MS';$('reactionText').textContent='Nice reaction. Try to beat your best.';
  $('reactionBox').className='reaction-box';$('reactionStart').disabled=false;reactionState='idle';
  if(ms<250)unlock('achReaction');
 }else{$('reactionText').textContent='Press START TEST first.'}
}

// TRAINING CHECKLIST
function updateTraining(){
 const tasks=[...document.querySelectorAll('.task')];
 const done=tasks.filter(t=>t.checked).length;
 $('trainingProgress').style.width=(done/tasks.length*100)+'%';
 $('trainingCount').textContent=done+' / '+tasks.length+' completed';
}
document.querySelectorAll('.task').forEach(t=>t.addEventListener('change',updateTraining));
function resetTraining(){document.querySelectorAll('.task').forEach(t=>t.checked=false);updateTraining()}
const tips=[
 ['Focus on crosshair placement.','Keep your crosshair at head height and pre-aim common angles.'],
 ['Practice counter-strafing.','Work on stopping accurately before firing.'],
 ['Learn your spray patterns.','Practice controlled bursts before attempting long sprays.'],
 ['Use utility with purpose.','Practice useful smokes, flashes and molotovs on your main maps.'],
 ['Review your demos.','Look at your positioning and decisions after each match.'],
 ['Communicate clearly.','Give short and useful information to your teammates.']
];
function newTip(){const t=tips[Math.floor(Math.random()*tips.length)];$('practiceTip').textContent=t[0];$('practiceDescription').textContent=t[1]}

// PRACTICE TIMER
let practiceInterval=null,practiceSeconds=900;
function startPracticeTimer(){
 stopPracticeTimer();
 let minutes=Math.max(1,Math.min(180,Number($('timerMinutes').value)||15));
 practiceSeconds=minutes*60;updatePracticeTimer();
 practiceInterval=setInterval(()=>{
  practiceSeconds--;updatePracticeTimer();
  if(practiceSeconds<=0){stopPracticeTimer();showToast('Practice session complete!')}
 },1000);
}
function updatePracticeTimer(){$('practiceTimer').textContent=String(Math.floor(practiceSeconds/60)).padStart(2,'0')+':'+String(practiceSeconds%60).padStart(2,'0')}
function stopPracticeTimer(){clearInterval(practiceInterval);practiceInterval=null}

// MATCH TRACKER
let matches=readStorage('hamzaMatches',[]);
if(!Array.isArray(matches))matches=[];
function addMatch(){
 const kills=Math.max(0,Number($('matchKills').value)||0);
 const deaths=Math.max(0,Number($('matchDeaths').value)||0);
 matches.unshift({map:$('matchMap').value,kills,deaths,result:$('matchResult').value,date:new Date().toLocaleDateString('da-DK')});
 localStorage.setItem('hamzaMatches',JSON.stringify(matches));
 renderMatches();unlock('achMatch');showToast('Match saved');
}
function renderMatches(){
 $('matchTotal').textContent=matches.length;
 const wins=matches.filter(m=>m.result==='WIN').length,losses=matches.length-wins;
 $('matchWins').textContent=wins;$('matchLosses').textContent=losses;
 $('matchWinrate').textContent='Win rate: '+(matches.length?Math.round(wins/matches.length*100):0)+'%';
 $('matchHistory').innerHTML='';
 if(!matches.length){$('matchHistory').innerHTML='<p>No matches saved yet.</p>';return}
 matches.slice(0,15).forEach(m=>{
  const row=document.createElement('div');row.className='match-row';
  const map=document.createElement('strong');map.textContent=m.map;
  const kd=document.createElement('span');kd.textContent=m.kills+'/'+m.deaths;
  const result=document.createElement('strong');result.textContent=m.result;result.style.color=m.result==='WIN'?'#38d98b':'#ff5555';
  const date=document.createElement('span');date.textContent=m.date;
  row.append(map,kd,result,date);$('matchHistory').appendChild(row);
 });
}
function clearMatches(){
 if(!confirm('Are you sure you want to clear your match history?'))return;
 matches=[];localStorage.removeItem('hamzaMatches');renderMatches();showToast('History cleared');
}

// PREMIER TRACKER
let premier=readStorage('hamzaPremier',{
 rating:0,peak:0,gained:0,lost:0,history:[]
});
if(!premier||typeof premier!=='object')premier={rating:0,peak:0,gained:0,lost:0,history:[]};
premier.rating=Number(premier.rating)||0;
premier.peak=Number(premier.peak)||0;
premier.gained=Number(premier.gained)||0;
premier.lost=Number(premier.lost)||0;
if(!Array.isArray(premier.history))premier.history=[];

function savePremier(){
 localStorage.setItem('hamzaPremier',JSON.stringify(premier));
 renderPremier();
}
function renderPremier(){
 $('premierRating').textContent=premier.rating.toLocaleString('da-DK');
 $('premierPeak').textContent=premier.peak.toLocaleString('da-DK');
 $('premierGained').textContent=premier.gained.toLocaleString('da-DK');
 $('premierLost').textContent=premier.lost.toLocaleString('da-DK');
 $('premierInput').value=premier.rating;
 const history=$('premierHistory');history.innerHTML='';
 if(!premier.history.length){history.innerHTML='<p>No Premier matches saved yet.</p>';return}
 premier.history.slice(0,20).forEach(match=>{
  const row=document.createElement('div');row.className='premier-entry';
  const date=document.createElement('span');date.textContent=match.date;
  const result=document.createElement('strong');result.textContent=match.result;
  const points=document.createElement('strong');
  points.textContent=(match.change>0?'+':'')+match.change.toLocaleString('da-DK');
  points.className=match.change>=0?'positive':'negative';
  const rating=document.createElement('span');rating.textContent=match.rating.toLocaleString('da-DK')+' pts';
  row.append(date,result,points,rating);history.appendChild(row);
 });
}
function setPremierRating(){
 const value=Number($('premierInput').value);
 if(!Number.isFinite(value)||value<0){showToast('Enter a valid Premier rating');return}
 premier.rating=Math.floor(value);premier.peak=Math.max(premier.peak,premier.rating);
 savePremier();showToast('Premier rating saved!');
}
function addPremierMatch(){
 const amount=Math.floor(Number($('premierChange').value));
 if(!Number.isFinite(amount)||amount<=0){showToast('Enter a valid amount of points');return}
 const result=$('premierResult').value;
 const change=result==='win'?amount:-amount;
 if(change<0&&Math.abs(change)>premier.rating){showToast('You cannot lose more points than your rating');return}
 premier.rating+=change;
 if(change>0)premier.gained+=change;else premier.lost+=Math.abs(change);
 premier.peak=Math.max(premier.peak,premier.rating);
 premier.history.unshift({
  date:new Date().toLocaleDateString('da-DK'),
  result:result==='win'?'WIN':'LOSS',
  change:change,rating:premier.rating
 });
 $('premierChange').value='';savePremier();
 showToast(change>0?'Premier points added!':'Premier points removed!');
}
function resetPremier(){
 if(!confirm('Are you sure you want to reset your Premier tracker?'))return;
 premier={rating:0,peak:0,gained:0,lost:0,history:[]};
 savePremier();showToast('Premier tracker reset');
}

// PRO PLAYERS
const pros={
 donk:'Aggressive rifler for Team Spirit.',
 m0NESY:'AWPer known for fast reactions and mechanical skill.',
 s1mple:'One of the most well-known CS players.',
 ZywOo:'Star player for Team Vitality.',
 ropz:'Known for smart positioning and precise aim.'
};
function selectPro(name,button){
 document.querySelectorAll('.player').forEach(p=>p.classList.remove('active'));
 button.classList.add('active');$('proName').textContent=name;$('proDescription').textContent=pros[name];
}

// PLAYER STATS
function updateStats(){
 const name=$('statName').value.trim()||'HAMZAA';
 const kd=Math.max(0,Number($('statKd').value)||0);
 const hs=Math.min(100,Math.max(0,Number($('statHs').value)||0));
 const win=Math.min(100,Math.max(0,Number($('statWin').value)||0));
 $('topName').textContent=name;$('topKd').textContent=kd.toFixed(2);$('topHs').textContent=hs;
 $('showKd').textContent=kd.toFixed(2);$('showHs').textContent=hs+'%';$('showWin').textContent=win+'%';
 $('kdBar').style.width=Math.min(100,kd*50)+'%';$('hsBar').style.width=hs+'%';$('winBar').style.width=win+'%';
 showToast('Stats updated');
}

// SETTINGS
function generateSettings(){
 const dpi=Number($('dpi').value),sens=Number($('sens').value),zoom=Number($('zoom').value);
 if(dpi<=0||sens<=0||zoom<=0){showToast('Enter valid settings');return}
 $('settingsOutput').textContent='DPI: '+dpi+'\nSensitivity: '+sens+'\nZoom sensitivity: '+zoom+'\neDPI: '+(dpi*sens)+'\n\nEnter your values in CS2 settings.';
 $('calcDpi').value=dpi;$('calcSens').value=sens;calculateEdpi();unlock('achSettings');showToast('Settings generated');
}
function calculateEdpi(){
 const dpi=Number($('calcDpi').value)||0,sens=Number($('calcSens').value)||0;
 $('edpi').textContent=Math.round(dpi*sens);
}

// PROFILE
let profileEdited=false;
function updateProfile(){
 const name=$('profileName').value||'HAMZAA',bio=$('profileBio').value,initial=$('profileInitial').value||'H',color=$('profileColor').value;
 $('namePreview').textContent=name;$('bioPreview').textContent=bio;$('avatarPreview').textContent=initial;
 $('avatarPreview').style.background=color;$('avatarPreview').style.boxShadow='0 0 35px '+color+'55';
 $('topName').textContent=name;
 if(profileEdited)unlock('achProfile');
}
['profileName','profileBio','profileInitial','profileColor'].forEach(id=>{
 $(id).addEventListener('input',()=>{profileEdited=true;updateProfile()});
 $(id).addEventListener('change',()=>{profileEdited=true;updateProfile()});
});

// MUSIC
let currentMusicUrl=null;
function loadMusic(){
 const file=$('musicFile').files[0];
 if(!file){showToast('Choose a music file first');return}
 if(currentMusicUrl)URL.revokeObjectURL(currentMusicUrl);
 currentMusicUrl=URL.createObjectURL(file);
 $('musicPlayer').src=currentMusicUrl;
 $('musicStatus').textContent=file.name;
 $('musicPlayer').play().catch(()=>showToast('Press play to start'));
}

// SETUP
function saveSetup(){
 const ids=['setupMonitor','setupMouse','setupKeyboard','setupHeadset','setupGpu','setupCpu'];
 const labels=['MONITOR','MOUSE','KEYBOARD','HEADSET','GPU','CPU'];
 $('setupDisplay').innerHTML='';
 ids.forEach((id,i)=>{
  const item=document.createElement('div');item.className='setup-item';
  const label=document.createElement('span');label.textContent=labels[i];
  const value=document.createElement('strong');value.textContent=$(id).value||'Not set';
  item.append(label,value);$('setupDisplay').appendChild(item);
 });
 showToast('Setup updated');
}

// ACHIEVEMENTS
const unlocked=new Set();
function unlock(id){
 if(unlocked.has(id))return;
 unlocked.add(id);
 const el=$(id);if(el)el.classList.remove('locked');
 $('achievementCount').textContent=unlocked.size+' / 7 unlocked';
}
function checkAchievements(){
 if(aimHits>=1)unlock('achFirst');
 if(aimHits>=10)unlock('achTen');
 if(aimHits>=20)unlock('achTwenty');
}

// INITIALIZE
renderWeapons();renderLoadout();renderMaps();renderMatches();
renderPremier();calculateEdpi();updateProfile();updateTraining();
</script>
</body>
</html>

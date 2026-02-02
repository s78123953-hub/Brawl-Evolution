<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Mini Brawl – Global v2</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{margin:0;background:#0b1020;color:#fff;font-family:Arial;text-align:center}
button{padding:10px 14px;border:none;border-radius:14px;background:#ffb300;font-weight:bold;margin:6px}
.top{display:flex;justify-content:space-around;padding:10px}
.card{width:240px;height:300px;margin:10px auto;border-radius:24px;display:flex;flex-direction:column;justify-content:flex-end;padding-bottom:16px;transition:.3s}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;padding:10px}
.fBtn{background:#1b214a;border-radius:14px;padding:8px}
.active{outline:3px solid #ffb300}
.panel{background:#141a3a;border-radius:18px;padding:10px;margin:10px}
.tab button{background:#26307a}
.hidden{display:none}
.popup{position:fixed;inset:0;background:rgba(0,0,0,.7);display:none;align-items:center;justify-content:center}
.popupBox{background:#111;border-radius:22px;padding:20px;animation:pop .5s}
@keyframes pop{0%{transform:scale(.3)}100%{transform:scale(1)}}

/* RANK COLORS */
.r0{background:#9e9e9e}
.r1{background:#8d6e63}
.r2{background:#cfd8dc;color:#000}
.r3{background:#ffd54f;color:#000}
.r4{background:#4fc3f7}
.r5{background:#ab47bc}
.r6{background:linear-gradient(135deg,#ff9800,#ff1744)}

.stars{letter-spacing:2px;font-size:18px}
</style>
</head>
<body>

<h2>🔥 Mini Brawl Global</h2>

<div class="top">
🪙 <span id="coins"></span>
💎 <span id="gems"></span>
</div>

<div id="card" class="card"></div>
<div id="stars" class="stars"></div>

<div class="grid" id="fighters"></div>

<button onclick="battle()">⚔ Бой</button>

<!-- DAILY -->
<div class="panel">
<h3>🎁 Ежедневная награда</h3>
<div id="daily"></div>
<button onclick="claimDaily()">Забрать</button>
</div>

<!-- SHOP -->
<div class="panel">
<h3>🏪 Магазин</h3>
<div class="tab">
<button onclick="showTab('boxes')">📦 Ящики</button>
<button onclick="showTab('currency')">💰 Валюта</button>
<button onclick="showTab('boosts')">🔥 Бусты</button>
</div>

<div id="boxes">
<button onclick="openBox('common')">Обычный (50🪙)</button>
<button onclick="openBox('rare')">Редкий (100🪙)</button>
<button onclick="openBox('epic')">Эпик (200🪙)</button>
<button onclick="openBox('legendary')">Легендарный (20💎)</button>
</div>

<div id="currency" class="hidden">
<button onclick="buyCoins()">10💎 ➜ 300🪙</button>
</div>

<div id="boosts" class="hidden">
<button onclick="buyBoost()">+10% побед (10 боёв)</button>
</div>
</div>

<div id="popup" class="popup">
<div class="popupBox" id="popupBox"></div>
</div>

<script>
/* ===== DATA ===== */
const ranks=[
 {n:"Новичок",c:"r0",need:5},
 {n:"Бронза",c:"r1",need:7},
 {n:"Серебро",c:"r2",need:9},
 {n:"Золото",c:"r3",need:11},
 {n:"Алмаз",c:"r4",need:13},
 {n:"Мастер",c:"r5",need:15},
 {n:"Легенда",c:"r6",need:999}
];

const fightersAll=[
 {name:"Шелли",rar:"common",color:"#6a1b9a"},
 {name:"Кольт",rar:"common",color:"#1565c0"},
 {name:"Нита",rar:"common",color:"#2e7d32"},
 {name:"Булл",rar:"rare",color:"#4e342e"},
 {name:"Пайпер",rar:"epic",color:"#f06292"},
 {name:"Спайк",rar:"legendary",color:"#43a047"},
 {name:"Леон",rar:"legendary",color:"#00e676"}
];

let state={
 coins:300,gems:20,active:0,boost:0,
 dailyDay:1,lastDaily:0
};

let owned=[
 {name:"Шелли",color:"#6a1b9a",rank:0,stars:0}
];

/* ===== SAVE ===== */
function save(){localStorage.setItem("mb_v2",JSON.stringify({state,owned}))}
function load(){
 let s=localStorage.getItem("mb_v2");
 if(s){let d=JSON.parse(s);state=d.state;owned=d.owned}
}
load();

/* ===== UI ===== */
function update(){
 let f=owned[state.active];
 let r=ranks[f.rank];
 card.className="card "+r.c;
 card.style.background=f.color;
 card.innerHTML=`${f.name}<br>${r.n}`;

 stars.innerHTML="⭐".repeat(f.stars)+"☆".repeat(r.need-f.stars);

 coins.innerText=state.coins;
 gems.innerText=state.gems;

 fighters.innerHTML="";
 owned.forEach((x,i)=>{
  let d=document.createElement("div");
  d.className="fBtn"+(i===state.active?" active":"");
  d.innerText=x.name;
  d.onclick=()=>{state.active=i;update()};
  fighters.appendChild(d);
 });

 daily.innerHTML=`День ${state.dailyDay} / 7`;
 save();
}

/* ===== BATTLE ===== */
function battle(){
 let f=owned[state.active];
 let lose=0.25 + f.rank*0.05 - (state.boost>0?0.1:0);
 if(Math.random()>lose){
  f.stars++;
  state.coins+=5;
  if(f.stars>=ranks[f.rank].need){
   f.stars=0;f.rank++;
   rankUp();
  }
 }else if(f.stars>0)f.stars--;
 if(state.boost>0)state.boost--;
 update();
}

/* ===== RANK UP ===== */
function rankUp(){
 popupBox.innerHTML="⬆ РАНГ ПОВЫШЕН!<br>+50🪙 +3💎";
 popup.style.display="flex";
 state.coins+=50;state.gems+=3;
 setTimeout(()=>popup.style.display="none",1500);
}

/* ===== DAILY ===== */
function claimDaily(){
 let now=Date.now();
 if(now-state.lastDaily<86400000)return;
 state.lastDaily=now;
 if(state.dailyDay===7){
  state.gems+=5;state.dailyDay=1;
 }else{
  state.coins+=100;state.dailyDay++;
 }
 update();
}

/* ===== SHOP ===== */
function showTab(t){
 boxes.classList.add("hidden");
 currency.classList.add("hidden");
 boosts.classList.add("hidden");
 document.getElementById(t).classList.remove("hidden");
}

function openBox(type){
 let cost={common:50,rare:100,epic:200,legendary:0}[type];
 if(type==="legendary"){
  if(state.gems<20)return;
  state.gems-=20;
 }else{
  if(state.coins<cost)return;
  state.coins-=cost;
 }
 let pool=fightersAll.filter(f=>f.rar===type&&!owned.find(o=>o.name===f.name));
 if(pool.length){
  let f=pool[Math.floor(Math.random()*pool.length)];
  owned.push({name:f.name,color:f.color,rank:0,stars:0});
  popupBox.innerHTML="🎉 Новый боец!<br>"+f.name;
 }else{
  state.coins+=50;
  popupBox.innerHTML="🪙 Дубликат → монеты";
 }
 popup.style.display="flex";
 setTimeout(()=>popup.style.display="none",1200);
 update();
}

function buyCoins(){if(state.gems>=10){state.gems-=10;state.coins+=300;update()}}
function buyBoost(){if(state.coins>=100){state.coins-=100;state.boost=10;update()}}

update();
</script>
</body>
</html>

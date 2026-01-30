# GAMES-THAMAM361
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Platformer 2D Mobile</title>

<meta name="theme-color" content="#020617">

<style>
html,body{
  margin:0;
  padding:0;
  overflow:hidden;
  background:#020617;
  font-family:Arial,sans-serif;
}
canvas{display:block}

.ui{
  position:fixed;
  top:10px;
  left:10px;
  color:white;
  font-weight:bold;
  z-index:10;
}

.controls{
  position:fixed;
  bottom:15px;
  left:0;
  right:0;
  display:flex;
  justify-content:space-between;
  padding:0 20px;
}

.btn{
  width:70px;
  height:70px;
  border-radius:50%;
  background:rgba(255,255,255,.25);
  color:white;
  font-size:26px;
  display:flex;
  align-items:center;
  justify-content:center;
  user-select:none;
}
.jump{background:#22c55e}
</style>
</head>

<body>

<canvas id="game"></canvas>

<div class="ui">
❤️ <span id="life">3</span> |
🪙 <span id="coin">0</span> |
🏁 <span id="level">1</span>
</div>

<div class="controls">
  <div class="btn" id="left">◀</div>
  <div class="btn jump" id="jump">⬆</div>
  <div class="btn" id="right">▶</div>
</div>

<script>
/* ===== CANVAS ===== */
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

function resize(){
  canvas.width = innerWidth;
  canvas.height = innerHeight;
}
resize();
addEventListener("resize", resize);

/* ===== UI ===== */
const lifeEl = document.getElementById("life");
const coinEl = document.getElementById("coin");
const levelEl = document.getElementById("level");

/* ===== SAVE ===== */
let save = JSON.parse(localStorage.getItem("save")) || {
  life:3, coin:0, level:1
};

/* ===== PLAYER ===== */
const player = {
  x:50, y:200, w:40, h:40,
  vx:0, vy:0,
  speed:5,
  jump:-12,
  onGround:false
};

const gravity = 0.6;

/* ===== ENEMY ===== */
const enemy = {
  x:400, y:200, w:40, h:40, v:2
};

/* ===== PLATFORM ===== */
let platforms = [
  {x:0, y:canvas.height-40, w:canvas.width, h:40},
  {x:150, y:350, w:120, h:20},
  {x:350, y:260, w:120, h:20},
  {x:550, y:180, w:120, h:20}
];

/* ===== COIN ===== */
let coins = [];
function spawnCoins(){
  coins=[];
  for(let i=0;i<3+save.level;i++){
    coins.push({x:200+i*120, y:200, r:10});
  }
}
spawnCoins();

/* ===== INPUT ===== */
let L=false, R=false, J=false;

function bind(btn, down, up){
  btn.addEventListener("touchstart", e=>{e.preventDefault();down()});
  btn.addEventListener("touchend", up);
  btn.addEventListener("mousedown", down);
  btn.addEventListener("mouseup", up);
}

bind(left, ()=>L=true, ()=>L=false);
bind(right, ()=>R=true, ()=>R=false);
bind(jump, ()=>J=true, ()=>J=false);

/* ===== COLLISION ===== */
function hit(a,b){
  return a.x<b.x+b.w &&
         a.x+a.w>b.x &&
         a.y<b.y+b.h &&
         a.y+a.h>b.y;
}

/* ===== GAME LOOP ===== */
function update(){
  player.vx=0;
  if(L) player.vx=-player.speed;
  if(R) player.vx=player.speed;

  player.vy+=gravity;
  if(J && player.onGround){
    player.vy=player.jump;
    player.onGround=false;
  }

  player.x+=player.vx;
  player.y+=player.vy;

  player.onGround=false;
  platforms.forEach(p=>{
    if(player.x<p.x+p.w &&
       player.x+player.w>p.x &&
       player.y+player.h>p.y &&
       player.y+player.h<p.y+20){
      player.y=p.y-player.h;
      player.vy=0;
      player.onGround=true;
    }
  });

  enemy.x+=enemy.v;
  if(enemy.x<0||enemy.x+enemy.w>canvas.width) enemy.v*=-1;

  if(hit(player,enemy)){
    save.life--;
    player.x=50;player.y=200;
    if(save.life<=0){
      save={life:3,coin:0,level:1};
    }
  }

  coins = coins.filter(c=>{
    if(player.x<c.x+10&&player.x+40>c.x&&player.y<c.y+10&&player.y+40>c.y){
      save.coin++;
      return false;
    }
    return true;
  });

  if(coins.length===0){
    save.level++;
    spawnCoins();
  }

  localStorage.setItem("save", JSON.stringify(save));

  lifeEl.textContent=save.life;
  coinEl.textContent=save.coin;
  levelEl.textContent=save.level;
}

function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  ctx.fillStyle="#22c55e";
  ctx.fillRect(player.x,player.y,player.w,player.h);

  ctx.fillStyle="#ef4444";
  ctx.fillRect(enemy.x,enemy.y,enemy.w,enemy.h);

  ctx.fillStyle="#64748b";
  platforms.forEach(p=>ctx.fillRect(p.x,p.y,p.w,p.h));

  ctx.fillStyle="#facc15";
  coins.forEach(c=>{
    ctx.beginPath();
    ctx.arc(c.x,c.y,c.r,0,Math.PI*2);
    ctx.fill();
  });
}

(function loop(){
  update();
  draw();
  requestAnimationFrame(loop);
})();
</script>

</body>
</html>

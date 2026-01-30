<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Snake Pro Mobile</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Poppins,Arial}
body{
  background:linear-gradient(135deg,#020617,#0f172a,#020617);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  color:#fff;
}
.game{
  width:100%;
  max-width:400px;
  text-align:center;
}
canvas{
  background:#020617;
  width:100%;
  aspect-ratio:1/1;
  border-radius:14px;
  box-shadow:0 0 20px #22c55e55;
}
h1{margin-bottom:6px}
.info{font-size:14px;margin:6px 0}
.menu button{
  margin:4px;
  padding:10px 14px;
  border:none;
  border-radius:8px;
  font-weight:600;
  background:#22c55e;
}
.menu button:active{transform:scale(.95)}
.controls{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:6px;
  margin-top:8px;
}
.controls button{
  padding:10px;
  border:none;
  border-radius:8px;
  background:#38bdf8;
  font-size:16px;
}
</style>
</head>

<body>
<div class="game">
<h1>🐍 Snake Pro</h1>

<canvas id="game"></canvas>

<div class="info">
Skor: <span id="score">0</span> |
High: <span id="high">0</span> |
Level: <span id="level">1</span>
</div>

<div class="menu">
<button onclick="start()">▶ Mulai</button>
<button onclick="pause()">⏸ Pause</button>
<button onclick="reset()">🔄 Reset</button>
<button onclick="changeSkin()">🎨 Skin</button>
</div>

<div class="controls">
<div></div><button onclick="setDir('up')">⬆</button><div></div>
<button onclick="setDir('left')">⬅</button>
<button onclick="setDir('down')">⬇</button>
<button onclick="setDir('right')">➡</button>
</div>
</div>

<script>
const c=document.getElementById("game");
const ctx=c.getContext("2d");
c.width=c.height=360;
const size=20;

let snake,food,dir,score,level,speed,run=false,loop;
let skins=[
 {snake:"#22c55e",bg:"#020617"},
 {snake:"#38bdf8",bg:"#020617"},
 {snake:"#facc15",bg:"#020617"},
 {snake:"#fb7185",bg:"#020617"}
];
let skinIndex=0;

// SOUND
const eatSound=new Audio("https://actions.google.com/sounds/v1/cartoon/pop.ogg");
const dieSound=new Audio("https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg");

let high=localStorage.getItem("snakeHigh")||0;
document.getElementById("high").innerText=high;

function init(){
 snake=[{x:180,y:180}];
 dir="right";
 score=0;
 level=1;
 speed=130;
 food=spawn();
 updateInfo();
}

function spawn(){
 return{
  x:Math.floor(Math.random()*18)*size,
  y:Math.floor(Math.random()*18)*size
 };
}

function draw(){
 ctx.fillStyle=skins[skinIndex].bg;
 ctx.fillRect(0,0,c.width,c.height);

 ctx.fillStyle="#ef4444";
 ctx.fillRect(food.x,food.y,size,size);

 ctx.fillStyle=skins[skinIndex].snake;
 snake.forEach(s=>ctx.fillRect(s.x,s.y,size,size));
}

function move(){
 if(!run)return;
 let h={...snake[0]};
 if(dir=="up")h.y-=size;
 if(dir=="down")h.y+=size;
 if(dir=="left")h.x-=size;
 if(dir=="right")h.x+=size;

 if(h.x<0||h.y<0||h.x>=c.width||h.y>=c.height) return over();

 for(let s of snake) if(h.x==s.x&&h.y==s.y) return over();

 snake.unshift(h);

 if(h.x==food.x&&h.y==food.y){
  score++;
  eatSound.play();
  food=spawn();

  if(score%5==0){
   level++;
   speed=Math.max(60,speed-10);
   restartLoop();
  }
 }else snake.pop();

 updateInfo();
 draw();
}

function updateInfo(){
 document.getElementById("score").innerText=score;
 document.getElementById("level").innerText=level;
 if(score>high){
  high=score;
  localStorage.setItem("snakeHigh",high);
  document.getElementById("high").innerText=high;
 }
}

function setDir(d){
 if(d=="up"&&dir!="down")dir=d;
 if(d=="down"&&dir!="up")dir=d;
 if(d=="left"&&dir!="right")dir=d;
 if(d=="right"&&dir!="left")dir=d;
}

function start(){
 if(run)return;
 run=true;
 loop=setInterval(move,speed);
}

function pause(){
 run=false;
 clearInterval(loop);
}

function reset(){
 pause();
 init();
 draw();
}

function restartLoop(){
 clearInterval(loop);
 loop=setInterval(move,speed);
}

function over(){
 dieSound.play();
 pause();
 alert("GAME OVER\nSkor: "+score);
}

function changeSkin(){
 skinIndex=(skinIndex+1)%skins.length;
 draw();
}

// SWIPE CONTROL
let sx,sy;
c.addEventListener("touchstart",e=>{
 sx=e.touches[0].clientX;
 sy=e.touches[0].clientY;
});
c.addEventListener("touchend",e=>{
 let dx=e.changedTouches[0].clientX-sx;
 let dy=e.changedTouches[0].clientY-sy;
 if(Math.abs(dx)>Math.abs(dy)){
  if(dx>30)setDir("right");
  if(dx<-30)setDir("left");
 }else{
  if(dy>30)setDir("down");
  if(dy<-30)setDir("up");
 }
});

init();
draw();
</script>
</body>
</html>

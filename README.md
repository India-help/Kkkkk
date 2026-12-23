<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Car Racing Game</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#111;color:white;
 font-family:Arial;text-align:center;
 overflow:hidden;
}
h2{margin:10px}
#score{font-size:20px;margin:8px}
#game{
 width: min(95vw,400px);
 height:75vh;max-height:650px;
 margin:auto;background:#333;
 position:relative;overflow:hidden;
 border-left:6px solid white;
 border-right:6px solid white;
}
.line{
 position:absolute;left:49%;width:5px;height:80px;
 background:white;
 animation:road 0.7s linear infinite;
}
@keyframes road{
 from{transform:translateY(-100px)}
 to{transform:translateY(700px)}
}
.car{
 position:absolute;width:48px;height:78px;
 border-radius:12px;bottom:20px;
 left:calc(50% - 24px);
 background:#00d9ff;
 border:4px solid #fff;
}
.enemy{
 position:absolute;width:48px;height:78px;
 border-radius:12px;background:#ff3030;
 border:4px solid white;top:-90px;
}
.controls{display:flex;justify-content:center;gap:35px;margin:12px}
button{
 background:#087cff;color:white;border:0;
 padding:15px 35px;border-radius:12px;
 font-size:22px;font-weight:bold;
}
#over{
 display:none;position:absolute;inset:0;
 background:#000d;z-index:5;
 align-items:center;justify-content:center;
 flex-direction:column;
}
</style>
</head>
<body>
<h2>🏎️ CAR RACING</h2>
<div id="score">Score: 0</div>

<div id="game">
 <div class="line" style="top:0"></div>
 <div class="line" style="top:180px"></div>
 <div class="line" style="top:360px"></div>
 <div class="car" id="player"></div>
 <div id="over">
  <h1>GAME OVER</h1>
  <h2 id="final"></h2>
  <button onclick="restart()">RESTART</button>
 </div>
</div>

<div class="controls">
 <button onclick="move(-1)">⬅️</button>
 <button onclick="move(1)">➡️</button>
</div>

<script>
const game=document.getElementById("game");
const player=document.getElementById("player");
const scoreBox=document.getElementById("score");
const over=document.getElementById("over");

let lane=1,score=0,playing=true,enemies=[];
const lanes=[25,50,75];

function move(d){
 if(!playing)return;
 lane=Math.max(0,Math.min(2,lane+d));
 player.style.left=`calc(${lanes[lane]}% - 24px)`;
}

document.addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft")move(-1);
 if(e.key==="ArrowRight")move(1);
});

let last=0,spawn=0;
function loop(t){
 if(!playing)return;
 if(t-last>16){
  last=t;
  score++;
  scoreBox.textContent="Score: "+Math.floor(score/10);
  enemies.forEach((e)=>{
   e.y+=4+score/500;
   e.el.style.top=e.y+"px";
   let a=player.getBoundingClientRect();
   let b=e.el.getBoundingClientRect();
   if(a.left<b.right-8&&a.right>b.left+8&&
      a.top<b.bottom-8&&a.bottom>b.top+8)endGame();
  });
  enemies=enemies.filter(e=>{
   if(e.y>game.clientHeight){
    e.el.remove();return false;
   }
   return true;
  });
  spawn+=16;
  if(spawn>850){
   spawn=0;
   let el=document.createElement("div");
   el.className="enemy";
   let l=Math.floor(Math.random()*3);
   el.style.left=`calc(${lanes[l]}% - 24px)`;
   game.appendChild(el);
   enemies.push({el,y:-90});
  }
 }
 if(playing)requestAnimationFrame(loop);
}

function endGame(){
 playing=false;
 over.style.display="flex";
 document.getElementById("final").textContent=
 "Your Score: "+Math.floor(score/10);
}

function restart(){
 enemies.forEach(e=>e.el.remove());
 enemies=[];score=0;lane=1;spawn=0;
 player.style.left="calc(50% - 24px)";
 over.style.display="none";
 playing=true;last=0;
 requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>

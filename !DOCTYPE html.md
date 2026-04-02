#   
<!DOCTYPE html>  
<html>  
<head>  
<meta charset="UTF-8">  
<title>Jud Game Hub Pro</title>  
  
<style>  
body {  
  margin:0;  
  font-family:Arial;  
  color:white;  
  text-align:center;  
  overflow:hidden;  
}  
  
/* Background slideshow */  
body::before {  
  content:"";  
  position:fixed;  
  top:0;  
  left:0;  
  width:100%;  
  height:100%;  
  z-index:-1;  
  background-size:cover;  
  background-position:center;  
  animation:bg 25s infinite;  
  filter:brightness(0.5);  
}  
  
@keyframes bg {  
  0% {background-image:url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee');}  
  25% {background-image:url('https://images.unsplash.com/photo-1519681393784-d120267933ba');}  
  50% {background-image:url('https://images.unsplash.com/photo-1496307042754-b4aa456c4a2d');}  
  75% {background-image:url('https://images.unsplash.com/photo-1470770841072-f978cf4d019e');}  
  100% {background-image:url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee');}  
}  
  
.screen {  
  display:none;  
  padding-top:50px;  
}  
  
#menu { display:block; }  
  
button {  
  padding:15px;  
  margin:10px;  
  font-size:18px;  
  border:none;  
  border-radius:10px;  
  cursor:pointer;  
  background:#22c55e;  
}  
  
canvas {  
  background:black;  
  display:none;  
  margin:auto;  
}  
</style>  
</head>  
  
<body>  
  
<!-- MENU -->  
<div id="menu" class="screen">  
  <h1>🔥 Jud Game Hub Pro 🔥</h1>  
  
  <button onclick="subscribe()">SUBSCRIBE</button>  
  <button onclick="openGames()">PLAY GAMES</button>  
  <button onclick="openChannel()">CHANNEL</button>  
  
  <audio autoplay loop>  
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_4c4b8f2c1d.mp3" type="audio/mpeg">  
  </audio>  
</div>  
  
<!-- GAMES MENU -->  
<div id="games" class="screen">  
  <h2>🎮 Games</h2>  
  
  <button onclick="startGD()">Geometry Dash+</button>  
  <button onclick="reactionGame()">Reaction Test</button>  
  <button onclick="clickGame()">Click Speed</button>  
  <button onclick="memoryGame()">Memory Game</button>  
  <button onclick="rainGame()">Dodge Rain</button>  
  <button onclick="backMenu()">Back Home</button>  
</div>  
  
<!-- CHANNEL -->  
<div id="channel" class="screen">  
  <h2>📺 Channel</h2>  
  
  <iframe width="560" height="315"  
    src="https://www.youtube.com/embed?listType=user_uploads&list=Jud12387">  
  </iframe>  
  
  <br><br>  
  <button onclick="subscribe()">SUBSCRIBE</button>  
  <button onclick="backMenu()">Back Home</button>  
</div>  
  
<canvas id="game" width="600" height="300"></canvas>  
  
<script>  
  
const screens = ["menu","games","channel"];  
  
function show(screen){  
  screens.forEach(s=>{  
    document.getElementById(s).style.display="none";  
  });  
  document.getElementById(screen).style.display="block";  
  canvas.style.display="none";  
}  
  
function backMenu(){ show("menu"); }  
function openGames(){ show("games"); }  
function openChannel(){ show("channel"); }  
  
function subscribe(){  
  window.open("https://www.youtube.com/@Jud12387?sub_confirmation=1");  
}  
  
//////////////////////  
// CANVAS SETUP  
//////////////////////  
let canvas = document.getElementById("game");  
let ctx = canvas.getContext("2d");  
  
//////////////////////  
// GEOMETRY DASH STYLE  
//////////////////////  
let player, obstacles, gravity, speed, running=false;  
  
function startGD(){  
  show("menu");  
  document.getElementById("game").style.display="block";  
  
  player={x:50,y:200,vy:0};  
  obstacles=[];  
  gravity=0.6;  
  speed=5;  
  running=true;  
  
  document.onkeydown=()=>player.vy=-10;  
  
  loopGD();  
}  
  
function loopGD(){  
  if(!running) return;  
  
  ctx.clearRect(0,0,600,300);  
  
  // player  
  player.vy += gravity;  
  player.y += player.vy;  
  
  if(player.y>200){  
    player.y=200;  
    player.vy=0;  
  }  
  
  ctx.fillStyle="lime";  
  ctx.fillRect(player.x,player.y,20,20);  
  
  // obstacles  
  if(Math.random()<0.03){  
    obstacles.push({x:600});  
  }  
  
  obstacles.forEach(o=>{  
    o.x -= speed;  
  
    ctx.fillStyle="red";  
    ctx.fillRect(o.x,200,20,20);  
  
    if(player.x<o.x+20 && player.x+20>o.x && player.y+20>200){  
      running=false;  
      alert("💀 You died");  
      backMenu();  
    }  
  });  
  
  if(running){  
    requestAnimationFrame(loopGD);  
  }  
}  
  
//////////////////////  
// REACTION GAME  
//////////////////////  
function reactionGame(){  
  show("games");  
  document.getElementById("game").style.display="block";  
  
  ctx.fillText("Wait...",250,150);  
  
  setTimeout(()=>{  
    let start=Date.now();  
  
    canvas.onclick=()=>{  
      alert("Reaction: "+(Date.now()-start)+"ms");  
      backMenu();  
    };  
  
    ctx.fillText("CLICK!",260,150);  
  },Math.random()*3000);  
}  
  
//////////////////////  
// CLICK GAME  
//////////////////////  
function clickGame(){  
  show("games");  
  document.getElementById("game").style.display="block";  
  
  let clicks=0;  
  let time=5;  
  
  canvas.onclick=()=>clicks++;  
  
  let i=setInterval(()=>{  
    time--;  
    if(time<=0){  
      clearInterval(i);  
      alert("Clicks: "+clicks);  
      backMenu();  
    }  
  },1000);  
}  
  
//////////////////////  
// MEMORY GAME  
//////////////////////  
function memoryGame(){  
  show("games");  
  document.getElementById("game").style.display="block";  
  
  let seq=[];  
  
  function next(){  
    seq.push(Math.floor(Math.random()*4));  
    let input=prompt("Pattern: "+seq.join(","));  
  
    if(input==seq.join(",")){  
      next();  
    } else {  
      alert("Wrong!");  
      backMenu();  
    }  
  }  
  
  next();  
}  
  
//////////////////////  
// RAIN GAME  
//////////////////////  
function rainGame(){  
  show("games");  
  document.getElementById("game").style.display="block";  
  
  let p={x:300,y:250};  
  let drops=[];  
  
  document.onmousemove=(e)=>p.x=e.clientX;  
  
  function loop(){  
    if(canvas.style.display==="none") return;  
  
    ctx.clearRect(0,0,600,300);  
  
    if(Math.random()<0.1){  
      drops.push({x:Math.random()*600,y:0});  
    }  
  
    ctx.fillStyle="cyan";  
    ctx.fillRect(p.x,p.y,30,30);  
  
    drops.forEach(d=>{  
      d.y+=5;  
      ctx.fillStyle="blue";  
      ctx.fillRect(d.x,d.y,5,10);  
  
      if(d.y>250 && Math.abs(d.x-p.x)<30){  
        alert("Hit!");  
        backMenu();  
      }  
    });  
  
    requestAnimationFrame(loop);  
  }  
  
  loop();  
}  
  
</script>  
  
</body>  
</html>  

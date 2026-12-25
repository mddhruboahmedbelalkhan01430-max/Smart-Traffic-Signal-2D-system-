HTML

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Smart Traffic City 3D</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101827;color:white;
 font-family:Arial;text-align:center;
}
h2{color:#ffd43b;font-size:21px}
#panel{
 display:flex;justify-content:space-around;
 flex-wrap:wrap;gap:8px;padding:10px;
 background:#24344b;
}
.stat{font-weight:bold;font-size:14px}
canvas{
 width:100%;max-width:950px;
 background:#82b76d;display:block;
 margin:auto;border:3px solid #718096;
 touch-action:manipulation;
}
.controls{
 display:grid;grid-template-columns:1fr 1fr;
 gap:8px;padding:10px;
 max-width:950px;margin:auto;
}
button{
 padding:13px 5px;border:0;border-radius:9px;
 background:#2563eb;color:white;
 font-weight:bold;font-size:14px;
}
button:active{transform:scale(.97)}
.green{background:#159447}
.red{background:#c83b3b}
.yellow{background:#d99a16;color:black}
#message{padding:8px;color:#ffda58}
</style>
</head>
<body>

<h2>🚦 SMART TRAFFIC CITY</h2>
<div id="panel">
 <div class="stat">SCORE: <span id="score">0</span></div>
 <div class="stat">LIVES: <span id="lives">3</span></div>
 <div class="stat">LEVEL: <span id="level">1</span></div>
 <div class="stat">PASSED: <span id="passed">0</span></div>
</div>

<canvas id="game" width="900" height="650"></canvas>

<div class="controls">
<button class="green" onclick="signal('NS')">
🟢 NORTH-SOUTH
</button>
<button class="red" onclick="signal('EW')">
🔴 EAST-WEST
</button>
<button class="yellow" onclick="startGame()">▶ START / RESUME</button>
<button onclick="pauseGame()">Ⅱ PAUSE</button>
<button onclick="autoMode()">AUTO SIGNAL</button>
<button onclick="restart()">↻ RESTART</button>
</div>

<div id="message">Press START to play!</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

const W=900,H=650;
const roadsX=[180,450,720];
const roadsY=[160,325,490];

let cars=[];
let people=[];
let score=0,lives=3,passed=0,level=1;
let light="NS";
let running=false,paused=false,automatic=false;
let last=0,spawnTimer=0,autoTimer=0;
let animation;

const vehicles=[
 {icon:"🚗",speed:2,points:10},
 {icon:"🚌",speed:1.3,points:20},
 {icon:"🚚",speed:1.2,points:20},
 {icon:"🏍️",speed:2.7,points:10},
 {icon:"🛺",speed:1.8,points:12},
 {icon:"🚙",speed:2,points:12},
 {icon:"🚐",speed:1.7,points:15},
 {icon:"🚑",speed:2.3,points:40},
 {icon:"🛻",speed:1.7,points:15},
 {icon:"🚛",speed:1.1,points:22}
];

// 3D-style polygon
function polygon(points,color){
 ctx.beginPath();
 ctx.moveTo(points[0][0],points[0][1]);
 points.slice(1).forEach(p=>ctx.lineTo(p[0],p[1]));
 ctx.closePath();
 ctx.fillStyle=color;
 ctx.fill();
}

function building(x,y,w,h,color){
 // building shadow
 polygon([
 [x,y+h],[x+18,y+h+12],
 [x+w+18,y+12],[x+w,0+y]
 ],"#415348");

 // side wall
 polygon([
 [x+w,y],[x+w+18,y-12],
 [x+w+18,y+h-12],[x+w,y+h]
 ],"#778899");

 // front wall
 ctx.fillStyle=color;
 ctx.fillRect(x,y,w,h);

 // roof
 polygon([
 [x,y],[x+18,y-12],
 [x+w+18,y-12],[x+w,y]
 ],"#e5d3ad");

 // windows
 for(let a=x+15;a<x+w-10;a+=32){
  for(let b=y+18;b<y+h-8;b+=30){
   ctx.fillStyle="#b9e7ff";
   ctx.fillRect(a,b,15,12);
  }
 }
 ctx.fillStyle="#27394c";
 ctx.font="bold 11px Arial";
 ctx.textAlign="center";
 ctx.fillText("CITY BUILDING",x+w/2,y+h-5);
}

function drawCity(){

 // Grass
 ctx.fillStyle="#78ad70";
 ctx.fillRect(0,0,W,H);

 // Buildings and parking
 building(15,20,115,90,"#d6a76d");
 building(280,20,110,95,"#b4c8d8");
 building(555,20,110,95,"#c9b5a0");
 building(785,20,100,95,"#c5a4c9");

 building(15,220,115,80,"#b4c8d8");
 building(280,220,110,80,"#d8bd8e");
 building(555,220,110,80,"#b5c7a1");
 building(785,220,100,80,"#d2a88b");

 building(15,530,115,80,"#d3b38e");
 building(280,530,110,80,"#a9bdcc");
 building(555,530,110,80,"#c7a9bb");
 building(785,530,100,80,"#d5c69d");

 // Parking lots
 ctx.fillStyle="#596574";
 ctx.fillRect(145,65,30,70);
 ctx.fillRect(415,65,30,70);
 ctx.fillRect(685,65,30,70);

 ctx.fillStyle="white";
 ctx.font="12px Arial";
 ctx.fillText("P",160,105);
 ctx.fillText("P",430,105);
 ctx.fillText("P",700,105);

 // Roads
 ctx.fillStyle="#343d48";
 roadsX.forEach(x=>ctx.fillRect(x-43,0,86,H));
 roadsY.forEach(y=>ctx.fillRect(0,y-43,W,86));

 // Sidewalks
 ctx.fillStyle="#d1d5db";
 roadsX.forEach(x=>{
  ctx.fillRect(x-51,0,8,H);
  ctx.fillRect(x+43,0,8,H);
 });
 roadsY.forEach(y=>{
  ctx.fillRect(0,y-51,W,8);
  ctx.fillRect(0,y+43,W,8);
 });

 // Road lane markings
 ctx.strokeStyle="#f5e7bd";
 ctx.lineWidth=2;
 ctx.setLineDash([15,13]);

 roadsX.forEach(x=>{
  ctx.beginPath();
  ctx.moveTo(x-20,0);ctx.lineTo(x-20,H);
  ctx.moveTo(x+20,0);ctx.lineTo(x+20,H);
  ctx.stroke();
 });

 roadsY.forEach(y=>{
  ctx.beginPath();
  ctx.moveTo(0,y-20);ctx.lineTo(W,y-20);
  ctx.moveTo(0,y+20);ctx.lineTo(W,y+20);
  ctx.stroke();
 });
 ctx.setLineDash([]);

 // Zebra crossing
 roadsX.forEach(x=>roadsY.forEach(y=>{
  ctx.fillStyle="white";
  for(let i=0;i<6;i++){
   ctx.fillRect(x-38+i*13,y-55,8,12);
   ctx.fillRect(x-38+i*13,y+43,8,12);
  }
 }));

 // Traffic signal lights
 roadsX.forEach(x=>roadsY.forEach(y=>{
  ctx.fillStyle="#17212c";
  ctx.fillRect(x+43,y-42,15,40);

  ctx.fillStyle=light==="NS"?"#22c55e":"#e53935";
  ctx.beginPath();ctx.arc(x+50,y-32,5,0,7);ctx.fill();

  ctx.fillStyle=light==="EW"?"#22c55e":"#e53935";
  ctx.beginPath();ctx.arc(x+50,y-12,5,0,7);ctx.fill();
 }));

 // Foot over bridge
 ctx.fillStyle="#66788a";
 ctx.fillRect(300,310,300,13);

 ctx.fillStyle="#e6edf4";
 ctx.fillRect(300,305,300,5);
 ctx.fillRect(300,323,300,5);

 ctx.fillStyle="#f5d66d";
 for(let x=305;x<600;x+=25){
  ctx.fillRect(x,306,3,20);
 }

 ctx.fillStyle="#172b42";
 ctx.font="bold 12px Arial";
 ctx.fillText("FOOT OVER BRIDGE",450,300);

 // Bridge stairs
 ctx.fillStyle="#aebbc7";
 ctx.fillRect(285,300,25,35);
 ctx.fillRect(590,300,25,35);
}

// Vehicle generation
function spawnCar(){
 let vertical=Math.random()<.5;
 let dir=Math.random()<.5?-1:1;
 let lane=(vertical?roadsX:roadsY)[
  Math.floor(Math.random()*3)
 ];

 let type=vehicles[
  Math.floor(Math.random()*vehicles.length)
 ];

 let car={
  vertical,dir,lane,
  icon:type.icon,
  speed:type.speed,
  points:type.points,
  x:0,y:0,done:false
 };

 if(vertical){
  car.x=lane+(dir===1? -18:18);
  car.y=dir===1?-30:H+30;
 }else{
  car.x=dir===1?-30:W+30;
  car.y=lane+(dir===1?18:-18);
 }

 cars.push(car);
}

// Pedestrian generation
function spawnPerson(){
 let y=roadsY[Math.floor(Math.random()*3)];
 people.push({
  x:Math.random()<.5?0:W,
  y:y+(Math.random()<.5?-58:58),
  dir:Math.random()<.5?1:-1
 });
}

// Vehicle rendering
function drawCars(){
 cars.forEach(car=>{
  ctx.save();
  ctx.translate(car.x,car.y);
  if(car.vertical)ctx.rotate(Math.PI/2);
  ctx.font="25px Arial";
  ctx.textAlign="center";
  ctx.textBaseline="middle";
  ctx.fillText(car.icon,0,0);
  ctx.restore();
 });
}

// Pedestrian rendering
function drawPeople(){
 people.forEach(p=>{
  ctx.font="19px Arial";
  ctx.fillText("🚶",p.x,p.y);
 });
}

// Traffic control
function signal(s){
 if(!running||paused)return;
 light=s;
 document.getElementById("message").innerText=
  "GREEN SIGNAL: "+s;
}

function updateUI(){
 document.getElementById("score").innerText=score;
 document.getElementById("lives").innerText=lives;
 document.getElementById("level").innerText=level;
 document.getElementById("passed").innerText=passed;
}

// Main game loop
function update(time){
 if(!running||paused)return;

 let dt=Math.min((time-last)/16.67||1,2);
 last=time;

 if(time-spawnTimer>1100){
  spawnCar();
  spawnTimer=time;
 }

 if(Math.random()<.012)spawnPerson();

 if(automatic && time-autoTimer>4000){
  light=light==="NS"?"EW":"NS";
  autoTimer=time;
 }

 cars.forEach(car=>{
  let allowed=car.vertical?
   light==="NS":light==="EW";

  let position=car.vertical?car.y:car.x;
  let crossings=car.vertical?roadsY:roadsX;

  let near=crossings.some(v=>
   Math.abs(position-v)<65
  );

  if(allowed||!near){
   if(car.vertical)car.y+=car.dir*car.speed*dt;
   else car.x+=car.dir*car.speed*dt;
  }

  if(car.x<-50||car.x>W+50||
     car.y<-50||car.y>H+50){
   car.done=true;
   passed++;
   score+=car.points;
   level=1+Math.floor(score/200);
  }
 });

 cars=cars.filter(c=>!c.done);

 people.forEach(p=>{
  p.x+=p.dir*.6*dt;
 });

 people=people.filter(p=>p.x>-20&&p.x<W+20);

 updateUI();
 draw();

 animation=requestAnimationFrame(update);
}

function draw(){
 drawCity();
 drawCars();
 drawPeople();
}

function startGame(){
 if(lives<=0)restart();

 if(running&&!paused)return;

 running=true;
 paused=false;
 last=performance.now();
 spawnTimer=last;
 autoTimer=last;

 cancelAnimationFrame(animation);
 animation=requestAnimationFrame(update);

 document.getElementById("message").innerText=
 "GAME STARTED!";
}

function pauseGame(){
 if(!running)return;
 paused=!paused;

 if(paused){
  cancelAnimationFrame(animation);
  document.getElementById("message").innerText="PAUSED";
 }else{
  last=performance.now();
  animation=requestAnimationFrame(update);
  document.getElementById("message").innerText="GAME RESUMED";
 }
}

function autoMode(){
 automatic=!automatic;
 document.getElementById("message").innerText=
 "AUTO SIGNAL: "+(automatic?"ON":"OFF");
}

function restart(){
 cancelAnimationFrame(animation);
 cars=[];
 people=[];
 score=0;
 lives=3;
 passed=0;
 level=1;
 light="NS";
 running=false;
 paused=false;
 automatic=false;
 updateUI();
 draw();

 document.getElementById("message").innerText=
 "NEW GAME READY!";
}

draw();
updateUI();
</script>
</body>
</html>

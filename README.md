# Elevator-Physics-Quest.
What you can do:  Pick a scenario: at rest, constant speed, speeding up or down, or free fall (cable snap) Adjust the person's mass and the elevator's acceleration with sliders Turn on a free-body diagram to see the forces acting on the person
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Elevator Physics Quest</title>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
<style>
:root{--cream:#FFDFB9;--orange:#FF9A5C;--rose:#C27F78;--mauve:#7B5169;--plum:#2A1721;--lav:#C9A0DC;--panel:#3A2030;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:inherit}
html,body{margin:0;background:var(--plum);color:var(--cream);font-family:'VT323',monospace;font-size:20px}
body{background:linear-gradient(180deg,#2A1721 0%,#3a2030 60%,#7B5169 130%) fixed}
.ps{font-family:'Press Start 2P',monospace}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px 12px}
h1{margin:0;font:14px/1.4 'Press Start 2P',monospace;color:var(--orange)}
button,.btn{font-family:'Press Start 2P',monospace;font-size:8px;line-height:1.5;color:var(--cream);background:var(--mauve);border:3px solid var(--cream);box-shadow:3px 3px 0 var(--plum);padding:8px 6px;min-height:44px;cursor:pointer;touch-action:manipulation}
button:hover{background:var(--rose)}
button:focus-visible,input:focus-visible{outline:3px solid var(--orange);outline-offset:2px}
button.on{background:var(--orange);color:var(--plum)}
.app{display:grid;grid-template-columns:minmax(260px,430px) 1fr;gap:14px;padding:0 12px 16px;align-items:start}
.panel{background:var(--panel);border:4px solid var(--cream);box-shadow:5px 5px 0 var(--mauve);padding:10px;margin-bottom:14px}
.panel h2{margin:0 0 8px;font:10px/1.4 'Press Start 2P',monospace;color:var(--orange)}
canvas{display:block;width:100%;height:auto;max-height:calc(100vh - 90px);object-fit:contain;image-rendering:pixelated;image-rendering:crisp-edges;background:var(--plum)}
.hud{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.cell{background:var(--plum);border:3px solid var(--mauve);padding:6px 8px}
.cell small{display:block;font:7px/1.5 'Press Start 2P',monospace;color:var(--rose)}
.cell b{font-size:30px;font-weight:400;color:var(--cream)}
.cell i{font-style:normal;font-size:18px;color:var(--rose)}
.badge{display:inline-block;font:7px/1 'Press Start 2P',monospace;background:var(--cream);color:var(--plum);padding:3px 4px;margin-left:4px;vertical-align:middle}
.wide{grid-column:1/-1}
#fn{color:var(--cream)}
.predict{border:4px solid var(--orange);background:var(--plum);padding:10px;margin-bottom:14px;box-shadow:5px 5px 0 var(--mauve)}
.predict h2{margin:0 0 8px;font:10px/1.4 'Press Start 2P',monospace;color:var(--orange)}
.predict p{margin:5px 0;font-size:24px;line-height:1.1}
.predict .big{font-size:30px;line-height:1.05}
.badge.chg{background:var(--orange)}
.scalebox{margin-top:8px;background:var(--plum);border:3px solid var(--cream);padding:8px}
.scalebox small{display:block;font:7px/1.5 'Press Start 2P',monospace;color:var(--rose);text-align:center}
.scalebox .num{font-size:52px;line-height:1;text-align:center;margin:4px 0}
.scalebox .kg{text-align:center;font-size:22px;color:var(--rose);margin-bottom:6px}
.bar{display:grid;grid-template-columns:92px 1fr;align-items:center;gap:6px;margin:4px 0;font:7px/1.4 'Press Start 2P',monospace}
.track{height:16px;background:var(--mauve);border:2px solid var(--cream)}
.fill{height:100%;transition:width .15s steps(4)}
.presets{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.row{display:flex;align-items:center;gap:8px;margin:8px 0;flex-wrap:wrap}
.row label{flex:1 1 100%;font-size:20px}
input[type=range]{flex:1;min-width:140px;height:32px;accent-color:var(--orange)}
.tog{display:flex;align-items:center;gap:10px;margin:8px 0;font-size:21px;min-height:44px}
.tog input{width:26px;height:26px;accent-color:var(--orange)}
.callout{border:3px dashed var(--orange);padding:8px;font-size:20px;line-height:1.15;background:var(--plum)}
.callout p{margin:0 0 6px}
@media (max-width:800px){
 .app{grid-template-columns:1fr}
 canvas{max-height:70vh}
 h1{font-size:10px}
}
@media (prefers-reduced-motion:reduce){*{scroll-behavior:auto}}
</style>
</head>
<body>
<header>
 <h1>ELEVATOR PHYSICS QUEST</h1>
 <button id="fs" type="button" aria-label="Toggle full screen">FULL SCREEN</button>
</header>
<main class="app">
 <section class="panel" style="padding:6px"><canvas id="cv" width="220" height="280" aria-label="Pixel-art elevator with a person standing on a scale"></canvas>
 <div class="scalebox"><small>THE SCALE SAYS</small><div class="num" id="sn">588 N</div><div class="kg" id="skg">60.0 kg</div>
  <div class="bar"><span>TRUE WEIGHT</span><div class="track"><div class="fill" id="bt" style="background:var(--cream)"></div></div></div>
  <div class="bar"><span>SCALE READS</span><div class="track"><div class="fill" id="bs"></div></div></div>
 </div></section>
 <section>
  <div class="predict"><h2>WHAT WILL HAPPEN</h2><p id="p1"></p><p id="p2"></p><p id="p3" class="big"></p><p id="p4"></p></div>
  <div class="panel">
   <h2>MASS VS. WEIGHT</h2>
   <div class="hud">
    <div class="cell"><small>MASS (m)<span class="badge">NEVER CHANGES</span></small><b id="rm">60</b> <i>kg</i></div>
    <div class="cell"><small>TRUE WEIGHT Fg = mg<span class="badge">NEVER CHANGES</span></small><b id="rg">588</b> <i>N</i></div>
    <div class="cell wide"><small>APPARENT WEIGHT (SCALE) FN = m(g + a)<span class="badge chg">CHANGES!</span></small><b id="fn">588</b> <i>N</i> &nbsp; <i id="fnkg">= 60.0 kg on the scale</i></div>
    <div class="cell"><small>VELOCITY (v)</small><b id="rv">0.0</b> <i>m/s</i></div>
    <div class="cell"><small>ACCELERATION (a)</small><b id="ra">0.0</b> <i>m/s²</i></div>
   </div>
  </div>
  <div class="panel">
   <h2>SCENARIOS</h2>
   <div class="presets" id="presets"></div>
  </div>
  <div class="panel">
   <h2>CONTROLS</h2>
   <div class="row"><label for="sm">Person’s mass: <span id="vm">60</span> kg</label><input id="sm" type="range" min="30" max="120" step="1" value="60"></div>
   <div class="row"><label for="sa">Elevator acceleration: <span id="va">0.0</span> m/s²</label><input id="sa" type="range" min="-9.8" max="5" step="0.1" value="0"><button id="rz" type="button">RESET a TO 0</button></div>
   <label class="tog"><input type="checkbox" id="t1"> Free-body diagram (forces on the person)</label>
   <label class="tog"><input type="checkbox" id="t2"> Action–reaction pair inspector</label>
  </div>
  <div class="callout" id="co">
   <p><b>Why Fg and FN are NOT an action–reaction pair:</b> both act on the same object (the person), they come from different interactions (Earth’s gravity vs. the scale), and they differ in size whenever a ≠ 0.</p>
   <p><b>The real pair:</b> your feet push DOWN on the scale, and the scale pushes UP on your feet. Different objects, always equal and opposite.</p>
  </div>
 </section>
</main>
<script>
(function(){
var G=9.8,C={cream:'#FFDFB9',orange:'#FF9A5C',rose:'#C27F78',mauve:'#7B5169',plum:'#2A1721',lav:'#C9A0DC',wall:'#5A3346'};
var cv=document.getElementById('cv'),x=cv.getContext('2d');x.imageSmoothingEnabled=false;
var P=[
 {n:'AT REST',a:0,v:0},
 {n:'CONSTANT SPEED, GOING UP',a:0,v:3},
 {n:'SPEEDING UP, GOING UP',a:2,v:0},
 {n:'SPEEDING UP, GOING DOWN',a:-2,v:0},
 {n:'FREE FALL: CABLE SNAP!',a:-9.8,v:0}
];
var s={m:60,a:0,v:0,y:0,pre:P[0],t:0,fbd:false,ar:false};
var $=function(i){return document.getElementById(i)};
var pb=$('presets');
P.forEach(function(p,i){var b=document.createElement('button');b.type='button';b.textContent=p.n;b.onclick=function(){setPre(i)};pb.appendChild(b)});
function setPre(i){var p=P[i];s.pre=p;s.a=p.a;s.v=p.v;$('sa').value=p.a;mark()}
function mark(){[].forEach.call(pb.children,function(b,i){b.classList.toggle('on',P[i]===s.pre)});$('va').textContent=s.a.toFixed(1)}
$('sm').oninput=function(){s.m=+this.value;$('vm').textContent=s.m};
$('sa').oninput=function(){s.a=+this.value;s.pre=null;s.v=0;mark()};
$('rz').onclick=function(){s.a=0;s.v=0;s.pre=P[0];$('sa').value=0;mark()};
$('t1').onchange=function(){s.fbd=this.checked};
$('t2').onchange=function(){s.ar=this.checked};
$('fs').onclick=function(){var d=document,e=d.documentElement;try{
 if(d.fullscreenElement||d.webkitFullscreenElement){(d.exitFullscreen||d.webkitExitFullscreen).call(d)}
 else{(e.requestFullscreen||e.webkitRequestFullscreen).call(e)}}catch(err){}};
mark();

function step(dt){
 s.t+=dt;s.v+=s.a*dt;s.y+=s.v*dt;
 var lim=Math.abs(s.a)>5?30:12,p=s.pre;
 if(p&&p.v!==0&&p.a!==0&&s.v*p.v<=0){s.v=p.v}
 else if(Math.abs(s.v)>lim){s.v=p?p.v:0}
}
function R(px,py,w,h,c){x.fillStyle=c;x.fillRect(Math.round(px),Math.round(py),w,h)}
function arrow(px,y0,len,dir,c){
 len=Math.round(len);if(len<6)return;
 var y1=y0+dir*len;
 R(px-2,Math.min(y0,y1-dir*4)-1,5,len-3,C.plum);
 R(px-1,Math.min(y0,y1-dir*4),3,len-4,c);
 for(var i=0;i<6;i++){var yy=dir>0?y1-1-i:y1+i;R(px-i-1,yy,2*i+3,1,C.plum);R(px-i,yy,2*i+1,1,c)}
}
function txt(t,px,py,c,al){x.font='6px "Press Start 2P",monospace';x.textAlign=al||'left';x.fillStyle=c;x.fillText(t,Math.round(px),Math.round(py))}
function led(t,px,py,c){x.font='16px "VT323",monospace';x.textAlign='center';x.fillStyle=c;x.fillText(t,Math.round(px),Math.round(py))}

function draw(){
 var m=s.m,a=s.a,v=s.v,Fg=m*G,FN=Math.max(0,m*(G+a)),ratio=FN/Fg;
 var col=a>0.05?C.orange:(a<-0.05?C.lav:C.cream);
 var heavy=a>0.3,light=a<-0.3,weightless=a<=-9.7;
 x.clearRect(0,0,220,280);R(0,0,220,280,C.plum);
 var off=(((s.y*8)%24)+24)%24;
 for(var i=-1;i<13;i++){var ty=i*24+off;R(6,ty,6,3,C.mauve);R(168,ty,6,3,C.mauve)}
 R(12,0,6,280,C.mauve);R(162,0,6,280,C.mauve);
 // cabin
 R(20,20,140,230,C.wall);R(20,20,140,50,'#6e4153');R(20,20,140,22,'#8a5160');
 R(70,20,40,5,C.cream);R(60,25,60,3,C.orange);
 R(20,222,140,28,C.rose);R(20,222,140,3,C.cream);
 R(17,17,146,3,C.cream);R(17,250,146,3,C.cream);R(17,17,3,236,C.cream);R(160,17,3,236,C.cream);
 // floor counter
 var fl=1+((Math.floor(s.y/3)%20)+20)%20;
 R(62,32,56,14,C.plum);R(62,32,56,2,col);
 txt('FLOOR '+(fl<10?'0':'')+fl,90,43,col,'center');
 // scale
 var cx=78,h=16-Math.round(Math.min(ratio,2)*4),sTop=222-h;
 R(cx-24,sTop,48,h,C.mauve);R(cx-24,sTop,48,3,C.cream);R(cx-24,222-2,48,2,C.plum);
 R(cx-22,226,44,18,C.plum);R(cx-22,226,44,2,col);
 led(Math.round(FN)+'N',cx,240,col);
 // person pose
 var gap=(s.ar?14:0)+(weightless?8+Math.round(Math.sin(s.t*3)*2):0);
 var fy=sTop-gap;
 var sq=heavy?Math.min(6,Math.round(a*1.5+1)):0;
 var lh=18-sq,ty=fy-lh-18;
 R(cx-9,fy-lh,6,lh,C.plum);R(cx+3,fy-lh,6,lh,C.plum);
 if(sq){R(cx-11,fy-lh,3,lh,C.plum);R(cx+8,fy-lh,3,lh,C.plum)}
 R(cx-11,fy-3,8,3,C.cream);R(cx+3,fy-3,8,3,C.cream);
 R(cx-9,ty,18,18,C.orange);R(cx-9,ty+15,18,3,C.rose);
 var up=light,ay=up?ty-8:ty+(heavy?5:2);
 R(cx-14,ay,4,up?12:14,C.orange);R(cx+10,ay,4,up?12:14,C.orange);
 R(cx-14,ay+(up?-3:(heavy?14:13)),4,3,C.cream);R(cx+10,ay+(up?-3:(heavy?14:13)),4,3,C.cream);
 R(cx-7,ty-14,14,14,C.cream);
 if(light){R(cx-8,ty-22,3,9,C.plum);R(cx-2,ty-25,3,12,C.plum);R(cx+4,ty-22,3,9,C.plum);R(cx-8,ty-16,16,3,C.plum)}
 else{R(cx-8,ty-17,16,5,C.plum);R(cx-8,ty-14,3,5,C.plum)}
 if(light){R(cx-5,ty-10,3,4,C.plum);R(cx+2,ty-10,3,4,C.plum);R(cx-2,ty-4,4,3,C.plum)}
 else if(heavy){R(cx-5,ty-8,3,1,C.plum);R(cx+2,ty-8,3,1,C.plum);R(cx-3,ty-4,6,1,C.plum);R(cx-4,ty-3,1,1,C.plum);R(cx+3,ty-3,1,1,C.plum)}
 else{R(cx-5,ty-9,2,3,C.plum);R(cx+3,ty-9,2,3,C.plum);R(cx-3,ty-3,6,1,C.plum)}
 if(heavy){for(var k=0;k<3;k++){var sy=ty-12+((s.t*14+k*6)%12);R(cx+9+k*2,sy,2,3,'#FFFFFF');R(cx-12-k*2,sy+3,2,3,'#FFFFFF')}}
 // arrows
 var K=0.045,cap=80,Lg=Math.min(Fg*K,cap),Ln=Math.min(FN*K,cap);
 if(s.fbd){
  arrow(cx-26,ty+9,Lg,1,C.cream);txt('Fg',cx-26,ty+6,C.cream,'center');
  arrow(cx-34,fy,Ln,-1,col);txt('FN',cx-34,fy+8,col,'center');
 }
 if(s.ar){
  var L=Math.min(FN*K,55);
  arrow(cx+30,fy,L,-1,col);arrow(cx+30,sTop,L,1,col);
  txt('REACTION',cx+36,fy-Math.max(L,6)/2,col);txt('(ON PERSON)',cx+36,fy-Math.max(L,6)/2+8,col);
  txt('ACTION',cx+36,sTop+Math.max(L,6)/2,col);txt('(ON SCALE)',cx+36,sTop+Math.max(L,6)/2+8,col);
 }
 // v & a arrows outside shaft
 txt('v',186,30,C.cream,'center');txt('a',206,30,col,'center');
 R(176,138,20,1,C.mauve);R(196,138,20,1,C.mauve);
 var vl=Math.min(Math.abs(v)*5,60),al=Math.min(Math.abs(a)*8,60);
 if(Math.abs(v)>0.05)arrow(186,138,vl,v>0?-1:1,C.cream);
 if(Math.abs(a)>0.05)arrow(206,138,al,a>0?-1:1,col);
 txt(v.toFixed(1),186,272,C.cream,'center');txt(a.toFixed(1),206,272,col,'center');
 // HUD
 $('rm').textContent=m;$('rg').textContent=Fg.toFixed(0);
 $('fn').textContent=FN.toFixed(1);$('fn').style.color=col;
 $('fnkg').textContent='= '+(FN/G).toFixed(1)+' kg on the scale';
 $('rv').textContent=v.toFixed(1);$('ra').textContent=a.toFixed(1);$('ra').style.color=col;
 var mo=Math.abs(v)<0.05?'The elevator is at rest':(v>0?'The elevator is moving up':'The elevator is moving down');
 $('p1').textContent='MASS: '+m+' kg. It stays the same, always.';
 $('p2').textContent='TRUE WEIGHT: '+Fg.toFixed(0)+' N. It stays the same, always.';
 $('p3').textContent='THE SCALE READS '+FN.toFixed(0)+' N: '+(weightless?'ZERO! You are weightless.':a>0.05?'MORE than your true weight. You feel HEAVIER.':a<-0.05?'LESS than your true weight. You feel LIGHTER.':'EQUAL to your true weight. You feel NORMAL.');
 $('p3').style.color=col;
 $('p4').textContent=mo+(a>0.05?' and accelerating upward':a<-0.05?' and accelerating downward':' with zero acceleration (speed alone changes nothing)')+'. FN = m(g + a) = '+m+' × ('+G+(a<0?' − ':' + ')+Math.abs(a).toFixed(1)+') = '+FN.toFixed(0)+' N';
 $('sn').textContent=FN.toFixed(0)+' N';$('sn').style.color=col;
 $('skg').textContent='= '+(FN/G).toFixed(1)+' kg (your mass is still '+m+' kg)';
 $('bt').style.width=Math.min(100,Fg/(Fg*2)*100)+'%';
 $('bs').style.width=Math.min(100,FN/(Fg*2)*100)+'%';$('bs').style.background=col;
}
var last=performance.now();
function loop(n){var dt=Math.min(0.05,(n-last)/1000);last=n;step(dt);draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
})();
</script>
</body>
</html>

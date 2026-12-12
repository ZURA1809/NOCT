# NOCT
<!DOCTYPE html>
<html lang="hr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TAJNO MJESTO - ULTRA</title>
<style>
body{margin:0;background:#0b1026;font-family:Arial;overflow:hidden;color:#fff}
canvas{display:block;width:100vw;height:100vh}
#top{position:fixed;top:8px;left:8px;right:8px;display:flex;justify-content:space-between;font-weight:bold;z-index:10;text-shadow:1px 1px 2px #000}
#box{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);background:rgba(0,0,0,.85);padding:18px;border-radius:16px;text-align:center;z-index:20;width:92%;max-width:380px}
button{padding:10px 16px;border:0;border-radius:10px;background:#ffcc00;font-weight:bold;margin:4px;font-size:15px}
.skin{padding:8px 10px;border:2px solid #555;border-radius:10px;background:#222;color:#fff}
.skin.on{border-color:#ffcc00;background:#444}
#popup{position:fixed;top:35%;left:50%;transform:translate(-50%,-50%);font-size:32px;font-weight:bold;color:#ffe600;text-shadow:2px 2px 5px #000;z-index:30;display:none}
#mission{position:fixed;bottom:8px;left:8px;background:rgba(0,0,0,.6);padding:8px 10px;border-radius:10px;font-size:12px;z-index:10}
</style>
</head>
<body>
<div id="top"><div>🪙 <span id="coins">0</span> | 🔑 <span id="keys">0/3</span></div><div><span id="m">0</span>m | 🏆 <span id="best">0</span></div></div>
<div id="mission">🎯 MISIJE:<br><span id="mis1">⬜ Skupi 3 ključa</span><br><span id="mis2">⬜ Preživi 100m</span><br><span id="mis3">⬜ Skoči 10x</span></div>
<div id="popup">+50 🪙</div>
<div id="box">
<div id="title" style="font-size:24px;font-weight:bold">TAJNO MJESTO 🌃</div>
<div id="daily" style="background:#2a1a5e;padding:10px;border-radius:10px;margin:10px 0">🎁 DNEVNA NAGRADA<br><span id="dailyTxt">Provjera...</span><br><button id="dailyBtn" onclick="claimDaily()">UZMI NAGRADU</button></div>
<div>🎁 START BONUS: <span id="bonusTxt">Nisi uzeo</span><br><button onclick="claimBonus()">UZMI 100 COINA + SPIN</button></div>
<div style="margin-top:10px">👕 TVOJ LIK:<br>
<button class="skin on" id="s0" onclick="setSkin(0,'#1e90ff')">🔵 Plavi - FREE</button>
<button class="skin" id="s1" onclick="setSkin(1,'#ff3b3b')">🔥 Vatreni - 200🪙</button>
<button class="skin" id="s2" onclick="setSkin(2,'#ffd700')">👑 Zlatni - 500🪙</button>
</div>
<div style="margin-top:10px;font-size:13px">🏆 TOP 5:<br><span id="board">Nitko još...</span></div>
<br><button style="font-size:20px;padding:14px 28px" onclick="start()">▶ IGRAJ</button>
<div style="font-size:12px;margin-top:8px">SPACE / TAP / KLIK = SKOK</div>
</div>
<canvas id="c"></canvas>
<script>
var cv=document.getElementById('c'),ctx=cv.getContext('2d');
var W,H,player={x:80,y:200,vy:0,w:34,h:52,onGround:false},roofs=[],score=0,keysGot=0,speed=4,gameOn=false,frame=0,jumps=0;
var coins=parseInt(localStorage.getItem('tm_coins')||'0');
var best=parseInt(localStorage.getItem('tm_best')||'0');
var skinColor=localStorage.getItem('tm_skin')||'#1e90ff';
var skinId=parseInt(localStorage.getItem('tm_skinId')||'0');
var bonusTaken=localStorage.getItem('tm_bonus')==='1';
var today=new Date().toDateString();
var lastDaily=localStorage.getItem('tm_daily')||'';
function resize(){W=cv.width=window.innerWidth;H=cv.height=window.innerHeight;}
window.addEventListener('resize',resize);resize();
function save(){localStorage.setItem('tm_coins',coins);localStorage.setItem('tm_best',best);}
function updHUD(){document.getElementById('coins').textContent=coins;document.getElementById('keys').textContent=keysGot+'/3';document.getElementById('m').textContent=Math.floor(score);document.getElementById('best').textContent=best;}
function beep(f){try{var a=new (window.AudioContext||window.webkitAudioContext)();var o=a.createOscillator();var g=a.createGain();o.connect(g);g.connect(a.destination);o.frequency.value=f;o.start();g.gain.exponentialRampToValueAtTime(0.001,a.currentTime+0.25);}catch(e){}}
function showPop(t){var p=document.getElementById('popup');p.textContent=t;p.style.display='block';setTimeout(function(){p.style.display='none'},800);}
function claimBonus(){if(bonusTaken){alert('Već si uzeo bonus!');return;}bonusTaken=true;localStorage.setItem('tm_bonus','1');var win=Math.floor(Math.random()*3);var get=[100,150,250][win];coins+=get;save();updHUD();document.getElementById('bonusTxt').textContent='Uzeo si '+get+' coina!';beep(880);showPop('+'+get+' 🪙');}
function claimDaily(){if(lastDaily===today){alert('Već si uzeo današnju! Dođi sutra za veću!');return;}localStorage.setItem('tm_daily',today);lastDaily=today;coins+=50;save();updHUD();document.getElementById('dailyTxt').textContent='Uzeo si 50 coina! Sutra opet!';beep(880);showPop('+50 DNEVNA 🎁');}
if(lastDaily===today){document.getElementById('dailyTxt').textContent='Već uzeto danas. Sutra opet!';}else{document.getElementById('dailyTxt').textContent='50 coina čeka! Ne propusti!';}
if(bonusTaken)document.getElementById('bonusTxt').textContent='Već uzeto';
function setSkin(id,col){var cost=[0,200,500][id];if(id!==skinId&&coins<cost){alert('Nemaš dovoljno coina! Treba ti '+cost);return;}if(id!==skinId){coins-=cost;save();}skinId=id;skinColor=col;localStorage.setItem('tm_skin',col);localStorage.setItem('tm_skinId',id);updHUD();for(var i=0;i<3;i++)document.getElementById('s'+i).className='skin'+(i===id?' on':'');beep(660);showPop('NOVI SKIN!');}
for(var i=0;i<3;i++)document.getElementById('s'+i).className='skin'+(i===skinId?' on':'');
function getBoard(){try{return JSON.parse(localStorage.getItem('tm_board')||'[]');}catch(e){return [];}}
function showBoard(){var b=getBoard();if(!b.length){document.getElementById('board').innerHTML='Nitko još...';return;}var h='';for(var i=0;i<b.length;i++)h+=(i+1)+'. '+b[i].name+' - '+b[i].score+'m<br>';document.getElementById('board').innerHTML=h;}
showBoard();updHUD();
function newRoof(x){var w=180+Math.random()*200;var y=H*0.55+Math.random()*H*0.25;return {x:x,y:y,w:w,h:H-y,antena:Math.random()<0.4,key:Math.random()<0.3};}
function start(){document.getElementById('box').style.display='none';player={x:80,y:H*0.4,vy:0,w:34,h:52,onGround:false};roofs=[];var x=0;for(var i=0;i<6;i++){var r=newRoof(x);roofs.push(r);x+=r.w+80+Math.random()*70;}keysGot=0;score=0;speed=4;gameOn=true;frame=0;jumps=0;updHUD();}
function jump(){if(!gameOn)return;if(player.onGround){player.vy=-15;player.onGround=false;jumps++;checkMissions();}}
document.addEventListener('keydown',function(e){if(e.code==='Space'){e.preventDefault();jump();}});
cv.addEventListener('touchstart',function(e){e.preventDefault();jump();});
cv.addEventListener('mousedown',jump);
function checkMissions(){
document.getElementById('mis1').textContent=(keysGot>=3?'✅':'⬜')+' Skupi 3 ključa';
document.getElementById('mis2').textContent=(score>=100?'✅':'⬜')+' Preživi 100m';
document.getElementById('mis3').textContent=(jumps>=10?'✅':'⬜')+' Skoči 10x';
if(keysGot>=3&&score>=100&&jumps>=10){coins+=100;save();updHUD();showPop('MISIJA +100 🪙');beep(990);}
}
function endGame(win){
gameOn=false;
var sc=Math.floor(score);
if(sc>best){best=sc;save();}
var b=getBoard();var name=prompt(win?'POBIJEDIO SI! Upisi ime za TOP listu:':'PAO SI na '+sc+'m! Upisi ime za TOP listu:','Igrač')||'Igrač';
b.push({name:name,score:sc});b.sort(function(a,b){return b.score-a.score;});b=b.slice(0,5);localStorage.setItem('tm_board',JSON.stringify(b));
showBoard();updHUD();
var box=document.getElementById('box');
box.style.display='block';
document.getElementById('title').textContent=win?'USPIO SI! 🎉':'PAO SI... SKORO! 😭';
if(!win){document.getElementById('title').textContent+=' - Još samo malo i bio si na kraju!';}
}
function update(){
if(!gameOn||!roofs.length)return;
frame++;score+=0.08;speed+=0.001;player.vy+=0.7;player.y+=player.vy;player.onGround=false;
for(var i=0;i<roofs.length;i++)roofs[i].x-=speed;
if(roofs[0].x+roofs[0].w<0)roofs.shift();
var last=roofs[roofs.length-1];
if(last.x+last.w<W+300)roofs.push(newRoof(last.x+last.w+80+Math.random()*80));
for(var j=0;j<roofs.length;j++){var r=roofs[j];
if(player.x+player.w>r.x&&player.x<r.x+r.w){
if(player.vy>=0&&player.y+player.h<=r.y+25&&player.y+player.h+player.vy>=r.y){player.y=r.y-player.h;player.vy=0;player.onGround=true;}
if(r.antena){var ax=r.x+r.w*0.6,ay=r.y-28;if(player.x+player.w>ax&&player.x<ax+10&&player.y+player.h>ay&&player.y<ay+28){endGame(false);return;}}
if(r.key){var kx=r.x+r.w/2,ky=r.y-55;if(player.x+player.w>kx-18&&player.x<kx+18&&player.y+player.h>ky-18&&player.y<ky+18){r.key=false;keysGot++;coins+=50;save();updHUD();checkMissions();beep(880);showPop('+50 🪙 KLJUČ!');if(keysGot>=3)endGame(true);}}
}}
if(player.y>H+100)endGame(false);
updHUD();checkMissions();
}
function draw(){
var g=ctx.createLinearGradient(0,0,0,H);g.addColorStop(0,'#2b1055');g.addColorStop(0.5,'#e65c4d');g.addColorStop(1,'#ff9a5a');ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
ctx.fillStyle='#fff3b0';ctx.beginPath();ctx.arc(W-90,70,30,0,Math.PI*2);ctx.fill();
ctx.fillStyle='white';for(var i=0;i<50;i++)ctx.fillRect((i*137)%W,(i*71)%(H*0.3),2,2);
for(var k=0;k<roofs.length;k++){var r=roofs[k];ctx.fillStyle='#2c2c4a';ctx.fillRect(r.x,r.y,r.w,r.h);ctx.fillStyle='#ffcc00';ctx.fillRect(r.x,r.y,r.w,6);ctx.fillStyle='#ffd166';ctx.fillRect(r.x+20,r.y+22,20,12);
if(r.antena){ctx.strokeStyle='#ddd';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(r.x+r.w*0.6,r.y);ctx.lineTo(r.x+r.w*0.6,r.y-28);ctx.stroke();ctx.fillStyle='red';ctx.beginPath();ctx.arc(r.x+r.w*0.6,r.y-30,4,0,Math.PI*2);ctx.fill();}
if(r.key){ctx.fillStyle='#ffe600';ctx.beginPath();ctx.arc(r.x+r.w/2,r.y-55+Math.sin(frame*0.1)*5,13,0,Math.PI*2);ctx.fill();ctx.fillStyle='#000';ctx.font='bold 12px Arial';ctx.fillText('K',r.x+r.w/2-4,r.y-50+Math.sin(frame*0.1)*5);}}
if(player&&gameOn){ctx.fillStyle='#222';ctx.fillRect(player.x+6,player.y+4,22,14);ctx.fillStyle='#ff8c42';ctx.fillRect(player.x+8,player.y+14,18,6);ctx.fillStyle=skinColor;ctx.fillRect(player.x+4,player.y+20,26,22);ctx.fillStyle='#333';ctx.fillRect(player.x+8,player.y+20,16,20);ctx.fillStyle='#222';ctx.fillRect(player.x+6,player.y+42,10,10);ctx.fillRect(player.x+18,player.y+42,10,10);}
update();requestAnimationFrame(draw);
}
draw();
</script>
</body>
</html>

<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"><title>World Street Bites</title><style>
:root{--bg:#1b1330;color-scheme:dark}
@media (prefers-color-scheme:dark){:root{--bg:#120c22}}
html,body{margin:0;height:100%;background:radial-gradient(circle at 50% 30%,#3a2a66,var(--bg));overflow:hidden;touch-action:none;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent;overscroll-behavior:none}
body{display:flex;align-items:center;justify-content:center}
canvas{height:min(100vh,177.78vw);width:min(100vw,56.25vh);touch-action:none;display:block;border-radius:14px;box-shadow:0 10px 50px #000a;background:#222}
</style></head><body><canvas id="c"></canvas><script>window.onerror=function(m,s,l){var d=document.createElement('div');d.style.cssText='position:fixed;left:0;right:0;top:0;background:#b00020;color:#fff;font:12px monospace;padding:6px;z-index:9';d.textContent='Error: '+m+' (line '+l+') [build v3]';document.body.appendChild(d)};</script><script>
'use strict';
const cv=document.getElementById('c'),ctx=cv.getContext('2d'),W=360,H=640,DPR=Math.min(2,window.devicePixelRatio||1);
cv.width=W*DPR;cv.height=H*DPR;
let save={coins:0,stars:[0,0,0,0,0],up:{g:0,s:0,f:0},best:0,mute:0,played:0,city:0};
try{const s=JSON.parse(localStorage.getItem('wsb1'));if(s){save=Object.assign(save,s);save.up=Object.assign({g:0,s:0,f:0},s.up)}}catch(e){}
const persist=()=>{try{localStorage.setItem('wsb1',JSON.stringify(save))}catch(e){}};
const CITIES=[
{n:'New York',sub:'Classic Street Cart',e:'🗽',sky:['#2b6cb0','#f6ad55'],bl:'#2d3748',ac:'#e53e3e',cook:[['🌭','Hot Dog',4.2],['🍔','Burger',5]],ex:[['🥨','Pretzel'],['🍋','Lemonade']]},
{n:'Mexico City',sub:'Fiesta Taco Truck',e:'🌮',sky:['#d53f8c','#fbd38d'],bl:'#702459',ac:'#38a169',cook:[['🌮','Taco',4.2],['🌽','Elote',5]],ex:[['🥖','Churros'],['🥛','Horchata']]},
{n:'London',sub:'Chippy Van',e:'🎡',sky:['#718096','#cbd5e0'],bl:'#4a5568',ac:'#3182ce',cook:[['🐟','Fish',5],['🍟','Chips',4.2]],ex:[['🥬','Peas'],['🍵','Tea']]},
{n:'Tokyo',sub:'Midnight Ramen Stall',e:'🗼',sky:['#1a1040','#e0457b'],bl:'#171032',ac:'#f56565',cook:[['🍜','Ramen',5],['🥟','Gyoza',4.2]],ex:[['🍦','Matcha'],['🍵','Green Tea']]},
{n:'Rome',sub:'Piazza Gelato & Pizza',e:'🏛️',sky:['#f6ad55','#fff5d6'],bl:'#b7791f',ac:'#c53030',cook:[['🍕','Pizza',5],['🥖','Focaccia',4.2]],ex:[['🍨','Gelato'],['☕','Espresso']]}];
let seed=7;const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
CITIES.forEach(c=>{c.b=[];for(let x=-10;x<370;){const w=28+rnd()*34,h=40+rnd()*90;c.b.push([x,w,h]);x+=w+2}});
const U=[['g','⚡','Faster Grill','-15% cook time, wider perfect window',5,60,1.7],['s','🍽️','Extra Slots & Plates','+1 grill slot and +1 plate',2,150,2.3],['f','💰','Tip Jar & Truck Flair','More tips, patient crowd, fancier truck',5,80,1.8]];
const TX=[70,180,290],SK=['#f2c9a0','#d9a273','#a8734a','#7a4f33'],CL=['#e53e3e','#3182ce','#38a169','#d69e2e','#805ad5','#dd6b20'];
/* ---------- audio ---------- */
let AC;
function au(){if(!AC){try{AC=new(window.AudioContext||window.webkitAudioContext)()}catch(e){}}if(AC&&AC.state==='suspended')AC.resume()}
function tone(f,d,t='sine',v=.15,f2,dl=0){if(!AC||save.mute)return;const o=AC.createOscillator(),g=AC.createGain(),s=AC.currentTime+dl;o.type=t;o.frequency.setValueAtTime(f,s);if(f2)o.frequency.exponentialRampToValueAtTime(f2,s+d);g.gain.setValueAtTime(v,s);g.gain.exponentialRampToValueAtTime(.001,s+d);o.connect(g);g.connect(AC.destination);o.start(s);o.stop(s+d+.02)}
function noise(d,fq=3000,v=.12,dl=0){if(!AC||save.mute)return;const n=AC.sampleRate*d|0,b=AC.createBuffer(1,n,AC.sampleRate),a=b.getChannelData(0);for(let i=0;i<n;i++)a[i]=Math.random()*2-1;const s=AC.createBufferSource(),f=AC.createBiquadFilter(),g=AC.createGain(),t=AC.currentTime+dl;s.buffer=b;f.type='highpass';f.frequency.value=fq;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);s.connect(f);f.connect(g);g.connect(AC.destination);s.start(t)}
const SFX={sizzle:()=>noise(.5,4000,.12),chop:()=>{noise(.06,1500,.2);tone(300,.06,'square',.08)},pop:()=>tone(500,.12,'sine',.2,1000),coin:()=>{tone(988,.1,'square',.07);tone(1319,.25,'square',.07,0,.08)},bell:()=>{tone(1760,.6,'triangle',.12);tone(2349,.5,'triangle',.07)},cheer:()=>{for(let i=0;i<5;i++)noise(.25,800+i*300,.05,i*.06);tone(400,.4,'sawtooth',.04,800)},trash:()=>tone(160,.2,'sawtooth',.12,60),burn:()=>tone(200,.3,'square',.1,120),ready:()=>tone(880,.1,'sine',.12,1320),tap:()=>tone(700,.05,'sine',.1)};
/* ---------- state & helpers ---------- */
let scr='title',G=null,T=0,btns=[],shake=0,parts=[],pops=[],pr=null,rec=null;
const F=s=>`700 ${s}px system-ui,-apple-system,"Segoe UI","Apple Color Emoji","Segoe UI Emoji",sans-serif`;
function rr(x,y,w,h,r){ctx.beginPath();if(ctx.roundRect)ctx.roundRect(x,y,w,h,r);else ctx.rect(x,y,w,h)}
function tx(s,x,y,sz,c='#fff',a='center',st){ctx.font=F(sz);ctx.textAlign=a;ctx.textBaseline='middle';if(st){ctx.lineWidth=Math.max(2,sz/5);ctx.strokeStyle=st;ctx.lineJoin='round';ctx.strokeText(s,x,y)}ctx.fillStyle=c;ctx.fillText(s,x,y)}
function hit(x,y,w,h,fn){btns.push({x,y,w,h,fn,k:x+','+y})}
function sqz(x,y){const k=x+','+y;if(!pr||pr.k!==k)return 0;const d=(T-pr.t)/.3;return d<1?Math.sin(d*Math.PI)*.13:0}
function xf(x,y,w,h,p){const e=sqz(x,y),s=p?.04*Math.sin(T*6):0;ctx.translate(x+w/2,y+h/2);ctx.scale(1+e+s,1-e+s);ctx.translate(-x-w/2,-y-h/2)}
function btn(x,y,w,h,l,c,fn,p,sz=22){ctx.save();xf(x,y,w,h,p);ctx.fillStyle='#0006';rr(x,y+5,w,h,14);ctx.fill();ctx.fillStyle=c;rr(x,y,w,h,14);ctx.fill();ctx.fillStyle='#fff3';rr(x+4,y+3,w-8,h/3,10);ctx.fill();tx(l,x+w/2,y+h/2+1,sz,'#fff','center','#0005');ctx.restore();if(fn)hit(x,y,w,h,fn)}
function burst(x,y,n,c,sp=120,life=.8){for(let i=0;i<n;i++){const a=Math.random()*6.28,s=sp*(.3+Math.random());parts.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-40,l:life*(.6+Math.random()*.6),m:life,c,r:2+Math.random()*3,g:200})}}
function steam(x,y){parts.push({x:x+(Math.random()-.5)*20,y,vx:(Math.random()-.5)*10,vy:-30-Math.random()*20,l:1.1,m:1.1,c:'#fff',r:4+Math.random()*4,g:-10,s:1})}
function pop(s,x,y,c='#ffe066',sz=22){pops.push({s,x,y,l:1.3,c,sz})}
function muteBtn(){ctx.fillStyle='#0006';rr(320,6,32,32,8);ctx.fill();tx(save.mute?'🔇':'🔊',336,22,17);hit(320,6,32,32,()=>{save.mute=save.mute?0:1;persist();SFX.tap()})}
/* ---------- art ---------- */
function bg(i){const c=CITIES[i],g=ctx.createLinearGradient(0,0,0,300);g.addColorStop(0,c.sky[0]);g.addColorStop(1,c.sky[1]);ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
ctx.fillStyle='#ffffff77';ctx.beginPath();ctx.arc(56,96,20,0,7);ctx.fill();
ctx.fillStyle=c.bl;c.b.forEach(b=>ctx.fillRect(b[0],250-b[2],b[1],b[2]+10));
ctx.fillStyle='#ffe29a66';c.b.forEach(b=>{for(let y=250-b[2]+8;y<240;y+=13)for(let x=b[0]+5;x<b[0]+b[1]-6;x+=10)if(((x*7+y*3)|0)%3===0)ctx.fillRect(x,y,4,6)});
ctx.fillStyle='#0b0616cc';
if(i===0){ctx.fillRect(285,110,26,140);ctx.beginPath();ctx.moveTo(285,110);ctx.lineTo(298,70);ctx.lineTo(311,110);ctx.fill();ctx.fillRect(296,40,4,32)}
else if(i===1){for(let k=0;k<5;k++)ctx.fillRect(40+k*12,250-20*(k+1),120-k*24,20)}
else if(i===2){ctx.fillRect(40,100,30,150);ctx.beginPath();ctx.moveTo(36,100);ctx.lineTo(55,58);ctx.lineTo(74,100);ctx.fill();ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(55,126,9,0,7);ctx.fill()}
else if(i===3){ctx.beginPath();ctx.moveTo(275,250);ctx.lineTo(300,70);ctx.lineTo(325,250);ctx.fill();ctx.fillStyle=c.ac;[130,170,210].forEach(y=>{const h=(y-70)/180*25;ctx.fillRect(300-h,y,h*2,5)})}
else{ctx.fillRect(200,180,140,70);ctx.fillStyle=c.sky[1];for(let k=0;k<6;k++)ctx.fillRect(210+k*22,196,12,54)}
ctx.fillStyle='#3b3350';ctx.fillRect(0,250,W,H-250)}
function lights(y){ctx.strokeStyle='#000a';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(0,y);ctx.quadraticCurveTo(W/2,y+44,W,y);ctx.stroke();const fe=G&&G.fever>0;for(let i=0;i<=14;i++){const t=i/14,x=t*W,yy=y+44*t*(1-t)+Math.sin(T*2+i)*2;ctx.fillStyle=fe?`hsl(${(i*40+T*300)%360},100%,60%)`:['#ffd166','#ff9e7a','#fff1b8'][i%3];ctx.shadowColor=ctx.fillStyle;ctx.shadowBlur=8;ctx.beginPath();ctx.arc(x,yy+4,4,0,7);ctx.fill()}ctx.shadowBlur=0}
function awning(y,h){const f=save.up.f,n=4+f,w=W/n,ac=CITIES[save.city].ac;for(let i=0;i<n;i++){ctx.fillStyle=i%2?'#fff':ac;ctx.fillRect(i*w,y,w+1,h-6);ctx.beginPath();ctx.ellipse(i*w+w/2,y+h-6,w/2,7,0,0,Math.PI);ctx.fill()}}
function wheel(x,y,r){ctx.fillStyle='#111';ctx.beginPath();ctx.arc(x,y,r,0,7);ctx.fill();ctx.fillStyle=save.up.f>=4?'#f6c945':'#a0aec0';ctx.beginPath();ctx.arc(x,y,r*.58,0,7);ctx.fill();ctx.fillStyle='#333';ctx.beginPath();ctx.arc(x,y,r*.2,0,7);ctx.fill()}
function truck(cx,cy,s){const f=save.up.f,C=CITIES[save.city];ctx.save();ctx.translate(cx,cy);ctx.scale(s,s);
if(f>=3){ctx.strokeStyle='#cbd5e0';ctx.lineWidth=4;ctx.strokeRect(-90,-146,180,22);for(let i=-80;i<=80;i+=20){ctx.beginPath();ctx.moveTo(i,-146);ctx.lineTo(i,-124);ctx.stroke()}ctx.fillStyle=C.ac;ctx.fillRect(-60,-158,50,12);ctx.fillStyle='#ecc94b';ctx.fillRect(10,-160,36,14)}
ctx.fillStyle='#f7fafc';rr(-140,-124,280,190,20);ctx.fill();if(f>=5){ctx.strokeStyle='#f6c945';ctx.lineWidth=5;ctx.stroke()}
ctx.fillStyle=C.ac;ctx.fillRect(-140,30,280,22);
ctx.fillStyle='#2a1f3d';rr(-112,-74,224,86,8);ctx.fill();ctx.fillStyle='#ffb84d44';ctx.fill();tx('👨‍🍳',0,-18,40);
const n=6,w=224/n;for(let i=0;i<n;i++){ctx.fillStyle=i%2?'#fff':C.ac;ctx.fillRect(-112+i*w,-86,w,26);ctx.beginPath();ctx.ellipse(-112+i*w+w/2,-60,w/2,8,0,0,Math.PI);ctx.fill()}
if(f>=2){ctx.fillStyle='#111';rr(-64,-120,128,26,6);ctx.fill();ctx.shadowColor='#ff4fd8';ctx.shadowBlur=12;tx('STREET BITES',0,-107,15,'#ff7be8');ctx.shadowBlur=0}
ctx.fillStyle='#8d6e63';ctx.fillRect(-112,4,224,10);wheel(-85,66,26);wheel(85,66,26);ctx.restore()}
function person(x,y,k,s,mood,sd){ctx.save();ctx.translate(x,y);ctx.scale(s,s);
if(k===3){ctx.fillStyle='#744210';rr(14,-6,16,36,6);ctx.fill()}
ctx.fillStyle=CL[sd%6];rr(-22,-8,44,50,14);ctx.fill();
ctx.fillStyle=SK[(sd>>1)%4];ctx.beginPath();ctx.arc(0,-24,20,0,7);ctx.fill();
ctx.fillStyle=k===1?CL[(sd+2)%6]:'#2d1b0e';ctx.beginPath();ctx.arc(0,-28,20,Math.PI,0);ctx.fill();
if(k===2){ctx.fillStyle='#fff';ctx.fillRect(-20,-34,40,7);ctx.fillStyle='#e53e3e';ctx.fillRect(-20,-30,40,2)}
ctx.fillStyle='#222';ctx.beginPath();ctx.arc(-7,-24,2.6,0,7);ctx.arc(7,-24,2.6,0,7);ctx.fill();
ctx.strokeStyle='#722';ctx.lineWidth=2;ctx.beginPath();
if(mood>0)ctx.arc(0,-19,7,.1*Math.PI,.9*Math.PI);else if(mood<0)ctx.arc(0,-8,7,1.1*Math.PI,1.9*Math.PI);else{ctx.moveTo(-6,-14);ctx.lineTo(6,-14)}
ctx.stroke();ctx.restore()}
/* ---------- gameplay ---------- */
const ctOf=it=>it[2]*Math.pow(.85,save.up.g),winOf=()=>2.2+.5*save.up.g,slW=n=>(340-(n-1)*6)/n;
function startShift(){au();const u=save.up;G={city:save.city,t:60,slots:new Array(2+u.s).fill(null),plates:Array.from({length:1+u.s},()=>({m:-1,ex:[],pf:0})),sel:0,cust:[],sp:.5,coins:0,streak:0,best:0,served:0,fever:0,rush:0};scr='play';parts=[];pops=[];SFX.bell()}
function spawn(s){const g=G,vip=g.served>2&&Math.random()<.12,two=Math.random()<.3+.05*g.city,max=(24-g.city*1.5)*(1+.12*save.up.f);
g.cust.push({s,x:-40,o:{m:Math.random()*2|0,ex:two?[0,1]:[Math.random()<.5?0:1]},pat:max,max,vip,k:vip?2+(Math.random()*2|0):Math.random()*4|0,sd:Math.random()*12|0,lv:0});tone(1200,.15,'sine',.08,1600)}
function place(i){const g=G,fi=g.slots.indexOf(null);if(fi<0){SFX.burn();return}g.slots[fi]={i,t:0,r:0,b:0};SFX.sizzle();burst(10+fi*(slW(g.slots.length)+6)+slW(g.slots.length)/2,300,6,'#fff',50,.5)}
function tapSlot(k){const g=G,s=g.slots[k];if(!s)return;const C=CITIES[g.city],ct=ctOf(C.cook[s.i]),w=winOf(),x=10+k*(slW(g.slots.length)+6)+slW(g.slots.length)/2;
if(s.t>=ct+w+2.5){g.slots[k]=null;SFX.trash();pop('Tossed!',x,290,'#ccc',16);return}
if(s.t<ct){SFX.tap();return}
let pl=g.plates[g.sel].m<0?g.plates[g.sel]:g.plates.find(p=>p.m<0);if(!pl){SFX.burn();pop('Plates full!',180,400,'#ff9f9f',16);return}
pl.m=s.i;pl.pf=s.t<=ct+w?1:0;g.slots[k]=null;SFX.pop();if(pl.pf){pop('PERFECT COOK!',x,290,'#7cfc00',16);burst(x,310,14,'#ffe066',110)}check()}
function addEx(j){const g=G,p=g.plates[g.sel];if(p.ex.includes(j)){SFX.burn();return}p.ex.push(j);SFX.chop();burst(90+j*175,500,5,'#fff',60,.4);check()}
function trashPlate(){const p=G.plates[G.sel];if(p.m<0&&!p.ex.length){SFX.tap();return}p.m=-1;p.ex=[];p.pf=0;SFX.trash()}
function check(){const g=G;g.plates.forEach(p=>{if(p.m<0)return;for(const c of g.cust){if(!c.lv&&c.o.m===p.m&&c.o.ex.length===p.ex.length&&c.o.ex.every(e=>p.ex.includes(e))){serve(c,p);break}}})}
function serve(c,p){const g=G,n=1+c.o.ex.length,vo=c.vip&&c.pat>c.max*.5;g.streak++;g.best=Math.max(g.best,g.streak);g.served++;
const base=Math.round((10+8*n)*(1+.25*g.city))*(vo?3:1)+(p.pf?8:0),tip=Math.round((4+2*save.up.f)*(1+Math.min(g.streak,10)*.2)*(g.fever>0?2:1)),tot=base+tip;g.coins+=tot;
pop('+$'+tot,c.x,170,'#ffe066',26);if(vo)pop('VIP 3x!',c.x,140,'#ffd54a',18);if(g.streak>1)pop('COMBO x'+g.streak+'!',180,270,'#ff9f43',24);
burst(c.x,170,p.pf?20:8,p.pf?'#ffd54a':'#fff',140);SFX.coin();if(p.pf||vo)SFX.cheer();
p.m=-1;p.ex=[];p.pf=0;c.lv=1;
if(g.streak%4===0){g.fever=10;SFX.bell();pop('FEVER MODE!',180,300,'#ff7be8',32);shake=.6;burst(180,200,30,'#ff7be8',200)}}
function endShift(){const g=G,i=g.city,t=[120+80*i,240+150*i,380+250*i],st=t.filter(v=>g.coins>=v).length;save.coins+=g.coins;save.stars[i]=Math.max(save.stars[i],st);const nb=g.coins>save.best;if(nb)save.best=g.coins;save.played++;persist();rec={city:i,coins:g.coins,best:g.best,served:g.served,stars:st,nb,t:T};scr='receipt';SFX.bell();SFX.cheer();G=null;parts=[];pops=[]}
function updatePlay(dt){const g=G,C=CITIES[g.city],k=g.fever>0?1.5:1;g.t-=dt;if(g.t<=0){endShift();return}
if(g.fever>0)g.fever=Math.max(0,g.fever-dt);
if(g.t<15&&!g.rush){g.rush=1;SFX.bell();pop('RUSH HOUR!',180,300,'#ff6b6b',30);shake=.5}
g.slots.forEach((s,i)=>{if(!s)return;s.t+=dt*k;const ct=ctOf(C.cook[s.i]),w=winOf();if(s.t>=ct&&!s.r){s.r=1;SFX.ready()}if(s.t>ct+w&&!s.b){s.b=1;SFX.burn()}if(s.t<ct+w+2.5&&Math.random()<dt*5)steam(10+i*(slW(g.slots.length)+6)+slW(g.slots.length)/2,290)});
g.sp-=dt;const live=g.cust.filter(c=>!c.lv);
if(g.sp<=0&&live.length<3){const used=live.map(c=>c.s),s=[0,1,2].find(i=>!used.includes(i));spawn(s);g.sp=Math.max(1.3,4-(60-g.t)*.04-g.city*.12)*(.7+Math.random()*.6)*(g.t<15?.75:1)}
g.cust.forEach(c=>{if(c.lv){c.x+=320*dt;return}c.x+=(TX[c.s]-c.x)*Math.min(1,dt*5);c.pat-=dt;if(c.pat<=0){c.lv=-1;g.streak=0;SFX.burn();pop('😠 Left!',c.x,150,'#ff6b6b',18)}});
g.cust=g.cust.filter(c=>c.x<420)}
function update(dt){shake=Math.max(0,shake-dt);parts=parts.filter(p=>(p.l-=dt)>0);parts.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=p.g*dt});pops=pops.filter(p=>(p.l-=dt)>0);pops.forEach(p=>p.y-=38*dt);
if(scr==='play')updatePlay(dt);else if(scr==='title'&&Math.random()<dt*8)steam(180+(Math.random()-.5)*120,345)}
/* ---------- screens ---------- */
function drawPlay(){const g=G,C=CITIES[g.city];ctx.save();if(g.fever>0||shake>0){const m=g.fever>0?2:shake*8;ctx.translate((Math.random()-.5)*m,(Math.random()-.5)*m)}
bg(g.city);lights(54);
g.cust.forEach(c=>{ctx.save();ctx.globalAlpha=c.lv?Math.max(0,1-(c.x-TX[c.s])/220):1;const r=c.pat/c.max;person(c.x,212,c.k,c.k===1?.85:1,c.lv===1?1:c.lv===-1?-1:(r>.6?1:r>.3?0:-1),c.sd);
if(!c.lv){const it=[C.cook[c.o.m][0]].concat(c.o.ex.map(e=>C.ex[e][0])),w=it.length*36+14,bx=c.x-w/2,vo=c.vip&&r>.5;
ctx.fillStyle=vo?'#ffd54a':'#fff';if(vo){ctx.shadowColor='#ffd54a';ctx.shadowBlur=14}rr(bx,66,w,60,12);ctx.fill();ctx.beginPath();ctx.moveTo(c.x-8,124);ctx.lineTo(c.x+8,124);ctx.lineTo(c.x,136);ctx.fill();ctx.shadowBlur=0;
it.forEach((e,i)=>tx(e,bx+25+i*36,98,28));if(c.vip)tx('🎫 3x',c.x,76,11,'#7a4b00');
ctx.fillStyle='#0005';rr(c.x-34,141,68,6,3);ctx.fill();ctx.fillStyle=r>.5?'#48bb78':r>.25?'#ecc94b':'#f56565';rr(c.x-34,141,68*Math.max(0,r),6,3);ctx.fill()}
ctx.restore()});
const gr=ctx.createLinearGradient(0,250,0,H);gr.addColorStop(0,'#3a2d4f');gr.addColorStop(1,'#1c1428');ctx.fillStyle=gr;ctx.fillRect(0,250,W,H-250);awning(246,24);
const n=g.slots.length,w=slW(n);
g.slots.forEach((s,i)=>{const x=10+i*(w+6),y=282;ctx.save();xf(x,y,w,68);ctx.fillStyle='#120c1d';rr(x,y,w,68,12);ctx.fill();
if(s){const it=C.cook[s.i],ct=ctOf(it),wn=winOf(),cx=x+w/2,cy=y+32;let col,fr=1;if(s.t<ct){col='#ecc94b';fr=s.t/ct}else if(s.t<=ct+wn)col='#48ff7a';else if(s.t<=ct+wn+2.5)col=Math.sin(T*20)>0?'#f56565':'#fc8181';else col='#555';
ctx.lineWidth=6;ctx.strokeStyle='#ffffff22';ctx.beginPath();ctx.arc(cx,cy,27,0,7);ctx.stroke();ctx.strokeStyle=col;if(s.t>=ct&&s.t<=ct+wn){ctx.shadowColor=col;ctx.shadowBlur=14+6*Math.sin(T*10)}ctx.beginPath();ctx.arc(cx,cy,27,-Math.PI/2,-Math.PI/2+6.283*fr);ctx.stroke();ctx.shadowBlur=0;
ctx.globalAlpha=col==='#555'?.4:1;tx(col==='#555'?'💨':it[0],cx,cy+1,32);ctx.globalAlpha=1;
if(s.t>=ct&&s.t<=ct+wn)tx('PERFECT',cx,y+62,10,'#48ff7a');else if(col==='#555')tx('TRASH',cx,y+62,10,'#aaa')}
else tx('empty',x+w/2,y+34,12,'#ffffff44');
ctx.restore();hit(x,y,w,68,()=>tapSlot(i))});
C.cook.forEach((it,i)=>{const x=10+i*118,y=356,full=g.slots.indexOf(null)<0;ctx.save();xf(x,y,112,46);ctx.globalAlpha=full?.45:1;ctx.fillStyle='#5b4a78';rr(x,y,112,46,12);ctx.fill();tx(it[0],x+26,y+23,26);tx(it[1],x+72,y+17,12);tx('RAW · tap',x+72,y+33,9,'#ccc');ctx.restore();hit(x,y,112,46,()=>place(i))});
btn(248,356,102,46,'🗑 TRASH','#9b2c4a',trashPlate,0,14);
const pn=g.plates.length,pw=(340-(pn-1)*8)/pn;
g.plates.forEach((p,i)=>{const x=10+i*(pw+8),y=410;ctx.save();xf(x,y,pw,70);ctx.fillStyle='#120c1d';rr(x,y,pw,70,12);ctx.fill();if(i===g.sel){ctx.strokeStyle='#ffd166';ctx.lineWidth=3;ctx.shadowColor='#ffd166';ctx.shadowBlur=10;ctx.stroke();ctx.shadowBlur=0}
ctx.fillStyle='#f7fafc';ctx.beginPath();ctx.ellipse(x+pw/2,y+38,pw/2-8,24,0,0,7);ctx.fill();ctx.fillStyle='#e2e8f0';ctx.beginPath();ctx.ellipse(x+pw/2,y+38,pw/2-18,17,0,0,7);ctx.fill();
const its=(p.m>=0?[C.cook[p.m][0]]:[]).concat(p.ex.map(e=>C.ex[e][0]));its.forEach((e,j)=>tx(e,x+pw/2+(j-(its.length-1)/2)*27,y+36,24));if(!its.length)tx('PLATE '+(i+1),x+pw/2,y+37,11,'#718096');if(p.pf&&p.m>=0)tx('★',x+pw-14,y+10,14,'#ffd166');
ctx.restore();hit(x,y,pw,70,()=>{g.sel=i;SFX.tap()})});
C.ex.forEach((it,j)=>{const x=10+j*175,y=490;ctx.save();xf(x,y,165,66);ctx.fillStyle=j?'#2b6a8a':'#8a4b2b';rr(x,y,165,66,14);ctx.fill();ctx.fillStyle='#fff2';rr(x+4,y+3,157,20,10);ctx.fill();tx(it[0],x+36,y+33,34);tx(it[1],x+106,y+33,14);ctx.restore();hit(x,y,165,66,()=>addEx(j))});
ctx.fillStyle='#0006';rr(10,566,340,14,7);ctx.fill();
if(g.fever>0){const gg=ctx.createLinearGradient(10,0,350,0);['#f56565','#ecc94b','#48bb78','#4299e1','#9f7aea'].forEach((c,i)=>gg.addColorStop(i/4,c));ctx.fillStyle=gg;rr(10,566,340*g.fever/10,14,7);ctx.fill();tx('FEVER MODE  x2 TIPS',180,573,11,'#fff','center','#0008')}
else{ctx.fillStyle='#ecc94b';rr(10,566,Math.max(0.1,340*(g.streak%4)/4),14,7);ctx.fill();tx('Serve 4 in a row for FEVER',180,573,10,'#fff','center','#0008')}
wheel(60,612,22);wheel(300,612,22);tx(C.e+' '+C.n,180,612,16,'#fff','center','#0008');
tx('⏱ '+Math.ceil(g.t),14,22,22,'#fff','left','#0008');tx('$'+g.coins,160,22,24,'#ffd166','center','#0008');if(g.streak>1)tx('x'+g.streak+' 🔥',306,22,16,'#fff','right','#0008');muteBtn();
if(!save.played&&!g.served){let hx,hy;const cu=g.cust.find(c=>!c.lv),k=g.slots.findIndex(s=>s&&s.t>=ctOf(C.cook[s.i])&&s.t<=ctOf(C.cook[s.i])+winOf());
if(k>=0){hx=10+k*(w+6)+w/2;hy=312}else{const pl=g.plates.find(p=>p.m>=0);if(pl){const e=cu?cu.o.ex.find(e=>!pl.ex.includes(e)):0;if(e!=null){hx=10+e*175+82;hy=520}}else if(!g.slots.some(s=>s)){hx=10+(cu?cu.o.m:0)*118+56;hy=380}}
if(hx!=null){const b=Math.sin(T*8)*6;ctx.fillStyle='#ffffff55';ctx.beginPath();ctx.arc(hx,hy,24+b/2,0,7);ctx.fill();tx('👆',hx,hy+20+b,34)}}
ctx.restore()}
function drawTitle(){bg(save.city);lights(34);const b=Math.sin(T*3)*4;tx('WORLD',180,84+b,46,'#fff','center','#7a2e8a');tx('STREET BITES',180,132+b,38,'#ffd166','center','#c0392b');
truck(180,400,1);for(let i=0;i<3;i++)person(((T*28+i*150)%480)-60,522,i,.8,1,i*3+1);
tx('$'+save.coins,16,22,22,'#ffd166','left','#0008');muteBtn();
btn(90,574,250,56,'OPEN TRUCK','#e53e3e',startShift,1,26);btn(16,574,62,56,'🗺️','#6b46c1',()=>{scr='shop'},0,26)}
function drawRec(){bg(rec.city);ctx.fillStyle='#000a';ctx.fillRect(0,0,W,H);const a=Math.min(1,(T-rec.t)*3),y=130-(1-a)*40;ctx.save();ctx.globalAlpha=a;ctx.fillStyle='#fffdf5';rr(30,y,300,370,18);ctx.fill();
tx('SHIFT RECEIPT',180,y+34,22,'#2d3748');tx(CITIES[rec.city].n,180,y+58,14,'#718096');
[['Customers served',rec.served],['Best streak','x'+rec.best],['Coins earned','$'+rec.coins],['High score','$'+save.best]].forEach((r,i)=>{tx(r[0],52,y+100+i*32,15,'#4a5568','left');tx(String(r[1]),308,y+100+i*32,17,'#2d3748','right')});
if(rec.nb)tx('NEW HIGH SCORE!',180,y+222,16,'#e53e3e');
for(let i=0;i<3;i++){const d=Math.max(0,Math.min(1,(T-rec.t-.5-i*.4)*4)),s=d<1?d*1.25:1;ctx.save();ctx.translate(90+i*90,y+288);ctx.scale(s,s);tx('★',0,0,70,i<rec.stars?'#ffc107':'#cfd8dc');ctx.restore()}
ctx.restore();btn(70,515,220,58,'CONTINUE ▶','#38a169',()=>{scr='shop';SFX.tap()},1)}
function buy(i,cost,mx){if(mx){SFX.burn();return}if(save.coins<cost){SFX.burn();pop('Not enough coins',180,430,'#ff9f9f',16);return}save.coins-=cost;save.up[U[i][0]]++;persist();SFX.coin();burst(180,300,24,'#ffd166')}
function drawShop(){bg(save.city);ctx.fillStyle='#150d26ee';ctx.fillRect(0,0,W,H);tx('$'+save.coins,16,26,26,'#ffd166','left');tx('WORLD TOUR',180,26,16,'#fff');muteBtn();
ctx.strokeStyle='#fff4';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(40,100);ctx.lineTo(320,100);ctx.stroke();
CITIES.forEach((c,i)=>{const x=40+i*70,un=i===0||save.stars[i-1]>=1,sel=i===save.city;ctx.save();xf(x-27,73,54,54);ctx.fillStyle=un?c.ac:'#4a4560';ctx.beginPath();ctx.arc(x,100,sel?29:25,0,7);ctx.fill();if(sel){ctx.strokeStyle='#fff';ctx.lineWidth=4;ctx.stroke()}tx(un?c.e:'🔒',x,101,24);ctx.restore();
tx('★'.repeat(save.stars[i])+'☆'.repeat(3-save.stars[i]),x,138,12,'#ffd166');
hit(x-27,73,54,54,()=>{if(un){save.city=i;persist();SFX.tap()}else{SFX.burn();pop('Earn 1★ in '+CITIES[i-1].n,180,170,'#ff9f9f',14)}})});
tx(CITIES[save.city].n+' · '+CITIES[save.city].sub,180,164,15,'#fff');
U.forEach((u,i)=>{const y=186+i*76,l=save.up[u[0]],mx=l>=u[4],cost=Math.round(u[5]*Math.pow(u[6],l)),ok=!mx&&save.coins>=cost;ctx.fillStyle='#2a2140';rr(10,y,340,68,14);ctx.fill();tx(u[1],36,y+34,28);tx(u[2],64,y+19,15,'#fff','left');tx(u[3],64,y+39,10.5,'#b8a9d9','left');tx('Lv '+l+'/'+u[4],64,y+56,11,'#ffd166','left');
btn(256,y+12,86,44,mx?'MAX':'$'+cost,mx?'#4a4560':ok?'#38a169':'#6b5a7e',()=>buy(i,cost,mx),0,18)});
truck(180,486,.4);btn(40,540,280,60,'OPEN TRUCK ▶','#e53e3e',startShift,1,24)}
function draw(){ctx.setTransform(DPR,0,0,DPR,0,0);ctx.clearRect(0,0,W,H);btns=[];
if(scr==='play'&&G)drawPlay();else if(scr==='title')drawTitle();else if(scr==='receipt')drawRec();else if(scr==='shop')drawShop();
parts.forEach(p=>{const a=Math.max(0,p.l/p.m);ctx.globalAlpha=p.s?a*.45:a;ctx.fillStyle=p.c;ctx.beginPath();ctx.arc(p.x,p.y,p.s?p.r*(1+(1-a)*1.5):p.r,0,7);ctx.fill()});ctx.globalAlpha=1;
pops.forEach(p=>{ctx.save();ctx.globalAlpha=Math.min(1,p.l*2);const sc=p.l>1.1?1+(p.l-1.1)*4:1;ctx.translate(p.x,p.y);ctx.scale(sc,sc);tx(p.s,0,0,p.sz,p.c,'center','#000a');ctx.restore()})}
let last=0;function loop(ts){const dt=Math.min(.05,(ts-last)/1000||0);last=ts;T+=dt;update(dt);draw();requestAnimationFrame(loop)}
cv.addEventListener('pointerdown',e=>{e.preventDefault();au();const r=cv.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*W,y=(e.clientY-r.top)/r.height*H;
for(let i=btns.length-1;i>=0;i--){const b=btns[i];if(x>=b.x&&x<=b.x+b.w&&y>=b.y&&y<=b.y+b.h){pr={k:b.k,t:T};b.fn();break}}});
['contextmenu','gesturestart','dblclick'].forEach(n=>document.addEventListener(n,e=>e.preventDefault()));
requestAnimationFrame(loop);
</script></body></html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Survival Resource Calculator (SRC)</title>
<style>
@property --angle-1{syntax:"<angle>";inherits:false;initial-value:-75deg}
@property --angle-2{syntax:"<angle>";inherits:false;initial-value:-45deg}
:root{--bg:#fff;--card:#fff;--ink:#0a0a0a;--mute:#6a6a6a;--line:#e6e6e6;--accent:#d90429;--ok:#0a0a0a;--warn:#ef6b6b;--bad:#d90429;--inp:#fafafa;--hover-time:400ms;--hover-ease:cubic-bezier(.25,1,.5,1);
box-sizing:border-box;padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:calc(env(safe-area-inset-top,0px) + 76px)}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 "Inter",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased}
.dots{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
nav,header,main{position:relative;z-index:1}
nav{position:sticky;top:0;z-index:20;padding:calc(env(safe-area-inset-top,0px) + 10px) 20px 10px;background:rgba(255,255,255,.8);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.logo{display:flex;align-items:center;gap:10px;font-weight:700}
.logo b{background:var(--accent);color:#fff;padding:3px 9px;border-radius:6px;letter-spacing:.05em}
.links{display:flex;gap:4px}.links a{color:var(--ink);text-decoration:none;padding:6px 12px;border-radius:99px;font-size:.88rem;transition:all .25s}
.links a:hover{background:var(--ink);color:#fff}
header{max-width:1240px;margin:auto;padding:36px 20px 8px}
h1{margin:0;font-size:clamp(1.8rem,4vw,2.8rem);letter-spacing:-.03em;line-height:1.1}h1 em{font-style:normal;color:var(--accent)}
header p{margin:10px 0 0;color:var(--mute);max-width:640px}
main{max-width:1240px;margin:auto;padding:18px 20px 50px;display:grid;grid-template-columns:minmax(290px,370px) 1fr;gap:22px;align-items:start}
@media(max-width:900px){main{grid-template-columns:1fr}}
.col{display:grid;gap:18px;min-width:0}
.card{background:rgba(255,255,255,.92);border:1px solid var(--line);border-radius:16px;padding:18px;box-shadow:0 6px 24px rgba(0,0,0,.05);animation:rise .6s var(--hover-ease) both}
#inputs{position:sticky;top:76px}@media(max-width:900px){#inputs{position:static}}
.tag{display:inline-block;background:var(--ink);color:#fff;font-size:.7rem;font-weight:700;padding:2px 8px;border-radius:6px;margin-right:8px;letter-spacing:.08em}
h2{font-size:1.05rem;margin:0 0 14px;display:flex;align-items:center}
fieldset{border:0;border-top:1px dashed var(--line);margin:14px 0 0;padding:12px 0 0}
legend{font-size:.72rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);padding-right:8px}
label{display:block;font-size:.78rem;color:var(--mute);margin:8px 0 3px}
input,select{width:100%;padding:9px 11px;border:1px solid var(--line);border-radius:10px;background:var(--inp);color:var(--ink);font:inherit;transition:border .2s,box-shadow .2s}
input:focus,select:focus{outline:0;border-color:var(--accent);box-shadow:0 0 0 3px rgba(217,4,41,.15)}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.hero{display:flex;gap:26px;align-items:center;flex-wrap:wrap}
.score{font-size:4rem;font-weight:800;line-height:1;letter-spacing:-.04em;animation:pop .5s var(--hover-ease)}
.pill{display:inline-block;padding:4px 12px;border-radius:99px;font-size:.78rem;font-weight:700;color:#fff;letter-spacing:.03em}
.ok{background:var(--ok)}.warn{background:var(--warn)}.bad{background:var(--bad)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px;margin-top:18px}
.m{border:1px solid var(--line);border-radius:12px;padding:13px;background:#fff;animation:rise .5s var(--hover-ease) both;transition:transform .25s,box-shadow .25s,border-color .25s}
.m:hover{transform:translateY(-3px);border-color:var(--ink);box-shadow:0 8px 18px rgba(0,0,0,.08)}
.m small{color:var(--mute)}.m b{display:block;font-size:1.35rem;letter-spacing:-.02em}
.bar{height:6px;background:var(--line);border-radius:4px;margin-top:9px;overflow:hidden}.bar i{display:block;height:100%;border-radius:4px;animation:grow .9s var(--hover-ease) both;transform-origin:left}
ul{margin:0;padding-left:20px}li{margin:7px 0}
.alerts{list-style:none;padding:0}.alerts li{color:var(--bad);font-weight:500;border-left:3px solid var(--bad);padding:3px 0 3px 10px}
#recs li::marker{color:var(--accent)}
.note{font-size:.76rem;color:var(--mute);margin-top:14px;border-top:1px dashed var(--line);padding-top:12px}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
@keyframes pop{from{transform:scale(.7);opacity:0}to{transform:none;opacity:1}}
@keyframes grow{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
/* glass buttons */
.btns{display:flex;gap:16px;flex-wrap:wrap;margin-top:20px}
.button-wrap{position:relative;z-index:2;border-radius:999vw;background:transparent;pointer-events:none;font-size:1rem;transition:all var(--hover-time) var(--hover-ease)}
.button-shadow{--cut:2em;position:absolute;width:calc(100% + var(--cut));height:calc(100% + var(--cut));top:calc(0% - var(--cut)/2);left:calc(0% - var(--cut)/2);filter:blur(clamp(2px,.125em,12px));overflow:visible;pointer-events:none}
.button-shadow::after{content:"";position:absolute;z-index:0;inset:0;border-radius:999vw;background:linear-gradient(180deg,rgba(0,0,0,.2),rgba(0,0,0,.1));width:calc(100% - var(--cut) - .25em);height:calc(100% - var(--cut) - .25em);top:calc(var(--cut) - .5em);left:calc(var(--cut) - .875em);padding:.125em;box-sizing:border-box;mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);mask-composite:exclude;transition:all var(--hover-time) var(--hover-ease)}
.button-wrap button{--bw:clamp(1px,.0625em,4px);all:unset;cursor:pointer;position:relative;-webkit-tap-highlight-color:transparent;pointer-events:auto;z-index:3;background:linear-gradient(-75deg,rgba(255,255,255,.05),rgba(255,255,255,.2),rgba(255,255,255,.05));border-radius:999vw;box-shadow:inset 0 .125em .125em rgba(0,0,0,.05),inset 0 -.125em .125em rgba(255,255,255,.5),0 .25em .125em -.125em rgba(0,0,0,.2),0 0 .1em .25em inset rgba(255,255,255,.2);backdrop-filter:blur(clamp(1px,.125em,4px));-webkit-backdrop-filter:blur(clamp(1px,.125em,4px));transition:all var(--hover-time) var(--hover-ease)}
.button-wrap button:hover{transform:scale(.975);backdrop-filter:blur(.01em);box-shadow:inset 0 .125em .125em rgba(0,0,0,.05),inset 0 -.125em .125em rgba(255,255,255,.5),0 .15em .05em -.1em rgba(0,0,0,.25),0 0 .05em .1em inset rgba(255,255,255,.5)}
.button-wrap button span{position:relative;display:block;user-select:none;-webkit-user-select:none;letter-spacing:-.03em;font-weight:600;color:#0a0a0a;text-shadow:0 .25em .05em rgba(0,0,0,.1);padding:.875em 1.6em;transition:all var(--hover-time) var(--hover-ease)}
.button-wrap button span::after{content:"";display:block;position:absolute;width:calc(100% - var(--bw));height:calc(100% - var(--bw));top:calc(var(--bw)/2);left:calc(var(--bw)/2);border-radius:999vw;overflow:clip;background:linear-gradient(var(--angle-2),rgba(255,255,255,0) 0%,rgba(255,255,255,.5) 40% 50%,rgba(255,255,255,0) 55%);z-index:3;mix-blend-mode:screen;pointer-events:none;background-size:200% 200%;background-position:0% 50%;background-repeat:no-repeat;transition:background-position calc(var(--hover-time)*1.25) var(--hover-ease),--angle-2 calc(var(--hover-time)*1.25) var(--hover-ease)}
.button-wrap button:hover span::after{background-position:25% 50%}
.button-wrap button:active span::after{background-position:50% 15%;--angle-2:-15deg}
.button-wrap button::after{content:"";position:absolute;z-index:1;inset:0;border-radius:999vw;width:calc(100% + var(--bw));height:calc(100% + var(--bw));top:calc(0% - var(--bw)/2);left:calc(0% - var(--bw)/2);padding:var(--bw);box-sizing:border-box;background:conic-gradient(from var(--angle-1) at 50% 50%,rgba(0,0,0,.5),rgba(0,0,0,0) 5% 40%,rgba(0,0,0,.5) 50%,rgba(0,0,0,0) 60% 95%,rgba(0,0,0,.5)),linear-gradient(180deg,rgba(255,255,255,.5),rgba(255,255,255,.5));mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);mask-composite:exclude;transition:all var(--hover-time) var(--hover-ease),--angle-1 500ms ease;box-shadow:inset 0 0 0 calc(var(--bw)/2) rgba(255,255,255,.5)}
.button-wrap button:hover::after{--angle-1:-125deg}
.button-wrap button:active::after{--angle-1:-75deg}
.button-wrap:has(button:hover) .button-shadow{filter:blur(clamp(2px,.0625em,6px))}
.button-wrap:has(button:hover) .button-shadow::after{top:calc(var(--cut) - .875em)}
.button-wrap:has(button:active){transform:rotate3d(1,0,0,25deg)}
.button-wrap:has(button:active) button{box-shadow:inset 0 .125em .125em rgba(0,0,0,.05),inset 0 -.125em .125em rgba(255,255,255,.5),0 .125em .125em -.125em rgba(0,0,0,.2),0 .225em .05em 0 rgba(0,0,0,.05),inset 0 .25em .05em 0 rgba(0,0,0,.15)}
.button-wrap:has(button:active) .button-shadow::after{top:calc(var(--cut) - .5em);opacity:.75}
@media(hover:none) and (pointer:coarse){.button-wrap button span::after,.button-wrap button:active span::after{--angle-2:-45deg}.button-wrap button::after,.button-wrap button:hover::after,.button-wrap button:active::after{--angle-1:-75deg}}
.button-wrap.red button{background:linear-gradient(-75deg,rgba(217,4,41,.7),rgba(255,70,95,.85),rgba(217,4,41,.7))}
.button-wrap.red button span{color:#fff;text-shadow:0 .15em .1em rgba(0,0,0,.3)}
</style>
</head>
<body>
<svg class="dots" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="dottedGrid" width="30" height="30" patternUnits="userSpaceOnUse"><circle cx="2" cy="2" r="1" fill="rgba(0,0,0,0.15)"/></pattern></defs><rect width="100%" height="100%" fill="url(#dottedGrid)"/></svg>
<nav><div class="logo"><b>SRC</b> Survival Resource Calculator</div>
<div class="links"><a href="#inputs">Inputs</a><a href="#results">Results</a><a href="#actions">Actions</a></div></nav>
<header><h1>How long can they <em>hold out?</em></h1>
<p>Enter a disaster and your available resources. SRC calculates how long supplies last, flags shortages early and tells you what to fix first.</p></header>
<main>
<aside class="card" id="inputs">
<h2><span class="tag">01</span>Inputs</h2>
<fieldset><legend>Scenario</legend>
<label>Disaster type</label>
<select id="dis"><option value="base">Baseline (no modifiers)</option><option value="flood">Flood</option><option value="earthquake">Earthquake</option><option value="hurricane">Hurricane</option><option value="pandemic">Pandemic</option><option value="wildfire">Wildfire</option><option value="tsunami">Tsunami</option><option value="drought">Drought</option></select>
<div class="row"><div><label>Population</label><input id="pop" type="number" min="1" value="50000"></div>
<div><label>Target period (days)</label><input id="tgt" type="number" min="1" value="30"></div></div></fieldset>
<fieldset><legend>Food &amp; water</legend>
<div class="row"><div><label>Food (meals)</label><input id="food" type="number" min="0" value="500000"></div>
<div><label>Water (liters)</label><input id="water" type="number" min="0" value="2000000"></div>
<div><label>Meals / person / day</label><input id="mpd" type="number" min="0.1" step="0.1" value="1"></div>
<div><label>Liters / person / day</label><input id="lpd" type="number" min="0.1" step="0.1" value="2"></div></div></fieldset>
<fieldset><legend>Medical &amp; shelter</legend>
<div class="row"><div><label>Medical kits</label><input id="kits" type="number" min="0" value="10000"></div>
<div><label>Doctors</label><input id="docs" type="number" min="0" value="100"></div></div>
<label>Shelter capacity</label><input id="shel" type="number" min="0" value="40000"></fieldset>
<fieldset><legend>Response &amp; energy</legend>
<div class="row"><div><label>Rescue teams</label><input id="resc" type="number" min="0" value="20"></div>
<div><label>Fuel (liters)</label><input id="fuel" type="number" min="0" value="100000"></div></div>
<label>Electricity (MWh)</label><input id="elec" type="number" min="0" value="600"></fieldset>
<div class="btns">
<div class="button-wrap red"><button id="go"><span>Calculate</span></button><div class="button-shadow"></div></div>
<div class="button-wrap"><button id="rst"><span>Reset</span></button><div class="button-shadow"></div></div>
</div>
</aside>
<div class="col">
<section class="card" id="results">
<h2><span class="tag">02</span>Results</h2>
<div class="hero"><div><div class="score" id="score">–</div><small style="color:var(--mute)">Overall survival score</small></div>
<div><span class="pill" id="risk">–</span><p style="margin:8px 0 0" id="crit"></p></div></div>
<div class="grid" id="cards"></div>
<ul class="alerts" id="alerts" style="margin-top:16px"></ul>
</section>
<section class="card" id="actions">
<h2><span class="tag">03</span>Recommendations</h2><ul id="recs"></ul>
<p class="note">Formulas: Food days = meals ÷ (population × meals/person/day) · Water days = liters ÷ (population × liters/person/day) · Doctors needed = population ÷ 1000 · Shelter deficit = people needing shelter − capacity. Disaster types apply preset multipliers (extra water use, supply losses, share displaced). Planning estimates only, not a substitute for official emergency guidance.</p>
</section>
</div>
</main>
<script>
// Disaster modifiers: f/w = extra food/water use, fl/wl = share of stock lost, s = share needing shelter, m = medical demand factor
var D={base:{f:1,w:1,fl:0,wl:0,s:1,m:1},flood:{f:1,w:1.2,fl:.15,wl:.3,s:.8,m:1.2},earthquake:{f:1,w:1.1,fl:.2,wl:.25,s:.9,m:1.5},hurricane:{f:1,w:1.1,fl:.2,wl:.2,s:.85,m:1.2},pandemic:{f:1.1,w:1.1,fl:0,wl:0,s:.3,m:2},wildfire:{f:1,w:1.3,fl:.1,wl:.1,s:.6,m:1.3},tsunami:{f:1,w:1.3,fl:.35,wl:.4,s:.95,m:1.5},drought:{f:1,w:1.5,fl:.05,wl:.4,s:.4,m:1}};
var ids=['pop','mpd','lpd','food','water','shel','kits','docs','resc','fuel','elec','tgt'],defs={};
ids.forEach(function(i){defs[i]=document.getElementById(i).value});
var $=function(i){return document.getElementById(i)},n=function(i){return Math.max(0,parseFloat($(i).value)||0)};
var f0=function(x){return Math.round(x).toLocaleString()},f1=function(x){return (Math.round(x*10)/10).toLocaleString()};
function cls(c){return c>=1?'ok':c>=.6?'warn':'bad'}
function col(c){return 'var(--'+cls(c)+')'}
function calc(){
 var d=D[$('dis').value],pop=Math.max(1,n('pop')),t=Math.max(1,n('tgt'));
 var foodStock=n('food')*(1-d.fl),waterStock=n('water')*(1-d.wl);
 var foodDays=foodStock/(pop*n('mpd')*d.f),waterDays=waterStock/(pop*n('lpd')*d.w);
 var docsNeeded=Math.ceil(pop/1000),docCov=n('docs')/docsNeeded;
 var kitCov=n('kits')/(pop*d.m);
 var needShel=pop*d.s,shelDef=Math.max(0,needShel-n('shel')),shelCov=n('shel')/needShel;
 var teamsNeeded=Math.ceil(pop/2500),teamCov=n('resc')/teamsNeeded;
 var fuelDays=n('fuel')/(n('resc')*50+pop*0.02),elecDays=n('elec')/(pop*0.0004);
 var R=[
  {k:'Food',cov:foodDays/t,main:f1(foodDays)+' days',sub:'of '+f0(foodStock)+' meals',w:.25},
  {k:'Water',cov:waterDays/t,main:f1(waterDays)+' days',sub:'of '+f0(waterStock)+' L',w:.25},
  {k:'Medical kits',cov:kitCov,main:f0(Math.min(kitCov,1)*100)+'%',sub:f0(n('kits'))+' kits for '+f0(pop*d.m)+' needed',w:.08},
  {k:'Doctors',cov:docCov,main:n('docs')+' / '+docsNeeded,sub:'doctors vs needed (pop ÷ 1000)',w:.07},
  {k:'Shelter',cov:shelCov,main:f0(Math.min(shelCov,1)*100)+'%',sub:shelDef>0?'deficit '+f0(shelDef)+' people':'capacity sufficient',w:.15},
  {k:'Rescue teams',cov:teamCov,main:n('resc')+' / '+teamsNeeded,sub:'teams vs needed (1 per 2,500)',w:.1},
  {k:'Fuel',cov:fuelDays/t,main:f1(fuelDays)+' days',sub:'generators + rescue vehicles',w:.05},
  {k:'Electricity',cov:elecDays/t,main:f1(elecDays)+' days',sub:'at basic-needs demand',w:.05}
 ];
 var score=0;R.forEach(function(r){score+=Math.min(r.cov,1)*r.w});score*=100;
 var crit=R.reduce(function(a,b){return b.cov<a.cov?b:a});
 render(R,score,crit,{foodDays:foodDays,waterDays:waterDays,foodStock:foodStock,waterStock:waterStock,pop:pop,d:d,t:t,docsNeeded:docsNeeded,shelDef:shelDef,kitNeed:pop*d.m,teamsNeeded:teamsNeeded,mpd:n('mpd'),lpd:n('lpd')});
}
function render(R,score,crit,x){
 $('score').textContent=f0(score)+'%';$('score').style.color=col(score/80);
 var rl=score>=80?['Low risk','ok']:score>=55?['Moderate risk','warn']:['High risk','bad'];
 $('risk').textContent=rl[0];$('risk').className='pill '+rl[1];
 $('crit').innerHTML='Critical resource: <b>'+crit.k+'</b> ('+f0(Math.min(crit.cov,9.99)*100)+'% of target)';
 $('cards').innerHTML=R.map(function(r){var c=Math.min(r.cov,1);return '<div class="m"><small>'+r.k+'</small><b>'+r.main+'</b><small>'+r.sub+'</small><div class="bar"><i style="width:'+c*100+'%;background:'+col(r.cov)+'"></i></div></div>'}).join('');
 var al=[],rc=[];
 R.forEach(function(r){if(r.cov<1)al.push((r.cov<.6?'Critical: ':'Warning: ')+r.k+' covers only '+f0(r.cov*100)+'% of the '+x.t+'-day target.')});
 if(x.shelDef>0)al.push('Shelter overflow: '+f0(x.shelDef)+' people have no shelter space.');
 $('alerts').innerHTML=al.length?al.map(function(a){return '<li>'+a+'</li>'}).join(''):'<li style="color:var(--ok)">No critical shortages for the target period.</li>';
 if(x.foodDays<x.t)rc.push('Prioritize food distribution: add about '+f0(x.pop*x.mpd*x.d.f*x.t-x.foodStock)+' meals, or ration to extend supply.');
 if(x.waterDays<x.t)rc.push('Increase water supply by about '+f0(x.pop*x.lpd*x.d.w*x.t-x.waterStock)+' L, and set up purification units.');
 if(x.shelDef>0)rc.push('Expand shelter capacity by at least '+f0(x.shelDef)+' places (tents, schools, community halls).');
 if(R[2].cov<1)rc.push('Stock about '+f0(x.kitNeed-n('kits'))+' more medical kits.');
 if(R[3].cov<1)rc.push('Deploy additional medical teams: '+f0(x.docsNeeded-n('docs'))+' more doctors needed.');
 if(R[5].cov<1)rc.push('Add '+f0(x.teamsNeeded-n('resc'))+' rescue teams to speed up response.');
 if(R[6].cov<1||R[7].cov<1)rc.push('Secure more fuel and power, and reduce non-essential electricity use.');
 if(!rc.length)rc.push('Resources are sufficient. Keep monitoring consumption and maintain reserves.');
 $('recs').innerHTML=rc.map(function(a){return '<li>'+a+'</li>'}).join('');
}
$('go').onclick=calc;
$('dis').onchange=calc;
$('rst').onclick=function(){ids.forEach(function(i){$(i).value=defs[i]});$('dis').value='base';calc()};
calc();
</script>
</body>
</html>

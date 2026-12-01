[The Hurlyburly Hunt.html](https://github.com/user-attachments/files/35532361/The.Hurlyburly.Hunt.html)
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>The Hurlyburly Hunt</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IM+Fell+English+SC&family=IM+Fell+English:ital@0;1&family=Inter:wght@400;500;600&display=swap">
<style>
/* Layout: one column of play (clue card) beside a scoreboard; a seven-stop trail runs across the top.
   Look: cold fog-slate ground, heather accent for action, tarnished gold only for relics and points. */
:root{
  --bg:#e6eae7; --surface:#f3f6f4; --surface2:#dbe2de; --line:#bcc7c1;
  --ink:#151a1f; --muted:#4e5b64;
  --accent:#5a49a6; --on-accent:#ffffff;
  --gold:#85600f; --gold-soft:#eadfbd;
  --bad:#9e2f2a; --bad-soft:#f1d8d5; --good:#2c6a40; --good-soft:#d6e9db;
  --p0:#5a49a6; --p1:#85600f; --p2:#2c6a40; --p3:#2f6f94; --pw:#4e5b64; --on-p:#ffffff;
  --display:"IM Fell English SC","Iowan Old Style",Georgia,serif;
  --serif:"IM Fell English","Iowan Old Style",Georgia,serif;
  --ui:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#111418; --surface:#1a1f25; --surface2:#232a32; --line:#36414c;
    --ink:#e7e3d8; --muted:#9ba6ab;
    --accent:#a495e0; --on-accent:#14121b;
    --gold:#d2ab5a; --gold-soft:#3b3220;
    --bad:#e0675f; --bad-soft:#3a1f1e; --good:#7fbf8d; --good-soft:#1f3326;
    --p0:#a495e0; --p1:#d2ab5a; --p2:#7fbf8d; --p3:#79b6d6; --pw:#9ba6ab; --on-p:#14121b;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#111418; --surface:#1a1f25; --surface2:#232a32; --line:#36414c;
  --ink:#e7e3d8; --muted:#9ba6ab;
  --accent:#a495e0; --on-accent:#14121b;
  --gold:#d2ab5a; --gold-soft:#3b3220;
  --bad:#e0675f; --bad-soft:#3a1f1e; --good:#7fbf8d; --good-soft:#1f3326;
  --p0:#a495e0; --p1:#d2ab5a; --p2:#7fbf8d; --p3:#79b6d6; --pw:#9ba6ab; --on-p:#14121b;
  color-scheme:dark;
}
*{box-sizing:border-box}
body{
  background:var(--bg);color:var(--ink);font:16px/1.55 var(--ui);
  padding-block:20px 48px;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
}
.wrap{max-width:1040px;margin:0 auto}
h1,h2,h3,h4{margin:0;font-weight:400}
p{margin:0 0 .8em}
button{font:inherit}
.kicker{font-size:.72rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);font-weight:500}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}

/* header */
.top{display:flex;align-items:flex-end;justify-content:space-between;gap:12px;flex-wrap:wrap;padding-bottom:14px;border-bottom:1px solid var(--line)}
h1{font:400 clamp(1.9rem,5vw,2.8rem)/1.05 var(--display);letter-spacing:.03em}
.top .kicker{margin-top:6px}

/* buttons */
.btn{display:inline-block;padding:10px 20px;border-radius:4px;border:1px solid var(--accent);background:var(--accent);color:var(--on-accent);font-weight:600;font-size:.95rem;cursor:pointer}
.btn:hover{filter:brightness(1.08)}
.btn.ghost{background:transparent;color:var(--accent)}
.btn.small{padding:6px 12px;font-size:.85rem}
.btn:focus-visible,.opt:focus-visible,summary:focus-visible,.blank:focus-visible,select:focus-visible,.nm-in:focus-visible{outline:3px solid var(--accent);outline-offset:2px}

/* trail */
.trail{list-style:none;display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:6px;margin:18px 0 20px;padding:0}
.trail li{position:relative;text-align:center;font-size:.72rem;line-height:1.25;color:var(--muted)}
.trail li:not(:first-child)::before{content:"";position:absolute;top:17px;right:50%;width:calc(100% + 6px);height:1.5px;background:var(--line)}
.trail .node{position:relative;z-index:1;display:grid;place-items:center;width:34px;height:34px;margin:0 auto 5px;border:1.5px solid var(--line);border-radius:50%;background:var(--surface);font:400 .95rem var(--display);color:var(--muted)}
.trail .done .node{background:var(--gold-soft);border-color:var(--gold);color:var(--gold)}
.trail .now .node{border-color:var(--accent);color:var(--accent);box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 28%,transparent)}
.trail .now{color:var(--ink)}
@media (max-width:560px){.trail .lbl{display:none}}

/* cards */
.card{background:var(--surface);border:1px solid var(--line);border-radius:5px;padding:20px}
@media (prefers-reduced-motion:no-preference){.card{animation:rise .25s ease-out}@keyframes rise{from{opacity:.4;transform:translateY(5px)}to{opacity:1;transform:none}}}
.stage{display:grid;grid-template-columns:minmax(0,1fr) 250px;gap:20px;align-items:start}
@media (max-width:780px){.stage{grid-template-columns:minmax(0,1fr)}.board{order:-1}}
.meta{display:flex;justify-content:space-between;gap:12px;align-items:flex-start;flex-wrap:wrap;margin-bottom:14px}
.meta h2{font:400 1.45rem/1.2 var(--display);margin-top:3px}
.place{color:var(--muted);font-size:.95rem;font-family:var(--serif);font-style:italic;text-transform:none}
.count{font-size:.85rem;color:var(--muted);white-space:nowrap}

.turn{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin:0 0 14px;padding:10px 12px;border:1px solid var(--line);border-radius:4px;background:var(--surface2);font-weight:600;min-height:46px}
.turn small{font-weight:400;color:var(--muted)}
.badge{display:inline-block;font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600;border:1px solid var(--line);border-radius:3px;padding:2px 8px;color:var(--muted)}
.prompt,.line{font:400 1.4rem/1.4 var(--serif);margin:12px 0 18px;text-wrap:pretty}
.line{font-size:1.65rem;line-height:1.7}
.blank{font:inherit;color:var(--accent);background:transparent;border:0;border-bottom:2px solid var(--accent);width:9ch;text-align:center;padding:0 4px;border-radius:0}
.blank:disabled{opacity:.5}
mark.ans{background:var(--good-soft);color:var(--good);padding:0 6px;border-radius:3px;font-style:italic}

.opts{display:grid;gap:10px;margin:0 0 16px}
.opt{display:grid;grid-template-columns:28px minmax(0,1fr);gap:10px;align-items:start;width:100%;text-align:left;padding:12px 14px;border:1px solid var(--line);border-radius:4px;background:var(--surface);color:var(--ink);cursor:pointer;font-size:1rem}
.opt:hover:not([disabled]){border-color:var(--accent)}
.opt .k{display:grid;place-items:center;width:24px;height:24px;border:1px solid var(--line);border-radius:50%;font-size:.78rem;font-weight:600;color:var(--muted)}
.opt[disabled]{cursor:default}
.opt.good{border-color:var(--good);background:var(--good-soft)}
.opt.good .k{background:var(--good);border-color:var(--good);color:var(--surface)}
.opt.bad{border-color:var(--bad);background:var(--bad-soft)}
.opt.bad .k{background:var(--bad);border-color:var(--bad);color:var(--surface)}
.opt.gone{opacity:.35;text-decoration:line-through}

.actions{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:6px}
.timer{height:6px;background:var(--surface2);border-radius:3px;overflow:hidden;flex:1 1 120px;min-width:80px}
.timer i{display:block;height:100%;width:100%;background:var(--accent)}
.timer.low i{background:var(--bad)}
.timerrow{display:flex;align-items:center;gap:10px;margin:0 0 14px;font-size:.85rem;color:var(--muted)}
.hint{font-size:.95rem;color:var(--muted);margin:-6px 0 14px}
.verdict{margin-top:14px;padding:10px 14px;border-left:3px solid var(--line);background:var(--surface2)}
.verdict p{margin:.15em 0}
.why{font:400 1.1rem/1.5 var(--serif);margin:12px 0 16px}
.wait{color:var(--muted);font-style:italic;font-family:var(--serif);font-size:1.1rem}

/* players */
.chip{display:inline-grid;place-items:center;width:26px;height:26px;border-radius:50%;background:var(--c);color:var(--on-p);font:600 .8rem var(--ui);flex:none}
.board{background:var(--surface);border:1px solid var(--line);border-radius:5px;padding:14px 16px}
.board h2{font:400 1.05rem var(--display);letter-spacing:.06em;margin-bottom:8px}
.board ol{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.board li{display:grid;grid-template-columns:26px minmax(0,1fr) auto;gap:4px 10px;align-items:center;padding:6px 8px;border-radius:4px;border:1px solid transparent}
.board li.up{border-color:var(--accent);background:var(--surface2)}
.board .nm{font-weight:600;overflow-wrap:anywhere}
.board .pts{font:400 1.3rem var(--display);color:var(--gold)}
.board .sub{grid-column:2 / 4;font-size:.78rem;color:var(--muted);margin-top:-4px}

/* setup */
.setup{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,1fr);gap:20px;align-items:start}
@media (max-width:820px){.setup{grid-template-columns:minmax(0,1fr)}}
fieldset{border:0;margin:0 0 20px;padding:0;min-width:0}
legend{padding:0;margin-bottom:8px;font:400 1.1rem var(--display);letter-spacing:.04em}
.pills{display:flex;gap:8px;flex-wrap:wrap}
.pill{position:relative}
.pill input{position:absolute;opacity:0;pointer-events:none}
.pill span{display:block;padding:8px 14px;border:1px solid var(--line);border-radius:4px;background:var(--surface);cursor:pointer;font-size:.92rem}
.pill input:checked + span{background:var(--accent);border-color:var(--accent);color:var(--on-accent);font-weight:600}
.pill input:focus-visible + span{outline:3px solid var(--accent);outline-offset:2px}
.names{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:8px;margin-top:12px}
.nm-in,select{font:inherit;width:100%;padding:9px 10px;border:1px solid var(--line);border-radius:4px;background:var(--surface);color:var(--ink)}
.rival{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
.rival label{display:flex;gap:8px;align-items:center;cursor:pointer}
.rival input[type=checkbox]{accent-color:var(--accent);width:18px;height:18px}
.rival select{width:auto}
.how ol{margin:0;padding-left:1.2em}
.how li{margin-bottom:.6em}
.how h2,.recap h2,.final h2{font:400 1.45rem var(--display);margin-bottom:10px}
details{margin-top:20px;border:1px solid var(--line);border-radius:5px;background:var(--surface);padding:10px 14px}
summary{cursor:pointer;font-weight:600}
details h4{font:400 1.05rem var(--display);margin:14px 0 4px}
details ol{margin:0;padding-left:1.3em;font-size:.9rem}
details li{margin-bottom:4px}

/* recap + final */
.seal{display:grid;place-items:center;width:84px;height:84px;border-radius:50%;background:var(--gold-soft);border:2px solid var(--gold);box-shadow:inset 0 0 0 5px var(--gold-soft),inset 0 0 0 6.5px var(--gold);font:400 2rem var(--display);color:var(--gold);flex:none}
.seal.lost{background:transparent;border-style:dashed;box-shadow:none;color:var(--muted);border-color:var(--line)}
.relic{display:flex;gap:16px;align-items:center;margin:14px 0}
.relic-name{font:400 1.4rem var(--display);margin:0 0 2px}
table{width:100%;border-collapse:collapse;margin:8px 0 18px;font-size:.95rem}
th,td{text-align:left;padding:7px 8px;border-bottom:1px solid var(--line)}
th{font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);font-weight:500}
td.n,th.n{text-align:right;font-variant-numeric:tabular-nums}
.final{display:grid;gap:20px}
.cabinet{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:14px}
.cab{display:flex;gap:10px;align-items:center;font-size:.85rem}
.cab .seal{width:52px;height:52px;font-size:1.2rem;box-shadow:inset 0 0 0 3px var(--gold-soft),inset 0 0 0 4px var(--gold)}
.cab.lostc .seal{box-shadow:none}
.cab b{display:block;font-weight:600}
.cab span.who{color:var(--muted)}
.bars{display:grid;gap:8px}
.barrow{display:grid;grid-template-columns:150px minmax(0,1fr) 64px;gap:10px;align-items:center;font-size:.9rem}
@media (max-width:560px){.barrow{grid-template-columns:90px minmax(0,1fr) 54px}}
.bar{height:10px;background:var(--surface2);border-radius:5px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--accent)}
.bar i.low{background:var(--bad)}
.review{display:grid;gap:12px}
.review article{border-left:3px solid var(--bad);padding:2px 0 2px 12px}
.review .q{font:400 1.1rem/1.4 var(--serif);margin:0 0 4px}
.review .a{margin:0 0 4px;font-size:.92rem}
.review .a strong{color:var(--good)}
.review .w{margin:0;font-size:.9rem;color:var(--muted)}
.copybox{width:100%;min-height:150px;margin-top:10px;font:.85rem/1.4 ui-monospace,Menlo,monospace;background:var(--surface2);color:var(--ink);border:1px solid var(--line);border-radius:4px;padding:8px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
</style>

<div class="wrap">
  <header class="top">
    <div>
      <h1>The Hurlyburly Hunt</h1>
      <p class="kicker">Macbeth, Act 1 · a scavenger hunt in seven scenes</p>
    </div>
    <button class="btn ghost small" id="quit" data-act="quit" hidden>End hunt</button>
  </header>
  <main id="app"></main>
</div>

<script>
(function(){
"use strict";

/* ---------- helpers ---------- */
var app=document.getElementById("app");
var quitBtn=document.getElementById("quit");
function $(s,r){return (r||document).querySelector(s);}
function esc(s){return String(s).replace(/[&<>"']/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c];});}
function shuffle(a){var b=a.slice();for(var i=b.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=b[i];b[i]=b[j];b[j]=t;}return b;}
function norm(s){return String(s).toLowerCase().replace(/[^a-z-]/g,"");}
function promptText(q){return q.t==="fill"?q.pre+"_____"+q.post:q.q;}
function answerText(q){return q.t==="fill"?q.a[0]:q.o[0];}
function totalClues(per){return SCENES.reduce(function(n,s){return n+Math.min(s.qs.length,per);},0);}
function chip(p){return '<span class="chip" style="--c:var(--'+(p.rival?"pw":"p"+p.k)+')" aria-hidden="true">'+(p.rival?"W":p.k+1)+'</span>';}

var cfg={count:2,names:["","","",""],rival:false,level:"seer",len:"standard",timer:0};
var G=null,T=null;
function clearTimer(){if(T){clearInterval(T);T=null;}}

/* ---------- setup ---------- */
function pill(name,val,label,checked){
  return '<label class="pill"><input type="radio" name="'+name+'" value="'+val+'"'+(checked?" checked":"")+'><span>'+label+'</span></label>';
}
function setupHTML(){
  var names="";
  for(var i=0;i<cfg.count;i++){
    names+='<label><span class="sr">Name for player '+(i+1)+'</span><input class="nm-in" data-n="'+i+'" maxlength="20" placeholder="Player '+(i+1)+'" value="'+esc(cfg.names[i])+'"></label>';
  }
  var key=SCENES.map(function(s){
    return '<h4>Scene '+s.roman+': '+esc(s.title)+'</h4><ol>'+s.qs.map(function(q){
      return '<li>'+esc(promptText(q))+' <strong>'+esc(answerText(q))+'</strong></li>';
    }).join("")+'</ol>';
  }).join("");
  return '<div class="setup" style="margin-top:6px">'+
  '<section class="card">'+
    '<fieldset><legend>Who is hunting?</legend><div class="pills" role="radiogroup">'+
      [1,2,3,4].map(function(n){return pill("count",n,n===1?"1 player":n+" players or teams",cfg.count===n);}).join("")+
    '</div><div class="names">'+names+'</div></fieldset>'+
    '<fieldset><legend>Computer rival</legend><div class="rival">'+
      '<label><input type="checkbox" id="rival"'+(cfg.rival?" checked":"")+'> Add the Weird Sisters</label>'+
      '<label><span class="sr">Rival level</span><select id="level"'+(cfg.rival?"":" disabled")+'>'+
        Object.keys(LEVELS).map(function(k){return '<option value="'+k+'"'+(cfg.level===k?" selected":"")+'>'+LEVELS[k].label+'</option>';}).join("")+
      '</select></label></div></fieldset>'+
    '<fieldset><legend>Length of the hunt</legend><div class="pills" role="radiogroup">'+
      pill("len","quick","Quick · "+totalClues(PER.quick)+" clues",cfg.len==="quick")+
      pill("len","standard","Standard · "+totalClues(PER.standard)+" clues",cfg.len==="standard")+
      pill("len","full","Full · "+totalClues(PER.full)+" clues",cfg.len==="full")+
    '</div></fieldset>'+
    '<fieldset><legend>Clue timer</legend><div class="pills" role="radiogroup">'+
      pill("timer",0,"Off",cfg.timer===0)+pill("timer",30,"30 seconds",cfg.timer===30)+pill("timer",60,"60 seconds",cfg.timer===60)+
    '</div></fieldset>'+
    '<button class="btn" data-act="start">Begin the hunt</button>'+
  '</section>'+
  '<section class="card how"><h2>How the hunt works</h2><ol>'+
    '<li>Each scene of Act 1 is a stop on the trail. Clues ask what happens, who speaks, and what the lines mean.</li>'+
    '<li>Answer right for 3 points, or 2 if you use a hint. Miss it and the next player gets a steal for 1 point.</li>'+
    '<li>The top scorer in a scene claims its relic for 2 bonus points. Playing alone, get half the clues right to claim it.</li>'+
    '<li>At the end, a comprehension report shows accuracy by scene and the clues to review.</li>'+
    '<li>One screen, one keyboard: pass it around the room.</li>'+
  '</ol></section></div>'}
}

/* ---------- game flow ---------- */
function startGame(){
  var parts=[];
  for(var i=0;i<cfg.count;i++){parts.push({k:i,name:cfg.names[i].trim()||"Player "+(i+1),rival:false,score:0,sc:0,relics:[]});}
  if(cfg.rival){parts.push({k:4,name:"The Weird Sisters",rival:true,score:0,sc:0,relics:[]});}
  var per=PER[cfg.len],clues=[];
  SCENES.forEach(function(s,si){s.qs.slice(0,per).forEach(function(q,qi){clues.push({si:si,qi:qi,q:q});});});
  G={parts:parts,clues:clues,i:0,log:[],screen:"play",cur:null,recap:null,relicBy:{}};
  beginClue();
}
function beginClue(){
  var clue=G.clues[G.i],q=clue.q,n=G.parts.length,ai=G.i%n;
  G.cur={clue:clue,active:G.parts[ai],stealer:n>1?G.parts[(ai+1)%n]:null,phase:"ask",hint:false,removed:[],wrong:[],events:[],deadline:null,
    opts:q.o?shuffle(q.o.map(function(t,i){return {t:t,ok:i===0};})):null};
  G.screen="play";
  render(true);kick();
}
function whoNow(){var c=G.cur;return c.phase==="steal"?c.stealer:c.active;}
function kick(){
  var c=G.cur;
  if(!G||G.screen!=="play"||!c||c.phase==="result")return;
  var who=whoNow();
  if(who.rival){
    var ph=c.phase;
    setTimeout(function(){if(G&&G.cur===c&&c.phase===ph)rivalMove();},1500);
  }else if(cfg.timer){
    if(!c.deadline)c.deadline=Date.now()+cfg.timer*1000;
    startTimer();
  }
}
function startTimer(){
  var c=G.cur,bar=$(".timer i"),lab=$(".timer-lab"),box=$(".timer");
  if(!bar)return;
  var total=cfg.timer*1000;
  clearTimer();
  T=setInterval(function(){
    var left=c.deadline-Date.now();
    if(left<=0){clearTimer();resolve(whoNow(),false,c.phase==="steal",null,true);return;}
    bar.style.width=(left/total*100)+"%";
    lab.textContent=Math.ceil(left/1000)+"s";
    box.classList.toggle("low",left<6000);
  },100);
}
function rivalMove(){
  var c=G.cur,isSteal=c.phase==="steal",who=isSteal?c.stealer:c.active;
  var p=LEVELS[cfg.level].p*(isSteal?0.85:1),ok=Math.random()<p,val;
  if(c.opts){
    var corr=c.opts.findIndex(function(o){return o.ok;});
    var wrongs=c.opts.map(function(o,i){return i;}).filter(function(i){return !c.opts[i].ok&&c.wrong.indexOf(i)<0;});
    val=ok?corr:wrongs[Math.floor(Math.random()*wrongs.length)];
  }else{val=ok?c.clue.q.a[0]:"";}
  resolve(who,ok,isSteal,val,false);
}
function resolve(who,ok,isSteal,val,timedOut){
  clearTimer();
  var c=G.cur,pts=ok?(isSteal?1:(c.hint?2:3)):0;
  if(ok){who.score+=pts;who.sc+=pts;c.phase="result";}
  else if(!isSteal&&c.stealer){c.phase="steal";}
  else{c.phase="result";}
  c.deadline=null;
  if(typeof val==="number"){c.wrong.indexOf(val)<0&&!ok&&c.wrong.push(val);}
  c.events.push({who:who,ok:ok,pts:pts,isSteal:isSteal,timedOut:timedOut,val:val});
  if(!who.rival)G.log.push({si:c.clue.si,qi:c.clue.qi,ok:ok,isSteal:isSteal});
  render(false);kick();
}
function submitMC(i){
  var c=G.cur;
  if(!c||c.phase==="result"||whoNow().rival)return;
  resolve(whoNow(),c.opts[i].ok,c.phase==="steal",i,false);
}
function submitFill(){
  var inp=$("#fillIn"),c=G.cur;
  if(!inp||!inp.value.trim()||c.phase==="result"||whoNow().rival)return;
  var ok=c.clue.q.a.indexOf(norm(inp.value))>=0;
  resolve(whoNow(),ok,c.phase==="steal",inp.value.trim(),false);
}
function useHint(){
  var c=G.cur;
  if(c.phase!=="ask"||c.hint)return;
  var inp=$("#fillIn"),keep=inp?inp.value:"";
  c.hint=true;
  if(c.opts){c.removed=shuffle(c.opts.map(function(o,i){return i;}).filter(function(i){return !c.opts[i].ok;})).slice(0,2);}
  render(false);
  var n=$("#fillIn");if(n){n.value=keep;n.focus();}
  startTimer();
}
function nextClue(){
  var prev=G.cur.clue.si;
  G.i++;
  var end=G.i>=G.clues.length;
  if(!end&&G.clues[G.i].si===prev){beginClue();}else{finishScene(prev,end);}
}
function finishScene(si,end){
  var parts=G.parts,n=G.clues.filter(function(x){return x.si===si;}).length,winners=[];
  if(parts.length===1){
    var right=G.log.filter(function(l){return l.si===si&&l.ok;}).length;
    if(right*2>=n)winners=[parts[0]];
  }else{
    var top=Math.max.apply(null,parts.map(function(p){return p.sc;}));
    if(top>0)winners=parts.filter(function(p){return p.sc===top;});
  }
  winners.forEach(function(w){w.relics.push(si);w.score+=2;});
  G.relicBy[si]=winners.slice();
  G.recap={si:si,winners:winners,end:end,rows:parts.map(function(p){return {p:p,sc:p.sc};})};
  G.screen="recap";
  render(true);
}
function continueHunt(){
  if(G.recap.end){G.screen="final";render(true);return;}
  G.parts.forEach(function(p){p.sc=0;});
  beginClue();
}

/* ---------- rendering ---------- */
function trailHTML(){
  var cur=G.screen==="final"?99:(G.screen==="recap"?G.recap.si+1:G.cur.clue.si);
  return '<ol class="trail" aria-label="Hunt trail">'+SCENES.map(function(s,i){
    var cls=i<cur?"done":(i===cur?"now":"");
    var st=i<cur?"complete":(i===cur?"current":"ahead");
    return '<li class="'+cls+'"'+(i===cur?' aria-current="step"':"")+'><span class="node">'+s.roman+'</span><span class="lbl">'+esc(s.title)+'</span><span class="sr">Scene '+s.roman+', '+st+'</span></li>';
  }).join("")+'</ol>';
}
function boardHTML(){
  var c=G.cur,w=(G.screen==="play"&&c.phase!=="result")?whoNow():null;
  return '<aside class="board" aria-label="Scoreboard"><h2>Scoreboard</h2><ol>'+G.parts.map(function(p){
    var up=w===p;
    return '<li class="'+(up?"up":"")+'">'+chip(p)+'<span class="nm">'+esc(p.name)+'</span><span class="pts">'+p.score+'</span>'+
      '<span class="sub">'+(up?(c.phase==="steal"?"Steal chance":"Up now"):p.relics.length+(p.relics.length===1?" relic":" relics"))+'</span></li>';
  }).join("")+'</ol></aside>';
}
function playHTML(){
  var c=G.cur,q=c.clue.q,sc=SCENES[c.clue.si];
  var group=G.clues.filter(function(x){return x.si===c.clue.si;}),num=group.indexOf(c.clue)+1;
  var res=c.phase==="result",who=whoNow(),thinking=!res&&who.rival;
  var turn;
  if(res){turn='<span>Clue settled</span>';}
  else if(c.phase==="steal"){turn=chip(who)+'<span>'+esc(who.name)+', steal it for 1 point</span>';}
  else{turn=chip(who)+'<span>'+esc(who.name)+(who.rival?" are up":", you're up")+'</span>';}
  var body="";
  if(q.t==="fill"){
    if(res){
      body='<p class="line">'+esc(q.pre)+'<mark class="ans">'+esc(q.a[0])+'</mark>'+esc(q.post)+'</p>';
    }else{
      body='<p class="line">'+esc(q.pre)+'<input class="blank" id="fillIn" autocomplete="off" autocapitalize="off" spellcheck="false" aria-label="Missing word"'+(thinking?" disabled":"")+'>'+esc(q.post)+'</p>';
      if(c.hint)body+='<p class="hint">Hint: '+esc(q.hint)+'</p>';
    }
  }else{
    body='<p class="prompt">'+esc(q.q)+'</p><div class="opts">'+c.opts.map(function(o,i){
      var cls="opt";
      if(res&&o.ok)cls+=" good";else if(c.wrong.indexOf(i)>=0)cls+=" bad";else if(!res&&c.removed.indexOf(i)>=0)cls+=" gone";
      var dis=res||thinking||c.wrong.indexOf(i)>=0||c.removed.indexOf(i)>=0;
      return '<button class="'+cls+'" data-act="opt" data-i="'+i+'"'+(dis?" disabled":"")+'><span class="k">'+"ABCD"[i]+'</span><span>'+esc(o.t)+'</span></button>';
    }).join("")+'</div>';
  }
  var controls="";
  if(thinking){controls='<p class="wait">The Weird Sisters ponder, muttering over the cauldron…</p>';}
  else if(!res){
    var timer=cfg.timer?'<div class="timerrow"><div class="timer" role="presentation"><i></i></div><span class="timer-lab">'+cfg.timer+'s</span></div>':"";
    var btns='<div class="actions">';
    if(q.t==="fill")btns+='<button class="btn" data-act="submit">Check my answer</button>';
    if(c.phase==="ask"&&!c.hint)btns+='<button class="btn ghost" data-act="hint">Use a hint (−1 point)</button>';
    btns+='</div>';
    controls=timer+btns;
  }
  var lines=c.events.map(function(e){
    var nm='<strong>'+esc(e.who.name)+'</strong>';
    if(e.ok)return '<p>'+nm+' got it: +'+e.pts+(e.isSteal?" (steal)":"")+'.</p>';
    var guess=(typeof e.val==="string"&&e.val)?' (“'+esc(e.val)+'”)':"";
    var pass=(!res&&c.stealer&&!e.isSteal)?" The clue passes to "+esc(c.stealer.name)+".":"";
    return '<p>'+nm+(e.timedOut?" ran out of time":" missed it")+guess+'.'+pass+'</p>';
  });
  if(res&&!c.events.some(function(e){return e.ok;}))lines.push("<p>Nobody found it this time.</p>");
  var verdict=lines.length?'<div class="verdict" aria-live="polite">'+lines.join("")+'</div>':'<div aria-live="polite"></div>';
  var after="";
  if(res){
    var nxt=G.clues[G.i+1],last=!nxt||nxt.si!==c.clue.si;
    after='<p class="why">'+esc(q.why)+'</p><button class="btn" data-act="next">'+(last?"Finish the scene":"Next clue")+'</button>';
  }
  return '<div class="stage"><section class="card" aria-labelledby="ct">'+
    '<div class="meta"><div><div class="kicker">Act 1, Scene '+sc.roman+'</div><h2 id="ct">'+esc(sc.title)+' <span class="place">'+esc(sc.place)+'</span></h2></div><div class="count">Clue '+num+' of '+group.length+'</div></div>'+
    '<div class="turn">'+turn+'</div><span class="badge">'+TYPE[q.t]+'</span>'+body+controls+verdict+after+
    '</section>'+boardHTML()+'</div>';
}
function recapHTML(){
  var r=G.recap,sc=SCENES[r.si];
  var names=r.winners.map(function(w){return esc(w.name);}).join(" and ");
  var rows=r.rows.map(function(x){return '<tr><td>'+chip(x.p)+' '+esc(x.p.name)+'</td><td class="n">'+x.sc+'</td></tr>';}).join("");
  return '<section class="card recap"><div class="kicker">Scene '+sc.roman+' complete</div><h2>'+esc(sc.title)+'</h2>'+
    '<div class="relic"><div class="seal'+(r.winners.length?"":" lost")+'" aria-hidden="true">'+sc.roman+'</div><div>'+
    '<div class="kicker">Relic</div><p class="relic-name">'+esc(sc.relic)+'</p>'+
    '<p>'+(r.winners.length?'Claimed by '+names+' for 2 bonus points.':'Unclaimed. Nobody scored enough to find it.')+'</p></div></div>'+
    '<p class="why">'+esc(sc.recap)+'</p>'+
    '<table><thead><tr><th>Scene points</th><th class="n">Points</th></tr></thead><tbody>'+rows+'</tbody></table>'+
    '<button class="btn" data-act="cont">'+(r.end?"See the results":"On to Scene "+SCENES[r.si+1].roman)+'</button></section>';
}
function stats(){
  var by=SCENES.map(function(){return {n:0,ok:0};}),tot={n:0,ok:0};
  G.log.forEach(function(l){by[l.si].n++;tot.n++;if(l.ok){by[l.si].ok++;tot.ok++;}});
  var missed=[],seen={};
  G.log.forEach(function(l){
    if(l.ok)return;
    var k=l.si+"-"+l.qi;
    if(seen[k])return;seen[k]=1;
    missed.push({si:l.si,qi:l.qi,q:SCENES[l.si].qs[l.qi]});
  });
  missed.sort(function(a,b){return a.si-b.si||a.qi-b.qi;});
  return {by:by,tot:tot,missed:missed};
}
function pct(o){return o.n?Math.round(o.ok/o.n*100):null;}
function ranked(){return G.parts.slice().sort(function(a,b){return b.score-a.score||b.relics.length-a.relics.length;});}
function finalHTML(){
  var rk=ranked(),st=stats(),top=rk[0];
  var winners=rk.filter(function(p){return p.score===top.score&&p.relics.length===top.relics.length;});
  var head=G.parts.length===1?"You finished with "+top.score+" points.":(winners.length>1?"A tie: "+winners.map(function(w){return esc(w.name);}).join(" and ")+".":esc(top.name)+" wins the hunt.");
  var table=rk.map(function(p,i){return '<tr><td>'+(i+1)+'</td><td>'+chip(p)+' '+esc(p.name)+'</td><td class="n">'+p.relics.length+'</td><td class="n">'+p.score+'</td></tr>';}).join("");
  var cab=SCENES.map(function(s,i){
    var w=(G.relicBy[i]||[]);
    return '<div class="cab'+(w.length?"":" lostc")+'"><div class="seal'+(w.length?"":" lost")+'" aria-hidden="true">'+s.roman+'</div><div><b>'+esc(s.relic)+'</b><span class="who">'+(w.length?w.map(function(x){return esc(x.name);}).join(", "):"Unclaimed")+'</span></div></div>';
  }).join("");
  var bars=SCENES.map(function(s,i){
    var o=st.by[i],p=pct(o);
    return '<div class="barrow"><span>'+s.roman+'. '+esc(s.title)+'</span><div class="bar"><i class="'+(p!==null&&p<60?"low":"")+'" style="width:'+(p===null?0:p)+'%"></i></div><span>'+(p===null?"n/a":p+"%")+'</span></div>';
  }).join("");
  var rev=st.missed.length?st.missed.map(function(m){
    return '<article><p class="kicker">Scene '+SCENES[m.si].roman+'</p><p class="q">'+esc(promptText(m.q))+'</p><p class="a">Answer: <strong>'+esc(answerText(m.q))+'</strong></p><p class="w">'+esc(m.q.why)+'</p></article>';
  }).join(""):'<p>No human answer was missed. Every clue was solved on the first try or by a steal.</p>';
  var overall=pct(st.tot);
  return '<div class="final"><section class="card"><div class="kicker">The hunt is over</div><h2>'+head+'</h2>'+
    '<table><thead><tr><th>#</th><th>Player</th><th class="n">Relics</th><th class="n">Points</th></tr></thead><tbody>'+table+'</tbody></table>'+
    '<div class="row"><button class="btn" data-act="again">Hunt again</button><button class="btn ghost" data-act="new">Change settings</button><button class="btn ghost" data-act="copy">Copy results</button><span id="copystatus" aria-live="polite"></span></div>'+
    '<div id="copyarea"></div></section>'+
    '<section class="card"><h2>Relics found</h2><div class="cabinet">'+cab+'</div></section>'+
    '<section class="card"><h2>Comprehension report</h2><p>'+(overall===null?"No human answers were recorded.":"Players answered "+st.tot.ok+" of "+st.tot.n+" attempts correctly ("+overall+"%). Scenes under 60% are shown in red.")+'</p><div class="bars">'+bars+'</div></section>'+
    '<section class="card"><h2>Clues to review ('+st.missed.length+')</h2><div class="review">'+rev+'</div></section></div>';
}
function render(top){
  clearTimer();
  if(!G){quitBtn.hidden=true;app.innerHTML=setupHTML();return;}
  quitBtn.hidden=false;quitBtn.textContent="End hunt";
  var body=G.screen==="play"?playHTML():(G.screen==="recap"?recapHTML():finalHTML());
  app.innerHTML=trailHTML()+body;
  if(top){try{window.scrollTo(0,0);}catch(e){}}
  if(G.screen==="play"){
    var c=G.cur;
    if(c.phase!=="result"&&!whoNow().rival){
      var f=$("#fillIn")||$(".opt:not([disabled])");
      if(f)try{f.focus({preventScroll:true});}catch(e){}
    }
  }
}

/* ---------- results text ---------- */
function resultsText(){
  var rk=ranked(),st=stats(),o=pct(st.tot);
  var t="The Hurlyburly Hunt (Macbeth, Act 1)\n\nScores\n"+rk.map(function(p){return p.name+": "+p.score+" points, "+p.relics.length+" relics";}).join("\n");
  t+="\n\nComprehension: "+(o===null?"no human answers":st.tot.ok+" of "+st.tot.n+" ("+o+"%)")+"\n"+SCENES.map(function(s,i){var p=pct(st.by[i]);return "Scene "+s.roman+" "+s.title+": "+(p===null?"n/a":p+"%");}).join("\n");
  if(st.missed.length){t+="\n\nClues to review\n"+st.missed.map(function(m){return "Scene "+SCENES[m.si].roman+": "+promptText(m.q)+" -> "+answerText(m.q);}).join("\n");}
  return t;
}
function copyResults(){
  var text=resultsText(),st=$("#copystatus");
  function fallback(){
    var area=$("#copyarea");
    area.innerHTML='<textarea class="copybox" id="cbox" readonly aria-label="Results text"></textarea>';
    var b=$("#cbox");b.value=text;b.focus();b.select();
    if(st)st.textContent="Select and copy the text below.";
  }
  try{
    if(navigator.clipboard&&navigator.clipboard.writeText){
      navigator.clipboard.writeText(text).then(function(){if(st)st.textContent="Copied.";},fallback);
    }else{fallback();}
  }catch(e){fallback();}
}

/* ---------- events ---------- */
document.addEventListener("click",function(e){
  var b=e.target.closest("[data-act]");
  if(!b)return;
  var a=b.getAttribute("data-act");
  if(a==="start"){startGame();}
  else if(a==="opt"){submitMC(+b.getAttribute("data-i"));}
  else if(a==="submit"){submitFill();}
  else if(a==="hint"){useHint();}
  else if(a==="next"){nextClue();}
  else if(a==="cont"){continueHunt();}
  else if(a==="again"){startGame();}
  else if(a==="new"){G=null;render(true);}
  else if(a==="copy"){copyResults();}
  else if(a==="quit"){
    if(G&&G.armed){G=null;render(true);}
    else if(G){
      G.armed=true;b.textContent="Click again to end";
      setTimeout(function(){if(G){G.armed=false;b.textContent="End hunt";}},3000);
    }
  }
});
document.addEventListener("change",function(e){
  var t=e.target;
  if(G)return;
  if(t.name==="count"){cfg.count=+t.value;render(false);}
  else if(t.name==="len"){cfg.len=t.value;}
  else if(t.name==="timer"){cfg.timer=+t.value;}
  else if(t.id==="rival"){cfg.rival=t.checked;var l=$("#level");if(l)l.disabled=!t.checked;}
  else if(t.id==="level"){cfg.level=t.value;}
});
document.addEventListener("input",function(e){
  var t=e.target;
  if(t.classList&&t.classList.contains("nm-in")){cfg.names[+t.getAttribute("data-n")]=t.value;}
});
document.addEventListener("keydown",function(e){
  if(e.key==="Enter"&&e.target&&e.target.id==="fillIn"){e.preventDefault();submitFill();}
});

render(false);
})();
</script>

</body></html>

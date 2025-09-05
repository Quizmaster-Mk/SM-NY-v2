<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Spider-Man : Nuit à New York — V2 complet</title>
<style>
:root{
  --bg:#0b1b2b; --panel:#112635; --accent:#ff385c; --accent2:#ffd166;
  --text:#f7f7f7; --muted:#b9c6d0;
}
html,body{height:100%;margin:0;background:linear-gradient(180deg,#09121b,#071218);color:var(--text);font-family:Inter,system-ui,Segoe UI,Roboto,Arial;padding:12px}
.wrap{max-width:720px;margin:12px auto;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.04));border-radius:14px;padding:12px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 20px 60px rgba(1,7,12,0.7)}
header{display:flex;align-items:center;justify-content:space-between;gap:12px}
h1{margin:.2rem 0;font-size:20px}
.muted{color:var(--muted);font-size:13px}
.panel{background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.003));padding:12px;border-radius:10px;margin-top:10px;border:1px solid rgba(255,255,255,0.02)}
.center{display:flex;align-items:center;justify-content:center}
.btn{background:var(--accent);border:none;color:#fff;padding:10px 14px;border-radius:10px;font-weight:700;cursor:pointer;margin:6px}
.btn.secondary{background:#153d58}
.row{display:flex;gap:8px;align-items:center}
.col{flex:1}
.hud{display:flex;gap:12px;align-items:center}
.avatar{font-size:46px}
.pvbar{height:14px;background:#07202a;border-radius:10px;overflow:hidden;border:1px solid rgba(255,255,255,0.03);width:200px}
.fill{height:100%;background:linear-gradient(90deg,var(--accent2),#ff7b7b);transition:width .45s}
#log{height:180px;overflow:auto;padding:8px;background:rgba(0,0,0,0.12);border-radius:8px;color:var(--muted);font-size:13px}
.actions{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap}
.action{flex:1;padding:10px;border-radius:8px;background:#071827;border:1px solid rgba(255,255,255,0.03);cursor:pointer;font-weight:800;color:var(--text)}
.floating{position:fixed;pointer-events:none;font-weight:900;text-shadow:0 6px 18px rgba(0,0,0,0.7);animation:floatUp 1000ms ease-out forwards;z-index:9999}
@keyframes floatUp{from{opacity:1;transform:translate(-50%,0) scale(1)}to{opacity:0;transform:translate(-50%,-120px) scale(1.06)}}
.attackAnim{position:fixed;padding:6px 10px;border-radius:10px;background:rgba(255,255,255,0.02);font-weight:900;z-index:9998;transition:transform .36s,opacity .36s}
.shake{animation:shakeAnim .35s}
@keyframes shakeAnim{0%{transform:translateY(0)}25%{transform:translateY(-6px)}50%{transform:translateY(4px)}75%{transform:translateY(-3px)}100%{transform:translateY(0)}}
.particle{position:fixed;border-radius:50%;pointer-events:none;z-index:1200;opacity:0.95}
.small{font-size:12px;padding:6px 8px;border-radius:8px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.03)}
@media(max-width:720px){ .hud{flex-direction:column;align-items:flex-start} .pvbar{width:140px} .actions{flex-direction:column} }
</style>
</head>
<body>
<div class="wrap" id="app">
  <header>
    <div>
      <h1>🕷️ Spider-Man : Nuit à New York</h1>
      <div class="muted">V2 — combats coup par coup, jauges PV visibles</div>
    </div>
    <div class="small">PV: <span id="uiPV">—</span> · Score: <span id="uiScore">0</span></div>
  </header>

  <main id="mainArea">
    <section id="screenStart" class="panel">
      <h2>La ville a besoin de toi</h2>
      <p class="muted">Choisis la difficulté — plus dur, plus les ennemis frappent fort.</p>
      <div class="row">
        <button class="btn" data-diff="easy">😃 Facile</button>
        <button class="btn" data-diff="normal">😐 Normal</button>
        <button class="btn" data-diff="hard">😈 Difficile</button>
      </div>
    </section>

    <section id="screenGame" class="panel" style="display:none">
      <div class="hud">
        <div class="avatar" id="playerAvatar">🕷️</div>
        <div class="col">
          <div style="display:flex;align-items:center;justify-content:space-between">
            <strong id="playerName">Spider-Man</strong>
            <div class="muted">PV: <span id="playerPV">0</span>/<span id="playerMax">0</span></div>
          </div>
          <div class="pvbar"><div id="playerFill" class="fill" style="width:100%"></div></div>
        </div>
        <div style="width:180px;text-align:right">
          <div class="small">Mission: <span id="missionTitle">—</span></div>
          <div style="margin-top:8px" class="small">Difficulté: <span id="diffLabel">—</span></div>
        </div>
      </div>

      <div class="panel" style="margin-top:12px">
        <div id="missionArea" class="center"></div>
      </div>

      <div class="actions" id="actionButtons" style="margin-top:12px"></div>

      <div style="margin-top:12px">
        <div id="log" ></div>
      </div>
    </section>

    <section id="screenEnd" class="panel" style="display:none">
      <h2 id="endTitle">—</h2>
      <p id="endText" class="muted"></p>
      <div style="margin-top:12px">
        <button class="btn" id="btnReplay">🔁 Rejouer</button>
      </div>
    </section>
  </main>
</div>

<script>
/* ---------- CONFIG ---------- */
const MISSIONS=[
  {id:'bus',title:'Sauvetage Bus',type:'qte',desc:'Tisse une toile pour sauver les passagers.',failDamage:18},
  {id:'jump',title:'Saut Gratte-ciel',type:'timing',desc:'Attrape la façade.',failDamage:12},
  {id:'pursuit',title:'Poursuite Voleur',type:'choice',desc:'Choisis la bonne direction.',failDamage:14},
  {id:'fight',title:'Combat Vilain',type:'combat',desc:'Affronte le vilain.',failDamage:0}
];
const VILLAINS=[
  {id:'rhino',name:'Rhino',emoji:'🦏',pv:42,dmg:[6,10]},
  {id:'electro',name:'Electro',emoji:'⚡',pv:36,dmg:[5,9]},
  {id:'goblin',name:'Bouffon Vert',emoji:'🎃',pv:40,dmg:[6,11]}
];
const DIFFS={
  easy:{playerMax:120,enemyMult:0.85},
  normal:{playerMax:100,enemyMult:1.0},
  hard:{playerMax:85,enemyMult:1.18}
};

/* ---------- DOM ---------- */
const $ = id=>document.getElementById(id);
const screenStart=$('screenStart'),screenGame=$('screenGame'),screenEnd=$('screenEnd');
const missionArea=$('missionArea'),actionButtons=$('actionButtons');
const logEl=$('log');
const playerPVEl=$('playerPV'),playerMaxEl=$('playerMax'),playerFill=$('playerFill');
const missionTitleEl=$('missionTitle'),diffLabel=$('diffLabel');
const uiScore=$('uiScore'),uiPV=$('uiPV');
const btnReplay=$('btnReplay');

/* ---------- STATE ---------- */
let STATE={difficulty:'normal',player:{pv:100,max:100},missions:[],currentIndex:0,score:0,currentMission:null,inCombat:false,currentVillain:null};

/* ---------- UTILS ---------- */
function log(msg){const d=document.createElement('div');d.innerHTML=msg;logEl.prepend(d);}
function setPVUI(){playerPVEl.textContent=STATE.player.pv;playerMaxEl.textContent=STATE.player.max;uiPV.textContent=STATE.player.pv;playerFill.style.width=Math.max(0,STATE.player.pv/STATE.player.max*100)+'%';}
function rand(min,max){return Math.floor(Math.random()*(max-min+1))+min;}
function shuffleArray(arr){for(let i=arr.length-1;i>0;i--){const j=rand(0,i);[arr[i],arr[j]]=[arr[j],arr[i]];}return arr;}

/* ---------- START ---------- */
document.querySelectorAll('.btn[data-diff]').forEach(btn=>{
  btn.addEventListener('click',()=>startGame(btn.getAttribute('data-diff')));
});
btnReplay.addEventListener('click',()=>{showScreen('start');logEl.innerHTML='';});

function startGame(d){
  STATE.difficulty=d;
  const conf=DIFFS[d];
  STATE.player.max=conf.playerMax;
  STATE.player.pv=conf.playerMax;
  STATE.missions=shuffleArray(MISSIONS.slice());
  STATE.currentIndex=0;
  STATE.score=0;
  setPVUI();
  diffLabel.textContent=d;
  log(`<i>Mode: ${d}</i> — La nuit commence...`);
  showScreen('game');
  nextMission();
}
function showScreen(s){screenStart.style.display='none';screenGame.style.display='none';screenEnd.style.display='none';if(s==='start')screenStart.style.display='block';if(s==='game')screenGame.style.display='block';if(s==='end')screenEnd.style.display='block';}

/* ---------- MISSIONS ---------- */
function nextMission(){
  actionButtons.innerHTML='';missionArea.innerHTML='';
  if(STATE.currentIndex>=STATE.missions.length){finishRun(true);return;}
  const m=STATE.currentMission=STATE.missions[STATE.currentIndex];
  missionTitleEl.textContent=m.title;
  missionArea.textContent=m.desc;

  if(m.type==='combat'){
    startCombat();
  } else {
    const btn=new ActionButton('Continuer',()=>{log(`Mission "${m.title}" accomplie !`);STATE.currentIndex++;nextMission();});
    btn.render(actionButtons);
  }
}

/* ---------- COMBAT ---------- */
function startCombat(){
  const villain=STATE.currentVillain=shuffleArray(VILLAINS.slice())[0];
  villain.currentPV=villain.pv;
  updateVillainHUD();
  log(`Un vilain apparaît ! ${villain.emoji} <strong>${villain.name}</strong> PV:${villain.currentPV}`);
  renderCombatActions();
}

function updateVillainHUD(){
  missionArea.innerHTML=`${STATE.currentVillain.emoji} <strong>${STATE.currentVillain.name}</strong> — PV: ${STATE.currentVillain.currentPV}`;
}

function renderCombatActions(){
  actionButtons.innerHTML='';
  ['🕸️ Toile','🕷️ Coup rapide','💥 Puissance'].forEach((atk,i)=>{
    const btn=new ActionButton(atk,()=>playerAttack(atk));
    btn.render(actionButtons);
  });
}

function playerAttack(atk){
  const dmg=rand(6,12);
  STATE.currentVillain.currentPV-=dmg;
  createFloating(`-${dmg}`, missionArea);
  log(`Spider-Man utilise <strong>${atk}</strong> et inflige ${dmg} dégâts !`);
  if(STATE.currentVillain.currentPV<=0){log(`Vilain vaincu !`);STATE.currentIndex++;STATE.score+=10;nextMission();return;}
  updateVillainHUD();
  setTimeout(villainAttack,400);
}

function villainAttack(){
  const v=STATE.currentVillain;
  const conf=DIFFS[STATE.difficulty];
  const dmg=Math.floor(rand(v.dmg[0],v.dmg[1])*conf.enemyMult);
  STATE.player.pv-=dmg;
  createFloating(`-${dmg}`, playerPVEl);
  log(`${v.name} attaque et inflige ${dmg} dégâts !`);
  setPVUI();
  if(STATE.player.pv<=0){finishRun(false);}
}

function finishRun(success){
  showScreen('end');
  if(success){$('endTitle').textContent='Mission réussie ! 🕷️';$('endText').textContent=`Bravo ! Spider-Man a sauvé la nuit ! Score: ${STATE.score}`;}
  else{$('endTitle').textContent='Défaite... 😢';$('endText').textContent=`Spider-Man a été mis KO. Score: ${STATE.score}`;}
}

/* ---------- ACTION BTN CLASS ---------- */
class ActionButton{
  constructor(label,cb){this.label=label;this.cb=cb;}
  render(container){
    const b=document.createElement('button');
    b.className='action';
    b.textContent=this.label;
    b.addEventListener('click',this.cb);
    container.appendChild(b);
  }
}

/* ---------- FLOATING EFFECT ---------- */
function createFloating(text,target){
  const el=document.createElement('div');el.className='floating';el.textContent=text;
  const rect=target.getBoundingClientRect();
  el.style.left=(rect.left+rect.width/2)+'px';
  el.style.top=(rect.top-20)+'px';
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),1000);
}

</script>
</body>
</html>

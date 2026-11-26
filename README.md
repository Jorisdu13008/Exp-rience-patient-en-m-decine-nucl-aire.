
[L’atelier de médecine nucléaire (2).html](https://github.com/user-attachments/files/35475510/L.atelier.de.medecine.nucleaire.2.html)

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>L’atelier de médecine nucléaire</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;700&family=Atkinson+Hyperlegible:wght@400;700&display=swap">
<style>
:root{--bg:#eaf5f1;--card:#fff;--ink:#12313a;--mute:#4d6b73;--line:#cfe3dc;--acc:#0f8f5f;--accInk:#fff;--hz:#ffc933;--hzInk:#3a2c00;--bad:#c4382f;--ok:#0f8f5f;--soft:#dff1ea;--lead:#26414a;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b1a1f;--card:#13262d;--ink:#e6f4ef;--mute:#9bb8bf;--line:#244048;--acc:#4fe3a0;--accInk:#062417;--hz:#ffd24d;--bad:#ff7a6e;--ok:#4fe3a0;--soft:#183339;--lead:#0a1418;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0b1a1f;--card:#13262d;--ink:#e6f4ef;--mute:#9bb8bf;--line:#244048;--acc:#4fe3a0;--accInk:#062417;--hz:#ffd24d;--bad:#ff7a6e;--ok:#4fe3a0;--soft:#183339;--lead:#0a1418;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Atkinson Hyperlegible",system-ui,sans-serif;padding:16px}
h1,h2,h3,.tab,button{font-family:Fredoka,"Trebuchet MS",sans-serif}
.wrap{max-width:920px;margin:auto}
header{display:flex;align-items:center;gap:14px;margin-bottom:14px}
.trefoil{font-size:44px;animation:spin 14s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
h1{margin:0;font-size:clamp(24px,5vw,36px);line-height:1.1}
.sub{margin:2px 0 0;color:var(--mute)}
nav{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:14px}
.tab{flex:1;min-width:130px;padding:10px 12px;border:2px solid var(--line);background:var(--card);color:var(--ink);border-radius:999px;font-size:16px;cursor:pointer}
.tab[aria-selected="true"]{background:var(--acc);color:var(--accInk);border-color:var(--acc)}
.tab:focus-visible,button:focus-visible,input:focus-visible,select:focus-visible,summary:focus-visible{outline:3px solid var(--hz);outline-offset:2px}
section.panel{display:none;background:var(--card);border:2px solid var(--line);border-radius:18px;padding:20px}
section.panel.on{display:block}
h2{margin:0 0 6px;font-size:24px}
h3{margin:0 0 6px;font-size:18px}
label{display:block;margin-top:12px;font-weight:700}
input[type=number],input[type=time],select{width:100%;padding:10px;margin-top:4px;border:2px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);font:inherit}
.row{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
button.go{margin-top:16px;width:100%;padding:12px;border:0;border-radius:12px;background:var(--acc);color:var(--accInk);font-size:18px;cursor:pointer;transition:transform .15s}
button.go:active{transform:scale(.97)}
button.sec{padding:8px 14px;border:2px solid var(--acc);background:transparent;color:var(--ink);border-radius:10px;cursor:pointer;font-size:15px}
.fiche{margin-top:14px;padding:14px;border-radius:12px;background:var(--soft);border-left:6px solid var(--acc)}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin:14px 0}
.tile{padding:12px;border-radius:12px;background:var(--soft)}
.tile b{display:block;font:700 26px Fredoka,sans-serif}
.tile span{color:var(--mute);font-size:14px}
.gauge{height:22px;border-radius:99px;background:var(--soft);overflow:hidden;border:2px solid var(--line)}
.gauge i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--acc),var(--hz));transition:width .9s cubic-bezier(.2,.8,.2,1)}
canvas{width:100%;height:210px;border-radius:12px;background:var(--bg);display:block}
.notice{font-size:14px;color:var(--mute);margin-top:10px}
details{border:2px solid var(--line);border-radius:12px;margin:8px 0;padding:2px 14px;background:var(--bg)}
summary{cursor:pointer;padding:10px 0;font:700 17px Fredoka,sans-serif}
details[open]{border-color:var(--acc)}
details p,details ul{margin:6px 0 12px}
.dots{display:grid;grid-template-columns:repeat(16,1fr);gap:4px;max-width:380px;margin:10px 0}
.dots span{aspect-ratio:1;border-radius:50%;background:var(--acc);transition:all .5s}
.dots span.off{background:var(--line);transform:scale(.5)}
.bar{display:flex;gap:12px;flex-wrap:wrap;align-items:center;margin:8px 0}
.pill{padding:4px 12px;border-radius:99px;background:var(--hz);color:var(--hzInk);font:700 15px Fredoka,sans-serif}
.opts{display:grid;gap:8px;margin-top:12px}
.opt{padding:12px;border:2px solid var(--line);border-radius:12px;background:var(--bg);color:var(--ink);text-align:left;font:inherit;cursor:pointer}
.opt.good{border-color:var(--ok);background:var(--soft)}
.opt.wrong{border-color:var(--bad)}
.expl{margin-top:12px;padding:12px;border-radius:12px;background:var(--soft)}
.cw{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:3px;max-width:460px;margin:12px auto}
.cell{aspect-ratio:1;position:relative;border-radius:6px;min-width:0}
.cell.lead{background:var(--lead)}
.cell.clue{background:var(--hz);color:var(--hzInk);display:flex;align-items:center;justify-content:center;font:700 13px Fredoka,sans-serif;text-align:center;line-height:1.1}
.cell input{width:100%;height:100%;padding:0;margin:0;border:2px solid var(--line);border-radius:6px;text-align:center;text-transform:uppercase;font:700 clamp(16px,4.5vw,26px) Fredoka,sans-serif;background:var(--bg);color:var(--ink);caret-color:transparent}
.cell input.hl{background:var(--soft);border-color:var(--acc)}
.cell input.ok{background:var(--ok);color:var(--accInk);border-color:var(--ok)}
.cell input.ko{border-color:var(--bad);color:var(--bad)}
.cl{list-style:none;padding:0;margin:8px 0;display:grid;gap:6px;grid-template-columns:repeat(auto-fit,minmax(260px,1fr))}
.cl button{width:100%;text-align:left;border:2px solid var(--line);background:var(--bg);color:var(--ink);border-radius:10px;padding:8px 10px;font:inherit;cursor:pointer}
.msg{min-height:1.5em;font-weight:700}
@media (prefers-reduced-motion:reduce){.trefoil{animation:none}*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
<header><div class="trefoil" aria-hidden="true">☢️</div><div><h1>L’atelier de médecine nucléaire</h1><p class="sub">Calcule, apprends, joue : comprends ce qui se passe dans ton corps après un examen.</p></div></header>

<nav role="tablist">
<button class="tab" role="tab" aria-selected="true" data-p="calc">⚡ Calculateur</button>
<button class="tab" role="tab" aria-selected="false" data-p="learn">📚 Apprendre</button>
<button class="tab" role="tab" aria-selected="false" data-p="quiz">🎯 Quiz</button>
<button class="tab" role="tab" aria-selected="false" data-p="cw">🧩 Mot fléché</button>
</nav>

<section class="panel on" id="calc">
<h2>Ta radioactivité en temps réel</h2>
<label for="exam">Choisis l’examen</label>
<select id="exam"></select>
<div class="fiche" id="fiche"></div>
<div class="row">
<div><label for="act">Activité injectée (MBq)</label><input type="number" id="act" min="0" step="any" inputmode="decimal"></div>
<div><label for="t0">Heure d’injection</label><input type="time" id="t0" value="08:00"></div>
<div><label for="t1">Heure voulue</label><input type="time" id="t1" value="14:30"></div>
</div>
<button class="go" id="goBtn">Calculer</button>
<div id="res" aria-live="polite"></div>
</section>

<section class="panel" id="learn">
<h2>Les bases de la médecine nucléaire</h2>
<p>On injecte un <b>traceur</b> : une molécule que le corps utilise, marquée par un atome radioactif. Une caméra détecte son rayonnement et dessine une image du fonctionnement des organes.</p>
<details open><summary>⚛️ Atome, isotope, radioactivité</summary><p>Un noyau instable, comme celui du fluor-18, cherche à se stabiliser en émettant de l’énergie sous forme de rayonnement. On dit qu’il se <b>désintègre</b>. Deux isotopes d’un même élément ont le même nombre de protons mais pas de neutrons : l’iode-127 est stable, l’iode-131 est radioactif.</p></details>
<details><summary>⏳ La demi-vie</summary><p>C’est le temps au bout duquel l’activité est divisée par deux, puis encore par deux, et ainsi de suite. Celle du fluor-18 est d’environ 110 minutes, celle du technétium-99m de 6 heures, celle de l’iode-131 d’environ 8 jours. Fais l’expérience ci-dessous !</p>
<div class="bar"><button class="sec" id="half">⏱ Passer une demi-vie</button><button class="sec" id="rst">↺ Recommencer</button><span class="pill" id="dcount"></span></div>
<div class="dots" id="dots" aria-hidden="true"></div>
<p class="notice">Chaque point est un noyau radioactif. À chaque demi-vie, la moitié environ de ceux qui restent se désintègrent. Le hasard compte : on ne peut pas prédire quel noyau, seulement la proportion.</p></details>
<details><summary>🔦 Alpha, bêta, gamma</summary><ul><li><b>Alpha</b> : lourd, arrêté par une feuille de papier ou la peau. Utile en thérapie ciblée.</li><li><b>Bêta moins</b> : électrons, portée de quelques millimètres dans les tissus. Ils détruisent les cellules visées (lutétium-177, yttrium-90).</li><li><b>Gamma</b> : très pénétrant, il traverse le corps et permet de faire l’image.</li><li><b>Bêta plus (positon)</b> : il rencontre un électron et produit deux photons opposés, ce que détecte la TEP.</li></ul></details>
<details><summary>📷 TEP ou scintigraphie ?</summary><p>La <b>scintigraphie</b> utilise une gamma-caméra qui détecte les photons gamma d’un traceur comme le technétium-99m. La <b>TEP</b> (tomographie par émission de positons) détecte les paires de photons créées par les positons de traceurs comme le fluor-18 ou le gallium-68. Elle est plus sensible et plus précise. Le <b>FDG</b> ressemble au glucose : les cellules très actives, dont certaines tumeurs, en consomment davantage et apparaissent plus brillantes.</p></details>
<details><summary>🛡️ Radioprotection : le trio gagnant</summary><ul><li><b>Temps</b> : moins on reste près d’une source, moins on reçoit de dose.</li><li><b>Distance</b> : la dose diminue très vite quand on s’éloigne (à deux fois plus loin, quatre fois moins).</li><li><b>Écran</b> : plomb, verre plombé ou béton arrêtent les rayonnements. C’est le matériel du personnel.</li></ul><p>Principe directeur : <b>ALARA</b>, « aussi bas que raisonnablement possible ». L’examen est justifié quand son bénéfice dépasse largement le risque.</p></details>
<details><summary>🚰 Après l’examen : les bons réflexes</summary><ul><li>Boire beaucoup aide à éliminer le traceur par les urines.</li><li>Tirer la chasse deux fois, bien se laver les mains.</li><li>Garder ses distances avec les enfants et les femmes enceintes quelques heures, selon les consignes du service.</li><li>Tu n’es pas « contaminé par contact » : le produit est dans ton corps, pas sur ta peau.</li></ul></details>
<details><summary>🌍 La radioactivité naturelle</summary><p>Nous baignons tous dans un rayonnement naturel (sol, cosmos, radon). Ordres de grandeur du débit de dose ambiant :</p><ul><li>🏖️ Provence : 0,11 à 0,34 µSv/h</li><li>🌊 Bretagne : 0,23 à 0,68 µSv/h</li><li>🌴 Kerala (Inde) : 1 à 3 µSv/h</li><li>🌋 Ramsar (Iran) : environ 28 µSv/h, certains points</li></ul><p class="notice">Valeurs indicatives, variables selon les mesures. Les unités : le becquerel (Bq) mesure l’activité, le sievert (Sv) mesure l’effet sur le corps.</p></details>
</section>

<section class="panel" id="quiz">
<h2>Quiz radioprotection</h2>
<div class="bar"><span class="pill" id="qscore">Score 0</span><span class="pill" id="qstreak">Série 0 🔥</span><span class="notice" id="qprog"></span></div>
<div id="qbox"></div>
</section>

<section class="panel" id="cw">
<h2>Mot fléché nucléaire</h2>
<p>Les cases jaunes portent un numéro et une flèche : → le mot part vers la droite, ↓ vers le bas. Les cases sombres sont des blocs de plomb. Clique une case et tape tes lettres. Quatre grilles, dont une sur l’imagerie, t’attendent.</p>
<div class="cw" id="grid"></div>
<ul class="cl" id="clues"></ul>
<div class="bar"><button class="sec" id="chk">✔ Vérifier</button><button class="sec" id="hint">💡 Indice</button><button class="sec" id="clr">↺ Effacer</button></div>
<p class="msg" id="cmsg"></p>
</section>
</div>

<script>
const $=s=>document.querySelector(s);
const EX={
"TEP au 18F-FDG":{e:"🧠",demi:109.77,dose:7,kbio:Math.log(.75)/120,a:200,t:"Un sucre marqué (analogue du glucose) injecté pour repérer les cellules très actives, comme certaines tumeurs. Émetteur de positons."},
"Scintigraphie osseuse au Tc-99m":{e:"🦴",demi:360,dose:5,kbio:Math.log(.5)/180,a:700,t:"Un traceur qui se fixe là où l’os se renouvelle vite. La gamma-caméra tourne autour de toi pour imager le squelette."},
"TEP au Ga-68":{e:"🎯",demi:68,dose:4,kbio:Math.log(.8)/90,a:150,t:"Le gallium-68 est accroché à une molécule qui reconnaît une cible précise, par exemple sur certaines tumeurs neuroendocrines ou de la prostate."},
"Thérapie au Lu-177":{e:"💥",demi:9570,dose:8,kbio:Math.log(.9)/1440,a:7400,t:"Ici le rayonnement bêta sert à traiter : il détruit les cellules tumorales visées, sur quelques millimètres. Un peu de gamma permet aussi de contrôler l’image."},
"Thérapie à l’Yttrium-90":{e:"🩸",demi:64.1*60,dose:12,kbio:Math.log(.85)/1440,a:2000,t:"Émetteur bêta pur, utilisé pour irradier localement certaines tumeurs du foie. Il agit sur une très courte distance."},
"Thérapie à l’iode-131":{e:"🦋",demi:192*60,dose:15,kbio:Math.log(.85)/1440,a:3700,t:"La thyroïde capte l’iode. L’iode-131 y délivre un rayonnement bêta qui détruit les cellules thyroïdiennes, avec un peu de gamma."},
"Iode-127 (stable)":{e:"🧂",demi:999999,dose:0,kbio:0,a:0,t:"L’iode-127 est l’iode du sel et de l’alimentation. Il est stable : aucun rayonnement, aucune décroissance."}
};
/* Onglets */
document.querySelectorAll(".tab").forEach(b=>b.onclick=()=>{
 document.querySelectorAll(".tab").forEach(x=>x.setAttribute("aria-selected",x===b));
 document.querySelectorAll(".panel").forEach(p=>p.classList.toggle("on",p.id===b.dataset.p));
 if(b.dataset.p==="calc"&&last)draw(last);
});
/* Calculateur */
const sel=$("#exam");Object.keys(EX).forEach(k=>sel.add(new Option(EX[k].e+" "+k,k)));
let last=null;
function fiche(){const x=EX[sel.value];$("#fiche").innerHTML=`<h3>${x.e} ${sel.value}</h3><p style="margin:0">${x.t}</p><p class="notice">Demi-vie physique : ${x.demi>5000?(x.demi/1440).toFixed(1)+" jours":x.demi>=360?(x.demi/60).toFixed(1)+" h":x.demi+" min"}. Activité typique : ${x.a} MBq (exemple pédagogique).</p>`;$("#act").value=x.a}
sel.onchange=fiche;fiche();
const mins=v=>{const[h,m]=v.split(":").map(Number);return h*60+m};
$("#goBtn").onclick=()=>{
 const x=EX[sel.value],A0=parseFloat($("#act").value),a=$("#t0").value,b=$("#t1").value;
 if(!(A0>=0)||!a||!b){$("#res").innerHTML='<p class="notice">Renseigne l’activité et les deux heures pour lancer le calcul.</p>';return}
 let t=mins(b)-mins(a);if(t<0)t+=1440;
 const A=A0*Math.pow(2,-t/x.demi)*Math.exp(x.kbio*t),pct=A0?A/A0*100:0;
 last={x,A0,A,t,pct};
 const hh=Math.floor(t/60),mm=t%60;
 const mood=!A0?"🌿 Rien de radioactif ici !":pct>75?"🔥 Ça brille encore fort !":pct>40?"✨ La moitié est déjà partie.":pct>10?"🌙 Ça s’éteint doucement.":"💤 Presque plus rien.";
 $("#res").innerHTML=`<h3 style="margin-top:20px">${mood}</h3>
 <div class="gauge" role="img" aria-label="${pct.toFixed(1)} % restant"><i id="gi"></i></div>
 <div class="tiles">
 <div class="tile"><b>${A.toFixed(2)} MBq</b><span>activité restante</span></div>
 <div class="tile"><b>${pct.toFixed(1)} %</b><span>de l’activité initiale</span></div>
 <div class="tile"><b>${hh} h ${String(mm).padStart(2,"0")}</b><span>écoulées depuis l’injection</span></div>
 <div class="tile"><b>${(t/x.demi).toFixed(2)}</b><span>demi-vies écoulées</span></div>
 <div class="tile"><b>${x.dose} mSv</b><span>dose théorique de l’examen</span></div></div>
 <canvas id="cv" role="img" aria-label="Courbe de décroissance"></canvas>
 <p class="notice">La courbe combine la décroissance physique et une élimination biologique simplifiée (urines…). Le point jaune marque l’heure choisie. Calcul pédagogique : ne remplace jamais les consignes de ton service.</p>`;
 requestAnimationFrame(()=>{$("#gi").style.width=pct+"%"});draw(last);
};
function draw(o){
 const cv=$("#cv");if(!cv)return;const r=devicePixelRatio||1,W=cv.clientWidth,H=cv.clientHeight;cv.width=W*r;cv.height=H*r;
 const c=cv.getContext("2d");c.scale(r,r);
 const cs=getComputedStyle(document.documentElement),ink=cs.getPropertyValue("--ink"),mute=cs.getPropertyValue("--mute"),acc=cs.getPropertyValue("--acc"),hz=cs.getPropertyValue("--hz"),line=cs.getPropertyValue("--line");
 const{x,A0}=o,L=44,R=14,T=18,B=34,w=W-L-R,h=H-T-B,max=3*x.demi;
 const f=t=>A0*Math.pow(2,-t/x.demi)*Math.exp(x.kbio*t),px=t=>L+t/max*w,py=a=>T+h-(A0?a/A0:0)*h;
 c.font="12px Atkinson Hyperlegible,sans-serif";c.strokeStyle=line;c.fillStyle=mute;c.lineWidth=1;
 [0,.5,1].forEach(k=>{const y=py(A0*k);c.beginPath();c.moveTo(L,y);c.lineTo(W-R,y);c.stroke();c.fillText(Math.round(k*100)+"%",4,y+4)});
 ["H0","1 demi-vie","2","3"].forEach((s,i)=>{const X=px(i*x.demi);c.beginPath();c.moveTo(X,T);c.lineTo(X,T+h);c.stroke();c.fillText(s,Math.min(Math.max(X-14,L-8),W-R-56),H-12)});
 c.strokeStyle=acc;c.lineWidth=3;c.beginPath();
 for(let i=0;i<=60;i++){const t=max*i/60;i?c.lineTo(px(t),py(f(t))):c.moveTo(px(t),py(f(t)))}c.stroke();
 if(o.t<=max){c.fillStyle=hz;c.strokeStyle=ink;c.lineWidth=2;c.beginPath();c.arc(px(o.t),py(o.A),7,0,7);c.fill();c.stroke()}
}
addEventListener("resize",()=>last&&draw(last));
/* Jeu de la demi-vie */
let alive,hl;
function dots(){const d=$("#dots");if(!d.children.length)for(let i=0;i<256;i++)d.appendChild(document.createElement("span"));
 [...d.children].forEach((s,i)=>s.classList.toggle("off",!alive.includes(i)));
 $("#dcount").textContent=`${alive.length} noyaux · ${hl} demi-vie${hl>1?"s":""}`}
function rst(){alive=[...Array(256).keys()];hl=0;dots()}
$("#half").onclick=()=>{if(alive.length<2)return;alive.sort(()=>Math.random()-.5);alive=alive.slice(0,Math.round(alive.length/2));hl++;dots()};
$("#rst").onclick=rst;rst();
/* Quiz */
const Q=[
["Quelle est la meilleure protection contre les rayons gamma pour une personne de l’entourage ?",["Augmenter la distance","Porter un tablier de plomb","Se protéger les mains"],0,"La dose chute vite avec la distance. Le plomb est réservé au personnel qui manipule les sources."],
["Pourquoi te demande-t-on de boire après l’examen ?",["Pour éliminer le produit par les urines","Parce que l’examen donne soif","Il n’y a aucune raison"],0,"Le traceur s’élimine surtout par les reins : boire et uriner souvent réduit la dose reçue."],
["Peut-on être « contaminé » en touchant un patient qui a eu un examen ?",["Non, le produit est à l’intérieur du corps","Oui, par la peau","Oui, par les vêtements uniquement"],0,"Le rayonnement vient de l’intérieur. Le risque vient surtout de la proximité prolongée et des urines : d’où les consignes d’hygiène."],
["Après deux demi-vies, quelle fraction de l’activité reste-t-il ?",["25 %","50 %","0 %"],0,"1 → 1/2 → 1/4. Après trois demi-vies : 12,5 %."],
["Le FDG utilisé en TEP ressemble à quelle molécule ?",["Le glucose","L’eau","Le calcium"],0,"Les cellules très actives consomment beaucoup de glucose : elles captent le FDG et apparaissent plus brillantes."],
["Quelle unité mesure l’activité d’une source radioactive ?",["Le becquerel","Le sievert","Le mètre"],0,"Becquerel = désintégrations par seconde. Le sievert, lui, mesure l’effet biologique d’une dose."],
["Quel rayonnement est arrêté par une simple feuille de papier ?",["Alpha","Gamma","Aucun"],0,"Les particules alpha sont lourdes et peu pénétrantes. Les gamma, eux, traversent le corps."],
["Que signifie le principe ALARA ?",["Dose aussi basse que raisonnablement possible","Dose la plus forte possible","Aucune dose jamais"],0,"On cherche le meilleur compromis : une image utile avec la dose la plus faible possible."]
];
let qi,qs,qk,qbest;
function qstart(){qi=0;qs=0;qk=0;qbest=0;qshow()}
function qshow(){
 $("#qscore").textContent="Score "+qs;$("#qstreak").textContent="Série "+qk+" 🔥";
 const b=$("#qbox");
 if(qi>=Q.length){const rk=qs>=7?"🏆 Radioprotectionniste en chef":qs>=5?"🥈 Technicien confirmé":qs>=3?"🥉 Apprenti prometteur":"🌱 En formation";
  b.innerHTML=`<h3>${rk}</h3><p>Tu as trouvé ${qs} réponses sur ${Q.length}. Meilleure série : ${qbest}.</p><button class="go" id="again">Rejouer</button>`;$("#again").onclick=qstart;$("#qprog").textContent="";return}
 const q=Q[qi];$("#qprog").textContent=`Question ${qi+1} / ${Q.length}`;
 const o=q[1].map((t,i)=>({t,i})).sort(()=>Math.random()-.5);
 b.innerHTML=`<h3>${q[0]}</h3><div class="opts">${o.map(v=>`<button class="opt" data-i="${v.i}">${v.t}</button>`).join("")}</div><div id="ex"></div>`;
 b.querySelectorAll(".opt").forEach(btn=>btn.onclick=()=>{
  const ok=+btn.dataset.i===q[2];
  b.querySelectorAll(".opt").forEach(x=>{x.disabled=true;if(+x.dataset.i===q[2])x.classList.add("good")});
  if(!ok)btn.classList.add("wrong");
  if(ok){qs++;qk++;qbest=Math.max(qbest,qk)}else qk=0;
  $("#qscore").textContent="Score "+qs;$("#qstreak").textContent="Série "+qk+" 🔥";
  $("#ex").innerHTML=`<div class="expl"><b>${ok?"✔️ Bravo !":"❌ Pas tout à fait."}</b> ${q[3]}</div><button class="go" id="nx">${qi+1<Q.length?"Question suivante":"Voir mon résultat"}</button>`;
  $("#nx").onclick=()=>{qi++;qshow()};
 });
}
qstart();
/* Mot fléché : 3 grilles. d = a (→) ou d (↓), r/c = première lettre */
const LV=[
{t:"Niveau 1 · Les bases",W:[
{n:1,d:"a",r:1,c:1,a:"TRACEUR",q:"Substance marquée injectée pour « voir » un organe"},
{n:2,d:"d",r:1,c:1,a:"TEP",q:"Examen d’imagerie au FDG (sigle)"},
{n:3,d:"d",r:1,c:3,a:"ATOME",q:"Brique élémentaire de la matière"},
{n:4,d:"d",r:1,c:7,a:"RAYON",q:"Gamma, bêta ou alpha : un … ionisant"},
{n:5,d:"a",r:3,c:1,a:"PLOMB",q:"Métal lourd qui arrête les rayons"},
{n:6,d:"d",r:3,c:5,a:"BETA",q:"Particule émise par le lutétium-177"},
{n:7,d:"a",r:5,c:3,a:"EST",q:"Point cardinal où le Soleil se lève"}]},
{t:"Niveau 2 · Examens et organes",W:[
{n:1,d:"a",r:1,c:1,a:"ISOTOPE",q:"Même élément, mais nombre de neutrons différent"},
{n:2,d:"d",r:1,c:1,a:"IODE",q:"Élément capté par la thyroïde"},
{n:3,d:"d",r:1,c:3,a:"ORGANE",q:"Le cœur ou le foie en sont"},
{n:4,d:"d",r:1,c:5,a:"ONDE",q:"Elle se propage, comme la lumière"},
{n:5,d:"d",r:1,c:7,a:"EAU",q:"À boire en quantité après l’examen"},
{n:6,d:"a",r:4,c:1,a:"EXAMEN",q:"Rendez-vous à l’hôpital pour une image"},
{n:7,d:"a",r:6,c:2,a:"PET",q:"Sigle anglais de la TEP"}]},
{t:"Niveau 3 · Radioprotection",W:[
{n:1,d:"a",r:1,c:1,a:"SIEVERT",q:"Unité qui mesure l’effet d’une dose sur le corps"},
{n:2,d:"d",r:1,c:1,a:"SANG",q:"Il circule dans les vaisseaux"},
{n:3,d:"d",r:1,c:3,a:"ECRAN",q:"Le plomb en fait un contre les rayons"},
{n:4,d:"d",r:1,c:7,a:"TSH",q:"Hormone qui commande la thyroïde (sigle)"},
{n:5,d:"a",r:4,c:1,a:"GRAMME",q:"Un millième de kilogramme"},
{n:6,d:"d",r:4,c:6,a:"ERE",q:"Grande période de l’histoire"}]},
{t:"Niveau 4 · Imagerie",W:[
{n:1,d:"a",r:1,c:1,a:"SCANNER",q:"Appareil qui fait des coupes avec des rayons X"},
{n:2,d:"d",r:1,c:1,a:"SPECT",q:"Tomographie d’émission monophotonique (sigle anglais)"},
{n:3,d:"d",r:1,c:3,a:"AXIAL",q:"Coupe qui découpe le corps en tranches horizontales"},
{n:4,d:"d",r:1,c:7,a:"RADIO",q:"Image aux rayons X, en abrégé"},
{n:5,d:"a",r:4,c:1,a:"CHAMP",q:"L’IRM en utilise un, magnétique"},
{n:6,d:"d",r:4,c:5,a:"PAR",q:"Préposition : on passe … le scanner"},
{n:7,d:"a",r:6,c:4,a:"IRM",q:"Imagerie par résonance magnétique (sigle)"}]}];
const ROWS=7,COLS=8,grid=$("#grid"),cl=$("#clues"),done_=new Set();
let cells,clueAt,dir="a",cur=null,lvl=0;
const lv=document.createElement("div");lv.className="bar";grid.before(lv);
function build(i){
 lvl=i;cells={};clueAt={};cur=null;dir="a";grid.innerHTML="";cl.innerHTML="";$("#cmsg").textContent="";
 lv.innerHTML="";LV.forEach((L,j)=>{const b=document.createElement("button");b.className="sec";b.textContent=(done_.has(j)?"✅ ":"")+L.t;if(j===i)b.style.background="var(--soft)";b.onclick=()=>build(j);lv.appendChild(b)});
 const W=LV[i].W;
 W.forEach(w=>{const dr=w.d==="d",cr=dr?w.r-1:w.r,cc=dr?w.c:w.c-1;(clueAt[cr+","+cc]=clueAt[cr+","+cc]||[]).push(w);
  [...w.a].forEach((ch,k)=>{const key=(w.r+(dr?k:0))+","+(w.c+(dr?0:k));(cells[key]=cells[key]||{ch,ws:{}}).ws[w.d]=w})});
 for(let r=0;r<ROWS;r++)for(let c=0;c<COLS;c++){
  const k=r+","+c,d=document.createElement("div");d.className="cell";
  if(cells[k]){const n=document.createElement("input");n.maxLength=1;n.autocomplete="off";n.setAttribute("aria-label","Case ligne "+(r+1)+" colonne "+(c+1));cells[k].el=n;d.appendChild(n)}
  else if(clueAt[k]){d.classList.add("clue");d.innerHTML=clueAt[k].map(w=>w.n+(w.d==="a"?"→":"↓")).join("<br>")}
  else d.classList.add("lead");
  grid.appendChild(d)}
 W.forEach(w=>{const li=document.createElement("li"),b=document.createElement("button");b.innerHTML=`<b>${w.n}${w.d==="a"?"→":"↓"}</b> ${w.q} <span class="notice">(${w.a.length} lettres)</span>`;
  b.onclick=()=>{dir=w.d;cells[w.r+","+w.c].el.focus()};li.appendChild(b);cl.appendChild(li)});
 Object.entries(cells).forEach(([k,o])=>{
  o.el.onfocus=()=>{if(cur===k&&Object.keys(o.ws).length>1)dir=dir==="a"?"d":"a";else if(!o.ws[dir])dir=Object.keys(o.ws)[0];cur=k;hl2();o.el.select()};
  o.el.onclick=()=>o.el.select();
  o.el.oninput=()=>{o.el.value=o.el.value.toUpperCase().replace(/[^A-Z]/g,"");o.el.classList.remove("ko","ok");
   if(o.el.value){const n=cells[step(k,1)];if(n&&n.ws[dir])n.el.focus();else done()}};
  o.el.onkeydown=e=>{const m={ArrowRight:["a",1],ArrowLeft:["a",-1],ArrowDown:["d",1],ArrowUp:["d",-1]}[e.key];
   if(m){e.preventDefault();const[r,c]=k.split(",").map(Number),n=cells[m[0]==="a"?r+","+(c+m[1]):(r+m[1])+","+c];if(n){dir=m[0];n.el.focus()}}
   else if(e.key==="Backspace"&&!o.el.value){const p=cells[step(k,-1)];if(p&&p.ws[dir])p.el.focus()}};
 });
}
const step=(k,dx)=>{const[r,c]=k.split(",").map(Number);return dir==="a"?r+","+(c+dx):(r+dx)+","+c};
function hl2(){Object.values(cells).forEach(o=>o.el.classList.remove("hl"));if(!cur)return;
 const w=cells[cur].ws[dir]||Object.values(cells[cur].ws)[0];if(!w)return;dir=w.d;
 [...w.a].forEach((_,i)=>cells[(w.r+(w.d==="d"?i:0))+","+(w.c+(w.d==="a"?i:0))].el.classList.add("hl"))}
function done(){if(Object.values(cells).every(o=>o.el.value===o.ch)){Object.values(cells).forEach(o=>o.el.classList.add("ok"));done_.add(lvl);
 const nx=lvl+1<LV.length?" Passe au niveau suivant !":" Tu as terminé les "+LV.length+" grilles, bravo l’expert !";
 $("#cmsg").textContent="🎉 Grille complétée !"+nx;[...lv.children].forEach((b,j)=>{if(done_.has(j)&&!b.textContent.startsWith("✅"))b.textContent="✅ "+b.textContent})}}
$("#chk").onclick=()=>{let wrong=0,left=0;Object.values(cells).forEach(o=>{o.el.classList.remove("ok","ko");if(!o.el.value)left++;else if(o.el.value===o.ch)o.el.classList.add("ok");else{o.el.classList.add("ko");wrong++}});
 $("#cmsg").textContent=wrong?`❌ ${wrong} lettre${wrong>1?"s":""} à corriger (en rouge).`:left?`👍 Tout est juste pour l’instant. Il reste ${left} case${left>1?"s":""}.`:"";done()};
$("#hint").onclick=()=>{const e=Object.values(cells).filter(o=>o.el.value!==o.ch);if(!e.length)return;const o=e[Math.floor(Math.random()*e.length)];o.el.value=o.ch;o.el.classList.add("ok");$("#cmsg").textContent="💡 Une lettre offerte !";done()};
$("#clr").onclick=()=>{Object.values(cells).forEach(o=>{o.el.value="";o.el.classList.remove("ok","ko")});$("#cmsg").textContent=""};
build(0);
</script>
</body>
</html>

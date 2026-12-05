<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ambulance Billing Codes Practice</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#EEF2F5;--surface:#fff;--ink:#14263A;--muted:#566779;--line:#C9D4DD;--accent:#0E6F7E;--onaccent:#fff;--em:#B0302A;--emBg:#FBE7E4;--ne:#2D5A88;--neBg:#E2EDF7;--ok:#1C7347;--okBg:#DFF2E6;--bad:#B0302A;--badBg:#FBE7E4;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0E1923;--surface:#162838;--ink:#E7EEF4;--muted:#9DAFC0;--line:#2A3E52;--accent:#5CC6D6;--onaccent:#0E1923;--em:#FF9188;--emBg:#3A1F1E;--ne:#93C0EE;--neBg:#1B3248;--ok:#74D6A0;--okBg:#163425;--bad:#FF9188;--badBg:#3A1F1E;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0E1923;--surface:#162838;--ink:#E7EEF4;--muted:#9DAFC0;--line:#2A3E52;--accent:#5CC6D6;--onaccent:#0E1923;--em:#FF9188;--emBg:#3A1F1E;--ne:#93C0EE;--neBg:#1B3248;--ok:#74D6A0;--okBg:#163425;--bad:#FF9188;--badBg:#3A1F1E;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Atkinson Hyperlegible",system-ui,-apple-system,"Segoe UI",Arial,sans-serif;font-size:17px;line-height:1.45}
.wrap{max-width:680px;margin:0 auto;padding:20px 16px 48px}
h1{font-size:1.5rem;margin:0 0 2px;letter-spacing:-.01em}
.sub{color:var(--muted);margin:0 0 18px}
.tabs,.chips,.row{display:flex;gap:8px;flex-wrap:wrap}
.tabs{border-bottom:2px solid var(--line);margin-bottom:14px;gap:0}
.tab{background:none;border:0;border-bottom:4px solid transparent;margin-bottom:-2px;padding:10px 16px;font:inherit;font-weight:700;color:var(--muted);cursor:pointer}
.tab[aria-pressed="true"]{color:var(--ink);border-bottom-color:var(--accent)}
.chips{margin-bottom:16px}
.chip{background:var(--surface);border:1px solid var(--line);border-radius:999px;padding:6px 14px;font:inherit;font-size:.92rem;color:var(--ink);cursor:pointer}
.chip[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:var(--onaccent);font-weight:700}
button:focus-visible,input:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.meta{color:var(--muted);font-size:.92rem;margin-bottom:8px}
.card{width:100%;min-height:270px;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:24px 20px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;font:inherit;color:var(--ink);cursor:pointer}
.code{font-size:2.6rem;font-weight:700;letter-spacing:.02em;font-variant-numeric:tabular-nums}
.tap{color:var(--muted);font-size:.95rem}
.mean{font-size:1.5rem;font-weight:700;line-height:1.25}
.hint{color:var(--muted);max-width:30em}
.tags{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
.tag{border-radius:6px;padding:3px 10px;font-size:.88rem;font-weight:700}
.t-e{background:var(--emBg);color:var(--em)}.t-n{background:var(--neBg);color:var(--ne)}.t-x{background:var(--line);color:var(--ink)}
.row{margin-top:12px}
.row button,.act{flex:1;min-width:120px;padding:12px 14px;border-radius:10px;border:1px solid var(--line);background:var(--surface);color:var(--ink);font:inherit;font-weight:700;cursor:pointer}
.go{background:var(--accent)!important;border-color:var(--accent)!important;color:var(--onaccent)!important}
.soft{background:var(--badBg)!important;color:var(--bad)!important;border-color:transparent!important}
.ghost{font-weight:400!important;color:var(--muted)!important}
.q{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:20px}
.qlab{color:var(--muted);font-size:.95rem;margin-bottom:6px}
.qp{font-size:1.9rem;font-weight:700;margin:0 0 16px;font-variant-numeric:tabular-nums}
.qp.long{font-size:1.4rem}
.opt{display:block;width:100%;text-align:left;margin-top:8px;padding:12px 14px;border-radius:10px;border:2px solid var(--line);background:var(--bg);color:var(--ink);font:inherit;cursor:pointer}
.opt.right{border-color:var(--ok);background:var(--okBg)}
.opt.wrong{border-color:var(--bad);background:var(--badBg)}
.fb{margin-top:14px;padding:12px 14px;border-radius:10px;background:var(--bg)}
.dirs{margin-bottom:12px}
.score{font-size:2.4rem;font-weight:700;margin:4px 0 8px}
input[type=search]{width:100%;padding:12px 14px;border-radius:10px;border:1px solid var(--line);background:var(--surface);color:var(--ink);font:inherit;margin-bottom:12px}
.scroll{overflow-x:auto;border:1px solid var(--line);border-radius:12px;background:var(--surface)}
table{border-collapse:collapse;width:100%;min-width:560px}
th,td{text-align:left;padding:9px 12px;border-bottom:1px solid var(--line);vertical-align:top;font-size:.95rem}
th{color:var(--muted);font-weight:700}
td.c{font-weight:700;white-space:nowrap;font-variant-numeric:tabular-nums}
tr:last-child td{border-bottom:0}
.foot{margin-top:28px;color:var(--muted);font-size:.88rem}
</style>
</head>
<body>
<div class="wrap">
<h1>Ambulance Billing Codes Practice</h1>
<p class="sub">78 ICD-10-CM codes. Flip cards, take a quiz, or search the list.</p>
<div class="tabs" id="tabs"></div>
<div class="chips" id="chips"></div>
<div id="main"></div>
<p class="foot">Emergency and Non-Emergency labels follow one trainee’s handwritten notes. Check your own training material before using them for billing.</p>
</div>
<script>
const RAW=[[
["I49.9","Irregular heartbeat","Tachycardia"],
["R23.8","Abnormal skin signs","Edema, swelling"],
["R68.89","Abnormal vital signs","Last priority code"],
["F10.929","Alcohol intoxication","Drunk; intervention may be needed"],
["F10.10","Alcohol abuse","Unable to care for self or ambulate; suspected intoxication"],
["T78.2XXA","Anaphylactic shock","Life-threatening allergic reaction"],
["T78.40XA","Allergy, unspecified","Non-life-threatening allergy signs"],
["R41.82","Altered mental status","ALOC / AMS, GCS below 15"],
["I46.9","Cardiac arrest","Heart stopped"],
["R09.2","Respiratory arrest","Breathing stopped"],
["R73.09","Abnormal blood glucose","Below 80 or above 250"],
["R00.2","Palpitations","Irregular heartbeat felt"],
["R11.10","Vomiting","Coffee-ground emesis"],
["T17.200A","Choking","Airway obstruction, food stuck in throat"],
["R56.9","Seizure","Fits, convulsion, epilepsy"],
["E86.9","Dehydration","Vomiting, nausea, diarrhea"],
["R06.02","Shortness of breath","Dyspnea"],
["H57.9","Eye problem","Vision loss, vision signs"],
["R58","Hemorrhage, non-traumatic","GI bleeding; hematemesis = vomit blood; epistaxis = nose bleed; hematuria = blood in urine"],
["B99.9","Infectious disease","Isolation"],
["T82.599A","Device failure, life-threatening","Heart device malfunction, ventilator"],
["T83.498A","Device failure, non-life-threatening","Bone plates, oxygen tube"],
["I67.89","Stroke / CVA","Facial drooping, paralysis, slurred speech; check stroke scale"],
["K29.70","Abdominal pain with symptoms","Gastritis"],
["R10.9","Abdominal pain, plain","Without other symptoms"],
["M54.9","Back pain","Vascular cause"],
["R07.9","Chest pain","Non-traumatic"],
["G44.86","Headache","Neurologic distress or sudden onset, not from injury"],
["R52","Pain, unspecified","1 to 10 pain scale; unable to ambulate due to pain"],
["T50.904A","Overdose","Poisoning by unspecified drugs"],
["T81.9XXA","Postoperative complication","Non-life-threatening"],
["O26.90","Pregnancy complication","Active labor or pregnancy-related complication"],
["F19.939","Drug withdrawal","Abnormal mental status"],
["F29","Psychosis, danger to self or others","Suicidal, homicidal"],
["R50.9","Fever","With associated symptoms"],
["R55","Fainting (syncope)","Weakness, dizziness"]
],[
["S68.619A","Amputation: finger","Fingers / digits"],
["S98.119A","Amputation: great toe","Toe(s) / digits"],
["S48.919A","Amputation: shoulder / upper arm","Arms or hand"],
["S78.919A","Amputation: hip / thigh","Foot or leg"],
["T63.94XA","Venomous bite or sting, life-threatening","Undetermined intent"],
["T63.91XA","Venomous bite or sting, non-life-threatening","Accidental"],
["T79.2XXA","Traumatic bleeding","Bleeding after injury"],
["T30.0","Major burns","More than 10% of body surface"],
["T31.0","Minor burns","Other than those listed as major"],
["T75.4XXA","Electrocution","Can cause death or serious injury"],
["T14.8XXA","Fracture / dislocation","Elbow, wrist, hip, knee, ankle"],
["S05.90XA","Eye injury","Eye or vision injury"],
["S01.90XA","Open head injury","Gunshot, open head wound"],
["S09.90XA","Closed head injury","Scratches, cuts, head not opened"],
["S36.90XA","Abdominal injury","Suspected internal bleeding"],
["S27.1XXA","Hemothorax","Blood collecting in the chest"],
["S27.2XXA","Pneumothorax","Fracture or broken into lungs, not bleeding"],
["S41.009A","Laceration in extremity","Penetrating injury, GSW, CSM"],
["T76.21XA","Adult sexual abuse","Major injuries"],
["T76.91XA","Adult neglect or abandonment","Minor injuries"],
["T76.22XA","Child sexual abuse","Major injuries"],
["T76.92XA","Unspecified maltreatment","Minor injuries"],
["T07.XXXA","Major trauma, multiple injuries","BP below 90, RR below 10, penetrating injury, accident"],
["J96.00","Acute respiratory failure from trauma","Airway management required"]
],[
["J96.90","Respiratory failure on ventilator","Ventilator"],
["J98.4","Lung disease, ventilator only","Ventilator use only"],
["R06.89","Breathing problem, oxygen positioning","Airway control / positioning"],
["J43.9","Emphysema, oxygen help needed","Third party applies oxygen; patient cannot self-administer"],
["J44.9","COPD, IV fluids in transport","IV fluid management"],
["I49.89","Heart rhythm problem, monitoring","EKG and cardiac monitoring in transport"],
["F91.9","Conduct disorder, chemical restraint","Medicine given to psych patient"],
["F29","Psychosis, physical restraints","Physical restraints for psych patient"],
["F05","Delirium, psych monitoring","Psych monitoring"],
["F91.8","Other conduct disorder, psych monitoring","Psych monitoring (F05 or F91.8)"],
["F23","Brief psychotic disorder, flight risk","May jump from ambulance or leave prematurely"],
["B96.89","Bacterial infection, isolation","Isolation"],
["G89.29","Chronic pain, special positioning","Pain management, orthopedic devices"],
["M24.50","Contracture pain","Pain from contracture"],
["M25.559","Hip pain after surgery","Fracture or post-op; special positioning"],
["L89.90","Pressure ulcer","Decubitus ulcer, bedsore"],
["R27.9","Lack of coordination, patient safety","Fall risk, cannot safely sit in wheelchair"],
["R69","Illness, unspecified","Last priority code"]
]];
const GN=["Emergency medical","Emergency trauma","Non-Emergency"],CAT=["Emergency","Emergency","Non-Emergency"],TY=["Non-Trauma","Trauma","Non-Trauma"];
let n=0;const items=[];RAW.forEach((g,gi)=>g.forEach(r=>items.push({n:n++,code:r[0],mean:r[1],hint:r[2],g:gi})));
const $=s=>document.querySelector(s),main=$("#main");
const sh=a=>{a=a.slice();for(let k=a.length-1;k>0;k--){const j=Math.floor(Math.random()*(k+1));[a[k],a[j]]=[a[j],a[k]]}return a};
let mode="cards",f="all",i=0,flip=false,deck=null,hideKnown=false,q=null,qd="cm",search="";
const known=new Set();
const pool=()=>items.filter(x=>f==="all"||x.g===f);
const tags=c=>`<div class="tags"><span class="tag ${c.g<2?"t-e":"t-n"}">${CAT[c.g]}</span><span class="tag t-x">${TY[c.g]}</span></div>`;
function head(){
 $("#tabs").innerHTML=[["cards","Flashcards"],["quiz","Quiz"],["list","List"]].map(m=>`<button class="tab" data-mode="${m[0]}" aria-pressed="${mode===m[0]}">${m[1]}</button>`).join("");
 $("#chips").innerHTML=[["all","All 78"],[0,"Emergency medical (36)"],[1,"Emergency trauma (24)"],[2,"Non-Emergency (18)"]].map(c=>`<button class="chip" data-f="${c[0]}" aria-pressed="${f===c[0]}">${c[1]}</button>`).join("");
}
function cards(){
 if(!deck){deck=pool().filter(x=>!(hideKnown&&known.has(x.n)))}
 if(!deck.length){main.innerHTML=`<div class="q"><p class="mean">All cards known.</p><div class="row"><button class="go" data-a="reset">Start over</button></div></div>`;return}
 if(i>=deck.length)i=0;
 const c=deck[i],kc=deck.filter(x=>known.has(x.n)).length;
 const body=flip?`${tags(c)}<div class="mean">${c.mean}</div><div class="hint">${c.hint}</div><div class="tap">${c.code}</div>`:`<div class="code">${c.code}</div><div class="tap">Tap the card to see the meaning</div>`;
 main.innerHTML=`<div class="meta">Card ${i+1} of ${deck.length}. Marked known: ${kc}</div>
 <button class="card" data-a="flip" aria-live="polite">${body}</button>
 <div class="row"><button data-a="prev">Previous</button><button data-a="next">Next</button></div>
 <div class="row"><button class="soft" data-a="again">Review again</button><button class="go" data-a="know">I know this</button></div>
 <div class="row"><button class="ghost" data-a="shuffle">Shuffle</button><button class="ghost" data-a="hide">${hideKnown?"Show known cards":"Hide known cards"}</button></div>`;
}
function startQuiz(){q={items:sh(pool()).slice(0,10),k:0,score:0,sel:null,opts:null,missed:[]}}
function quiz(){
 if(!q)startQuiz();
 const dirs=[["cm","Code to meaning"],["mc","Meaning to code"],["ce","Emergency or not"]].map(d=>`<button class="chip" data-qd="${d[0]}" aria-pressed="${qd===d[0]}">${d[1]}</button>`).join("");
 if(q.k>=q.items.length){
  main.innerHTML=`<div class="dirs chips">${dirs}</div><div class="q"><div class="qlab">Quiz finished</div><div class="score">${q.score} of ${q.items.length}</div>${q.missed.length?`<p class="qlab">Review these:</p>`+q.missed.map(c=>`<p><b>${c.code}</b>: ${c.mean}. ${CAT[c.g]}, ${TY[c.g]}.</p>`).join(""):`<p>Perfect round.</p>`}<div class="row"><button class="go" data-a="newquiz">Try 10 new questions</button></div></div>`;return}
 const c=q.items[q.k];let prompt,correct,lab,long="";
 if(qd==="ce"){prompt=c.code;correct=CAT[c.g];lab="Is this an Emergency or Non-Emergency code?";if(!q.opts)q.opts=["Emergency","Non-Emergency"]}
 else if(qd==="cm"){prompt=c.code;correct=c.mean;lab="What does this code mean?"}
 else{prompt=c.mean;correct=c.code;lab="Which code is this?";long=" long"}
 if(!q.opts){const t=x=>qd==="cm"?x.mean:x.code;const cand=sh(items.filter(x=>x.n!==c.n&&t(x)!==correct));cand.sort((a,b)=>(b.g===c.g)-(a.g===c.g));const o=[];cand.forEach(x=>{if(o.length<3&&!o.includes(t(x)))o.push(t(x))});q.opts=sh(o.concat(correct))}
 const ans=q.sel!==null;
 const opts=q.opts.map(o=>`<button class="opt ${ans?(o===correct?"right":(o===q.sel?"wrong":"")):""}" data-a="pick" data-v="${o.replace(/"/g,"&quot;")}" ${ans?"disabled":""}>${o}</button>`).join("");
 const fb=ans?`<div class="fb" aria-live="polite"><b>${q.sel===correct?"Correct.":"Not quite."}</b> ${c.code} is ${c.mean}. ${c.hint}.${tags(c).replace('class="tags"','class="tags" style="justify-content:flex-start;margin-top:8px"')}<div class="row"><button class="go" data-a="qnext">${q.k+1===q.items.length?"See score":"Next question"}</button></div></div>`:"";
 main.innerHTML=`<div class="dirs chips">${dirs}</div><div class="meta">Question ${q.k+1} of ${q.items.length}. Score: ${q.score}</div><div class="q"><div class="qlab">${lab}</div><p class="qp${long}">${prompt}</p>${opts}${fb}</div>`;
}
function list(){
 const s=search.toLowerCase(),p=pool().filter(x=>!s||(x.code+" "+x.mean+" "+x.hint).toLowerCase().includes(s));
 main.innerHTML=`<input type="search" id="s" placeholder="Search a code or word" value="${search.replace(/"/g,"&quot;")}" aria-label="Search codes"><div class="meta">${p.length} codes</div><div class="scroll"><table><thead><tr><th>Code</th><th>Meaning</th><th>Category</th><th>Type</th><th>Hint</th></tr></thead><tbody>${p.map(c=>`<tr><td class="c">${c.code}</td><td>${c.mean}</td><td>${CAT[c.g]}</td><td>${TY[c.g]}</td><td>${c.hint}</td></tr>`).join("")}</tbody></table></div>`;
 const el=$("#s");el.addEventListener("input",e=>{search=e.target.value;const pos=e.target.selectionStart;list();const n2=$("#s");n2.focus();n2.setSelectionRange(pos,pos)});
}
function render(){head();mode==="cards"?cards():mode==="quiz"?quiz():list()}
function reset(){deck=null;i=0;flip=false;q=null}
document.addEventListener("click",e=>{
 const t=e.target.closest("[data-mode],[data-f],[data-qd],[data-a]");if(!t)return;const d=t.dataset;
 if(d.mode){mode=d.mode;reset()}
 else if(d.f!==undefined){f=d.f==="all"?"all":+d.f;reset()}
 else if(d.qd){qd=d.qd;q=null}
 else switch(d.a){
  case"flip":flip=!flip;break;
  case"next":i=(i+1)%deck.length;flip=false;break;
  case"prev":i=(i-1+deck.length)%deck.length;flip=false;break;
  case"know":known.add(deck[i].n);i=(i+1)%deck.length;flip=false;break;
  case"again":known.delete(deck[i].n);i=(i+1)%deck.length;flip=false;break;
  case"shuffle":deck=sh(deck);i=0;flip=false;break;
  case"hide":hideKnown=!hideKnown;deck=null;i=0;flip=false;break;
  case"reset":known.clear();reset();break;
  case"pick":{const c=q.items[q.k];const correct=qd==="ce"?CAT[c.g]:qd==="cm"?c.mean:c.code;q.sel=d.v;if(d.v===correct)q.score++;else q.missed.push(c);break}
  case"qnext":q.k++;q.sel=null;q.opts=null;break;
  case"newquiz":q=null;break;
 }
 render();
});
document.addEventListener("keydown",e=>{
 if(mode!=="cards"||!deck||!deck.length||e.target.tagName==="INPUT")return;
 if(e.key==="ArrowRight"){i=(i+1)%deck.length;flip=false;render()}
 else if(e.key==="ArrowLeft"){i=(i-1+deck.length)%deck.length;flip=false;render()}
});
render();
</script>
</body>
</html>


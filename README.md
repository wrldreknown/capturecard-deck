<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mirror Suit Binder</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Pirata+One&family=Rajdhani:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--steel:#c9d2dc;--ink:#10151f;--blade:#1f4fa8;--ryuki:#a3141c;--gold:#d8b35a;--page:#1b2433;--bg:#b01c12;--bg2:#4a0705;--panel:#0b1120;--binder:#5a1016;--btn:#2b374b;--cover:#3567b5;--frame:#a9b4c2}
*{box-sizing:border-box}
body{margin:0;font:500 16px Rajdhani,sans-serif;color:var(--steel);padding:16px;
background:#08080a}
h1,h2{font-family:Cinzel,serif;margin:0}
input,textarea,select,button{font:inherit;color:inherit;background:var(--panel);border:1px solid #667892;padding:6px 10px;border-radius:2px}
button{cursor:pointer;font-weight:700;background:var(--btn)}
button:hover,.card:hover{filter:brightness(1.2)}
:focus-visible{outline:2px solid var(--gold)}
.wrap{max-width:1100px;margin:auto}
header{display:grid;grid-template-columns:320px 1fr;gap:20px;align-items:center;border:3px double var(--gold);padding:16px;background:var(--panel)}
header input,header textarea{width:100%;margin-bottom:8px}
#name{font:700 26px Cinzel,serif}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0;align-items:center}
.emblem{width:min(80%,96px);aspect-ratio:1/.9;flex:none;margin:auto;display:grid;place-items:center;overflow:hidden;background:var(--c,#14336b);color:#fff;clip-path:polygon(25% 0,75% 0,100% 50%,75% 100%,25% 100%,0 50%)}
.emblem img{width:100%;height:100%;object-fit:cover;min-height:0}
.leaf .emblem{font-size:46px}
.suits{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:8px}
.suit{border:1px solid #56657d;border-left:6px solid var(--c);padding:10px;background:var(--panel)}
.suit.top{border-color:var(--gold);box-shadow:0 0 14px var(--c)}
.suit b{font-size:19px}.suit p{margin:4px 0}
.bar{height:6px;background:var(--c)}
#focus{font-size:20px;color:var(--gold);margin:12px 0}
.book{display:grid;grid-template-columns:1fr 34px 1fr;background:var(--binder);padding:14px;border-radius:12px;border:2px solid var(--gold);box-shadow:0 20px 40px #000a}
.page{background:var(--page);padding:12px;display:grid;grid-template-columns:repeat(3,1fr);gap:8px;align-content:start;box-shadow:inset 0 0 30px #0009}
.rings{background:repeating-linear-gradient(transparent 0 50px,var(--steel) 50px 58px,#4a5465 58px 62px,transparent 62px 100px)}
.pocket{border:1px solid #ffffff30;padding:4px;aspect-ratio:5/7.6;position:relative}
.no{position:absolute;bottom:-1px;right:4px;font-size:11px}
.card{width:100%;height:94%;padding:4px;display:flex;flex-direction:column;background:linear-gradient(135deg,#fff9,#0003 30%,#fff7 50%,#0004),var(--frame);color:var(--ink);border:0;border-radius:7px;text-align:center;overflow:hidden}
.card>*{flex:none}
.top1{display:flex;justify-content:space-between;background:var(--c);color:#fff;padding:0 5px;border-radius:4px 4px 0 0;font-size:13px}
.nm{font-weight:700;font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.art{flex:1;min-height:0;position:relative;overflow:hidden;border:2px solid var(--c);display:flex;flex-direction:column;justify-content:center;color:#fff;background:repeating-conic-gradient(from 20deg,#ffffff14 0 20deg,transparent 0 50deg),var(--ink)}
.emblem{grid-template:100%/100%;place-items:center}.art .emblem{font-size:30px;width:min(70%,72px)}
.art small{font-weight:700}
.ap{display:flex;justify-content:space-between;background:var(--ink);color:var(--gold);padding:0 5px;font-weight:700;font-size:12px;border-radius:0 0 4px 4px}
dialog{background:var(--panel);color:var(--steel);border:3px double var(--gold);width:min(420px,94vw)}
dialog::backdrop{background:#000b}
dialog label{display:block;margin-bottom:8px}dialog label>*{width:100%}
@media(max-width:760px){header,.book{grid-template-columns:1fr}.rings{display:none}.page{padding:6px;gap:4px}.nm,.top1,.ap{font-size:10px}.art .emblem{font-size:20px}}
.dock{flex:1 1 100%;display:grid;grid-template-columns:70px 1fr;align-items:end}
.dial{height:70px;border-radius:50%;background:repeating-radial-gradient(#555f70 0 4px,#161a22 4px 11px);border:3px solid var(--gold);margin-right:-14px;z-index:1}
.mini{flex:none;width:34px;height:44px}
.pages>span{flex:1;min-width:0;display:flex;background:radial-gradient(#14336b,#05070c)}
@media(max-width:600px){.dock{grid-template-columns:1fr}.dial{display:none}}
.master{flex:1 1 100%;display:grid;grid-template-columns:110px 1fr;align-items:center}.master .hilt{grid-area:1/1}
.holder{min-width:0;padding:10px 30px 0 10px;background:linear-gradient(#3a3f4a,#101218);clip-path:polygon(0 0,96% 0,100% 35%,92% 100%,5% 100%);text-align:center}
.holder .pages{height:56px}.holder .pages>span{align-items:center;justify-content:center;font-size:28px;color:#fff}
.holder strong{display:block;color:var(--gold);font:700 20px Cinzel,serif}.etch{height:16px;background:repeating-linear-gradient(105deg,var(--gold) 0 34px,#15181f 34px 42px)}
.empty .wrap>:not(#tabs):not(details):not(:first-child){display:none}
.rouzer{flex:1 1 100%;width:100%;height:auto;filter:drop-shadow(0 8px 8px #000a)}.rouzer text{text-anchor:middle;font-family:Cinzel,serif;font-weight:700}
.weapon{position:relative;flex:1 1 100%}.weapon .rouzer{display:block}.gun :is(path,rect)[fill]:not([fill=none]){filter:url(#bev) drop-shadow(1px 4px 1px #0008)}
.tome{display:block;width:100%;max-width:290px;margin:auto;padding:0;border:0;background:none;cursor:pointer}.tome svg{display:block;width:100%;filter:drop-shadow(0 8px 8px #000a)}
.tome text{text-anchor:middle;dominant-baseline:central;fill:#fff}
.blade{flex:1 1 100%;display:flex;justify-content:center;gap:clamp(8px,2.5vw,26px);padding:14px 0 6px}
.blade .relic{flex:0 1 190px;min-width:0;aspect-ratio:5/7.6;display:grid;grid-template-rows:minmax(0,1fr) auto auto;gap:5px;padding:26px 9px 24px;position:relative;border:4px solid #111;border-radius:12px;color:#2a1610;background:radial-gradient(circle at 30% 20%,#fffaf0,#d9ccb4);box-shadow:0 8px 16px #000a;transition:transform .2s}
.relic:hover{transform:translateY(-5px)}
.blade .relic.on{transform:translateY(-10px);box-shadow:0 0 0 3px var(--gold),0 0 22px var(--c)}
.blade.full .relic{box-shadow:0 0 10px 3px #ffd84a}.blade.full .relic.on{box-shadow:0 0 0 4px #fff,0 0 22px 8px #ffd84a}
.pip{position:absolute;top:3px;left:9px;font:400 19px/1 "Pirata One",serif;color:var(--c)}
.pip.low{top:auto;left:auto;bottom:3px;right:9px;transform:rotate(180deg)}
.window{min-height:0;position:relative;display:grid;place-items:center;overflow:hidden;border:4px ridge var(--gold);color:#fff;font-size:clamp(34px,7vw,76px);text-shadow:0 0 14px #000;background:repeating-conic-gradient(#ffffff17 0 6deg,transparent 0 22.5deg),radial-gradient(var(--c),#0a0608 85%)}
.window::after{content:"";position:absolute;inset:4px;border:1px solid var(--gold);clip-path:polygon(0 0,28% 0,0 20%,0 80%,28% 100%,72% 100%,100% 80%,100% 20%,72% 0,100% 0,100% 100%,0 100%)}
.window img{position:absolute;width:100%;height:100%;object-fit:cover}
.plate{background:#17100d;color:#ecd48f;border:2px solid var(--gold);font:400 clamp(13px,2vw,19px)/1.1 "Pirata One",serif;padding:4px 2px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.info{font-size:clamp(10px,1.4vw,14px);line-height:1.1}
.relic.blank .window{background:repeating-linear-gradient(45deg,#3a2a18 0 8px,#17100d 8px 16px);color:var(--gold)}
#bg{position:fixed;inset:0;z-index:-1;background:center/cover no-repeat}
#presets button{display:flex;align-items:center;gap:8px}#presets i{width:22px;height:22px;border:3px solid;border-radius:3px}
#presets .on{outline:2px solid var(--gold)}
[hidden]{display:none!important}.card.special{--frame:#c6afe0}

/* layered finish; weapons are left alone */
button:not(.card,.tome,.relic){border:1px solid var(--gold);border-radius:6px;background:linear-gradient(#ffffff2e,#ffffff0a 48%,#0003 52%,#0005),var(--btn);box-shadow:inset 0 1px #fff4,inset 0 -2px 4px #0008,0 3px 8px #0009;text-shadow:0 1px 2px #000}
button:not(.card,.tome,.relic):active{transform:translateY(1px)}button:disabled{opacity:.45;cursor:default}
input,textarea,select{border-radius:6px;box-shadow:inset 0 2px 6px #000a,0 1px #fff2}
h2,#name{color:var(--gold);text-shadow:0 1px #000,0 0 12px #d8b35a66}
header,dialog,details{border-radius:10px;background:radial-gradient(ellipse at top,#ffffff1c,transparent 60%),repeating-linear-gradient(45deg,#ffffff06 0 2px,transparent 2px 6px),var(--panel);box-shadow:inset 0 0 0 4px var(--panel),inset 0 0 0 5px #d8b35a80,0 12px 30px #000b}
header{padding:22px}details{padding:12px 16px;border:1px solid var(--gold)}summary{cursor:pointer;font:700 17px Cinzel,serif;color:var(--gold)}
#focus{padding:10px 16px;text-align:center;border-block:1px solid var(--gold);background:linear-gradient(90deg,transparent,var(--panel) 20% 80%,transparent)}
.suit{position:relative;overflow:hidden;border-radius:8px;background:linear-gradient(135deg,color-mix(in srgb,var(--c) 45%,transparent),transparent 65%),var(--panel);box-shadow:inset 0 1px #fff3,0 6px 14px #0009}
.suit::after{content:attr(data-sym);position:absolute;right:6px;top:-14px;font-size:84px;opacity:.14}
.bar{border-radius:4px;background:linear-gradient(#fff8,transparent 50%,#0006),var(--c);box-shadow:0 0 8px var(--c)}
#pg{font:700 15px Cinzel,serif;color:var(--gold)}
.book{position:relative;padding:20px;background:radial-gradient(circle at 25% 15%,#ffffff24,transparent 45%),repeating-radial-gradient(circle at 30% 40%,#0000 0 3px,#0002 3px 4px),linear-gradient(135deg,#0000 40%,#0008),var(--binder);box-shadow:inset 0 0 0 4px #0006,inset 0 0 40px #000a,0 24px 50px #000c}
.book::before{content:"";position:absolute;inset:8px;border:2px dashed #d8b35a99;border-radius:8px;pointer-events:none}
.page{border-radius:8px;border:1px solid #d8b35a66;background:repeating-linear-gradient(0deg,#ffffff07 0 1px,transparent 1px 4px),repeating-linear-gradient(90deg,#ffffff07 0 1px,transparent 1px 4px),radial-gradient(#ffffff14,transparent 75%),var(--page)}
.rings{background:repeating-linear-gradient(transparent 0 46px,#232a36 46px 49px,#fff 52px,var(--steel) 56px,#39414f 63px,#000a 66px,transparent 69px 100px)}
.pocket{border-radius:9px;background:linear-gradient(160deg,#ffffff1a,transparent 35%,#0004);box-shadow:inset 0 0 8px #000a,0 1px #fff2}
.no{color:var(--gold);text-shadow:0 1px 2px #000}
.card{position:relative;padding:5px;gap:2px;box-shadow:inset 0 0 0 1px #fff9,inset 0 0 0 3px #0004,0 5px 10px #000a;transition:transform .2s}
.card:hover{transform:translateY(-4px) scale(1.03);z-index:2}
.top1{align-items:center;background:linear-gradient(#fff5,#0000 45%,#0005),var(--c);text-shadow:0 1px 2px #000}
.stars{color:#ffe28a;font-size:10px;letter-spacing:-1px;white-space:nowrap}
.nm{font-family:Cinzel,serif;font-size:11px;background:linear-gradient(#fffc,#fff6);border:1px solid #0006;border-radius:3px;padding:1px 3px}
.art{border-radius:4px;box-shadow:inset 0 0 18px #000,0 0 0 1px var(--gold);background:radial-gradient(circle at 50% 45%,color-mix(in srgb,var(--c) 85%,#fff),transparent 62%),repeating-conic-gradient(from 20deg,#ffffff1c 0 8deg,transparent 0 24deg),linear-gradient(#0000 55%,#000b),var(--ink)}
.card[data-s="1"] .art{background:repeating-radial-gradient(circle,#0000 0 9px,#ffffff26 10px 11px),radial-gradient(var(--c),#0000 70%),var(--ink)}
.card[data-s="2"] .art{background:repeating-linear-gradient(45deg,#ffffff1f 0 1px,transparent 1px 11px),repeating-linear-gradient(-45deg,#ffffff1f 0 1px,transparent 1px 11px),radial-gradient(var(--c),#0000 75%),var(--ink)}
.card[data-s="3"] .art{background:radial-gradient(circle at 20% 25%,#fff5 0 2px,#0000 3px),radial-gradient(circle at 80% 70%,#fff5 0 2px,#0000 3px),radial-gradient(var(--c),#0000 75%),var(--ink)}
.art .emblem{filter:drop-shadow(0 0 2px var(--gold)) drop-shadow(0 3px 4px #000)}.art small{text-shadow:0 1px 3px #000}
.tx{font:500 10px/1.15 Rajdhani,sans-serif;height:27px;overflow:hidden;background:#fffaf0d9;border:1px solid #0005;border-radius:3px;padding:1px 3px}
.ap{background:linear-gradient(#ffffff30,#0000 50%),var(--ink);border:1px solid var(--gold)}
.card.special::after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(115deg,#0000 25%,#ff7ad94d 40%,#7ae7ff4d 50%,#fff07a4d 60%,#0000 75%);mix-blend-mode:screen}
.relic::before{content:"";position:absolute;inset:4px;border:1px solid var(--gold);border-radius:7px;box-shadow:inset 0 0 10px #8a6a2a66;pointer-events:none}
.window{box-shadow:inset 0 0 22px #000,0 0 0 2px #17100d}.plate{border-radius:4px;background:linear-gradient(#ffffff26,#0000 50%),#17100d}
.tome svg{filter:drop-shadow(0 10px 10px #000c) drop-shadow(0 0 8px #d8b35a55)}
.gbox{border:1px solid #d8b35a80;border-radius:8px;padding:10px;margin-bottom:10px;background:#ffffff08}
@media(max-width:760px){.nm{font-size:9px}.stars{font-size:7px}.tx{display:none}.book{padding:12px}}
@media(prefers-reduced-motion:reduce){.card,.relic{transition:none}.card:hover,.relic:hover{transform:none}}
#bg::after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse,transparent 55%,#000a)}
</style>
</head>
<body>
<div id="bg" aria-hidden="true"></div>
<div class="wrap">
<div class="row"><label>Page title <input id="title"></label><button id="save">Save as HTML</button></div>
<div class="row"><label>Cards in deck <input id="size" type="number" min="1" max="600" style="width:90px"></label></div>
<details><summary>Settings</summary><p>Background design</p><div class="row" id="presets"></div><div class="row"><button id="bgup">Upload your own background</button><button id="bgoff">Remove upload</button><label>Image fit <select id="bgfit"><option value="cover">Fill screen</option><option value="contain">Show whole image</option></select></label></div><p>Colors</p><div class="row" id="colors"></div> <button id="reset">Reset colors</button></details>
<div class="row tabs" id="tabs"></div>
<header>
 <div><button class="tome" id="tome" title="Change deck cover" aria-label="Change deck cover"></button>
 <div class="row"><button id="cover">Add cover image</button><button id="nocover">Remove</button></div></div>
 <div><input id="name" aria-label="Deck name"><textarea id="desc" rows="3" aria-label="Deck description"></textarea></div>
</header>
<div id="focus"></div>
<div class="suits" id="suits"></div>
<div class="row"><button id="prev">Previous pages</button><span id="pg"></span><button id="next">Next pages</button></div>
<div class="book"><div class="page" id="left"></div><div class="rings"></div><div class="page" id="right"></div></div>
</div>
<dialog id="gen">
 <h2>New decks</h2>
 <label><input type="checkbox" id="keep" style="width:auto"> Keep my current decks</label>
 <label>How many<select id="count"></select></label>
 <div id="briefs"></div>
 <p>Mention things like attack, combo, trap or healing, plus themes like fire or dragon. A blank box gives a surprise deck.</p>
 <div class="row"><button id="make">Generate</button><button id="cancel">Cancel</button></div>
</dialog>
<dialog id="dlg">
 <h2>Edit card</h2>
 <label>Name<input id="cn" maxlength="40"></label>
 <label>Suit<select id="cs"></select></label>
 <label>Stars<input id="cl" type="number" min="1" max="10"></label>
 <label>ATK<input id="ca" type="number" min="0" step="100"></label>
 <label>Effect<textarea id="ce" rows="3"></textarea></label>
  <p id="upg" style="white-space:pre-line"></p>
 <div class="row"><button id="ci">Add image</button><button id="cx">Remove image</button><button id="ok">Done</button></div>
</dialog>
<dialog id="exp"><h2>Deck code</h2><p id="expinfo"></p>
 <textarea id="code" rows="8" readonly style="width:100%;word-break:break-all" aria-label="Deck code"></textarea>
 <div class="row"><button id="copy">Copy code</button><button id="expx">Close</button></div></dialog>
<input type="file" id="file" accept="image/*" hidden>
<script type="application/json" id="data">null</script>
<script>
const $=id=>document.getElementById(id);
const S=[
{s:'♠',n:'Beast',c:'#1f4fa8',d:'Your fighters. They attack, defend and win the duel.',f:'an aggressive battle deck',a:['Iron','Mirror','Thunder','Crimson','Azure'],b:['Stag','Drake','Lion','Hawk','Cobra'],e:['Gains 500 ATK when attacking.','Can attack twice if you discard 1 card.','When destroyed, draw 1 card.']},
{s:'♦',n:'Spell',c:'#c46a12',d:'One-time powers you play on your turn to boost or strike.',f:'a combo and tactics deck',a:['Burst','Solar','Rapid','Prism'],b:['Vent','Surge','Slash','Shift'],e:['Draw 2 cards.','One Beast gains 1000 ATK this turn.','Destroy 1 set card.']},
{s:'♣',n:'Trap',c:'#23713f',d:'Set face down, then spring them on your opponent’s turn.',f:'a control deck that punishes attacks',a:['Hidden','Shattered','Silent','Binding'],b:['Snare','Reflection','Seal','Ambush'],e:['Negate 1 attack.','Return the attacker to its owner’s hand.','Cancel 1 Spell.']},
{s:'♥',n:'Bond',c:'#a3141c',d:'Allies and contracts that heal, protect and power up Beasts.',f:'a support deck built to outlast',a:['Guardian','Eternal','Sacred','Kindred'],b:['Pact','Oath','Charm','Link'],e:['Restore 1000 life.','Equipped Beast cannot be destroyed once.','Revive 1 Beast from your discard pile.']}];
const pick=a=>a[Math.random()*a.length|0];
const el=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
const img=src=>{const i=el('img');i.src=src;i.alt='';return i};
const emblem=(src,s)=>{const e=el('div','emblem');if(src)e.append(img(src));else e.textContent=s;return e};
const KEY=[/attack|aggress|beast|monster|fight|strong|rush|damage|power/g,/spell|combat|strike|skill|magic|combo|draw|burst|tactic|speed|fast/g,/trap|control|counter|defen|block|negat|trick|ambush/g,/heal|support|protect|life|bond|ally|allies|surviv|reviv|contract/g];
const ELEM=['fire','flame','water','ice','wind','earth','shadow','dark','light','thunder','mirror','steel'],BEAST=['dragon','wolf','knight','phoenix','tiger','shark','serpent','lion','hawk','beetle'];
const L=t=>t.trim().split('\n').map(x=>x.split('|'));
const PH={0:{d:'Rare summons that usually fight without skills.'},1:{n:'Combat',d:'Unique attacks you perform yourself.',f:'an aggressive combat deck',l:L(`
Rising Dragon Uppercut|Deal 900 damage and launch the target, so it cannot block next turn.
Falling Comet Heel|Deal 1000 damage. Deals 300 more if the target attacked last turn.
Iron Palm Breaker|Deal 700 damage and ignore the target’s defense.
Whirlwind Roundhouse|Deal 500 damage to every opposing Beast.
Viper Jab Flurry|Hit 4 times for 250 damage each.
Thunderclap Elbow|Deal 800 damage. The target cannot use Traps this turn.
Shoulder Ram|Deal 600 damage and switch the target to defense.
Crescent Sweep|Deal 500 damage and trip the target, cancelling its next attack.
Meteor Suplex|Deal 1200 damage, but you take 300.
Mirror Counter|When attacked, return the full damage to the attacker.
Flash Step Slash|Attack first, before any response, for 700 damage.
Lion’s Roar Headbutt|Deal 900 damage. Deals double if your life is below the target’s.
Phantom Knee|Deal 600 damage directly to your opponent.
Hundred Fist Barrage|Discard up to 3 cards and deal 500 damage for each.`)},
2:{d:'Debuffs you inflict on others.',f:'a control deck that weakens opponents',l:L(`
Crippled Stance|The target loses 500 ATK for 2 turns.
Shattered Guard|The target takes 300 extra damage from every hit this turn.
Concussion|The target skips its next attack.
Bleeding Cut|The target takes 200 damage at the start of each of its turns.
Pressure Point Lock|The target cannot use its effects until your next turn.
Blinding Dust|The target’s next attack misses.
Sapped Strength|Halve the target’s ATK this turn.
Heavy Limbs|The target cannot attack twice and loses 300 ATK.
Marked Prey|Your attacks on the target gain 500 ATK.
Dread|The target cannot attack you while you have a buff.`)},
3:{d:'Buffs you apply to yourself.',f:'a buff deck built to keep you standing',l:L(`
Second Wind|Restore 1000 of your life.
Adrenaline Surge|Gain 800 ATK this turn.
Iron Skin|Halve all damage you take until your next turn.
Battle Focus|Your next attack cannot miss or be countered.
Quickened Step|Use 2 Combat cards this turn.
Unbreakable Will|Survive one defeating hit with 100 life.
Warrior’s Breathing|Restore 400 life at the start of your next 3 turns.
Burning Spirit|Gain 300 ATK for each debuff on your opponents.
Clear Mind|Remove all debuffs from yourself and draw 1 card.
Guard Aura|Negate the next damage you would take.`)}};
const look=(i,p)=>p?{...S[i],...PH[i]}:S[i];
const kind=a=>{const n=a.filter(c=>c.p).length;return !n?0:n===a.length?1:2};
const suitsFor=a=>S.map((t,i)=>{const k=kind(a),q=look(i,k===1);return k===2&&i===1?{...q,n:'Spell/Combat'}:q});
const CAP=[0,1000,1500,1800,2000,2600,3000,3600,4000,4600,5000];
const rnd=(a,b)=>a+Math.floor(Math.random()*(b-a+1));
const atk=l=>rnd(l>1?CAP[l-1]/100+1:5,CAP[l]/100)*100,high=()=>pick([6,6,6,7,7,8,8,9,10]);
const UP=[[
['Then draw 1 card.','One Beast gains 300 ATK this turn.'],
['Your opponent cannot respond with Traps.','Return this card to your hand if a Beast wins a battle this turn.'],
['All your Beasts gain 800 ATK this turn.','Destroy 1 opposing Beast with 2000 ATK or less.'],
['Your Beasts cannot be destroyed until your next turn.','Revive 1 Beast and let it attack immediately.'],
['Destroy all opposing set cards, then one Beast attacks twice.','Fuse 2 Beasts from your hand or field without a Bond.']],[
['Chain: draw 1 card if this hits.','Gain 300 ATK this turn.'],
['This attack cannot be countered by Traps.','Attack again at half ATK.'],
['Break guard: ignore the defender’s effects.','Hit every opposing Beast for 800 damage.'],
['You take no damage until your next turn.','Recover life equal to half the damage dealt.'],
['Finisher: double your ATK and break through all defenders.','Use 2 other Combat cards from your discard pile at once.']]];
const full=c=>[c.text,...(c.s===1?UP[c.p?1:0].slice(0,Math.floor(c.level/2)).map((o,i)=>`${i*2+2}★: ${o[(c.v>>i)&1]}`):[])];
function fit(c){if(c.s)delete c.fus;if(c.s!==1)delete c.adv;if(c.s>1){delete c.level;c.ap=0;return}
 const hi=c.fus||c.adv?10:5,lo=hi>5?6:1;c.level=Math.min(hi,Math.max(lo,Math.round(c.level)||lo));c.ap=c.s?0:Math.min(CAP[c.level],Math.max(0,c.ap||atk(c.level)))}
function move(i,used){const l=PH[i].l,free=l.filter(x=>!used.has(x[0]));const [n,text]=pick(free.length?free:l);let name=n,k=2;while(used.has(name))name=n+' '+k++;used.add(name);return{name,text}}
function card(i,words={e:[],b:[]},p=false,used=new Set()){const t=look(i,p),l=rnd(1,5),c={s:i,p,v:rnd(0,31),name:(words.e.length&&Math.random()<.7?cap(pick(words.e)):pick(t.a))+' '+(!i&&words.b.length&&Math.random()<.7?cap(pick(words.b)):pick(t.b)),ap:i?0:atk(l),text:pick(t.e),img:''};if(i<2)c.level=l;if(p&&!i)c.text='Summons this beast to fight. '+(Math.random()<.85?'It has no skills.':pick(t.e));if(p&&i)Object.assign(c,move(i,used),{u:1});return c}
const cap=w=>w[0].toUpperCase()+w.slice(1);
function deck(about='',size=40,p=false){
 const q=about.toLowerCase(),has=w=>new RegExp('\\b'+w+'s?\\b').test(q),words={e:ELEM.filter(has),b:BEAST.filter(has)};
 let hit=KEY.map((k,i)=>[i,(q.match(k)||[]).length]).filter(x=>x[1]).sort((a,b)=>b[1]-a[1]).map(x=>x[0]);
 if(!hit.length&&words.b.length)hit=[0];
 if(!q.trim()){const f=pick([0,1,2,3,-1]);if(f>=0)hit=[f]}
 const [f,g]=hit,rest=[0,1,2,3].filter(x=>x!==f&&x!==g);
 const suit=n=>{if(p){const b=Math.max(1,Math.round(size*.05));if(n<b)return 0;
 const [a,c]=[...new Set(hit.map(x=>x||1))],o=[1,2,3].filter(x=>x!==a&&x!==c),x=(n-b)/(size-b);
 return a===undefined?1+n%3:x<(c?.45:.55)?a:c&&x<.75?c:o[n%o.length]}if(f===undefined)return n%4;const x=n/size;if(g===undefined)return x<.55?f:rest[n%3];return x<.45?f:x<.75?g:rest[n%2]};
 const used=new Set();const theme=[...words.e,...words.b].map(cap).slice(0,2).join(' ');
 return{name:(theme||(f===undefined?'Four Suit':look(p?f||1:f,p).n))+' Deck',desc:about.trim()||'Describe your strategy here.',cover:'',cards:Array.from({length:size},(_,n)=>card(suit(n),words,p,used)).sort((a,b)=>a.s-b.s)}}
let maxSide=420,W,D,page=0,cur,target,embedded=null;
try{embedded=JSON.parse($('data').textContent)}catch(e){}
const key='binder-'+(embedded?embedded.stamp:'main');
try{W=JSON.parse(localStorage.getItem(key))}catch(e){}
W=W||embedded||{decks:[deck()]};
if(W.cards)W={title:W.title,colors:W.colors,decks:[W]};
W.title=W.title||document.title;W.active=W.active||0;if(!W.decks[W.active])W.active=0;D=W.decks[W.active];
W.decks.forEach(d=>d.cards.forEach(c=>{if(c.v!=null)return;c.v=rnd(0,31);if(c.s<2){c.level=Math.min(5,Math.max(1,Math.ceil(c.level/2)));if(!c.s)c.ap=atk(c.level)}else delete c.level}));
function store(){try{localStorage.setItem(key,JSON.stringify(W))}catch(e){}}
function go(i){W.active=i;D=W.decks[i];page=0;render()}
W.decks.forEach(d=>{const used=new Set();d.cards.forEach(c=>{if(!c.p||!c.s||c.u)return;Object.assign(c,move(c.s,used),{u:1});if(c.of)c.of=[{...c,adv:false,of:undefined,level:Math.min(5,c.level)}]})});
W.decks.forEach(d=>{if(!d.parts)d.cards.forEach(c=>{if(c.adv){delete c.adv;fit(c)}})});
let BOOST=-1;const MULT=1.1,up=n=>Math.round(n*MULT/10)*10;
const lines=c=>full(c).map(t=>c.s===1&&BOOST===1?t.replace(/\d+(?= (?:damage|more\b|ATK\b(?! or less)))/g,n=>up(+n)):t);
function cardEl(c){const t=look(c.s,c.p),sp=c.adv||c.fus,kindName=c.fus?'Fusion':c.adv?'Advent '+t.n:t.n,b=el('button',sp?'card special':'card');b.style.setProperty('--c',sp?`color-mix(in srgb,${t.c} 60%,#8b3fd1)`:t.c);
 const top=el('div','top1');top.append(el('span','',t.s),el('span','stars',c.s<2?'★'.repeat(c.level):''));
 const art=el('div','art');art.append(emblem(c.img,t.s),el('small','',kindName));
 const ap=el('div','ap');ap.append(el('span','',c.s?kindName+(BOOST===c.s?' ▲':''):'ATK '+(BOOST===0?up(c.ap)+' ▲':c.ap)),el('span','',t.s));
 b.dataset.s=c.s;b.append(top,el('div','nm',c.name),art,el('div','tx',lines(c)[0]),ap);b.title=c.name+': '+lines(c).join(' ');b.onclick=()=>edit(c);return b}
const C=[['panel','Panels','#0b1120'],['btn','Buttons','#2b374b'],['steel','Text','#c9d2dc'],['gold','Trim','#d8b35a'],['binder','Binder','#5a1016'],['page','Pages','#1b2433'],['cover','Deck cover','#3567b5'],['frame','Card frame','#a9b4c2'],...S.map((t,i)=>['s'+i,t.n+' suit',t.c])];
function paint(){W.colors=W.colors||{};C.forEach(([k,,v])=>{const x=W.colors[k]||v;document.documentElement.style.setProperty('--'+k,x);$('col-'+k).value=x});S.forEach((t,i)=>t.c=W.colors['s'+i]||C[8+i][2])}
C.forEach(([k,n])=>{const l=el('label','',n+' '),i=el('input');i.type='color';i.id='col-'+k;i.style.cssText='width:44px;height:32px;padding:2px';i.oninput=()=>{W.colors[k]=i.value;render()};l.append(i);$('colors').append(l)});
$('reset').onclick=()=>{W.colors={};render()};
$('size').onchange=()=>{const n=Math.min(D.parts?600:200,Math.max(1,Math.round(+$('size').value)||D.cards.length)),a=D.cards;
 if(n<a.length){if(!confirm(`Remove ${a.length-n} cards from the end of the binder?`))return render();a.length=n}
 else{const p=kind(a)===1,used=new Set(a.map(c=>c.name));while(a.length<n)a.push(card(p?1+a.length%3:a.length%4,undefined,p,used))}
 a.sort((x,y)=>x.s-y.s);page=0;render()};
const lead=d=>{const n=S.map((_,i)=>d.cards.filter(c=>c.s===i).length);return n.indexOf(Math.max(...n))};
function btn(text,fn,cls){const b=el('button',cls,text);b.onclick=fn;return b}
function fuse(all,[ns,np]){const b=ns<2?[]:all.filter(c=>!c.s&&!c.of&&!c.p).sort(()=>Math.random()-.5),used=new Set(),made=[];
 for(let i=0;i+1<b.length;i+=2)if(Math.random()<.1){const x=b[i],y=b[i+1],l=high();used.add(x).add(y);
  made.push({s:0,v:0,p:false,fus:true,level:l,ap:atk(l),name:x.name.split(' ')[0]+' '+y.name.split(' ').pop(),text:`Fusion of ${x.name} and ${y.name}. ${pick(S[0].e)}`,img:x.img||y.img,from:x.from,of:[x,y]})}
 return all.filter(c=>!used.has(c)).map(c=>np>1&&c.p&&c.s===1&&!c.of&&Math.random()<.08?{...c,adv:true,level:high(),of:[c]}:c).concat(made)}
function merge(){const ds=W.decks,total=ds.reduce((n,d)=>n+d.cards.length,0);
 if(!confirm(`Combine ${ds.length} decks into one ${total}-card master deck? You can separate them again later.`))return;
 ds.forEach((d,i)=>d.cards.forEach(c=>{c.from=i;c.of?.forEach(o=>o.from=i)}));
 const k=[0,1].map(p=>ds.reduce((n,d)=>n+(d.k?d.k[p]:+(kind(d.cards)===p)),0));
 W.decks=[{k,from:ds.map(({cards,...d})=>d),name:'Master Deck',desc:'Combined from '+ds.map(d=>d.name).join(', ')+'.',cover:ds.find(d=>d.cover)?.cover||'',runes:'MASTER DECK',
 parts:ds.flatMap(d=>d.parts||[{s:lead(d),cover:d.cover}]).slice(0,3),cards:fuse(ds.flatMap(d=>d.cards),k).sort((a,b)=>a.s-b.s)}];go(0)}
function openGen(){const n=W.decks.length;$('keep').checked=n>0&&n<3;$('keep').disabled=!n||n>2;$('cancel').hidden=!!W.forced;slots();$('gen').showModal()}
function removeAll(){if(!confirm('Remove all decks? This cannot be undone.'))return;W.decks=[];W.active=0;W.forced=false;D=undefined;page=0;render()}
function discard(){if(!confirm('Discard the master deck? You will need to generate new decks.'))return;W.decks=[];W.active=0;W.forced=true;D=undefined;page=0;render();openGen()}
function separate(){const m=D,meta=m.from||m.parts.map((_,i)=>({name:'Deck '+(i+1),desc:'',cover:''}));
 if(!confirm(`Separate the master deck back into ${meta.length} decks?`))return;
 W.decks=meta.map((d,i)=>({...d,cards:m.cards.flatMap(c=>c.of||c).filter((c,k)=>(c.from??k%meta.length)===i)})).filter(d=>d.cards.length);go(0)}
function tabs(){const t=$('tabs'),n=W.decks.length;t.replaceChildren();
 if(n&&D.parts){t.append(btn('Export deck code',exportCode),btn('Separate decks',separate),btn('Discard master deck',discard),btn('Remove all decks',removeAll));return}
 const blade=el('div',n===3?'blade full':'blade');
 for(let i=0;i<3;i++){const d=W.decks[i],x=d?lead(d):null,b=btn('',d?()=>go(i):openGen,'relic'+(!d?' blank':i===W.active?' on':''));
  b.style.setProperty('--c',d?S[x].c:'#5a4a33');b.setAttribute('aria-pressed',!!d&&i===W.active);
  const mark=d?S[x].s:'✦',win=el('span','window',mark);if(d&&d.cover)win.replaceChildren(img(d.cover));
  b.append(el('span','pip',mark+' '+['I','II','III'][i]),win,el('span','plate',d?d.name:'Empty slot'),el('span','info',d?suitsFor(d.cards)[x].n+', '+d.cards.length+' cards':'Tap to create'),el('span','pip low',mark+' '+['I','II','III'][i]));blade.append(b)}
 if(n)t.append(blade);t.append(btn('New decks',openGen));
 if(n)t.append(btn('Export deck code',exportCode),btn('Remove all decks',removeAll));
 if(n>1)t.append(btn('Combine into master deck',merge),btn('Remove this deck',()=>{if(confirm('Remove '+D.name+'?')){W.decks.splice(W.active,1);go(0)}}))}
async function exportCode(){
 const json=JSON.stringify({deck:D,colors:W.colors||{}});
 const zip=new Blob([json]).stream().pipeThrough(new CompressionStream('gzip'));
 const bytes=new Uint8Array(await new Response(zip).arrayBuffer());
 let bin='';for(const x of bytes)bin+=String.fromCharCode(x);
 $('code').value='DECK1.'+btoa(bin);$('copy').textContent='Copy code';
 $('expinfo').textContent=D.name+', '+D.cards.length+' cards. Paste this into the weapons page.';
 $('exp').showModal();$('code').select()}
$('copy').onclick=async()=>{$('code').select();try{await navigator.clipboard.writeText($('code').value)}catch(e){if(!document.execCommand('copy'))return}$('copy').textContent='Copied'};
$('expx').onclick=()=>$('exp').close();
function slots(){const max=$('keep').checked?3-W.decks.length:3;$('count').replaceChildren(...Array.from({length:max},(_,i)=>new Option(i+1)));briefs()}
function briefs(){const nums=[...$('briefs').querySelectorAll('input')].map(t=>t.value);const cls=[...$('briefs').querySelectorAll('select')].map(t=>t.value);const old=[...$('briefs').querySelectorAll('textarea')].map(t=>t.value);$('briefs').replaceChildren(...Array.from({length:+$('count').value},(_,i)=>{const l=el('label','','Deck '+(i+1)+' should specialize in'),t=el('textarea');t.rows=2;t.maxLength=200;t.value=old[i]||'';l.append(t);const c=el('select');c.add(new Option('Summoner','0'));c.add(new Option('Physical','1'));c.value=cls[i]||'0';const k=el('label','','Deck '+(i+1)+' classification');k.append(c);const num=el('input');num.type='number';num.min=1;num.max=200;num.value=nums[i]||(D&&!D.parts?D.cards.length:40);const m=el('label','','Number of cards (1 to 200)');m.append(num);const box=el('div','gbox');box.append(k,m,l);return box}))}
$('gen').oncancel=e=>{if(W.forced)e.preventDefault()};$('keep').onchange=slots;$('count').onchange=briefs;$('cancel').onclick=()=>$('gen').close();
$('make').onclick=()=>{const keep=$('keep').checked;if(!keep&&W.decks.length&&!confirm('Replace all current decks?'))return;
 const cls=$('briefs').querySelectorAll('select'),nums=$('briefs').querySelectorAll('input'),made=[...$('briefs').querySelectorAll('textarea')].map((t,i)=>deck(t.value,Math.min(200,Math.max(1,Math.round(+nums[i].value)||40)),cls[i].value==='1')),first=keep?W.decks.length:0;
 W.decks=(keep?W.decks:[]).concat(made);W.forced=false;$('gen').close();go(first)};
function wheel(lead){const list=D.parts?D.parts.map(x=>x.s):lead===null?[0,1,2,3]:[lead];
 const cards=Array.from({length:12},(_,i)=>{const s=list[i%list.length];return `<g transform="rotate(${i*30} 150 150)"><path d="M113 12Q150 -2 187 12L165 112H135Z" fill="${S[s].c}" stroke="#d8b35a" stroke-width="4"/><path d="M122 20Q150 10 178 20L163 90H137Z" fill="none" stroke="#ffffff66" stroke-width="2"/><text x="150" y="42" font-size="24">${S[s].s}</text></g>`}).join('');
 $('tome').innerHTML=`<svg viewBox="0 0 300 300">${cards}<circle cx="150" cy="150" r="76" fill="#10182c" stroke="#d8b35a" stroke-width="7"/><clipPath id="hubclip"><circle cx="150" cy="150" r="70"/></clipPath>${D.cover?'<image x="80" y="80" width="140" height="140" preserveAspectRatio="xMidYMid slice" clip-path="url(#hubclip)"/>':`<text x="150" y="152" font-size="76">${lead===null?'✦':S[lead].s}</text>`}</svg>`;
 if(D.cover)$('tome').querySelector('image').setAttribute('href',D.cover)}
const P={silver:['Silver marble','#d9dadd','#6c7078','#d6d2ca','#8d867c'],copper:['Copper rust','#d0643c','#5a2012','#5a2410','#140805'],
jade:['Jade night','#8fc7a4','#245c46','#1d2c48','#060a14'],amber:['Amber ore','#e8bd4c','#6e4a0c','#a45a14','#33220c'],
steel:['Gold and steel','#e8bd4c','#6e4a0c','#8a8d92','#1c1d20'],obsidian:['Gold and obsidian','#e8bd4c','#6e4a0c','#46423d','#0b0a09']};
function scene(k){const [,hi,lo,s1,s2]=P[k],w=innerWidth,h=innerHeight,m=w/2;
 const tex=k==='steel'?`<pattern id="t" width="8" height="16" patternUnits="userSpaceOnUse"><rect width="8" height="7" fill="#fff" opacity=".22"/><rect y="13" width="8" height="3" opacity=".6"/></pattern><rect width="100%" height="100%" fill="url(#t)"/>`
 :`<filter id="n"><feTurbulence type="fractalNoise" baseFrequency="${k==='silver'?'.004 .012':'.025'}" numOctaves="5" seed="3"/><feDiffuseLighting surfaceScale="${k==='silver'?3:9}" lighting-color="#fff"><feDistantLight azimuth="225" elevation="50"/></feDiffuseLighting></filter><rect width="100%" height="100%" filter="url(#n)" style="mix-blend-mode:multiply" opacity=".8"/>`;
 const chain=d=>`<g fill="none" stroke-linecap="round"><path d="${d}" stroke="#000" opacity=".5" stroke-width="20" transform="translate(5 8)"/><path d="${d}" stroke="${lo}" stroke-width="7" stroke-dasharray="20 14"/><path d="${d}" stroke="url(#m)" stroke-width="18" stroke-dasharray="12 22" stroke-dashoffset="-17"/><path d="${d}" stroke="#000" opacity=".55" stroke-width="5" stroke-dasharray="10 24" stroke-dashoffset="-18"/></g>`;
 let o=`<svg xmlns="http://www.w3.org/2000/svg" width="${w}" height="${h}"><linearGradient id="m" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="${w}" y2="${h}"><stop stop-color="${hi}"/><stop offset=".3" stop-color="${lo}"/><stop offset=".55" stop-color="${hi}"/><stop offset="1" stop-color="${lo}"/></linearGradient><linearGradient id="f" x1="0" y1="0" x2="1" y2="1"><stop stop-color="${s1}"/><stop offset="1" stop-color="${s2}"/></linearGradient><rect width="100%" height="100%" fill="url(#f)"/>${tex}`;
 o+=`<rect x="10" y="10" width="${w-20}" height="${h-20}" fill="none" stroke="url(#m)" stroke-width="20"/><rect x="${m-9}" width="18" height="${h}" fill="url(#m)" stroke="#000" stroke-width="3"/>`;
 [[0,0,1,1],[w,0,-1,1],[0,h,1,-1],[w,h,-1,-1]].forEach(([x,y,a,b])=>o+=`<g transform="translate(${x} ${y}) scale(${a} ${b})"><path d="M0 0H110L0 110Z" fill="url(#m)" stroke="#000" stroke-width="3"/><circle cx="34" cy="34" r="10" fill="#a3141c" stroke="${hi}" stroke-width="4"/></g>`);
 for(let y=60;y<h-40;y+=70)o+=`<circle cx="10" cy="${y}" r="4" fill="${hi}" stroke="#000"/><circle cx="${w-10}" cy="${y}" r="4" fill="${hi}" stroke="#000"/>`;
 if(k!=='silver')o+=chain(`M0 ${h*.3}Q${m} ${h*.5} ${w} ${h*.8}`)+chain(`M${w} ${h*.3}Q${m} ${h*.5} 0 ${h*.8}`)+chain(`M0 ${h*.8}Q${m} ${h*1.05} ${w} ${h*.8}`);
 const R=Math.min(w,h)*.42,cy=h/2,ring=(q,wd,dash='',op=.5)=>`<circle cx="${m}" cy="${cy}" r="${q}" fill="none" stroke="url(#m)" stroke-width="${wd}" stroke-dasharray="${dash}" opacity="${op}"/>`;
 for(let i=0;i<24;i+=2){const p=k=>`${m+Math.cos(k*Math.PI/12)*(w+h)} ${cy+Math.sin(k*Math.PI/12)*(w+h)}`;o+=`<path d="M${m} ${cy}L${p(i)}L${p(i+1)}Z" fill="${hi}" opacity=".05"/>`}
 o+=ring(R,10)+ring(R-16,2,'',.7)+ring(R-34,16,'3 14',.45)+ring(R*.62,3,'40 8 4 8')+ring(R*1.18,2,'2 10',.6);
 for(let i=0;i<8;i++)o+=`<path transform="rotate(${i*45} ${m} ${cy})" d="M${m} ${cy-R-22}l12 22-12 22-12-22Z" fill="url(#m)" stroke="#000" stroke-width="2" opacity=".75"/>`;
 o+=`<radialGradient id="v" r=".75"><stop offset=".45" stop-opacity="0"/><stop offset="1" stop-opacity=".8"/></radialGradient><rect width="100%" height="100%" fill="url(#v)"/>`;
 for(const [q,wd] of [[28,2],[36,1]])o+=`<rect x="${q}" y="${q}" width="${w-q*2}" height="${h-q*2}" fill="none" stroke="url(#m)" stroke-width="${wd}"/>`;
 [[0,0,1,1],[w,0,-1,1],[0,h,1,-1],[w,h,-1,-1]].forEach(([x,y,a,b])=>o+=`<g transform="translate(${x} ${y}) scale(${a} ${b})" fill="none" stroke="url(#m)" stroke-linecap="round"><path d="M44 190C44 110 70 90 100 92s34 40 8 40-18-24-4-24M190 44C110 44 90 70 92 100s40 34 40 8-24-18-24-4" stroke-width="4"/><path d="M52 250V130M250 52H130" stroke-width="2"/></g>`);
 for(let i=0;i<70;i++){const x=(i*137.5*7)%w,y=(i*97.3*5)%h;o+=`<circle cx="${x}" cy="${y}" r="${1+i%3*.7}" fill="${hi}" opacity="${.2+i%5*.12}"/>`}
 return 'url("data:image/svg+xml,'+encodeURIComponent(o+'</svg>')+'")'}
function backdrop(){const k=P[W.bgKey]?W.bgKey:'obsidian',e=$('bg');e.style.backgroundImage=W.bgImg?`url("${W.bgImg}")`:scene(k);e.style.backgroundSize=W.bgImg?W.bgFit||'cover':'cover';
 $('bgfit').value=W.bgFit||'cover';$('bgoff').disabled=!W.bgImg;
 $('presets').replaceChildren(...Object.entries(P).map(([id,p])=>{const b=el('button',!W.bgImg&&id===k?'on':''),i=el('i');i.style.cssText=`border-color:${p[1]};background:${p[3]}`;b.append(i,p[0]);b.onclick=()=>{W.bgKey=id;W.bgImg='';backdrop();store()};return b}))}
$('bgup').onclick=()=>upload(u=>W.bgImg=u,1600);
$('bgoff').onclick=()=>{W.bgImg='';backdrop();store()};
$('bgfit').onchange=()=>{W.bgFit=$('bgfit').value;backdrop();store()};
let rz;addEventListener('resize',()=>{clearTimeout(rz);rz=setTimeout(backdrop,200)});
function render(){
 backdrop();
 document.body.classList.toggle('empty',!W.decks.length);tabs();if(!D){paint();$('title').value=W.title;document.title=W.title;store();return}
 paint();$('size').value=D.cards.length;
 const spreads=Math.ceil(D.cards.length/18);page=Math.min(page,spreads-1);
 document.title=W.title;$('title').value=W.title;$('name').value=D.name;$('desc').value=D.desc;
 const counts=S.map((_,i)=>D.cards.filter(c=>c.s===i).length),max=Math.max(...counts),lead=counts.indexOf(max);
 const mixed=max<D.cards.length*.35||counts.filter(n=>n===max).length>1;
 const V=suitsFor(D.cards);
 $('focus').textContent=mixed?'Specialty: balanced, with answers from several suits.':`Specialty: ${V[lead].s} ${V[lead].n}. This is ${V[lead].f} (${max} of ${D.cards.length} cards).`;
 BOOST=!mixed&&lead<2?lead:-1;if(BOOST>=0)$('focus').textContent+=` Specialty bonus: ${V[lead].n} ${lead?'damage and ATK boosts':'ATK'} ×1.1.`;
 $('suits').replaceChildren(...V.map((t,i)=>{const d=el('div','suit'+(!mixed&&i===lead?' top':''));d.style.setProperty('--c',t.c);d.dataset.sym=t.s;const bar=el('div','bar');bar.style.width=counts[i]/D.cards.length*100+'%';d.append(el('b','',`${t.s} ${t.n}: ${counts[i]}`),el('p','',t.d),bar);return d}));
 wheel(mixed?null:lead);
 [$('left'),$('right')].forEach((p,side)=>{const start=(page*2+side)*9;p.replaceChildren(...Array.from({length:9},(_,k)=>{const o=el('div','pocket'),c=D.cards[start+k];if(c)o.append(cardEl(c),el('span','no','No. '+String(start+k+1).padStart(3,'0')));return o}))});
 $('pg').textContent=`Spread ${page+1} of ${spreads}`;$('prev').disabled=!page;$('next').disabled=page>=spreads-1;store()}
function form(){$('cl').parentNode.hidden=cur.s>1;$('ca').parentNode.hidden=cur.s>0;$('upg').textContent=[...full(cur).slice(1),...(cur.s===BOOST?['Specialty bonus ×1.1: '+(cur.s?lines(cur).join(' '):'ATK '+up(cur.ap))]:[])].join('\n')}
function edit(c){cur=c;[...$('cs').options].forEach((o,i)=>o.text=S[i].s+' '+look(i,c.p).n);$('cn').value=c.name;$('cs').value=c.s;$('cl').value=c.level;$('ca').value=c.ap;$('ce').value=c.text;form();$('dlg').showModal()}
S.forEach((t,i)=>$('cs').add(new Option(t.s+' '+t.n,i)));
$('ok').onclick=()=>$('dlg').close();
$('dlg').onclose=()=>{fit(cur);D.cards.sort((a,b)=>a.s-b.s);render()};
[['cn','name'],['cs','s'],['cl','level'],['ca','ap'],['ce','text']].forEach(([id,k])=>$(id).oninput=()=>{cur[k]=['s','level','ap'].includes(k)?+$(id).value:$(id).value;form()});
[['title','title'],['name','name'],['desc','desc']].forEach(([id,k])=>$(id).onchange=()=>{(k==='title'?W:D)[k]=$(id).value;render()});
const upload=(fn,max=420)=>{target=fn;maxSide=max;$('file').value='';$('file').click()};
$('file').onchange=()=>{const f=$('file').files[0];if(!f)return;const i=new Image();i.onload=()=>{const r=Math.min(1,maxSide/Math.max(i.width,i.height)),c=el('canvas');c.width=i.width*r;c.height=i.height*r;c.getContext('2d').drawImage(i,0,0,c.width,c.height);target(c.toDataURL('image/webp',.82));URL.revokeObjectURL(i.src);render()};i.src=URL.createObjectURL(f)};
$('cover').onclick=$('tome').onclick=()=>upload(u=>D.cover=u);
$('nocover').onclick=()=>{D.cover='';render()};
$('ci').onclick=()=>upload(u=>cur.img=u);
$('cx').onclick=()=>{cur.img='';render()};

$('prev').onclick=()=>{page--;render()};$('next').onclick=()=>{page++;render()};
$('save').onclick=()=>{W.title=$('title').value||'Deck Binder';render();
 const root=document.documentElement.cloneNode(true);
 root.querySelector('#data').textContent=JSON.stringify({...W,stamp:Date.now()}).replace(/</g,'\\u003c');
 root.querySelector('#bg').removeAttribute('style');
 root.querySelectorAll('dialog').forEach(d=>d.removeAttribute('open'));
 ['suits','left','right','tome','cs','colors','tabs','briefs','count','presets'].forEach(id=>root.querySelector('#'+id).replaceChildren());
 const a=el('a');a.href=URL.createObjectURL(new Blob(['<!DOCTYPE html>'+root.outerHTML],{type:'text/html'}));
 a.download=(W.title.replace(/[^\p{L}\p{N} _-]/gu,'').trim()||'deck')+'.html';a.click()};
render();
</script>
</body>
</html>

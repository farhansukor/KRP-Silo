# KRP-Silo
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Filler Silo Tonnage Converter</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Barlow:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* VOICE: plant-floor tool, plain and exact, like a calibration chart taped by the silo ladder
   IDEA: the silo's own dip chart — pick the silo, measure down from the hatch, read tonnes
   PICTURE: a slowly turning 3D silo on legs with a caged monkey ladder, see-through shell, filler inside at the measured depth
   COLOUR and TYPE: white ground, steel ink, steel shell, filler in its own powder colour, hi-vis yellow for what you edit; Barlow Condensed + Barlow
   LAYOUT: silo picker + unit switch, inputs + big live result beside the silo; full conversion table below */
:root{color-scheme:light dark;--bg:light-dark(#ffffff,#0f1419);--ink:light-dark(#18212b,#e6ebf0);--mute:light-dark(#5b6773,#9aa6b2);--line:light-dark(#dfe4e9,#2a333d);--panel:light-dark(#f3f5f7,#161d24);--steel:light-dark(#2f6fa3,#5fa3d8);--s1:light-dark(#5d6b78,#3a4652);--s2:light-dark(#dfe6ec,#8796a4);--s3:light-dark(#9aa8b5,#56636f);--lad:light-dark(#c98a00,#e0a91c);--hv:#ffd400;--hvink:#1a1600}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Barlow,system-ui,sans-serif;overflow-x:clip}
.band{padding:clamp(24px,4vw,56px) max(5vw,16px)}
.wrap{max-width:1240px;margin:0 auto}
h1{font:700 clamp(32px,5vw,48px)/1.05 "Barlow Condensed",sans-serif;margin:0 0 6px;text-wrap:balance}
h1{margin-bottom:20px}
h2{font:700 26px/1.1 "Barlow Condensed",sans-serif;margin:0 0 12px}
.sub{color:var(--mute);margin:0 0 20px;max-width:62ch}
.bar{display:flex;flex-wrap:wrap;gap:12px 20px;align-items:center;margin-bottom:16px}
.bar label{font-weight:600}
.bar select{width:auto;min-width:11em;font-weight:600}
.grid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:clamp(20px,3vw,40px);align-items:start}
.panel{background:var(--panel);border-radius:10px;padding:16px 20px}
.field{display:grid;grid-template-columns:minmax(0,1fr) 12em;gap:10px;align-items:center;padding:7px 0;border-bottom:1px solid var(--line)}
.field:last-child{border-bottom:0}
label,.lab{font-weight:500}
.hint{display:block;font-size:13px;color:var(--mute);font-weight:400}
input,select{font:inherit;font-size:16px;width:100%;min-height:44px;padding:8px 10px;border:2px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink)}
.edit input,select.edit,input.edit{border-color:var(--hv)}
input:focus-visible,select:focus-visible,button:focus-visible{outline:3px solid var(--steel);outline-offset:2px}
.ftin{display:grid;grid-template-columns:1fr 1fr;gap:6px}
.u{position:relative}.u input{padding-right:2.2em}.u span{position:absolute;right:10px;top:50%;transform:translateY(-50%);color:var(--mute);font-size:14px;pointer-events:none}
.lock input{border-color:transparent;background:transparent;color:var(--ink);font-weight:600;opacity:1;-webkit-text-fill-color:var(--ink)}
.calc{font-variant-numeric:tabular-nums;text-align:right;font-weight:600;padding-right:4px}
.seg{display:inline-flex;border:2px solid var(--ink);border-radius:10px;overflow:hidden}
.seg button{border:0;border-radius:0;min-width:104px}
.seg button[aria-pressed=true]{background:var(--ink);color:var(--bg)}
.spec{display:flex;flex-wrap:wrap;gap:8px 14px;align-items:center;font-size:14px;color:var(--mute);padding:0 0 10px}
.spec button{min-height:36px;font-size:14px;padding:0 12px}
.result{margin-top:18px;background:var(--hv);color:var(--hvink);border-radius:10px;padding:16px 20px}
.result .field{border:0;padding:0 0 10px}
.result input{border-color:var(--hvink);background:#fff;color:#111}
.result .u span{color:#555}
.result .who{font-weight:600;font-size:14px;margin-bottom:6px}
.result .big{font:700 clamp(44px,8vw,72px)/1 "Barlow Condensed",sans-serif;font-variant-numeric:tabular-nums;white-space:nowrap}
.result .row{display:flex;flex-wrap:wrap;gap:6px 20px;margin-top:8px;font-weight:500}
.result .row span{white-space:nowrap}
.fig{position:relative;min-height:640px}.fig>svg{position:absolute;inset:0;width:100%;height:100%}
.figbar{display:flex;justify-content:space-between;gap:10px;align-items:center;flex-wrap:wrap}
svg text{font-family:Barlow,sans-serif}
.note{font-size:13px;color:var(--mute);margin-top:10px}
.tools{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:12px}
button{font:inherit;font-weight:600;min-height:44px;padding:0 16px;border-radius:8px;border:2px solid var(--ink);background:var(--bg);color:var(--ink);cursor:pointer}
.scroll{overflow-x:auto;border:1px solid var(--line);border-radius:10px;max-height:620px;overflow-y:auto}
table{border-collapse:collapse;width:100%;font-variant-numeric:tabular-nums}
th,td{padding:7px 12px;text-align:right;border-bottom:1px solid var(--line);white-space:nowrap}
th{position:sticky;top:0;background:var(--panel);font-weight:600;font-size:14px}
td:first-child,th:first-child{text-align:left}
td.t{font-weight:700}
tbody tr{cursor:pointer}
tr.hit td{background:color-mix(in srgb,var(--hv) 45%,transparent)}
tr.cone td{color:var(--mute)}
@media(max-width:800px){.grid{grid-template-columns:minmax(0,1fr)}.fig{min-height:560px}}
@media(max-width:600px){table{font-size:13px}th,td{padding:6px 8px}.field{grid-template-columns:minmax(0,1fr) 11em}.seg button{min-width:88px}}
</style>
</head>
<body>
<section class="band"><div class="wrap">
<h1>Filler Silo Tonnage Converter</h1>
<div class="bar">
  <label for="silo">Silo</label><select id="silo" class="edit"></select>
  <div class="seg" role="group" aria-label="Unit system"><button type="button" id="uImp" aria-pressed="true">Imperial</button><button type="button" id="uMet" aria-pressed="false">Metric</button></div>
</div>
<div class="grid">
  <div>
    <div class="panel">
      <div class="spec"><span id="specTxt"></span><button type="button" id="reset" hidden>Reset to spec</button></div>
      <div class="field"><span class="lab">Cylinder height <span class="hint">straight wall</span></span><div class="len edit" data-k="hc" data-n="Cylinder height"></div></div>
      <div class="field"><span class="lab">Diameter</span><div class="len edit" data-k="d" data-n="Diameter"></div></div>
      <div class="field"><span class="lab">Cone height <span class="hint">to a point</span></span><div class="len edit" data-k="hk" data-n="Cone height"></div></div>
      <div class="field"><span class="lab">Total height <span class="hint">cylinder + cone</span></span><div class="calc" id="tot"></div></div>
      <div class="field"><label for="mat">Filler type</label><select class="edit" id="mat"></select></div>
      <div class="field"><label for="rho">Bulk density <span class="hint">t/m³, from filler type</span></label><input class="edit" id="rho" type="number" min="0.1" step="0.01" inputmode="decimal"></div>
      <div class="field"><span class="lab">Full capacity</span><div class="calc" id="cap"></div></div>
    </div>
    <div class="result" aria-live="polite">
      <div class="who" id="who"></div>
      <div class="field"><span class="lab" style="font-weight:600">Depth from hatch</span><div class="len" data-k="dep" data-n="Depth from hatch"></div></div>
      <div class="big" id="ton"></div>
      <div class="row"><span id="vol"></span><span id="pct"></span><span id="lvlh"></span></div>
    </div>
  </div>
  <div>
    <div class="figbar"><span class="note" style="margin:0" id="figname"></span><button type="button" id="spin" aria-pressed="true">Pause animation</button></div>
    <div class="fig"><svg id="sv" role="img" aria-label="Rotating 3D silo with monkey ladder, filler level and dimensions"></svg></div>
  </div>
</div>
</div></section>

<section class="band" style="padding-top:0"><div class="wrap">
<h2 id="tabTitle">Depth to tonnes</h2>
<div class="tools">
  <label for="step">Step</label>
  <select id="step" style="width:auto"></select>
  <button id="copy" type="button">Copy table</button>
  <span id="msg" class="note" style="margin:0"></span>
</div>
<div class="scroll"><table><thead><tr id="th"></tr></thead><tbody id="tb"></tbody></table></div>
</div></section>

<script>
{
const FT=0.3048, IN=0.0254;
const MATS=[["Portland cement",1.15,"#a3a7ab","#c9ccce"],["Granite filler",1.18,"#8f8a85","#b9b4ae"],["Lime filler",0.8,"#ddd7c8","#f0ebe0"],["Hydrated lime",0.7,"#eeeeea","#fbfbf8"],["Custom",null,"#9c968e","#c4beb6"]];
const SPECS={"P3A - F1":{hc:40*FT,d:(9+5/12)*FT,hk:7*FT},"P3A - F2":{hc:22*FT,d:(9+5/12)*FT,hk:7*FT},"P3 - F2":{hc:30*FT,d:9*FT,hk:7*FT},"P3 - F3":{hc:30*FT,d:9*FT,hk:7*FT},"Custom":{hc:30*FT,d:9*FT,hk:7*FT,custom:true}};
const GR=[];{let s=7;const rnd=()=>(s=(s*16807)%2147483647)/2147483647;for(let i=0;i<70;i++)GR.push([Math.sqrt(rnd())*0.92,rnd()*Math.PI*2,rnd()<0.5?0:1,0.8+rnd()*1.4])}
const LOGO={"ar":0.62745,"w":[[[0.45865,0.84059],[[0.45694,0.84013,0.45089,0.83736,0.44521,0.83443],[0.43324,0.82827,0.42522,0.82162,0.41221,0.80706],[0.38969,0.78186,0.38409,0.7728,0.34609,0.7],[0.34145,0.69112,0.33587,0.68057,0.33368,0.67656],[0.33148,0.67255,0.32795,0.66576,0.32581,0.66146],[0.32194,0.65366,0.31151,0.6339,0.30442,0.62093],[0.30235,0.61715,0.29644,0.60586,0.29127,0.59583],[0.28611,0.58581,0.27051,0.55583,0.25661,0.52922],[0.23885,0.49521,0.23112,0.47965,0.23059,0.47683],[0.22995,0.47339,0.23002,0.47223,0.2311,0.46878],[0.23249,0.46429,0.24484,0.44139,0.25588,0.42279],[0.27136,0.39673,0.27849,0.38433,0.28606,0.37031],[0.29039,0.36229,0.29461,0.35479,0.29543,0.35365],[0.29625,0.3525,0.30046,0.34523,0.30479,0.3375],[0.31382,0.32135,0.3236,0.30452,0.3353,0.28499],[0.33979,0.27749,0.34586,0.26667,0.34877,0.26094],[0.35168,0.25521,0.35648,0.2463,0.35943,0.24115],[0.37093,0.22102,0.37607,0.204,0.37609,0.18594],[0.3761,0.17739,0.37588,0.17573,0.37361,0.16719],[0.36937,0.15117,0.36904,0.14956,0.36951,0.1466],[0.36976,0.14504,0.37075,0.14295,0.37171,0.14194],[0.37338,0.1402,0.38232,0.14009,0.54241,0.13984],[0.71134,0.13957],[0.71802,0.14213],[0.72169,0.14354,0.72833,0.14566,0.73277,0.14684],[0.74167,0.14921,0.7544,0.15553,0.76797,0.16433],[0.78032,0.17233,0.78548,0.17664,0.79586,0.18765],[0.80312,0.19536,0.80672,0.20013,0.81415,0.2119],[0.82677,0.23191,0.83218,0.24525,0.83821,0.27119],[0.84166,0.28606,0.84198,0.29023,0.8417,0.31715],[0.84146,0.34004,0.84136,0.34153,0.83965,0.34948],[0.83745,0.35972,0.83046,0.38253,0.82672,0.39167],[0.82519,0.3954,0.81938,0.40567,0.81375,0.41458],[0.79714,0.44089,0.78511,0.45436,0.7626,0.47185],[0.75459,0.47808,0.74462,0.48505,0.74043,0.48734],[0.72512,0.49573,0.72125,0.50115,0.72375,0.5107],[0.72478,0.51461,0.73086,0.52614,0.73982,0.54117],[0.747,0.55322,0.76037,0.57665,0.76667,0.58823],[0.76936,0.59319,0.77594,0.60454,0.78128,0.61347],[0.78663,0.62239,0.79365,0.63461,0.7969,0.64062],[0.80517,0.65597,0.84407,0.71748,0.85624,0.73447],[0.8689,0.75216,0.87471,0.75929,0.88791,0.77334],[0.89366,0.77946,0.9019,0.78845,0.90621,0.79331],[0.91052,0.79817,0.91831,0.80694,0.92351,0.81279],[0.93537,0.82614,0.93791,0.82993,0.93791,0.83423],[0.93791,0.83679,0.93747,0.83783,0.93578,0.8393],[0.93381,0.84102,0.93056,0.84115,0.88922,0.84115],[0.84477,0.84115],[0.83963,0.83825],[0.8319,0.83389,0.82125,0.82608,0.81518,0.82033],[0.80422,0.80993,0.78936,0.79018,0.78067,0.77446],[0.77782,0.76931,0.77224,0.75971,0.76826,0.75313],[0.76428,0.74654,0.75974,0.73857,0.75816,0.73542],[0.75659,0.73227,0.75129,0.72313,0.74639,0.7151],[0.7415,0.70708,0.73511,0.69607,0.7322,0.69063],[0.72929,0.68518,0.72524,0.67815,0.72319,0.675],[0.72115,0.67185,0.71696,0.66458,0.71389,0.65885],[0.71081,0.65312,0.70589,0.64445,0.70294,0.63958],[0.69999,0.63471,0.69552,0.62674,0.69301,0.62187],[0.69049,0.61701,0.68292,0.60318,0.67618,0.59115],[0.66944,0.57911,0.66109,0.56365,0.65762,0.55677],[0.65416,0.5499,0.64857,0.53911,0.6452,0.53281],[0.63681,0.51714,0.62945,0.50143,0.62794,0.49599],[0.6271,0.49297,0.62681,0.49032,0.62707,0.48808],[0.62781,0.48187,0.63103,0.47877,0.64496,0.47088],[0.66519,0.45943,0.67602,0.45207,0.69364,0.4378],[0.71156,0.42329,0.72195,0.412,0.7348,0.39311],[0.74607,0.37652,0.752,0.36285,0.75584,0.34461],[0.75727,0.33777,0.75752,0.33478,0.75752,0.32393],[0.75752,0.31004,0.7569,0.30501,0.75333,0.28971],[0.75007,0.27573,0.74758,0.26971,0.73987,0.25719],[0.72938,0.24016,0.72369,0.23496,0.70421,0.22463],[0.68731,0.21566,0.68161,0.21459,0.65054,0.21459],[0.63681,0.21459,0.62328,0.21507,0.62047,0.21567],[0.61379,0.2171,0.61,0.22015,0.60823,0.22553],[0.60686,0.22969],[0.60668,0.49167],[0.60656,0.67058,0.60672,0.75591,0.60719,0.76079],[0.60871,0.7766,0.61399,0.79508,0.62129,0.81017],[0.63014,0.82844,0.63081,0.83018,0.63059,0.83431],[0.63043,0.83737,0.62999,0.83834,0.6281,0.83984],[0.62596,0.84155,0.62066,0.84166,0.54379,0.84154],[0.49868,0.84148,0.46036,0.84105,0.45865,0.84059]]],[[0.11471,0.83803],[[0.10866,0.83456,0.10894,0.82955,0.11594,0.81584],[0.1242,0.79967,0.12877,0.7863,0.13121,0.77114],[0.13228,0.76449,0.13235,0.74727,0.13235,0.4875],[0.13235,0.18127,0.13271,0.20667,0.12818,0.188],[0.12561,0.1774,0.12247,0.16896,0.1179,0.16042],[0.11351,0.1522,0.1122,0.14843,0.11268,0.14538],[0.11352,0.14001,0.11217,0.14013,0.17647,0.1398],[0.20936,0.13963,0.23725,0.13978,0.23844,0.14012],[0.24285,0.14139,0.24436,0.14732,0.24191,0.15372],[0.24123,0.15548,0.23874,0.16075,0.23637,0.16543],[0.22933,0.17933,0.22367,0.20026,0.22223,0.21771],[0.22171,0.22401,0.2216,0.26109,0.22185,0.34635],[0.22205,0.41224,0.2222,0.46943,0.2222,0.47344],[0.22219,0.47745,0.22203,0.54331,0.22184,0.61979],[0.2216,0.71842,0.22171,0.76119,0.22222,0.7669],[0.22363,0.78266,0.22903,0.80244,0.23594,0.81719],[0.24125,0.82853,0.24178,0.83337,0.23814,0.83718],[0.23643,0.83896,0.23299,0.83908,0.17683,0.83929],[0.12656,0.83948,0.11692,0.83929,0.11471,0.83803]]]],"r":[[[0.51569,0.80503],[[0.51358,0.80341,0.50381,0.7886,0.48118,0.75269],[0.46381,0.72514,0.44705,0.69792,0.44394,0.69219],[0.44082,0.68646,0.43331,0.67406,0.42725,0.66464],[0.42119,0.65523,0.41356,0.64234,0.41029,0.636],[0.40702,0.62966,0.40123,0.61932,0.39743,0.61301],[0.39363,0.6067,0.38818,0.5971,0.38532,0.59166],[0.38247,0.58622,0.37583,0.57427,0.37058,0.5651],[0.35299,0.53437,0.33425,0.49601,0.33012,0.48229],[0.32807,0.47544,0.32778,0.47352,0.3278,0.46667],[0.32781,0.45996,0.3281,0.45797,0.32986,0.4526],[0.33461,0.43815,0.35116,0.40555,0.36796,0.37757],[0.3721,0.37067,0.37776,0.36073,0.38054,0.35548],[0.38722,0.34285,0.48396,0.18889,0.48912,0.18267],[0.49704,0.17313,0.50541,0.16857,0.51095,0.17079],[0.51707,0.17325,0.521,0.17954,0.52482,0.19298],[0.52853,0.20604,0.52873,0.20856,0.53072,0.2651],[0.5311,0.27595,0.53178,0.28523,0.53247,0.28906],[0.53353,0.2949,0.53362,0.31126,0.5338,0.53438],[0.53402,0.79224,0.53415,0.78186,0.53069,0.79467],[0.5299,0.79759,0.52811,0.80163,0.52672,0.80364],[0.52363,0.80808,0.52021,0.80851,0.51569,0.80503]]]]};
let clk=0;
const $=id=>document.getElementById(id);
const S={units:"imp",step:0,cur:"P3A - F1",spin:!matchMedia("(prefers-reduced-motion: reduce)").matches,silos:{}};
try{const o=JSON.parse(localStorage.getItem("siloTool")||"{}");Object.assign(S,o,{silos:Object.assign({},o.silos||{})})}catch(e){}
for(const k in SPECS){const {custom,...sz}=SPECS[k];S.silos[k]=Object.assign({...sz,dep:10*FT,mat:"Granite filler",rho:1.18},S.silos[k]||{});if(!custom)Object.assign(S.silos[k],sz)}
const isCustom=()=>!!SPECS[S.cur].custom;
if(!SPECS[S.cur])S.cur="P3A - F1";
const C=()=>S.silos[S.cur];
const save=()=>{try{localStorage.setItem("siloTool",JSON.stringify(S))}catch(e){}};
const f=(v,d)=>v.toLocaleString("en-GB",{minimumFractionDigits:d,maximumFractionDigits:d});
const ftin=m=>{let t=Math.round(m/IN*4)/4,ft=Math.floor(t/12+1e-9),i=Math.round((t-ft*12)*4)/4;if(i>=12){ft++;i=0}return[ft,i]};
const imp=m=>{const[a,b]=ftin(m);return b?`${a} ft ${b} in`:`${a} ft`};
const met=m=>`${f(m,2)} m`;
const L=m=>S.units==="imp"?imp(m):met(m), L2=m=>S.units==="imp"?met(m):imp(m);
const STEPS={imp:[[0.5*FT,"6 in"],[0.25*FT,"3 in"],[FT,"1 ft"]],met:[[0.1,"0.1 m"],[0.05,"0.05 m"],[0.25,"0.25 m"]]};

$("silo").innerHTML=Object.keys(SPECS).map(k=>`<option>${k}</option>`).join("");
$("mat").innerHTML=MATS.map(m=>`<option>${m[0]}</option>`).join("");

function renderAll(){
  const c=C();
  document.querySelectorAll(".len").forEach(el=>{
    const k=el.dataset.k,n=el.dataset.n,v=c[k], lock=k!=="dep"&&!isCustom(), dis=lock?" disabled":"";
    el.classList.toggle("edit",!lock);el.classList.toggle("lock",lock);
    if(S.units==="imp"){const[a,b]=ftin(v);
      el.innerHTML=`<div class="ftin"><div class="u"><input id="${k}_ft" type="number" min="0" step="1" inputmode="numeric" aria-label="${n} feet" value="${a}"${dis}><span>ft</span></div><div class="u"><input id="${k}_in" type="number" min="0" step="0.5" inputmode="decimal" aria-label="${n} inches" value="${b}"${dis}><span>in</span></div></div>`;
    }else el.innerHTML=`<div class="u"><input id="${k}_m" type="number" min="0" step="0.01" inputmode="decimal" aria-label="${n} metres" value="${+v.toFixed(3)}"${dis}><span>m</span></div>`;
  });
  $("step").innerHTML=STEPS[S.units].map((s,i)=>`<option value="${i}">${s[1]}</option>`).join("");
  $("step").value=S.step;
  $("uImp").setAttribute("aria-pressed",S.units==="imp");$("uMet").setAttribute("aria-pressed",S.units==="met");
  $("silo").value=S.cur;$("mat").value=c.mat;$("rho").value=c.rho;
  $("spin").textContent=S.spin?"Pause animation":"Play animation";$("spin").setAttribute("aria-pressed",S.spin);
}
function readLen(k){
  const p=id=>{const v=parseFloat($(id)?.value);return isFinite(v)&&v>=0?v:0};
  return S.units==="imp"?(p(k+"_ft")*12+p(k+"_in"))*IN:p(k+"_m");
}
const vol=(g,h)=>{h=Math.max(0,Math.min(h,g.T));const r=g.D/2;return h>=g.hk?Math.PI*r*r*(g.hk/3+h-g.hk):Math.PI*(r*h/g.hk)**2*h/3};

/* ---------- drawing ---------- */
const K=0.3; // ellipse squash: screen y per unit of depth
let G=null, theta=0.6;
const OFF=0.22, HW=0.24, CAGE=0.38; // ladder stand-off, half width, cage depth (m)

function drawStatic(g,dep,col){
  const s=$("sv"),W=s.clientWidth||400,H=s.clientHeight||620;
  const side=W<420?78:104, top=64, reach=g.D/2+OFF+CAGE;
  const sc=Math.min((W/2-side)/reach,(H-top-40)/(g.T+3.5+1.0+K*g.D));
  const rx=sc*g.D/2, ry=rx*K, cx=W/2, xl=cx-rx, xr=cx+rx;
  const yt=top+ry+sc*3.5, yj=yt+sc*g.hc, yb=yt+sc*g.T, yg=yb+Math.max(26,sc*0.9);
  const ext=sc*reach, xL=cx-ext-16, xR=cx+ext+16;
  const d=Math.max(0,Math.min(dep,g.T)), yl=yt+sc*d, h=g.T-d;
  const r=h>=g.hk?rx:rx*h/g.hk, rr=r*K;
  G={g,sc,rx,ry,cx,yt,yj,yb,yg,yl,r,rr,h,col};
  const shell=`M${xl} ${yt}L${xl} ${yj}L${cx} ${yb}L${xr} ${yj}L${xr} ${yt}Z`;
  const coneF=`M${xl} ${yj}A${rx} ${ry} 0 0 0 ${xr} ${yj}L${cx} ${yb}Z`;
  const fillP=h<=0?"":(h>=g.hk?`M${xl} ${yl}L${xl} ${yj}L${cx} ${yb}L${xr} ${yj}L${xr} ${yl}Z`:`M${cx-r} ${yl}L${cx} ${yb}L${cx+r} ${yl}Z`);
  const tk=(x,y)=>`<line x1="${x-6}" x2="${x+6}" y1="${y}" y2="${y}" stroke="var(--ink)" stroke-width="1.5"/>`;
  const exl=(x1,x2,y)=>`<line x1="${x1}" x2="${x2}" y1="${y}" y2="${y}" stroke="var(--mute)" stroke-opacity=".45"/>`;
  const two=(x,y,a,b,an)=>`<text x="${x}" y="${y-2}" text-anchor="${an}" fill="var(--ink)" font-size="13" font-weight="600">${a}</text><text x="${x}" y="${y+14}" text-anchor="${an}" fill="var(--mute)" font-size="12">${b}</text>`;
  const st=c=>`style="stop-color:${c}"`;
  const dy=top-14;
  const lab=L(d), lw=lab.length*7+12;
  const fw=Math.max(54,sc*2.2), fh=fw*LOGO.ar, ph=sc*3.1;
  G.fl={fw,fh,ph};
  let fstops="";for(let i=0;i<=10;i++)fstops+=`<stop id="fst${i}" offset="${i/10}" stop-color="#000" stop-opacity="0"/>`;
  s.innerHTML=`<defs><linearGradient id="gFlag" gradientUnits="userSpaceOnUse" x1="0" x2="${fw}" y1="0" y2="0">${fstops}</linearGradient>
   <linearGradient id="gBack" x1="0" x2="1"><stop offset="0" ${st("var(--s2)")}/><stop offset=".5" ${st("var(--s1)")}/><stop offset="1" ${st("var(--s3)")}/></linearGradient>
   <linearGradient id="gFront" x1="0" x2="1"><stop offset="0" ${st("var(--s1)")} stop-opacity=".55"/><stop offset=".28" ${st("var(--s2)")} stop-opacity=".18"/><stop offset=".36" ${st("#ffffff")} stop-opacity=".45"/><stop offset=".44" ${st("var(--s2)")} stop-opacity=".12"/><stop offset="1" ${st("var(--s1)")} stop-opacity=".6"/></linearGradient>
   <linearGradient id="gFill" x1="0" x2="1"><stop offset="0" ${st(col[0])} stop-opacity=".95"/><stop offset=".4" ${st(col[1])}/><stop offset="1" ${st(col[0])} stop-opacity=".85"/></linearGradient>
   <linearGradient id="gShade" x1="0" x2="1"><stop offset="0" ${st("#000")} stop-opacity=".28"/><stop offset=".4" ${st("#000")} stop-opacity="0"/><stop offset="1" ${st("#000")} stop-opacity=".35"/></linearGradient>
   <linearGradient id="gRoof" x1="0" x2="1" y1="0" y2="1"><stop offset="0" ${st("var(--s2)")}/><stop offset="1" ${st("var(--s3)")}/></linearGradient>
  </defs>
  <ellipse cx="${cx}" cy="${yg}" rx="${rx*1.5}" ry="${ry*1.5}" fill="var(--mute)" fill-opacity=".14"/>
  <g id="dynBack"></g>
  <path d="${shell}" fill="url(#gBack)"/>
  <ellipse cx="${cx}" cy="${yj}" rx="${rx}" ry="${ry}" fill="none" stroke="var(--ink)" stroke-opacity=".25"/>
  ${h>0?`<path d="${fillP}" fill="url(#gFill)"/><path d="${fillP}" fill="url(#gShade)"/>
   ${h>=g.hk?`<path d="${coneF}" fill="url(#gFill)"/><path d="${coneF}" fill="url(#gShade)"/>`:""}
   <ellipse cx="${cx}" cy="${yl}" rx="${r}" ry="${rr}" fill="${col[1]}"/>
   <ellipse cx="${cx}" cy="${yl}" rx="${r}" ry="${rr}" fill="none" stroke="#000" stroke-opacity=".25"/>
   <ellipse cx="${cx-r*0.15}" cy="${yl-rr*0.1}" rx="${r*0.55}" ry="${rr*0.5}" fill="#fff" fill-opacity=".25"/>`:""}
  <g id="dynFill"></g>
  <path d="${shell}" fill="url(#gFront)"/>
  <path d="${coneF}" fill="url(#gFront)"/>
  <path d="M${xl} ${yj}A${rx} ${ry} 0 0 0 ${xr} ${yj}" fill="none" stroke="var(--ink)" stroke-width="1.5" stroke-opacity=".7"/>
  <path d="M${xl} ${yt}L${xl} ${yj}L${cx} ${yb}L${xr} ${yj}L${xr} ${yt}" fill="none" stroke="var(--ink)" stroke-width="2" stroke-linejoin="round"/>
  <line x1="${xl}" x2="${xl}" y1="${yt-ry-4}" y2="${dy-6}" stroke="var(--mute)" stroke-opacity=".45"/><line x1="${xr}" x2="${xr}" y1="${yt-ry-4}" y2="${dy-6}" stroke="var(--mute)" stroke-opacity=".45"/>
  <line x1="${xl}" x2="${xr}" y1="${dy}" y2="${dy}" stroke="var(--ink)"/>
  <line x1="${xl}" x2="${xl}" y1="${dy-6}" y2="${dy+6}" stroke="var(--ink)" stroke-width="1.5"/><line x1="${xr}" x2="${xr}" y1="${dy-6}" y2="${dy+6}" stroke="var(--ink)" stroke-width="1.5"/>
  <text x="${cx}" y="${dy-9}" text-anchor="middle" fill="var(--ink)" font-size="13" font-weight="600">Ø ${L(g.D)} (${L2(g.D)})</text>
  <ellipse cx="${cx}" cy="${yt}" rx="${rx}" ry="${ry}" fill="url(#gRoof)" fill-opacity=".55" stroke="var(--ink)" stroke-width="2"/>
  <g id="roofBack"></g>
  <rect x="${cx-14}" y="${yt-12}" width="28" height="12" fill="var(--s1)"/><ellipse cx="${cx}" cy="${yt}" rx="14" ry="4.2" fill="var(--s1)"/><ellipse cx="${cx}" cy="${yt-12}" rx="14" ry="4.2" fill="var(--s3)" stroke="var(--ink)"/>
  <g id="roofFront"></g>
  ${d>0.05&&yl-yt>34?`<line x1="${cx}" x2="${cx}" y1="${yt+4}" y2="${yl-rr-3}" stroke="var(--steel)" stroke-width="2"/><path d="M${cx-5} ${yl-rr-10}L${cx} ${yl-rr-2}L${cx+5} ${yl-rr-10}Z" fill="var(--steel)"/>`:""}
  <g id="dynFront"></g>
  ${yl-yt>60?`<rect x="${cx-lw/2}" y="${(yt+yl)/2-11}" width="${lw}" height="20" rx="4" fill="var(--bg)" fill-opacity=".92"/><text x="${cx}" y="${(yt+yl)/2+4}" text-anchor="middle" fill="var(--steel)" font-size="12" font-weight="600">${lab}</text>`:""}
  ${exl(cx,xL-6,yt)}${exl(cx,xL-6,yj)}${exl(cx,xL-6,yb)}
  <line x1="${xL}" x2="${xL}" y1="${yt}" y2="${yb}" stroke="var(--ink)"/>${tk(xL,yt)}${tk(xL,yj)}${tk(xL,yb)}
  ${two(xL-10,(yt+yj)/2,L(g.hc),L2(g.hc),"end")}
  ${two(xL-10,(yj+yb)/2,L(g.hk),L2(g.hk),"end")}
  ${exl(cx,xR+6,yt)}${exl(cx,xR+6,yb)}
  <line x1="${xR}" x2="${xR}" y1="${yt}" y2="${yb}" stroke="var(--ink)"/>${tk(xR,yt)}${tk(xR,yb)}
  <text x="${xR+10}" y="${(yt+yb)/2-18}" fill="var(--mute)" font-size="12">Total</text>
  ${two(xR+10,(yt+yb)/2,L(g.T),L2(g.T),"start")}`;
  drawDyn();
}

function drawDyn(){
  if(!G)return;
  const {g,sc,rx,cx,yt,yj,yb,yg}=G, back=$("dynBack"), front=$("dynFront");
  if(!back||!front)return;
  const P=(x,z,y)=>[cx+x,y+K*z]; // x,z in px, y = world screen y
  let fb=[],ff=[];
  // legs: 4, from cone junction ring down to ground
  for(let i=0;i<4;i++){
    const a=theta+Math.PI/4+i*Math.PI/2, R=rx*1.04, x=R*Math.sin(a), z=R*Math.cos(a);
    const [x1,y1]=P(x,z,yj-2), [x2,y2]=P(x*1.08,z*1.08,yg);
    const ln=`<line x1="${x1}" x2="${x2}" y1="${y1}" y2="${y2}" stroke="var(--s1)" stroke-width="${Math.max(3,sc*0.12)}" stroke-linecap="round"/><line x1="${x1-1}" x2="${x2-1}" y1="${y1}" y2="${y2}" stroke="var(--s2)" stroke-width="1"/>`;
    (z>0?ff:fb).push(ln);
  }
  // monkey ladder
  const nx=Math.sin(theta), nz=Math.cos(theta), tx=Math.cos(theta), tz=-Math.sin(theta);
  const R=rx+OFF*sc, w=HW*sc, c=CAGE*sc;
  const pt=(u,v,y)=>P(R*nx+u*tx+v*nx, R*nz+u*tz+v*nz, y); // u along ladder width, v outward
  const isFront=nz>-0.05, out=isFront?ff:fb, op=1;
  const top=yt-sc*1.0, bot=yg, cageBot=yg-sc*2.4;
  const rail=u=>{const[a1,b1]=pt(u,0,top+sc*0.15),[a2,b2]=pt(u,0,bot);return `<line x1="${a1}" x2="${a2}" y1="${b1}" y2="${b2}" stroke="var(--lad)" stroke-width="2.2" stroke-opacity="${op}"/>`};
  let lad=rail(-w)+rail(w);
  // handrail goose-neck over the roof edge
  for(const u of [-w,w]){const[a1,b1]=pt(u,0,top+sc*0.15),[a2,b2]=pt(u,-OFF*sc-rx*0.12,top+sc*0.15),[a3,b3]=pt(u,-OFF*sc-rx*0.12,yt);lad+=`<polyline points="${a1},${b1} ${a2},${b2} ${a3},${b3}" fill="none" stroke="var(--lad)" stroke-width="2.2" stroke-opacity="${op}"/>`}
  const rung=Math.max(0.3*sc,5);
  for(let y=top+sc*0.3;y<bot-2;y+=rung){const[a1,b1]=pt(-w,0,y),[a2,b2]=pt(w,0,y);lad+=`<line x1="${a1}" x2="${a2}" y1="${b1}" y2="${b2}" stroke="var(--lad)" stroke-width="1.2" stroke-opacity="${op*0.9}"/>`}
  // cage hoops and vertical bars
  const hoop=y=>{let p=[];for(let k=0;k<=12;k++){const a=Math.PI*k/12,[px,py]=pt(w*Math.cos(a),c*Math.sin(a),y);p.push(`${px},${py}`)}return `<polyline points="${p.join(" ")}" fill="none" stroke="var(--lad)" stroke-width="1.6" stroke-opacity="${op}"/>`};
  const step=Math.max(0.9*sc,14);
  for(let y=top+sc*0.2;y<=cageBot;y+=step)lad+=hoop(y);
  for(const a of [Math.PI*0.25,Math.PI*0.5,Math.PI*0.75]){const[a1,b1]=pt(w*Math.cos(a),c*Math.sin(a),top+sc*0.2),[a2,b2]=pt(w*Math.cos(a),c*Math.sin(a),cageBot);lad+=`<line x1="${a1}" x2="${a2}" y1="${b1}" y2="${b2}" stroke="var(--lad)" stroke-width="1.2" stroke-opacity="${op*0.8}"/>`}
  out.push(lad);
  back.innerHTML=fb.join("");front.innerHTML=ff.join("");
  // filler texture that turns with the silo
  const fl=$("dynFill");
  if(fl){
    const {yl,r,rr,h,col}=G; let t="";
    if(h>0&&r>2){
      const inCyl=h>=g.hk;
      // streaks down the visible side of the filler
      for(let i=0;i<18;i++){
        const a=theta+i*Math.PI*2/18, sx=Math.sin(a), cz=Math.cos(a);
        if(cz<=0.05)continue;
        const x=cx+r*sx, y=yl+rr*cz, o=(0.10+0.22*cz).toFixed(2), dark=i%2===0;
        const endX=inCyl?x:cx, endY=inCyl?yj+K*rx*cz:yb;
        t+=`<line x1="${x}" x2="${endX}" y1="${y}" y2="${endY}" stroke="${dark?"#000":"#fff"}" stroke-opacity="${o*(dark?0.6:1)}" stroke-width="${dark?1.6:1.2}"/>`;
        if(inCyl)t+=`<line x1="${endX}" x2="${cx}" y1="${endY}" y2="${yb}" stroke="${dark?"#000":"#fff"}" stroke-opacity="${o*(dark?0.6:1)}" stroke-width="1"/>`;
      }
      // grains and lumps on the top surface
      for(const [q,ph,tone,sz] of GR){
        const a=ph+theta, x=cx+q*r*Math.sin(a), y=yl+q*rr*Math.cos(a), s2=sz*Math.max(0.6,Math.min(1.6,r/60));
        t+=`<ellipse cx="${x}" cy="${y}" rx="${s2*1.6}" ry="${s2*0.7}" fill="${tone?"#fff":"#000"}" fill-opacity="${tone?0.45:0.22}"/>`;
      }
      // a ridge line across the surface so the turn reads clearly
      const a0=theta+0.4, p1x=cx+r*0.85*Math.sin(a0), p1y=yl+rr*0.85*Math.cos(a0), p2x=cx-r*0.85*Math.sin(a0), p2y=yl-rr*0.85*Math.cos(a0);
      t+=`<line x1="${p1x}" x2="${p2x}" y1="${p1y}" y2="${p2y}" stroke="${col[0]}" stroke-width="2" stroke-opacity=".55" stroke-linecap="round"/>`;
    }
    fl.innerHTML=t;
  }
  drawFlag();
}

const cx_=()=>G.cx;
function drawFlag(){
  const F=G.fl, rb=$("roofBack"), rf=$("roofFront"); if(!F||!rb||!rf)return;
  const {fw,fh,ph}=F, a=theta+0.9, bx=cx_()+0.55*G.rx*Math.sin(a), by=G.yt+K*0.55*G.rx*Math.cos(a), py=by-ph;
  const amp=fh*0.11, kk=Math.PI*2*1.15, w=clk*5.2;
  const wv=(x,y)=>{const q=x/fw;return[x*(1-0.035*q*q)+bx, y+amp*q*Math.sin(kk*q-w)+amp*0.35*q*Math.sin(kk*1.9*q-w*1.4)+py]};
  const n2=v=>v.toFixed(2);
  const sub=(list)=>{let d="";for(const [st,segs] of list){let p=wv(st[0]*fw,st[1]*fh);d+=`M${n2(p[0])} ${n2(p[1])}`;for(const g of segs){if(g.length===2){p=wv(g[0]*fw,g[1]*fh);d+=`L${n2(p[0])} ${n2(p[1])}`}else{const a1=wv(g[0]*fw,g[1]*fh),a2=wv(g[2]*fw,g[3]*fh),a3=wv(g[4]*fw,g[5]*fh);d+=`C${n2(a1[0])} ${n2(a1[1])} ${n2(a2[0])} ${n2(a2[1])} ${n2(a3[0])} ${n2(a3[1])}`}}d+="Z"}return d};
  // flag cloth outline: rounded corners, densely sampled so the warp stays smooth
  const rc=fh*0.1, N=36; let pts=[];
  const arc=(cx0,cy0,a0,a1)=>{for(let i=0;i<=6;i++){const t=a0+(a1-a0)*i/6;pts.push([cx0+rc*Math.cos(t),cy0+rc*Math.sin(t)])}};
  pts.push([0,0]);for(let i=1;i<N;i++)pts.push([(fw-rc)*i/N,0]);arc(fw-rc,rc,-Math.PI/2,0);
  for(let i=1;i<8;i++)pts.push([fw,rc+(fh-2*rc)*i/8]);arc(fw-rc,fh-rc,0,Math.PI/2);
  for(let i=N-1;i>0;i--)pts.push([(fw-rc)*i/N,fh]);pts.push([0,fh]);
  let cloth="";pts.forEach((p,i)=>{const q=wv(p[0],p[1]);cloth+=(i?"L":"M")+n2(q[0])+" "+n2(q[1])});cloth+="Z";
  for(let i=0;i<=10;i++){const q=i/10,c=Math.cos(kk*q-w),el=$("fst"+i);if(el){el.setAttribute("stop-color",c>0?"#ffffff":"#000000");el.setAttribute("stop-opacity",n2(Math.abs(c)*q*(c>0?0.16:0.22)))}}
  const gf=$("gFlag");if(gf){gf.setAttribute("x1",n2(bx));gf.setAttribute("x2",n2(bx+fw))}
  const html=`<line x1="${n2(bx)}" y1="${n2(by)}" x2="${n2(bx)}" y2="${n2(py-6)}" stroke="var(--s1)" stroke-width="2.5" stroke-linecap="round"/><line x1="${n2(bx-0.8)}" y1="${n2(by)}" x2="${n2(bx-0.8)}" y2="${n2(py-6)}" stroke="var(--s2)" stroke-width="0.8"/><circle cx="${n2(bx)}" cy="${n2(py-7)}" r="2.6" fill="#d9b44a"/><ellipse cx="${n2(bx)}" cy="${n2(by)}" rx="4" ry="1.4" fill="var(--s1)"/>
   <g><path d="${cloth}" fill="#213675"/><path d="${sub(LOGO.w)}" fill="#ffffff" fill-rule="evenodd"/><path d="${sub(LOGO.r)}" fill="#e91d27"/><path d="${cloth}" fill="url(#gFlag)"/></g>`;
  const front=Math.cos(a)>0; rb.innerHTML=front?"":html; rf.innerHTML=front?html:"";
}
let last=0;
function tick(t){
  if(S.spin){const dt=last?Math.min(0.05,(t-last)/1000):0;theta+=dt*0.5;clk+=dt;drawDyn()}
  last=t;requestAnimationFrame(tick);
}

/* ---------- numbers ---------- */
let rows=[];
function update(){
  const c=C(), sp=SPECS[S.cur];
  const g={hc:Math.max(c.hc,0.01),hk:Math.max(c.hk,0.01),D:Math.max(c.d,0.01)};g.T=g.hc+g.hk;
  const m=MATS.find(x=>x[0]===c.mat)||MATS[4], col=[m[2],m[3]];
  const rho=c.rho>0?c.rho:0, vf=vol(g,g.T), full=vf*rho, dep=c.dep;
  $("specTxt").textContent=isCustom()?"Custom silo: type your own sizes in the yellow boxes.":`${S.cur} spec is fixed. Pick Custom at the bottom of the silo list to change sizes.`;
  $("reset").hidden=true;
  $("who").textContent=`${S.cur} · ${c.mat}`;
  $("figname").textContent=S.cur;
  $("tabTitle").textContent=`Depth to tonnes · ${S.cur}`;
  $("tot").textContent=L(g.T);
  $("cap").textContent=`${f(full,1)} t · ${f(vf,2)} m³`;
  const v=vol(g,g.T-dep);
  $("ton").textContent=`${f(v*rho,1)} t`;
  $("vol").textContent=`${f(v,2)} m³`;
  $("pct").textContent=`${f(full?v*rho/full*100:0,0)}% full`;
  $("lvlh").textContent=dep>g.T+1e-6?"Depth is deeper than the silo":`Filler height ${L(Math.max(0,g.T-dep))}`;
  const step=STEPS[S.units][S.step]?.[0]||STEPS[S.units][0][0];
  rows=[];const n=Math.floor(g.T/step+1e-9);
  for(let i=0;i<=n;i++){const d=i*step,vv=vol(g,g.T-d);rows.push([d,g.T-d,vv,vv*rho,full?vv*rho/full:0])}
  if(rows.at(-1)[0]<g.T-1e-6)rows.push([g.T,0,0,0,0]);
  let near=0,best=1e9;rows.forEach((r,i)=>{const e=Math.abs(r[0]-dep);if(e<best){best=e;near=i}});
  $("th").innerHTML=`<th>Depth from hatch</th><th>Depth (${S.units==="imp"?"m":"ft-in"})</th><th>Material height</th><th>Volume (m³)</th><th>Tonnes</th><th>% full</th>`;
  $("tb").innerHTML=rows.map((r,i)=>`<tr class="${i===near?"hit":""} ${r[1]<g.hk-1e-9?"cone":""}"><td>${L(r[0])}</td><td>${L2(r[0])}</td><td>${L(r[1])}</td><td>${f(r[2],2)}</td><td class="t">${f(r[3],1)}</td><td>${f(r[4]*100,0)}%</td></tr>`).join("");
  drawStatic(g,dep,col);
  save();
}

$("uImp").addEventListener("click",()=>{S.units="imp";S.step=0;renderAll();update()});
$("uMet").addEventListener("click",()=>{S.units="met";S.step=0;renderAll();update()});
$("silo").addEventListener("change",()=>{S.cur=$("silo").value;renderAll();update()});
$("reset").addEventListener("click",()=>{Object.assign(C(),SPECS[S.cur]);renderAll();update()});
$("spin").addEventListener("click",()=>{S.spin=!S.spin;renderAll();save()});
document.addEventListener("input",e=>{
  const el=e.target.closest(".len"), c=C();
  if(el){c[el.dataset.k]=readLen(el.dataset.k);update();return}
  if(e.target.id==="mat"){c.mat=$("mat").value;const m=MATS.find(x=>x[0]===c.mat);if(m&&m[1]!=null){c.rho=m[1];$("rho").value=m[1]}update()}
  if(e.target.id==="rho"){const v=parseFloat($("rho").value);c.rho=isFinite(v)?v:0;const m=MATS.find(x=>x[1]!=null&&Math.abs(x[1]-c.rho)<1e-9);c.mat=m?m[0]:"Custom";$("mat").value=c.mat;update()}
  if(e.target.id==="step"){S.step=+$("step").value;update()}
});
$("tb").addEventListener("click",e=>{const tr=e.target.closest("tr");if(!tr)return;const i=[...tr.parentNode.children].indexOf(tr);C().dep=rows[i][0];renderAll();update()});
$("copy").addEventListener("click",async()=>{
  const txt=[`${S.cur}\nDepth from hatch\tDepth (other unit)\tMaterial height\tVolume (m³)\tTonnes\t% full`,...rows.map(r=>[L(r[0]),L2(r[0]),L(r[1]),r[2].toFixed(2),r[3].toFixed(1),(r[4]*100).toFixed(0)+"%"].join("\t"))].join("\n");
  try{await navigator.clipboard.writeText(txt);$("msg").textContent="Copied – paste into Excel."}catch(e){$("msg").textContent="Copy was blocked by the browser."}
});
renderAll();
const ro=new ResizeObserver(update);ro.observe($("sv"));
update();
requestAnimationFrame(tick);
}
</script>
</body>
</html>

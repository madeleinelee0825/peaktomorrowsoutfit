[index.html](https://github.com/user-attachments/files/36785088/index.html)
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Tomorrow’s outfit</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#e8edf3;--card:#fff;--ink:#17233f;--soft:#566079;--accent:#2b50d8;--tag:#ffd84a}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#111a30;--card:#1c2745;--ink:#eef1f8;--soft:#a9b2ca;--accent:#8fa6ff}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "Bricolage Grotesque",system-ui,sans-serif}
main{max-width:520px;margin:auto;padding:20px 16px 48px}
h1{font-size:2.3rem;line-height:1;margin:0 0 14px}
h2{font-size:1.1rem;margin:26px 0 8px}
button,input,select,.btn{font:inherit;color:inherit;background:var(--card);border:1.5px solid var(--ink);border-radius:8px;padding:8px 12px}
button,.btn{cursor:pointer}
.primary{background:var(--accent);border-color:var(--accent);color:var(--bg);font-weight:700}
form,.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
form input{flex:1;min-width:0}
#weather{background:var(--tag);color:#17233f;padding:16px;border-radius:4px 28px 4px 4px;margin:12px 0}
#weather b{font-size:2.6rem;display:block;line-height:1.1}
.rail{border-top:5px solid var(--ink);position:relative;padding-top:10px}
.card{background:var(--card);border-radius:12px;height:230px;display:grid;place-items:center;overflow:hidden;touch-action:pan-y;user-select:none;cursor:grab;text-align:center;color:var(--soft)}
.card img{width:100%;height:230px;object-fit:contain;pointer-events:none}
.nav{display:flex;justify-content:space-between;align-items:center;margin-top:6px;color:var(--soft)}
#saved{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-top:10px}
#saved img{width:100%;aspect-ratio:1;object-fit:contain;background:var(--card);border-radius:8px}
input[type=file]{position:absolute;opacity:0;width:1px}
.btn:focus-within,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
#colors summary{cursor:pointer;width:fit-content}
#colors .row{margin:8px 0}
#colors label{display:flex;align-items:center;gap:6px}
#colors input{width:42px;height:32px;padding:3px;cursor:pointer}
</style>
</head>
<body>
<main>
<h1>Tomorrow’s outfit</h1>
<details id="colors">
<summary>Customize colors</summary>
<div class="row">
<label>Background <input type="color" data-color="--bg"></label>
<label>Cards <input type="color" data-color="--card"></label>
<label>Text <input type="color" data-color="--ink"></label>
<label>Muted text <input type="color" data-color="--soft"></label>
<label>Accent <input type="color" data-color="--accent"></label>
<label>Forecast <input type="color" data-color="--tag"></label>
<button type="button" id="reset-colors">Reset colors</button>
</div>
</details>
<form id="search"><input id="city" placeholder="Your city" aria-label="Your city" required><button>Get forecast</button><button type="button" id="locate">Use my location</button></form>
<div id="weather" role="status">Enter your city to see tomorrow’s weather.</div>

<h2>Add your clothes</h2>
<div class="row">
<select id="type" aria-label="Type of clothing"><option value="top">Top or dress</option><option value="bottom">Bottom</option><option value="layer">Jacket or layer</option><option value="shoes">Shoes</option><option value="accessories">Accessories</option></select>
<select id="warm" aria-label="Weather it suits"><option value="any">Any weather</option><option value="hot">Warm days</option><option value="mild">Mild days</option><option value="cold">Cold days</option></select>
<label class="btn primary">Upload photos<input type="file" id="files" accept="image/*" multiple></label>
</div>
<p id="note" role="status"></p>

<label class="row"><input type="checkbox" id="all"> Show clothes for all weather</label>
<div id="rails"></div>
<p class="row"><button class="primary" id="save">Save tomorrow’s outfit</button><button id="shuffle">Shuffle</button></p>
<div id="saved"></div>
</main>
<script>
const $=id=>document.getElementById(id);
const colorInputs=$("colors").querySelectorAll("input");
const themeRoot=document.documentElement;

function syncColorInputs(){
  const theme=getComputedStyle(themeRoot);
  colorInputs.forEach(input=>{input.value=theme.getPropertyValue(input.dataset.color).trim()});
}

colorInputs.forEach(input=>{
  input.addEventListener("input",()=>themeRoot.style.setProperty(input.dataset.color,input.value));
});
$("reset-colors").onclick=()=>{
  colorInputs.forEach(input=>themeRoot.style.removeProperty(input.dataset.color));
  syncColorInputs();
};
matchMedia("(prefers-color-scheme: dark)").addEventListener("change",syncColorInputs);
syncColorInputs();
const TYPES={top:"Tops and dresses",bottom:"Bottoms",layer:"Jackets and layers",shoes:"Shoes",accessories:"Accessories"};
let items=[],idx={},band=null,db=null;
const store={get(k){try{return JSON.parse(localStorage.getItem(k))}catch{return null}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch{}}};

function tx(mode,fn){return new Promise((res,rej)=>{const t=db.transaction("c",mode),r=fn(t.objectStore("c"));t.oncomplete=()=>res(r.result);t.onerror=t.onabort=()=>rej(t.error)})}
function openDB(){return new Promise((res,rej)=>{const r=indexedDB.open("closet",1);r.onupgradeneeded=()=>r.result.createObjectStore("c",{keyPath:"id"});r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error)})}

// Jackets and bottoms can be skipped (bare arms, or a dress)
function options(t){
  const list=items.filter(i=>i.type===t&&($("all").checked||!band||i.warm==="any"||i.warm===band));
  if(t==="layer")band==="hot"?list.unshift(null):list.push(null);
  if(t==="bottom"&&list.length)list.push(null);
  return list;
}
function current(t){const l=options(t);if(!l.length)return;idx[t]=((idx[t]||0)%l.length+l.length)%l.length;return l[idx[t]]}
function move(t,d){idx[t]=(idx[t]||0)+d;render()}

function render(){
  $("rails").replaceChildren(...Object.keys(TYPES).map(t=>{
    const s=document.createElement("section"),l=options(t),it=current(t);
    s.innerHTML=`<h2>${TYPES[t]}</h2><div class="rail"><div class="card"></div><div class="nav"><button aria-label="Previous">‹</button><span></span><button aria-label="Next">›</button></div></div>`;
    const card=s.querySelector(".card");
    if(it){const im=new Image();im.src=it.src;im.alt=TYPES[t];card.append(im)}
    else card.textContent=it===null?"None for this outfit (swipe to change)":items.some(i=>i.type===t)?"Nothing suits this weather. Tick “Show clothes for all weather”.":"Upload a photo to fill this rail.";
    s.querySelector("span").textContent=l.length?`${idx[t]+1} of ${l.length}`:"";
    const [prev,next]=s.querySelectorAll("button");
    prev.onclick=()=>move(t,-1);next.onclick=()=>move(t,1);
    if(it){const del=document.createElement("button");del.textContent="Remove";s.querySelector("span").append(" ",del);
      del.onclick=async()=>{if(del.textContent==="Remove"){del.textContent="Tap again to remove";return}
        if(db)await tx("readwrite",o=>o.delete(it.id));items=items.filter(i=>i!==it);render()}}
    let x=null;
    card.onpointerdown=e=>{x=e.clientX;card.setPointerCapture(e.pointerId)};
    card.onpointermove=e=>{if(x!==null)card.style.transform=`translateX(${e.clientX-x}px) rotate(${(e.clientX-x)/30}deg)`};
    card.onpointerup=e=>{if(x===null)return;const d=e.clientX-x;x=null;card.style.transform="";if(Math.abs(d)>60)move(t,d<0?1:-1)};
    card.onpointercancel=()=>{x=null;card.style.transform=""};
    return s;
  }));
  showSaved();
}

const day=()=>{const d=new Date();d.setDate(d.getDate()+1);return d.toLocaleDateString("en-CA")};
function showSaved(){
  const s=store.get("outfit"),box=$("saved");box.replaceChildren();
  if(!s)return;
  const p=document.createElement("p");p.style.gridColumn="1/-1";p.textContent="Saved outfit for "+s.date;box.append(p);
  s.ids.map(id=>items.find(i=>i.id===id)).filter(Boolean).forEach(i=>{const im=new Image();im.src=i.src;im.alt=TYPES[i.type];box.append(im)});
}
$("save").onclick=()=>{
  const ids=Object.keys(TYPES).map(current).filter(Boolean).map(i=>i.id);
  if(!ids.length){$("note").textContent="Upload some clothes first.";return}
  store.set("outfit",{date:day(),ids});showSaved();$("saved").scrollIntoView();
};
$("shuffle").onclick=()=>{Object.keys(TYPES).forEach(t=>idx[t]=Math.floor(Math.random()*(options(t).length||1)));render()};
$("all").onchange=render;

async function shrink(file){
  const img=await createImageBitmap(file),k=Math.min(1,800/Math.max(img.width,img.height)),c=document.createElement("canvas");
  c.width=img.width*k;c.height=img.height*k;c.getContext("2d").drawImage(img,0,0,c.width,c.height);
  return c.toDataURL("image/webp",.85);
}
$("files").onchange=async e=>{
  let bad=0,unsaved=0;
  for(const f of e.target.files){
    let it;
    try{it={id:Date.now()+"-"+Math.random(),type:$("type").value,warm:$("warm").value,src:await shrink(f)}}catch{bad++;continue}
    items.push(it);
    try{await tx("readwrite",o=>o.put(it))}catch{unsaved++}
    idx[it.type]=Math.max(0,options(it.type).indexOf(it));
  }
  $("note").textContent=bad?`${bad} photo(s) couldn’t be read. Try JPG or PNG.`:unsaved?"Added, but this browser won’t keep them after you close the page.":"Added to your closet.";
  e.target.value="";render();
};

async function forecast(lat,lon,name){
  $("weather").textContent="Checking the sky…";
  try{
    const us=navigator.language==="en-US";
    const r=await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,weather_code&timezone=auto&forecast_days=2${us?"&temperature_unit=fahrenheit":""}`);
    if(!r.ok)throw 0;
    const d=(await r.json()).daily,hi=Math.round(d.temperature_2m_max[1]),lo=Math.round(d.temperature_2m_min[1]),rain=d.precipitation_probability_max[1]??0,c=d.weather_code[1];
    const hiC=us?(hi-32)*5/9:hi;
    band=hiC>=23?"hot":hiC>=15?"mild":"cold";
    const sky=c===0?"Clear":c<=3?"Partly cloudy":c<=48?"Foggy":c<=67?"Rainy":c<=77?"Snowy":c<=82?"Showers":c<=86?"Snow showers":"Thunderstorms";
    const tip={hot:"Go light.",mild:"A light layer will help.",cold:"Bundle up."}[band]+(rain>=40?" Take something waterproof.":"");
    const w=$("weather");w.innerHTML="<span></span><b></b><span></span>";
    const [a,,z]=w.children;a.textContent=`${name}. Tomorrow, ${new Date(d.time[1]+"T12:00").toLocaleDateString("en-US",{weekday:"long",month:"long",day:"numeric"})}`;w.children[1].textContent=`${hi}° / ${lo}°`;z.textContent=`${sky}, ${rain}% chance of rain or snow. ${tip}`;
    store.set("place",{lat,lon,name});idx={};render();
  }catch{band=null;$("weather").textContent="Couldn’t load the forecast. Check your connection, and open this file in a web browser rather than a preview.";render()}
}
$("search").onsubmit=async e=>{
  e.preventDefault();
  try{
    const [city]=$("city").value.split(",");
    const j=await(await fetch("https://geocoding-api.open-meteo.com/v1/search?count=1&name="+encodeURIComponent(city.trim()))).json();
    const p=j.results?.[0];
    if(!p){$("weather").textContent="No city by that name. Check the spelling.";return}
    forecast(p.latitude,p.longitude,[p.name,p.admin1,p.country_code].filter(Boolean).join(", "));
  }catch{$("weather").textContent="Couldn’t search. Open this file in a web browser and check your connection."}
};
$("locate").onclick=()=>navigator.geolocation?.getCurrentPosition(p=>forecast(p.coords.latitude,p.coords.longitude,"Your location"),()=>$("weather").textContent="Location is blocked. Type your city instead.");

(async()=>{
  try{db=await openDB();items=await tx("readonly",o=>o.getAll())}catch{$("note").textContent="This browser can’t store photos, so they’ll last until you close the page."}
  render();
  const p=store.get("place");if(p)forecast(p.lat,p.lon,p.name);
})();
</script>
</body>
</html>

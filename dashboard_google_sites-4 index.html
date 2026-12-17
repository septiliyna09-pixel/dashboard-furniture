<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Dashboard Kinerja Penjualan Furniture</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#F4ECE1}
body{font-family:Figtree,"Segoe UI",Arial,sans-serif;color:#3D2B1F}
#stage{position:absolute;width:1600px;height:900px;transform-origin:0 0;background:#F4ECE1;padding:20px;display:grid;grid-template-columns:260px 760px 504px;grid-template-rows:52px 112px 320px 320px;gap:12px 0;column-gap:16px;align-content:space-between}
header{grid-column:1/-1;display:flex;justify-content:space-between;align-items:center;border-bottom:3px solid #9A5B2F;padding-bottom:8px}
h1{font:700 32px/1.1 "Source Serif 4",Georgia,serif}
#status{font-size:13px;color:#7A6556;text-align:right;max-width:640px}
#status.err{color:#A3321F;font-weight:600}
.panel{background:#FFFCF8;border:1px solid #E6D7C3;border-radius:10px;min-width:0;min-height:0}
aside{grid-column:1;grid-row:2/5;padding:14px;display:flex;flex-direction:column;gap:10px}
.sh{display:flex;justify-content:space-between;align-items:center}
h2{font-size:16px;font-weight:700}
.clr{border:0;background:none;color:#9A5B2F;font:600 12px Figtree,Arial,sans-serif;cursor:pointer}
button.opt{border:1px solid #E6D7C3;background:#FBF5EC;color:#3D2B1F;border-radius:6px;font:500 12px Figtree,Arial,sans-serif;cursor:pointer}
button.opt:hover{border-color:#9A5B2F}
button.opt[aria-pressed=true]{background:#8A4F28;border-color:#8A4F28;color:#fff}
button:focus-visible{outline:2px solid #3D2B1F;outline-offset:1px}
#fm{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
#fm button{height:30px}
#fk{display:flex;flex-direction:column;gap:3px;overflow-y:auto;flex:1;min-height:0}
#fk button{flex:0 0 24px;text-align:left;padding:0 8px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#cards{grid-column:2/4;grid-row:2;display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.card{padding:18px 20px;border-top:5px solid #9A5B2F}
.card:nth-child(2){border-top-color:#7A8654}
.card:nth-child(3){border-top-color:#D0952F}
.card h2{font-size:15px;color:#7A6556;font-weight:600}
.val{font-size:38px;font-weight:700;margin-top:8px;white-space:nowrap;font-variant-numeric:tabular-nums}
.chart{padding:14px 16px;display:flex;flex-direction:column}
.chart svg{display:block;width:100%;flex:1;min-height:0}
svg text{fill:#3D2B1F;font-family:Figtree,"Segoe UI",Arial,sans-serif;font-size:13px}
svg .lb{font-weight:700}
svg .in{fill:#fff;font-weight:700;font-size:15px;paint-order:stroke;stroke:#3D2B1F;stroke-width:2.5px}
</style>
</head>
<body>
<main id="stage">
<header><h1>Dashboard Kinerja Penjualan Furniture</h1><div id="status" role="status">Memuat data…</div></header>
<aside class="panel">
  <div class="sh"><h2>Bulan</h2><button class="clr" id="cm">Semua bulan</button></div>
  <div id="fm"></div>
  <div class="sh"><h2>Kota/Kab Pelanggan</h2><button class="clr" id="ck">Semua</button></div>
  <div id="fk"></div>
</aside>
<section id="cards">
  <div class="panel card"><h2>Total Penjualan</h2><div class="val" id="v1">–</div></div>
  <div class="panel card"><h2>Total Laba Kotor</h2><div class="val" id="v2">–</div></div>
  <div class="panel card"><h2>Jumlah Order</h2><div class="val" id="v3">–</div></div>
</section>
<section class="panel chart"><h2>Total Penjualan Setiap Bulan</h2><svg id="c1" viewBox="0 0 728 268"></svg></section>
<section class="panel chart"><h2>Top 3 Kategori Produk Terlaris</h2><svg id="c2" viewBox="0 0 472 268"></svg></section>
<section class="panel chart"><h2>Penjualan Sesuai Provinsi Pelanggan</h2><svg id="c3" viewBox="0 0 728 268"></svg></section>
<section class="panel chart"><h2>Jasa Pengiriman Paling Banyak Dipilih Pelanggan</h2><svg id="c4" viewBox="0 0 472 268"></svg></section>
</main>
<script>
// ====== ISI LINK CSV DI SINI ======
// Contoh: https://docs.google.com/spreadsheets/d/e/2PACX-xxxx/pub?gid=0&single=true&output=csv
const CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTucD-pnzxHWlj9W6Fhdc0JrIprcwNT8wEJqbfN_YbgUF3MkxCKQiOeU12ZnkSN6w/pub?output=csv";
const REFRESH_DETIK = 60;
const SNAPSHOT = /*SNAPSHOT*/null;

const MONTHS = ["Jan","Feb","Mar","Apr","Mei","Jun","Jul","Agu","Sep","Okt","Nov","Des"];
const ALIAS = {may:"Mei",aug:"Agu",agt:"Agu",oct:"Okt",dec:"Des"};
const COLORS = ["#8A4F28","#D0952F","#7A8654","#B9604A","#5E7C80","#A98B6F"];
const selM = new Set(), selK = new Set();
let DATA = [], lastText = null;
const $ = id => document.getElementById(id);

// Membaca "Rp 231.432.851.810" (format Indonesia) maupun "Rp 231,432,851,810" (US/UK)
function cleanNum(v){
  let s = String(v ?? "").replace(/Rp/gi, "").replace(/\s/g, "");  // buang "Rp" dan spasi
  if (/^-?\d{1,3}(\.\d{3})+(,\d+)?$/.test(s))
    s = s.replace(/\./g, "").replace(",", ".");   // titik = pemisah ribuan
  else
    s = s.replace(/,/g, "");                      // koma = pemisah ribuan
  return s === "-" ? "" : s;
}
function parseNum(v){
  if (typeof v === "number") return Number.isFinite(v) ? v : 0;
  return Number(cleanNum(v));   // sel kosong menjadi 0
}
// Mendeteksi nilai yang bukan angka
function isBad(v){
  const s = cleanNum(v);
  return s !== "" && !/^-?\d+(\.\d+)?$/.test(s);
}
function parseCSV(t){
  const rows=[]; let row=[], f="", q=false;
  for(let i=0;i<t.length;i++){
    const c=t[i];
    if(q){ if(c==='"'){ if(t[i+1]==='"'){f+='"';i++;} else q=false; } else f+=c; }
    else if(c==='"') q=true;
    else if(c===','){row.push(f);f="";}
    else if(c==='\n'){row.push(f);rows.push(row);row=[];f="";}
    else if(c!=='\r') f+=c;
  }
  if(f!==""||row.length){row.push(f);rows.push(row);}
  return rows;
}
function month(v){
  const s=String(v).trim().slice(0,3).toLowerCase();
  return ALIAS[s] || MONTHS.find(m=>m.toLowerCase()===s) || "";
}
function toData(text){
  const rows=parseCSV(text.replace(/^\uFEFF/,""));
  const head=(rows.shift()||[]).map(h=>h.trim().toLowerCase());
  const need=["Bulan","Kategori Produk","Jumlah Order","Total Penjualan","Laba Kotor","Provinsi Pelanggan","Kota/Kab Pelanggan","Jasa Pengiriman"];
  const ix=need.map(n=>head.indexOf(n.toLowerCase()));
  const miss=need.filter((n,i)=>ix[i]<0);
  if(miss.length) throw new Error("Kolom tidak ditemukan: "+miss.join(", ")+". Pastikan link CSV mengarah ke tab DATA.");
  let bad=0;
  const out=[];
  for(const r of rows){
    if(r.every(x=>!x.trim())) continue;
    const g=i=>(r[ix[i]]??"").trim();
    if(isBad(g(2))||isBad(g(3))||isBad(g(4))||!month(g(0))) bad++;
    out.push({m:month(g(0)),c:g(1),q:parseNum(g(2)),s:parseNum(g(3)),l:parseNum(g(4)),p:g(5),k:g(6),j:g(7)});
  }
  if(bad) throw new Error(bad+" baris tidak terbaca. Cek kolom angka dan kolom Bulan.");
  return out;
}

const full = n => Math.round(n).toLocaleString("id-ID");
function short(n){
  for(const [d,u] of [[1e12," T"],[1e9," M"],[1e6," Jt"],[1e3," Rb"]])
    if(Math.abs(n)>=d) return "Rp "+(n/d).toLocaleString("id-ID",{maximumFractionDigits:1})+u;
  return "Rp "+full(n);
}
const esc = s => String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const group = (rows,key) => { const o=new Map(); for(const r of rows) o.set(r[key],(o.get(r[key])||0)+r.s); return o; };
const empty = (w,h) => `<text x="${w/2}" y="${h/2}" text-anchor="middle">Tidak ada data untuk pilihan ini</text>`;

function columns(rows){
  const g=group(rows,"m");
  const last=Math.max(5,...DATA.map(r=>MONTHS.indexOf(r.m)));
  const ms=MONTHS.slice(0,last+1);
  const max=Math.max(1,...g.values());
  const step=10**Math.floor(Math.log10(max/4)), nice=[1,2,2.5,5,10].map(x=>x*step).find(x=>x*4>=max);
  const top=nice*4, X=76, W=640, B=238, H=206;
  let s="";
  for(let i=0;i<=4;i++){ const y=B-H*i/4;
    s+=`<line x1="${X}" x2="${X+W}" y1="${y}" y2="${y}" stroke="#EADDCB"/><text x="${X-8}" y="${y+4}" text-anchor="end" style="fill:#7A6556;font-size:12px">${short(nice*i)}</text>`; }
  ms.forEach((m,i)=>{ const slot=W/ms.length, w=Math.min(60,slot*.6), x=X+slot*i+(slot-w)/2, v=g.get(m)||0, h=H*v/top;
    if(g.has(m)) s+=`<rect x="${x}" y="${B-h}" width="${w}" height="${h}" rx="3" fill="#8A4F28"><title>${m}: Rp ${full(v)}</title></rect><text class="lb" x="${x+w/2}" y="${B-h-7}" text-anchor="middle">${short(v)}</text>`;
    s+=`<text x="${x+w/2}" y="${B+20}" text-anchor="middle">${m}</text>`; });
  s+=`<text transform="translate(10 ${B-H/2}) rotate(-90)" text-anchor="middle" style="font-size:12px">Total Penjualan</text>`;
  $("c1").innerHTML=s;
}
function bars(rows){
  const top3=[...group(rows,"c")].sort((a,b)=>b[1]-a[1]).slice(0,3);
  if(!top3.length){ $("c2").innerHTML=empty(472,268); return; }
  const X=130, W=250, max=Math.max(1,top3[0][1]);
  const step=10**Math.floor(Math.log10(max/4)), nice=[1,1.5,2,2.5,3,4,5,10].map(x=>x*step).find(x=>x*4>=max), top=nice*4;
  let s="";
  for(let i=0;i<=4;i++){ const x=X+W*i/4;
    s+=`<line x1="${x}" x2="${x}" y1="12" y2="226" stroke="${i?"#EADDCB":"#CDB79A"}"/><text x="${x}" y="243" text-anchor="middle" style="fill:#7A6556;font-size:11px">${short(nice*i)}</text>`; }
  top3.forEach(([n,v],i)=>{ const y=22+i*70, w=W*Math.max(0,v)/top;
    s+=`<text x="${X-10}" y="${y+27}" text-anchor="end">${esc(n)}</text><rect x="${X}" y="${y}" width="${w}" height="44" rx="3" fill="${COLORS[i]}"><title>${esc(n)}: Rp ${full(v)}</title></rect><text class="lb" x="${X+w+8}" y="${y+27}">${short(v)}</text>`; });
  s+=`<text x="${X+W/2}" y="262" text-anchor="middle" style="font-size:12px">Total Penjualan</text><text transform="translate(12 120) rotate(-90)" text-anchor="middle" style="font-size:12px">Kategori Produk</text>`;
  $("c2").innerHTML=s;
}
// Pie (hole=0) dan doughnut (hole>0) dengan label persen
function pie(id,rows,key,hole,cx,lx,w){
  const all=[...group(DATA,key)].sort((a,b)=>b[1]-a[1]).map(e=>e[0]);   // warna tetap saat difilter
  const items=[...group(rows,key)].filter(e=>e[1]>0).sort((a,b)=>b[1]-a[1]);
  const tot=items.reduce((a,e)=>a+e[1],0);
  if(!tot){ $(id).innerHTML=empty(w,268); return; }
  const cy=134, R=122;
  const pt=(a,r)=>[cx+r*Math.sin(a),cy-r*Math.cos(a)];
  let a=0, s="", labels="", legend="";
  items.forEach(([n,v],i)=>{ const f=v/tot, b=a+f*2*Math.PI, col=COLORS[all.indexOf(n)%COLORS.length];
    const tip=`<title>${esc(n)}: Rp ${full(v)}</title>`;
    if(f>.9999) s+=`<circle cx="${cx}" cy="${cy}" r="${R}" fill="${col}">${tip}</circle>`;
    else s+=`<path d="M${cx} ${cy}L${pt(a,R)}A${R} ${R} 0 ${f>.5?1:0} 1 ${pt(b,R)}Z" fill="${col}" stroke="#FFFCF8" stroke-width="2">${tip}</path>`;
    const p=(f*100).toLocaleString("id-ID",{maximumFractionDigits:1})+"%";
    const [x,y]=f>.9999&&!hole?[cx,cy]:pt((a+b)/2, hole?(R+hole)/2:R*.62);
    if(f>=.04) labels+=`<text class="in" x="${x}" y="${y+5}" text-anchor="middle">${p}</text>`;
    const ly=cy-items.length*22+i*44+14;
    legend+=`<rect x="${lx}" y="${ly}" width="14" height="14" rx="3" fill="${col}"/><text class="lb" x="${lx+22}" y="${ly+12}">${esc(n)}</text><text x="${lx+22}" y="${ly+30}">${short(v)} (${p})</text>`;
    a=b; });
  if(hole) s+=`<circle cx="${cx}" cy="${cy}" r="${hole}" fill="#FFFCF8"/><text x="${cx}" y="${cy-4}" text-anchor="middle" style="font-size:12px">Total</text><text class="lb" x="${cx}" y="${cy+14}" text-anchor="middle">${short(tot)}</text>`;
  $(id).innerHTML=s+labels+legend;
}
function fit(el){ let size=38; el.style.fontSize=size+"px"; while(el.scrollWidth>el.clientWidth && size>18) el.style.fontSize=(--size)+"px"; }

function render(){
  const byK = DATA.filter(r=>!selK.size||selK.has(r.k));
  const rows = byK.filter(r=>!selM.size||selM.has(r.m));
  let s=0,l=0,q=0; for(const r of rows){ s+=r.s; l+=r.l; q+=r.q; }
  $("v1").textContent="Rp "+full(s); $("v2").textContent="Rp "+full(l); $("v3").textContent=full(q);
  ["v1","v2","v3"].forEach(i=>fit($(i)));
  columns(rows); bars(rows);
  pie("c3",rows,"p",0,250,440,728);
  pie("c4",rows,"j",68,130,272,472);
}
function slicer(box,values,sel){
  for(const v of [...sel]) if(!values.includes(v)) sel.delete(v);
  const scroll=box.scrollTop; box.textContent="";
  for(const v of values){
    const b=document.createElement("button");
    b.type="button"; b.className="opt"; b.textContent=v; b.title=v;
    b.setAttribute("aria-pressed",sel.has(v));
    b.onclick=()=>{ sel.has(v)?sel.delete(v):sel.add(v); b.setAttribute("aria-pressed",sel.has(v)); render(); };
    box.appendChild(b);
  }
  box.scrollTop=scroll;
}
function show(data){
  DATA=data;
  slicer($("fm"), MONTHS.filter((m,i)=>i<6||data.some(r=>r.m===m)), selM);
  slicer($("fk"), [...new Set(data.map(r=>r.k))].filter(Boolean).sort((a,b)=>a.localeCompare(b,"id")), selK);
  render();
}
function clearSel(sel,box){ sel.clear(); box.querySelectorAll("button").forEach(b=>b.setAttribute("aria-pressed","false")); render(); }
$("cm").onclick=()=>clearSel(selM,$("fm"));
$("ck").onclick=()=>clearSel(selK,$("fk"));

function status(msg,err){ $("status").textContent=msg; $("status").className=err?"err":""; }
let busy=false;
async function load(){
  if(busy) return; busy=true;
  try{
    // Tanpa header khusus agar tidak memicu preflight CORS; cache-buster dicoba dulu, lalu tanpa cache-buster
    let res;
    try{ res=await fetch(CSV_URL+(CSV_URL.includes("?")?"&":"?")+"_="+Date.now()); }
    catch(e1){ res=await fetch(CSV_URL); }
    if(!res.ok) throw new Error("HTTP "+res.status);
    const text=await res.text();
    if(/^\s*</.test(text)) throw new Error("Link mengembalikan halaman web, bukan CSV");
    if(text!==lastText){ show(toData(text)); lastText=text; }
    status("Tersambung ke Google Sheets. Diperiksa "+new Date().toLocaleTimeString("id-ID"));
  }catch(e){
    const net=e.message==="Load failed"||e.message==="Failed to fetch";
    const hint=location.protocol==="file:"?"Halaman ini dibuka dari file lokal; Safari sering memblokirnya. Uji lewat Google Sites.":"Pastikan sheet masih dipublikasikan sebagai CSV.";
    status("Gagal memperbarui: "+(net?"browser tidak bisa menjangkau link CSV. "+hint:e.message)+(DATA.length?" (menampilkan data terakhir)":""),true);
  }finally{ busy=false; }
}
function scale(){
  const k=Math.min(innerWidth/1600,innerHeight/900)||1;
  $("stage").style.transform=`scale(${k})`;
  $("stage").style.left=Math.max(0,(innerWidth-1600*k)/2)+"px";
  $("stage").style.top=Math.max(0,(innerHeight-900*k)/2)+"px";
}
addEventListener("resize",scale); scale();

if(CSV_URL){
  load(); setInterval(load,REFRESH_DETIK*1000);
  document.addEventListener("visibilitychange",()=>{ if(!document.hidden) load(); });
}else if(SNAPSHOT){
  show(SNAPSHOT.map(([m,k,p,c,j,q,s,l])=>({m,k,p,c,j,q,s,l})));
  status("Pratinjau dari file Excel (belum tersambung ke Google Sheets)");
}else{
  status("Isi CSV_URL di dalam kode dengan link publikasi CSV Google Sheets Anda",true);
}
if(document.fonts) document.fonts.ready.then(()=>{ if(DATA.length) render(); });
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<title>DocDash | QueueZero</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<style>
  :root{color-scheme:light dark;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);}
  html{scroll-padding-top:env(safe-area-inset-top,0px);}
  body::before{content:'';position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:20;background:#fff;}
  @media (prefers-color-scheme: dark){body::before{background:#0f172a;}}
  ::-webkit-scrollbar{width:6px;height:6px}
</style>
</head>
<body class="bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-slate-100 min-h-screen">
<header class="sticky z-10 bg-white/90 dark:bg-slate-800/90 backdrop-blur border-b border-slate-200 dark:border-slate-700" style="top:env(safe-area-inset-top,0px)">
  <div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
    <div class="flex items-center gap-2">
      <span class="text-2xl">🏥</span>
      <div>
        <h1 class="font-bold leading-tight">DocDash</h1>
        <p class="text-xs text-slate-500 dark:text-slate-400 leading-tight">QueueZero live clinic tracker</p>
      </div>
    </div>
    <nav id="nav" class="flex flex-wrap gap-1 text-sm"></nav>
  </div>
</header>
<main id="content" class="max-w-5xl mx-auto px-4 py-5"></main>
<script>
const SPECS=['All','General Medicine','Pediatrics','Orthopedics','Cardiology'];
let D=[
 {id:1,name:'Dr. Anita Mehta',spec:'Cardiology',clinic:'Clinic A, Central',avg:12,status:'In Consultation',current:11,queue:[12,13],delay:0,done:[]},
 {id:2,name:'Dr. Raj Rao',spec:'General Medicine',clinic:'Clinic A, Central',avg:10,status:'In Consultation',current:5,queue:[6,7],delay:0,done:[]},
 {id:3,name:'Dr. Sara Iyer',spec:'Pediatrics',clinic:'Clinic B, North',avg:10,status:'On Break',current:20,queue:[21,22],delay:0,done:[]},
 {id:4,name:'Dr. Imran Khan',spec:'Orthopedics',clinic:'Clinic B, North',avg:15,status:'Delayed',current:3,queue:[4,5],delay:10,done:[]}
];
let bookings=[], tab='book', filterSpec='All', consoleId=1;

const card="rounded-2xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 p-4 shadow-sm";
const btn="px-3 py-1.5 rounded-lg text-sm font-medium transition";
const primaryBtn=btn+" bg-teal-600 hover:bg-teal-700 text-white";
const ghostBtn=btn+" bg-slate-100 dark:bg-slate-700 hover:bg-slate-200 dark:hover:bg-slate-600";
const chip="inline-block text-xs px-2 py-0.5 rounded-md bg-teal-100 dark:bg-teal-900/50 text-teal-700 dark:text-teal-300";

function ahead(doc,token){const all=doc.current!=null?[doc.current,...doc.queue]:[...doc.queue];const i=all.indexOf(token);return i<0?all.length:i;}
function estSec(doc,n){return n*doc.avg*60+doc.delay*60;}
function fmt(s){s=Math.max(0,Math.round(s));const m=Math.floor(s/60),ss=s%60;return m+':'+String(ss).padStart(2,'0');}
function nextTok(doc){return doc.queue.length?doc.queue[doc.queue.length-1]+1:(doc.current!=null?doc.current+1:1);}
function statusColor(s){return s==='In Consultation'?'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50 dark:text-emerald-300':s==='On Break'?'bg-amber-100 text-amber-700 dark:bg-amber-900/50 dark:text-amber-300':s==='Delayed'?'bg-rose-100 text-rose-700 dark:bg-rose-900/50 dark:text-rose-300':'bg-slate-100 text-slate-600 dark:bg-slate-700 dark:text-slate-300';}

function syncBookings(tick){
  bookings.forEach(b=>{
    const d=D.find(x=>x.id===b.doctorId);
    const a=ahead(d,b.token);
    if(a!==b.lastAhead){b.lastAhead=a;b.countdown=estSec(d,a);}
    else if(tick) b.countdown=Math.max(0,b.countdown-1);
  });
}

function setTab(t){tab=t;render();}

function book(docId){
  const doc=D.find(d=>d.id===docId);
  const nameEl=document.getElementById('patientName');
  const name=(nameEl&&nameEl.value.trim())||'Guest';
  const t=nextTok(doc);
  doc.queue.push(t);
  const a=ahead(doc,t);
  bookings.push({id:Date.now(),doctorId:docId,token:t,name,countdown:estSec(doc,a),lastAhead:a});
  tab='patient';
  render();
}

function callNext(id){const d=D.find(x=>x.id===id);if(d.current!=null)d.done.push(d.current);d.current=d.queue.length?d.queue.shift():null;d.status=d.current!=null?'In Consultation':'Idle';syncBookings(false);render();}
function markDone(id){const d=D.find(x=>x.id===id);if(d.current!=null){d.done.push(d.current);d.current=null;d.status='Idle';}syncBookings(false);render();}
function addDelay(id){const d=D.find(x=>x.id===id);d.delay+=10;d.status='Delayed';syncBookings(false);render();}
function skipPatient(id){const d=D.find(x=>x.id===id);if(d.current!=null)d.done.push(d.current+' (no-show)');d.current=d.queue.length?d.queue.shift():null;syncBookings(false);render();}

function renderNav(){
  const tabs=[['book','📅 Book'],['patient','🧍 My Appointment'],['board','📺 Queue Board'],['doctor','🩺 Doctor Console']];
  document.getElementById('nav').innerHTML=tabs.map(([k,l])=>`<button onclick="setTab('${k}')" class="${btn} ${tab===k?'bg-teal-600 text-white':'text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700'}">${l}</button>`).join('');
}

function renderBook(){
  const list=D.filter(d=>filterSpec==='All'||d.spec===filterSpec);
  return `<div class="space-y-4">
    <div class="flex flex-wrap gap-2">${SPECS.map(s=>`<button onclick="filterSpec='${s}';render()" class="${btn} ${filterSpec===s?'bg-teal-600 text-white':'bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700'}">${s}</button>`).join('')}</div>
    <input id="patientName" placeholder="Your name (optional)" class="${card} w-full px-3 py-2 text-sm outline-none focus:ring-2 ring-teal-400"/>
    <div class="grid sm:grid-cols-2 gap-3">${list.map(d=>`
      <div class="${card}">
        <div class="flex justify-between items-start gap-2">
          <div><p class="font-semibold">${d.name}</p><p class="text-sm text-slate-500 dark:text-slate-400">${d.clinic}</p></div>
          <span class="text-xs px-2 py-1 rounded-full whitespace-nowrap ${statusColor(d.status)}">${d.status}</span>
        </div>
        <span class="${chip} mt-2">${d.spec}</span>
        <p class="text-sm mt-2 text-slate-500 dark:text-slate-400">Now serving <b class="text-slate-700 dark:text-slate-200">#${d.current??'—'}</b>, about ${d.avg} min per patient</p>
        <button onclick="book(${d.id})" class="${primaryBtn} w-full mt-3">Book token #${nextTok(d)}</button>
      </div>`).join('')}</div>
  </div>`;
}

function renderPatient(){
  if(!bookings.length) return `<div class="${card} text-center py-10"><p class="text-slate-500 dark:text-slate-400 mb-3">No appointments booked yet.</p><button onclick="setTab('book')" class="${primaryBtn}">Book a token</button></div>`;
  return `<div class="space-y-4">${bookings.map(b=>{
    const d=D.find(x=>x.id===b.doctorId);
    const a=ahead(d,b.token);
    let banner;
    if(a===0) banner=`<div class="mt-3 rounded-lg bg-emerald-100 dark:bg-emerald-900/40 text-emerald-700 dark:text-emerald-300 px-3 py-2 text-sm font-medium">You're being called now, please head in.</div>`;
    else if(a<=2) banner=`<div class="mt-3 rounded-lg bg-amber-100 dark:bg-amber-900/40 text-amber-700 dark:text-amber-300 px-3 py-2 text-sm font-medium">SMS alert: ${a} patient${a===1?'':'s'} away, please arrive at the clinic now.</div>`;
    else banner=`<div class="mt-3 rounded-lg bg-slate-100 dark:bg-slate-700 text-slate-500 dark:text-slate-300 px-3 py-2 text-sm">You have time. We'll alert you when you're 2 away.</div>`;
    return `<div class="${card}">
      <div class="flex justify-between items-start gap-2">
        <div><p class="font-semibold">${d.name}</p><p class="text-xs text-slate-500 dark:text-slate-400">${d.clinic}</p></div>
        <span class="text-xs px-2 py-1 rounded-full whitespace-nowrap ${statusColor(d.status)}">${d.status}</span>
      </div>
      <div class="flex items-center gap-2 mt-2">
        <span class="${chip}">${d.spec}</span>
        <span class="text-xs text-slate-400 dark:text-slate-500">Token #${b.token}</span>
      </div>
      <div class="mt-3 flex items-end justify-between">
        <p class="text-sm text-slate-500 dark:text-slate-400">${a} patient${a===1?'':'s'} ahead, now serving #${d.current??'—'}</p>
        <p class="text-2xl font-bold tabular-nums text-teal-700 dark:text-teal-300">${fmt(b.countdown)}</p>
      </div>
      ${banner}
    </div>`;
  }).join('')}</div>`;
}

function renderBoard(){
  return `<div class="grid sm:grid-cols-2 gap-3">${D.map(d=>`
    <div class="${card}">
      <div class="flex justify-between items-start gap-2">
        <div><p class="font-semibold">${d.name}</p><p class="text-xs text-slate-500 dark:text-slate-400">${d.clinic}</p></div>
        <span class="text-xs px-2 py-1 rounded-full whitespace-nowrap ${statusColor(d.status)}">${d.status}</span>
      </div>
      <span class="${chip} mt-1">${d.spec}</span>
      <div class="mt-3 flex gap-6">
        <div><p class="text-xs text-slate-500 dark:text-slate-400">Now serving</p><p class="text-xl font-bold text-teal-700 dark:text-teal-300">#${d.current??'—'}</p></div>
        <div><p class="text-xs text-slate-500 dark:text-slate-400">Next up</p><p class="text-xl font-bold">${d.queue.slice(0,2).join(', ')||'—'}</p></div>
      </div>
    </div>`).join('')}</div>`;
}

function renderDoctor(){
  const d=D.find(x=>x.id===consoleId);
  return `<div class="space-y-4">
    <select onchange="consoleId=+this.value;render()" class="${card} px-3 py-2 text-sm w-full">
      ${D.map(x=>`<option value="${x.id}" ${x.id===consoleId?'selected':''}>${x.name} (${x.spec})</option>`).join('')}
    </select>
    <div class="${card}">
      <div class="flex justify-between items-center">
        <span class="text-xs px-2 py-1 rounded-full ${statusColor(d.status)}">${d.status}</span>
        <span class="text-xs text-slate-500 dark:text-slate-400">Delay offset: +${d.delay} min</span>
      </div>
      <p class="mt-3 text-sm text-slate-500 dark:text-slate-400">Now serving</p>
      <p class="text-4xl font-bold text-teal-700 dark:text-teal-300">#${d.current??'—'}</p>
      <p class="mt-2 text-sm text-slate-500 dark:text-slate-400">Up next: ${d.queue.join(', ')||'queue empty'}</p>
      <div class="flex flex-wrap gap-2 mt-4">
        <button onclick="callNext(${d.id})" class="${primaryBtn}">Call Next Patient</button>
        <button onclick="markDone(${d.id})" class="${ghostBtn}">Mark Completed</button>
        <button onclick="addDelay(${d.id})" class="${ghostBtn}">Delay 10 mins</button>
        <button onclick="skipPatient(${d.id})" class="${ghostBtn}">Patient Absent – Skip</button>
      </div>
    </div>
    <div class="${card}"><p class="text-sm text-slate-500 dark:text-slate-400">Completed today: ${d.done.length?d.done.join(', '):'none yet'}</p></div>
  </div>`;
}

function render(){
  renderNav();
  document.getElementById('content').innerHTML = tab==='book'?renderBook():tab==='patient'?renderPatient():tab==='board'?renderBoard():renderDoctor();
}

setInterval(()=>{syncBookings(true); if(tab==='patient'||tab==='board') render();},1000);
render();
</script>
</body>
</html>

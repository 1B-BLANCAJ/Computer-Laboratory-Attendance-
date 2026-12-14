<!doctype html>
<html lang="en">
<head>
<meta name="google-site-verification" content="DUYHLwNi0xJm3QBRYlJdZHuJvVo6udcG6nS8lN82Qik" />
<title>Computer Laboratory Student Attendance Monitoring System</title>
<style>
:root{--purple:#5145d8;--navy:#22263f;--panel:#4a4b5d;--green:#79c96b;--white:#fff;--muted:#d8d9e2;--line:rgba(255,255,255,.12);font-family:Arial,Helvetica,sans-serif}
*{box-sizing:border-box}body{margin:0;background:var(--navy);color:var(--white);font-family:Arial,Helvetica,sans-serif}button,input,select{font:inherit}button{cursor:pointer}.hidden{display:none!important}
.login{min-height:100vh;display:grid;place-items:center;padding:20px;background:var(--navy)}
.loginbox{width:min(420px,100%);padding:30px 26px;color:white}
.logo{background:var(--purple);color:white;border-radius:12px;width:58px;height:58px;display:grid;place-items:center;font-size:30px;margin:0 auto 18px}
h1{font-size:25px;color:white;margin:0 0 8px;text-align:center}h2{font-size:18px;margin:0;color:white}p,.muted{color:var(--muted);font-size:13px;line-height:1.5}
.loginbox>p{text-align:center}.loginbox label{display:block;font-weight:bold;font-size:14px;margin:22px 10px 9px}
label{display:block;font-weight:bold;font-size:12px;margin:14px 0 6px}
input,select{width:100%;padding:12px 14px;border:0;border-radius:22px;outline:none;background:var(--panel);color:white}
input::placeholder{color:#e0e0e5}input:focus,select:focus{box-shadow:0 0 0 2px var(--green)}
.btn{border:0;border-radius:18px;padding:12px 17px;background:var(--panel);color:white;font-weight:bold}.btn:hover{filter:brightness(1.12)}.btn.red{background:#713d4b;color:white}.full{width:70%;display:block;margin:28px auto 0;padding:14px;font-size:16px}
.note{background:var(--panel);border-radius:14px;padding:12px;margin-top:20px;color:white;font-size:12px}.err{color:#ffaaaa;min-height:18px;margin-top:8px}
.top{min-height:98px;background:var(--purple);display:flex;align-items:center;justify-content:space-between;padding:10px 16px;position:sticky;top:0;z-index:3}
.brand{display:flex;align-items:center;gap:9px;font-weight:800;color:white;font-size:19px;line-height:1.02;max-width:calc(100% - 95px)}
.mini{width:52px;height:58px;color:white;display:grid;place-items:center;font-size:36px;flex:none}
.layout{display:block;max-width:1600px;margin:auto}
aside{height:64px;padding:0 12px;background:#fff;display:flex;align-items:center;justify-content:space-around;gap:8px;overflow-x:auto}
.nav{white-space:nowrap;border:0;background:transparent;text-align:center;padding:13px 10px;color:#458b3d;font-weight:600;font-size:15px}
.nav.active{color:#458b3d;text-decoration:underline;text-underline-offset:7px}
main{padding:18px 16px 35px;min-width:0;max-width:1200px;margin:auto}
.head{display:flex;justify-content:space-between;align-items:start;gap:12px;margin-bottom:18px}.head h1{text-align:left;font-size:25px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:22px 0}
.stat,.panel{background:var(--panel);border-radius:19px;color:white}
.stat{padding:15px 16px;min-height:76px}.stat small{color:white;font-size:14px}.num{font-size:24px;font-weight:400;color:white;margin-top:6px}
.panel{padding:17px;margin-bottom:16px}.panelhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}.panelhead p{margin:5px 0 0}
.meta{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.meta label{margin:0 0 6px;color:white}
.toolbar{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:13px}.toolbar input{max-width:300px}
.pcs{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:10px}
.pc{background:var(--panel);border:1px solid rgba(255,255,255,.14);border-radius:13px;padding:12px;text-align:left;color:white}.pc.selected{border:2px solid var(--green);padding:11px;background:#55566a}.pc strong{color:white}.pc small{display:block;color:#e2e2e8;margin-top:8px}
.tag{font-size:10px;border-radius:20px;padding:4px 7px;background:#626477;color:white}.tag.used{background:#277d57;color:white}
.attendance-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:15px;padding:12px;background:#3b3d52;border:1px solid rgba(255,255,255,.18);border-radius:14px}.attendance-actions .action-btn{flex:1;min-width:150px;border:1px solid rgba(255,255,255,.25);border-radius:12px;padding:13px 16px;background:#626477;color:#fff;font-weight:700}.entry{display:grid;grid-template-columns:1.1fr .9fr;gap:14px}.slots{display:grid;gap:9px}.slot{display:grid;grid-template-columns:26px 1fr 130px;gap:8px;align-items:center}.slotno{background:#626477;border-radius:8px;padding:8px;text-align:center;font-weight:bold;font-size:11px;color:white}.slot input{padding:10px 13px;font-size:12px}.slot time{font-size:11px;color:#e1e1e8}
.tablewrap{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:600px}td,th{text-align:left;padding:10px;border-bottom:1px solid var(--line);font-size:12px}th{color:#d8d9e2;font-size:10px;text-transform:uppercase}
.result{background:#626477;border-radius:14px;padding:14px;margin-top:10px}.resultpc{font-size:25px;font-weight:bold;color:var(--green);margin:5px 0}.empty{text-align:center;color:#e0e0e8;padding:22px}
.warning{background:#55566a;color:white;border-radius:12px;padding:12px;font-size:12px;line-height:1.5;margin-bottom:15px}
.toast{position:fixed;bottom:20px;right:20px;background:var(--purple);color:white;padding:12px 16px;border-radius:10px;z-index:5}
@media(max-width:1000px){.pcs{grid-template-columns:repeat(4,1fr)}.stats{grid-template-columns:repeat(2,1fr)}.meta{grid-template-columns:repeat(2,1fr)}}
@media(max-width:760px){aside{height:62px;justify-content:space-around;padding:0 5px}.nav{font-size:13px;padding:12px 7px}main{padding:16px 14px}.top{padding:9px 10px;min-height:85px}.brand{font-size:16px;max-width:calc(100% - 76px)}.mini{width:42px;font-size:30px}.entry{grid-template-columns:1fr}.pcs{grid-template-columns:repeat(3,1fr)}}
@media(max-width:480px){.pcs{grid-template-columns:repeat(2,1fr)}.stats{gap:10px;margin:18px 0}.stat{min-height:66px;padding:10px}.stat small{font-size:13px}.num{font-size:22px}.head{display:block}.head .btn{margin-top:10px}.slot{grid-template-columns:24px 1fr}.slot time{grid-column:2}.loginbox{padding:25px 14px}.loginbox h1{font-size:23px}.panel{border-radius:18px}.meta{grid-template-columns:1fr 1fr}}
@media print{.top,aside,.toolbar,.btn,.warning{display:none!important}main{padding:0}.panel,.stat{box-shadow:none}}
</style>
</head>
<body>
<section class="login" id="loginScreen"><div class="loginbox"><div class="logo">📋</div><h1>Computer Laboratory</h1><p>Student Attendance Monitoring System<br>Teacher sign in to manage attendance.</p>
<form id="loginForm"><label>Username</label><input id="username" required placeholder="Teacher username"><label>Password</label><input id="password" type="password" required placeholder="Password"><div class="err" id="loginError"></div><button class="btn full">Log in to Dashboard</button></form>
<div class="note"><b>Demo login:</b> username <b>teacher</b> · password <b>lab123</b></div></div></section>
<div id="app" class="hidden"><header class="top"><div class="brand"><div class="mini">📋</div><span>Computer Laboratory Student<br>Attendance Monitoring System</span></div><button class="btn" id="logout">Log out</button></header>
<div class="layout"><aside><button class="nav active" data-page="dashboard">▦ Dashboard</button><button class="nav" data-page="attendance">▤ PC Attendance</button><button class="nav" data-page="search">⌕ Search Student</button><button class="nav" data-page="records">◷ Attendance Records</button></aside>
<main>
<section id="dashboard">
<div class="head"><div><h1>Dashboard</h1><p>Overview of computer laboratory usage and student attendance.</p></div><button class="btn" id="print">Print overview</button></div>
<div class="stats"><div class="stat"><small>Total Computer Units</small><div class="num">50</div><small>PC 01 – PC 50</small></div><div class="stat"><small>Total Student Slots</small><div class="num">450</div><small>9 per PC</small></div><div class="stat"><small>Recorded Students</small><div class="num" id="total">0</div><small>Saved attendance</small></div><div class="stat"><small>PCs With Records</small><div class="num" id="used">0</div><small>Units in use</small></div></div>
<div class="panel"><div class="panelhead"><div><h2>Attendance Information</h2><p>Set class details before entering names.</p></div></div><div class="meta"><div><label>Subject</label><input id="subject" placeholder="e.g. Introduction to Computing"></div><div><label>Instructor Name</label><input id="instructor" placeholder="Instructor name"></div><div><label>Current Time</label><input id="clock" readonly></div><div><label>Current Date</label><input id="date" readonly></div></div></div>
<div class="panel"><div class="panelhead"><div><h2>Computer Units</h2><p>Select a PC to enter or review its nine student slots.</p></div><span class="tag">50 UNITS</span></div><div class="toolbar"><input id="pcFilter" placeholder="Search PC number (e.g. 07)"><button class="btn" id="allPC">Show all PCs</button></div><div class="pcs" id="pcGrid"></div></div></section>
<section id="attendance" class="hidden"><div class="head"><div><h1>PC Attendance</h1><p>Teacher enters up to nine student names for the selected computer.</p></div></div>
<div class="panel"><div class="meta"><div><label>Subject</label><input id="subject2" placeholder="Subject"></div><div><label>Instructor Name</label><input id="instructor2" placeholder="Instructor name"></div><div><label>Current Time</label><input id="clock2" readonly></div><div><label>Current Date</label><input id="date2" readonly></div></div></div>
<div class="entry"><div class="panel"><div class="panelhead"><div><h2 id="pcTitle">PC 01</h2><p id="pcCount">0 of 9 slots used</p></div><span class="tag" id="pcStatus">AVAILABLE</span></div><div class="slots" id="slots"></div><div class="attendance-actions"><button class="btn action-btn" id="confirm">Confirm entered names</button><button class="btn action-btn" id="clear">Clear empty form</button></div><p class="muted">Time and date are recorded when the teacher confirms each new name.</p></div>
<div class="panel"><h2>Students Recorded on This PC</h2><div id="pcSummary" class="muted" style="margin-top:12px"></div></div></div></section>
<section id="search" class="hidden"><div class="head"><div><h1>Search Student</h1><p>Find which PC number a student used.</p></div></div><div class="panel"><h2>Student Name Search</h2><div class="toolbar" style="margin-top:14px"><input id="studentSearch" style="max-width:500px;flex:1" placeholder="Type student name..."><button class="btn" id="searchBtn">Search</button></div><div id="searchResults" class="empty">Search results will appear here.</div></div></section>
<section id="records" class="hidden"><div class="head"><div><h1>Attendance Records</h1><p>All confirmed student entries from PC 01 to PC 50.</p></div></div><div class="panel"><div class="toolbar"><input id="recordFilter" placeholder="Filter student or PC"><select id="sort"><option value="new">Newest first</option><option value="old">Oldest first</option><option value="name">Name A–Z</option></select></div><div class="tablewrap"><table><thead><tr><th>Student Name</th><th>PC</th><th>Subject</th><th>Instructor</th><th>Time</th><th>Date</th><th></th></tr></thead><tbody id="tbody"></tbody></table></div></div></section>
</main></div></div><div id="toast" class="toast hidden"></div>
<script>
(()=>{
"use strict";
const KEY="cl_attendance_records_v2",META="cl_attendance_meta_v2",user="teacher",pass="lab123";
const params=new URLSearchParams(location.search),pcParam=params.get("pc");
const detected=pcParam&&/^(0?[1-9]|[1-4][0-9]|50)$/.test(pcParam)?Number(pcParam):null;
let data=[],selected=detected||1,meta={subject:"",instructor:""},clockTimer=null;
const $=id=>document.getElementById(id),label=n=>"PC "+String(n).padStart(2,"0");
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
function load(){try{const parsed=JSON.parse(localStorage.getItem(KEY)||"[]");data=Array.isArray(parsed)?parsed:[]}catch{data=[]}try{meta=JSON.parse(localStorage.getItem(META)||'{"subject":"","instructor":""}')||{subject:"",instructor:""}}catch{meta={subject:"",instructor:""}}}
function save(){localStorage.setItem(KEY,JSON.stringify(data))}
function saveMeta(){meta={subject:$("subject").value.trim(),instructor:$("instructor").value.trim()};$("subject2").value=meta.subject;$("instructor2").value=meta.instructor;localStorage.setItem(META,JSON.stringify(meta))}
function stamp(){let d=new Date();return{time:d.toLocaleTimeString([],{hour:"2-digit",minute:"2-digit",second:"2-digit"}),date:d.toLocaleDateString([],{year:"numeric",month:"short",day:"2-digit"}),iso:d.toISOString()}}
function msg(t){$("toast").textContent=t;$("toast").classList.remove("hidden");clearTimeout(msg.timer);msg.timer=setTimeout(()=>$("toast").classList.add("hidden"),2500)}
function tick(){let d=new Date(),t=d.toLocaleTimeString(),dt=d.toLocaleDateString();["clock","clock2"].forEach(x=>$(x).value=t);["date","date2"].forEach(x=>$(x).value=dt)}
function pcRecords(n){return data.filter(r=>Number(r.pc)===n).sort((a,b)=>a.slot-b.slot)}
function stats(){$("total").textContent=data.length;$("used").textContent=new Set(data.map(r=>Number(r.pc))).size}
function grid(filter=""){$("pcGrid").innerHTML="";for(let n=1;n<=50;n++){if(filter&&!label(n).toLowerCase().includes(filter.toLowerCase())&&!String(n).includes(filter))continue;let count=pcRecords(n).length,b=document.createElement("button");b.className="pc"+(n===selected?" selected":"");b.innerHTML=`<strong>${label(n)}</strong> <span class="tag ${count?"used":""}">${count?"IN USE":"AVAILABLE"}</span><small>${count} / 9 student slots</small>`;b.onclick=()=>{selected=n;page("attendance");grid($("pcFilter").value);renderSlots()};$("pcGrid").append(b)}if(!$("pcGrid").children.length)$("pcGrid").innerHTML='<div class="empty">No matching PC found.</div>'}
function renderSlots(){let arr=pcRecords(selected);$("pcTitle").textContent=label(selected);$("pcCount").textContent=arr.length+" of 9 slots used";$("pcStatus").textContent=arr.length?"IN USE":"AVAILABLE";$("pcStatus").className="tag "+(arr.length?"used":"");$("slots").innerHTML="";for(let i=1;i<=9;i++){let r=arr.find(x=>Number(x.slot)===i),div=document.createElement("div");div.className="slot";div.innerHTML=`<div class="slotno">${i}</div><input id="s${i}" ${r?"disabled":""} placeholder="${r?"Already confirmed":"Enter student name"}" value="${r?esc(r.name):""}"><time>${r?esc(r.time)+" · "+esc(r.date):"Not recorded"}</time>`;$("slots").append(div)}$("pcSummary").innerHTML=arr.length?arr.map(r=>`<div style="padding:9px 0;border-bottom:1px solid rgba(255,255,255,.12)"><b>${esc(r.name)}</b><div class="muted">${esc(r.time)} · ${esc(r.date)}</div></div>`).join(""):'<div class="empty">No students recorded for this PC yet.</div>'}
function renderRecords(){let q=$("recordFilter").value.toLowerCase(),s=$("sort").value,list=data.filter(r=>String(r.name).toLowerCase().includes(q)||label(Number(r.pc)).toLowerCase().includes(q));list.sort(s==="old"?(a,b)=>a.iso.localeCompare(b.iso):s==="name"?(a,b)=>a.name.localeCompare(b.name):(a,b)=>b.iso.localeCompare(a.iso));$("tbody").innerHTML=list.length?list.map(r=>`<tr><td><b>${esc(r.name)}</b></td><td>${label(Number(r.pc))}</td><td>${esc(r.subject||"—")}</td><td>${esc(r.instructor||"—")}</td><td>${esc(r.time)}</td><td>${esc(r.date)}</td><td><button class="btn red" data-id="${esc(r.id)}">Delete</button></td></tr>`).join(""):'<tr><td colspan="7" class="empty">No attendance records found.</td></tr>';$("tbody").querySelectorAll("[data-id]").forEach(b=>b.onclick=()=>{if(confirm("Delete this attendance record?")){data=data.filter(r=>String(r.id)!==b.dataset.id);save();refresh();msg("Record deleted.")}})}
function refresh(){stats();grid($("pcFilter").value);renderSlots();renderRecords()}
function page(p){["dashboard","attendance","search","records"].forEach(x=>$(x).classList.toggle("hidden",x!==p));document.querySelectorAll(".nav").forEach(b=>b.classList.toggle("active",b.dataset.page===p));if(p==="attendance")renderSlots();if(p==="records")renderRecords();if(p==="dashboard")grid($("pcFilter").value)}
function confirmNames(){let subject=$("subject2").value.trim(),instructor=$("instructor2").value.trim();$("subject").value=subject;$("instructor").value=instructor;meta={subject,instructor};localStorage.setItem(META,JSON.stringify(meta));let added=0;for(let i=1;i<=9;i++){let input=$("s"+i);if(!input||input.disabled)continue;let name=input.value.trim();if(!name)continue;if(data.some(r=>Number(r.pc)===selected&&r.name.toLowerCase()===name.toLowerCase())){msg(name+" already recorded on this PC.");continue}let t=stamp();data.push({id:Date.now()+"-"+selected+"-"+i+"-"+Math.random().toString(36).slice(2),name,pc:selected,slot:i,subject,instructor,time:t.time,date:t.date,iso:t.iso});added++}if(!added){msg("Enter at least one new name.");return}save();refresh();msg(added+" attendance record(s) confirmed.")}
function search(){let q=$("studentSearch").value.trim().toLowerCase();if(!q){$("searchResults").innerHTML="Enter a student name to search.";return}let found=data.filter(r=>r.name.toLowerCase().includes(q)).sort((a,b)=>b.iso.localeCompare(a.iso));$("searchResults").className="";$("searchResults").innerHTML=found.length?found.map(r=>`<div class="result"><b>${esc(r.name)}</b><div class="resultpc">${label(Number(r.pc))}</div><div class="muted">${esc(r.subject||"No subject")} · ${esc(r.instructor||"No instructor")}</div><div class="muted">Recorded ${esc(r.time)} on ${esc(r.date)} · Slot ${r.slot}</div></div>`).join(""):'<div class="empty">No matching student found.</div>'}
$("loginForm").onsubmit=e=>{e.preventDefault();if($("username").value.trim()===user&&$("password").value===pass){$("loginError").textContent="";$("loginScreen").classList.add("hidden");$("app").classList.remove("hidden");load();$("subject").value=meta.subject||"";$("subject2").value=meta.subject||"";$("instructor").value=meta.instructor||"";$("instructor2").value=meta.instructor||"";refresh();tick();if(!clockTimer)clockTimer=setInterval(tick,1000);if(detected)msg("Workstation assigned to "+label(detected))}else $("loginError").textContent="Incorrect username or password."};
$("logout").onclick=()=>{$("app").classList.add("hidden");$("loginScreen").classList.remove("hidden");$("password").value=""};
document.querySelectorAll(".nav").forEach(b=>b.onclick=()=>page(b.dataset.page));
["subject","instructor"].forEach(id=>$(id).onchange=saveMeta);
$("subject2").onchange=()=>{$("subject").value=$("subject2").value;saveMeta()};
$("instructor2").onchange=()=>{$("instructor").value=$("instructor2").value;saveMeta()};
$("pcFilter").oninput=e=>grid(e.target.value);$("allPC").onclick=()=>{$("pcFilter").value="";grid()};
$("confirm").onclick=confirmNames;$("clear").onclick=()=>{for(let i=1;i<=9;i++){let x=$("s"+i);if(x&&!x.disabled)x.value=""}};
$("searchBtn").onclick=search;$("studentSearch").onkeydown=e=>{if(e.key==="Enter")search()};
$("recordFilter").oninput=renderRecords;$("sort").onchange=renderRecords;
$("print").onclick=()=>window.print();
})();
</script>
</body>
</html>

# DaySpark
daily check in promotes daily personal growth

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#20342d">
<meta name="description" content="DaySpark helps you build better habits, reach goals, and make every day count.">
<title>DaySpark — Make Today Count</title>

<style>
:root {
  --green:#20342d;
  --green2:#30483c;
  --orange:#f2b84b;
  --cream:#f8f6ef;
  --muted:#858c82;
  --white:#fff;
}
* {box-sizing:border-box}
body {
  margin:0;
  background:var(--cream);
  color:var(--green);
  font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
}
button,input {font:inherit}
button {cursor:pointer}
header {
  background:var(--green);
  color:white;
  padding:20px max(calc((100% - 1050px)/2),22px);
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.logo {font-size:25px;font-weight:900;color:var(--orange)}
.header-label {font-size:11px;color:#c3cec5;letter-spacing:1px}
main {max-width:1050px;margin:auto;padding:35px 22px 60px}
.hero {margin-bottom:30px}
.eyebrow {color:#b27c26;font-weight:800;font-size:12px;letter-spacing:2px}
h1 {font-size:clamp(34px,7vw,53px);margin:10px 0}
.subtitle {color:var(--muted);line-height:1.6}
.stats {display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:25px 0}
.card {
  background:white;border-radius:18px;padding:22px;
  box-shadow:0 3px 15px #20342d0a;
}
.stat-label {font-size:11px;color:var(--muted);font-weight:800}
.stat-value {font-size:30px;font-weight:900;margin-top:10px}
.layout {display:grid;grid-template-columns:1.5fr 1fr;gap:20px}
.section-title {font-size:21px;font-weight:900;margin:0 0 7px}
.description {color:var(--muted);font-size:13px;margin-bottom:20px}
.task {display:flex;align-items:center;gap:13px;padding:15px 0;border-bottom:1px solid #eee}
.task:last-child {border:0}
.check {
  width:25px;height:25px;border:2px solid #b9c2b9;
  border-radius:8px;background:white;color:white;flex-shrink:0;
}
.check.done {background:var(--green);border-color:var(--green)}
.task-name {font-weight:700;flex:1}
.task.completed .task-name {text-decoration:line-through;opacity:.45}
.xp {font-size:12px;color:#b27c26;font-weight:800}
.delete {border:0;background:transparent;color:#999;font-size:19px}
.progress {height:9px;background:#e8e9e2;border-radius:20px;overflow:hidden;margin:12px 0 22px}
.progress-fill {height:100%;width:0;background:var(--orange);transition:width .3s}
input {
  width:100%;padding:13px;border:1px solid #e4e5dd;
  border-radius:10px;background:var(--cream);outline:none;
}
input:focus {border-color:var(--green)}
.primary {
  background:var(--green);color:white;border:0;
  border-radius:10px;padding:13px 17px;font-weight:800;
}
.add-row {display:flex;gap:8px;margin-top:15px}
.add-row input {min-width:0}
.moods {display:flex;justify-content:space-between;gap:5px}
.mood {border:2px solid transparent;background:var(--cream);border-radius:12px;padding:11px;font-size:24px}
.mood.selected {border-color:var(--orange);background:#fff3d8}
.quote {background:var(--green);color:white;border-radius:18px;padding:23px;margin-top:20px;line-height:1.6}
.quote strong {color:var(--orange)}
nav {display:flex;gap:8px;margin-bottom:22px;flex-wrap:wrap}
.nav-btn {border:0;background:#eaece4;color:var(--green);border-radius:10px;padding:12px 17px;font-weight:800}
.nav-btn.active {background:var(--green);color:white}
.page {display:none}
.page.active {display:block}
.achievement {padding:16px 0;border-bottom:1px solid #eee;display:flex;gap:12px;align-items:center}
.achievement-icon {font-size:27px}
.achievement small {display:block;color:var(--muted);margin-top:5px}
footer {text-align:center;color:var(--muted);font-size:11px;padding:30px}
.toast {
  position:fixed;bottom:20px;left:50%;transform:translateX(-50%);
  background:var(--green);color:white;padding:13px 20px;
  border-radius:12px;display:none;z-index:10;
}
button:focus-visible,input:focus-visible {outline:3px solid var(--orange);outline-offset:3px}
@media(max-width:650px) {
 .layout {grid-template-columns:1fr}
 .stats {gap:8px}
 .card {padding:16px}
 .stat-value {font-size:24px}
 header {padding:18px}
 main {padding:28px 16px}
 .header-label {font-size:9px}
}
</style>
</head>

<body>

<header>
  <div class="logo">☀ dayspark.</div>
  <div class="header-label">YOUR PERSONAL GROWTH SPACE</div>
</header>

<main>

<section class="hero">
  <div class="eyebrow">A FRESH START, EVERY DAY</div>
  <h1>Make today count.</h1>
  <div class="subtitle" id="date"></div>
</section>

<nav>
  <button class="nav-btn active" data-page="today">☀ Today</button>
  <button class="nav-btn" data-page="progress">📈 Progress</button>
  <button class="nav-btn" data-page="profile">👤 Profile</button>
</nav>

<section id="today" class="page active">

  <div class="stats">
    <div class="card">
      <div class="stat-label">DAILY PROGRESS</div>
      <div class="stat-value" id="percentage">0%</div>
    </div>
    <div class="card">
      <div class="stat-label">XP EARNED</div>
      <div class="stat-value" id="xp">0 ✨</div>
    </div>
    <div class="card">
      <div class="stat-label">MISSIONS DONE</div>
      <div class="stat-value" id="count">0/3</div>
    </div>
  </div>

  <div class="layout">

    <div class="card">
      <h2 class="section-title">Today's missions 🎯</h2>
      <p class="description">Little wins create big changes.</p>

      <div class="progress">
        <div class="progress-fill" id="progressFill"></div>
      </div>

      <div id="tasks"></div>

      <div class="add-row">
        <input id="newTask" placeholder="Add a personal goal..." maxlength="100">
        <button class="primary" id="addBtn">+ Add</button>
      </div>
    </div>

    <div>
      <div class="card">
        <h2 class="section-title">How are you feeling?</h2>
        <p class="description">Take a moment for yourself.</p>

        <div class="moods" id="moods">
          <button class="mood" data-mood="😞">😞</button>
          <button class="mood" data-mood="😕">😕</button>
          <button class="mood" data-mood="😐">😐</button>
          <button class="mood" data-mood="😊">😊</button>
          <button class="mood" data-mood="🤩">🤩</button>
        </div>
      </div>

      <div class="quote">
        <strong>A LITTLE REMINDER ✨</strong><br>
        You don't have to be perfect.
        You just have to keep showing up.
      </div>
    </div>

  </div>
</section>

<section id="progress" class="page">
  <div class="card">
    <h2 class="section-title">Your journey 📈</h2>
    <p class="description">Every completed mission is progress.</p>

    <div class="stats">
      <div>
        <div class="stat-label">TOTAL XP</div>
        <div class="stat-value" id="totalXP">0</div>
      </div>
      <div>
        <div class="stat-label">COMPLETED</div>
        <div class="stat-value" id="totalDone">0</div>
      </div>
      <div>
        <div class="stat-label">LEVEL</div>
        <div class="stat-value" id="level">1</div>
      </div>
    </div>

    <h3>Achievements 🏆</h3>
    <div id="achievements"></div>
  </div>
</section>

<section id="profile" class="page">
  <div class="card">
    <h2 class="section-title">Your space 🌱</h2>
    <p class="description">Your personal growth journey.</p>

    <label for="username">Your name</label>
    <input id="username" placeholder="What should we call you?" maxlength="40">

    <p id="welcome"></p>

    <button class="primary" id="saveProfile">Save profile</button>
  </div>
</section>

</main>

<footer>DAYSPARK © 2026 · MAKE TODAY COUNT.</footer>
<div class="toast" id="toast"></div>

<script>
const defaults = [
 {id:1,title:"Drink a glass of water",xp:20,done:false},
 {id:2,title:"Move your body for 10 minutes",xp:30,done:false},
 {id:3,title:"Work on a personal goal",xp:50,done:false}
];

function loadState() {
 try {
  const saved=JSON.parse(localStorage.getItem("dayspark-data"));
  if(saved && Array.isArray(saved.tasks)) return saved;
 } catch(e) {}
 return {
  tasks:defaults.map(t=>({...t})),
  totalXP:0,
  totalDone:0,
  moods:{},
  profile:"",
  day:localDate()
 };
}

function localDate() {
 const d=new Date();
 return `${d.getFullYear()}-${d.getMonth()+1}-${d.getDate()}`;
}

let state=loadState();

function save() {
 localStorage.setItem("dayspark-data",JSON.stringify(state));
}

function notify(message) {
 const el=document.getElementById("toast");
 el.textContent=message;
 el.style.display="block";
 setTimeout(()=>el.style.display="none",2200);
}

function resetDay() {
 if(state.day!==localDate()) {
  state.totalXP+=state.tasks.filter(t=>t.done).reduce((s,t)=>s+t.xp,0);
  state.totalDone+=state.tasks.filter(t=>t.done).length;
  state.tasks=defaults.map(t=>({...t}));
  state.day=localDate();
 }
}

function escapeHTML(str) {
 return String(str).replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}

function render() {
 const tasks=state.tasks;
 const done=tasks.filter(t=>t.done);
 const xp=done.reduce((s,t)=>s+t.xp,0);
 const percent=tasks.length?Math.round(done.length/tasks.length*100):0;

 document.getElementById("percentage").textContent=percent+"%";
 document.getElementById("xp").textContent=xp+" ✨";
 document.getElementById("count").textContent=done.length+"/"+tasks.length;
 document.getElementById("progressFill").style.width=percent+"%";

 document.getElementById("tasks").innerHTML=tasks.map(t=>`
  <div class="task ${t.done?"completed":""}">
   <button class="check ${t.done?"done":""}"
    data-toggle="${t.id}" aria-label="Toggle ${escapeHTML(t.title)}">
    ${t.done?"✓":""}
   </button>
   <span class="task-name">${escapeHTML(t.title)}</span>
   <span class="xp">${t.xp} XP</span>
   <button class="delete" data-delete="${t.id}" aria-label="Delete mission">×</button>
  </div>
 `).join("");

 const allXP=state.totalXP+xp;
 const allDone=state.totalDone+done.length;

 document.getElementById("totalXP").textContent=allXP;
 document.getElementById("totalDone").textContent=allDone;
 document.getElementById("level").textContent=Math.floor(allXP/250)+1;

 const badges=[
  ["🌱","First steps","Complete your first mission.",allDone>=1],
  ["⭐","Goal getter","Complete three missions.",allDone>=3],
  ["🔥","Dedicated","Complete ten missions.",allDone>=10],
  ["🏆","Legend","Complete fifty missions.",allDone>=50]
 ];

 document.getElementById("achievements").innerHTML=badges.map(b=>`
  <div class="achievement">
   <div class="achievement-icon">${b[0]}</div>
   <div><strong>${b[1]}</strong><small>${b[2]}</small></div>
   <span>${b[3]?"✅":"🔒"}</span>
  </div>
 `).join("");

 document.getElementById("username").value=state.profile;
 document.getElementById("welcome").textContent=
  state.profile?"Welcome back, "+state.profile+"!":"";

 document.querySelectorAll(".mood").forEach(b=>{
  b.classList.toggle("selected",state.moods[localDate()]===b.dataset.mood);
 });

 save();
}

document.getElementById("date").textContent=
 new Date().toLocaleDateString(undefined,{
  weekday:"long",month:"long",day:"numeric"
 });

document.getElementById("tasks").addEventListener("click",e=>{
 const toggle=e.target.closest("[data-toggle]");
 const del=e.target.closest("[data-delete]");

 if(toggle) {
  const task=state.tasks.find(t=>String(t.id)===toggle.dataset.toggle);
  if(task) {
   task.done=!task.done;
   notify(task.done?"Mission completed! +"+task.xp+" XP ✨":"Mission unchecked");
  }
  render();
 }

 if(del) {
  state.tasks=state.tasks.filter(t=>String(t.id)!==del.dataset.delete);
  render();
  notify("Mission removed");
 }
});

function addTask() {
 const input=document.getElementById("newTask");
 const title=input.value.trim();
 if(!title)return;

 state.tasks.push({
  id:Date.now(),
  title,
  xp:25,
  done:false
 });

 input.value="";
 render();
 notify("New mission added!");
}

document.getElementById("addBtn").addEventListener("click",addTask);
document.getElementById("newTask").addEventListener("keydown",e=>{
 if(e.key==="Enter")addTask();
});

document.getElementById("moods").addEventListener("click",e=>{
 const b=e.target.closest("[data-mood]");
 if(!b)return;
 state.moods[localDate()]=b.dataset.mood;
 render();
 notify("Mood saved ❤️");
});

document.querySelectorAll(".nav-btn").forEach(b=>{
 b.addEventListener("click",()=>{
  document.querySelectorAll(".nav-btn").forEach(x=>x.classList.remove("active"));
  document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));
  b.classList.add("active");
  document.getElementById(b.dataset.page).classList.add("active");
 });
});

document.getElementById("saveProfile").addEventListener("click",()=>{
 state.profile=document.getElementById("username").value.trim();
 render();
 notify("Profile saved!");
});

resetDay();
render();
</script>

</body>
</html>

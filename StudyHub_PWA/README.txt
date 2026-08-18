StudyHub PWA
Upload all files to a GitHub Pages site.
Then open the HTTPS site on Android Chrome and choose Install app / Add to Home screen.
<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#0b1220"><title>StudyHub App</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#080d18;color:#eef3ff;font-family:Arial,"Noto Sans Bengali",sans-serif}
.app{max-width:1100px;margin:auto;min-height:100vh;background:#0b1220}.top{position:sticky;top:0;z-index:5;background:#0e1728ee;backdrop-filter:blur(12px);padding:18px 20px;border-bottom:1px solid #202d47;display:flex;justify-content:space-between;align-items:center}.brand{font-weight:800;font-size:24px;color:#65e6bd}.brand span{color:#8ea0ff}
main{padding:22px 20px 95px}.page{display:none}.page.active{display:block}.hero{padding:24px 0}.hero h1{font-size:34px;margin:0 0 8px}.hero b{color:#65e6bd}.muted{color:#91a0ba;line-height:1.6}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}.card,.form{background:#111a2d;border:1px solid #24314d;border-radius:18px;padding:18px}.stat{font-size:28px;font-weight:800}.small{font-size:13px;color:#91a0ba}.bar{height:8px;background:#202b43;border-radius:10px;overflow:hidden;margin:12px 0}.fill{height:100%;background:#65e6bd;border-radius:10px}.btn{border:0;border-radius:11px;padding:11px 15px;background:#65e6bd;color:#061019;font-weight:700;cursor:pointer}.btn.alt{background:#8798ff;color:white}.btn.red{background:#d95d6a;color:white}.btn.gray{background:#24314d;color:#dce4f5}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
input,textarea,select{width:100%;padding:12px;margin:7px 0 13px;background:#09101d;border:1px solid #2a3855;border-radius:10px;color:white;outline:0}textarea{min-height:110px;resize:vertical}.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}.subject{position:relative}.subject h3{margin:5px 0 8px}.pill{display:inline-block;background:#1b2943;color:#9eeed8;padding:5px 9px;border-radius:20px;font-size:12px;margin:3px}.empty{text-align:center;padding:30px;border:1px dashed #33425f;border-radius:16px;color:#8290aa}
.chapter{margin-top:12px;padding:13px;background:#0c1424;border-radius:12px;border:1px solid #25334f}.topic{padding:8px 0;border-bottom:1px solid #202c43}.topic:last-child{border:0}.done{text-decoration:line-through;color:#65738c}.check{width:18px;height:18px;vertical-align:middle}
.timer{font-size:58px;text-align:center;color:#65e6bd;font-weight:800;margin:15px}.center{text-align:center}.noteitem{white-space:pre-wrap;background:#0c1424;border:1px solid #25334f;padding:14px;border-radius:12px;margin-top:10px}
.bottom{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:min(1100px,100%);background:#0e1728;border-top:1px solid #24314d;display:grid;grid-template-columns:repeat(4,1fr);padding:9px 6px;z-index:10}.nav{background:none;border:0;color:#8795ae;padding:7px;cursor:pointer;font-size:12px}.nav.active{color:#65e6bd}.nav div{font-size:20px}
.modal{position:fixed;inset:0;background:#0009;display:none;align-items:center;justify-content:center;padding:20px;z-index:20}.modal.show{display:flex}.modal .form{width:min(650px,100%);max-height:90vh;overflow:auto}
@media(max-width:650px){.row{grid-template-columns:1fr}.hero h1{font-size:29px}.grid{grid-template-columns:1fr 1fr}.card{padding:14px}.top{padding:15px}}
</style></head>
<body><div class="app">
<header class="top"><div class="brand">Study<span>Hub</span> 📚</div><button class="btn alt" onclick="openSettings()">⚙️</button></header>
<main>
<section id="home" class="page active">
<div class="hero"><h1>পড়াশোনা হোক <b>Smart</b> 🚀</h1><p class="muted">তোমার Subject, Chapter, Topic, Notes, Progress ও Exam—সব এক জায়গায়।</p></div>
<div class="grid" id="stats"></div><div style="margin-top:22px"><h2>🎯 আজকের পড়া</h2><div id="today"></div></div>
</section>

<section id="subjects" class="page"><h2>📚 My Subjects</h2><button class="btn" onclick="openSubject()">＋ Add Subject</button><div id="subjectsList" class="grid" style="margin-top:16px"></div></section>

<section id="notes" class="page"><h2>📝 My Notes</h2><div class="form"><input id="noteTitle" placeholder="Note-এর title"><textarea id="noteText" placeholder="তোমার note লিখো..."></textarea><button class="btn" onclick="saveNote()">Save Note</button></div><div id="notesList"></div></section>

<section id="timer" class="page"><h2>⏱️ Study Timer</h2><div class="card center"><div class="timer" id="clock">25:00</div><button class="btn" onclick="start()">Start</button> <button class="btn gray" onclick="pause()">Pause</button> <button class="btn alt" onclick="reset()">Reset</button><p class="muted">25 মিনিট Focus • 5 মিনিট Break</p></div><div class="form" style="margin-top:15px"><h3>📅 Exam Countdown</h3><input id="examDate" type="date" onchange="saveExam()"><p id="countdown" class="muted"></p></div></section>
</main>
<nav class="bottom"><button class="nav active" data-page="home" onclick="show('home',this)"><div>🏠</div>Home</button><button class="nav" data-page="subjects" onclick="show('subjects',this)"><div>📚</div>Subjects</button><button class="nav" data-page="notes" onclick="show('notes',this)"><div>📝</div>Notes</button><button class="nav" data-page="timer" onclick="show('timer',this)"><div>⏱️</div>Timer</button></nav>
</div>

<div class="modal" id="modal"><div class="form"><h2 id="modalTitle">Add Subject</h2><label>Subject-এর নাম *</label><input id="subName" placeholder="যেমন: Statistics"><div class="row"><div><label>প্রতিদিন কত মিনিট?</label><input id="subMin" type="number" value="60" min="1"></div><div><label>পড়ার সময়</label><input id="subTime" type="time" value="09:00"></div></div><label>Exam Date (optional)</label><input id="subExam" type="date"><h3>📖 Chapter & Topic</h3><div id="chapterFields"></div><button class="btn gray" onclick="addChapterField()">＋ Chapter</button><div class="actions"><button class="btn" onclick="saveSubject()">Save Subject</button><button class="btn red" onclick="closeModal()">Cancel</button></div></div></div>

<script>
const S='studyhub_app_v1',N='studyhub_notes_v1';let data=JSON.parse(localStorage.getItem(S)||'[]'),notes=JSON.parse(localStorage.getItem(N)||'[]');let editId=null;
function esc(x=''){return x.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#039;'}[c]))}
function save(){localStorage.setItem(S,JSON.stringify(data))}
function show(id,btn){document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('.nav').forEach(x=>x.classList.remove('active'));(btn||document.querySelector('[data-page="'+id+'"]')).classList.add('active');render()}
function render(){
let total=data.length,mins=data.reduce((a,s)=>a+s.min,0),topics=data.reduce((a,s)=>a+s.chapters.reduce((b,c)=>b+c.topics.length,0),0),done=data.reduce((a,s)=>a+s.chapters.reduce((b,c)=>b+c.topics.filter(t=>t.done).length,0),0),pct=topics?Math.round(done/topics*100):0;
document.getElementById('stats').innerHTML=`<div class="card"><div class="small">Subjects</div><div class="stat">${total}</div></div><div class="card"><div class="small">Daily Study</div><div class="stat">${mins}m</div></div><div class="card"><div class="small">Topics Done</div><div class="stat">${done}/${topics}</div></div><div class="card"><div class="small">Overall Progress</div><div class="stat">${pct}%</div><div class="bar"><div class="fill" style="width:${pct}%"></div></div></div>`;
document.getElementById('today').innerHTML=data.length?data.map(s=>`<div class="card" style="margin:10px 0"><b>${esc(s.name)}</b> • ${s.time} • ${s.min} min<br><span class="muted">${esc(s.chapters.flatMap(c=>c.topics).filter(t=>!t.done).slice(0,2).map(t=>t.name).join(', ')||'সব topic complete 🎉')}</span></div>`).join(''):'<div class="empty">প্রথমে Subjects থেকে একটি Subject যোগ করো।</div>';
document.getElementById('subjectsList').innerHTML=data.length?data.map(s=>subjectHTML(s)).join(''):'<div class="empty" style="grid-column:1/-1">কোনো Subject নেই। ＋ Add Subject চাপো।</div>';
document.getElementById('notesList').innerHTML=notes.length?notes.map((n,i)=>`<div class="noteitem"><b>${esc(n.title||'Untitled')}</b><br>${esc(n.text)}<br><button class="btn red" style="margin-top:8px" onclick="delNote(${i})">Delete</button></div>`).join(''):'<div class="empty" style="margin-top:15px">কোনো note নেই।</div>';
}
function subjectHTML(s){
let ts=s.chapters.flatMap(c=>c.topics),done=ts.filter(t=>t.done).length,p=ts.length?Math.round(done/ts.length*100):0;
return `<div class="card subject"><h3>📘 ${esc(s.name)}</h3><span class="pill">⏱ ${s.min} min</span><span class="pill">🕘 ${s.time}</span>${s.exam?`<span class="pill">📅 ${s.exam}</span>`:''}<div class="bar"><div class="fill" style="width:${p}%"></div></div><div class="small">${p}% complete • ${done}/${ts.length} topics</div>${s.chapters.map((c,ci)=>`<div class="chapter"><b>Chapter ${ci+1}: ${esc(c.name)}</b>${c.topics.map((t,ti)=>`<div class="topic"><label><input class="check" type="checkbox" ${t.done?'checked':''} onchange="toggleTopic(${s.id},${ci},${ti})"> <span class="${t.done?'done':''}">${esc(t.name)}</span></label></div>`).join('')}</div>`).join('')}<div class="actions"><button class="btn alt" onclick="openSubject(${s.id})">Edit</button><button class="btn red" onclick="delSubject(${s.id})">Delete</button></div></div>`}
function openSubject(id=null){editId=id;document.getElementById('chapterFields').innerHTML='';let s=data.find(x=>x.id===id);document.getElementById('modalTitle').textContent=id?'Edit Subject':'Add Subject';if(s){subName.value=s.name;subMin.value=s.min;subTime.value=s.time;subExam.value=s.exam||'';s.chapters.forEach(c=>addChapterField(c))}else{document.getElementById('subName').value='';subMin.value=60;subTime.value='09:00';subExam.value='';addChapterField()}document.getElementById('modal').classList.add('show')}
function addChapterField(c={name:'',topics:[]}){let d=document.createElement('div');d.className='chapter';d.innerHTML=`<label>Chapter name</label><input class="cname" value="${esc(c.name)}" placeholder="যেমন: Chapter 1"><label>Topics (প্রতি লাইনে একটি)</label><textarea class="ctopics" placeholder="Topic 1\nTopic 2">${esc(c.topics.map(t=>t.name).join('\n'))}</textarea>`;document.getElementById('chapterFields').appendChild(d)}
function saveSubject(){let name=subName.value.trim();if(!name)return alert('Subject-এর নাম দাও।');let chapters=[...document.querySelectorAll('#chapterFields .chapter')].map(d=>({name:d.querySelector('.cname').value.trim()||'Untitled Chapter',topics:d.querySelector('.ctopics').value.split('\n').map(x=>x.trim()).filter(Boolean).map(x=>({name:x,done:false}))}));if(editId){let old=data.find(x=>x.id===editId);chapters.forEach((c,i)=>{let oldc=old.chapters[i];c.topics.forEach((t,j)=>{if(oldc&&oldc.topics[j]&&oldc.topics[j].name===t.name)t.done=oldc.topics[j].done})});data=data.map(x=>x.id===editId?{...x,name,min:+subMin.value||60,time:subTime.value,exam:subExam.value,chapters}:x)}else data.push({id:Date.now(),name,min:+subMin.value||60,time:subTime.value,exam:subExam.value,chapters});save();closeModal();render()}
function closeModal(){document.getElementById('modal').classList.remove('show')}
function delSubject(id){if(confirm('এই Subject delete করবে?')){data=data.filter(x=>x.id!==id);save();render()}}
function toggleTopic(si,ci,ti){let s=data.find(x=>x.id===si);s.chapters[ci].topics[ti].done=!s.chapters[ci].topics[ti].done;save();render()}
function saveNote(){let t=document.getElementById('noteTitle').value.trim(),x=document.getElementById('noteText').value.trim();if(!x)return alert('Note লিখো।');notes.unshift({title:t,text:x});localStorage.setItem(N,JSON.stringify(notes));noteTitle.value='';noteText.value='';render()}
function delNote(i){notes.splice(i,1);localStorage.setItem(N,JSON.stringify(notes));render()}
let sec=1500,tm=null;function tick(){let m=Math.floor(sec/60),s=sec%60;clock.textContent=String(m).padStart(2,'0')+':'+String(s).padStart(2,'0')}function start(){if(tm)return;tm=setInterval(()=>{if(sec>0){sec--;tick()}else{pause();alert('🎉 Session শেষ!')}} ,1000)}function pause(){clearInterval(tm);tm=null}function reset(){pause();sec=1500;tick()}
function saveExam(){localStorage.setItem('studyhub_exam',examDate.value);countdown()}function countdown(){let d=localStorage.getItem('studyhub_exam');if(!d){countdown.textContent='';return}examDate.value=d;let x=Math.ceil((new Date(d)-new Date())/86400000);countdown.textContent=x>=0?`Exam পর্যন্ত ${x} দিন বাকি।`:'Exam date পেরিয়ে গেছে।'}function openSettings(){alert('এই App-এর সব Subject, Topic ও Note তোমার browser-এই save থাকে।')}
window.onload=()=>{render();tick();countdown()}
</script></body></html>

# dovah-primaris
Dovah Primaris - Asistente personal
DP
DOVAH PRIMARISASISTENTE PERSONAL · v0.1.0
Comprobando
SISTEMA INICIALIZADO
Tu voluntad. Mi propósito.
Soy Dovah Primaris. Mi núcleo local está activo. La conexión con un modelo de inteligencia artificial todavía no está configurada.
NÚCLEO LOCAL OPERATIVO · IA EXTERNA NO CONECTADA
Chat Memoria Módulos Ajustes
DOVAH CORE
Conversación
Limpiar
DP
DOVAH PRIMARIS
Estoy aquí. Esta primera versión funciona localmente: puedo conservar notas y conversaciones en este dispositivo, pero todavía no tengo conectado un modelo de IA. ¿Qué deseas hacer?
↑
Modo local: las respuestas son limitadas y no se envían a ningún servidor.
DOVAH PRIMARIS · CONTROLADO POR SU PROPIETARIO
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{color-scheme:dark;--bg:#090d16;--panel:#111a29;--panel2:#0e1623;--line:#243248;--text:#edf3fb;--muted:#93a3b8;--cyan:#69d9df;--gold:#d8b879;--red:#e78b8b}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -20%,#1b3045 0,transparent 55%),var(--bg);color:var(--text);font-family:Manrope,-apple-system,BlinkMacSystemFont,sans-serif;min-height:100vh}
.app-shell{max-width:760px;margin:auto;padding:env(safe-area-inset-top) 18px calc(22px + env(safe-area-inset-bottom))}
.topbar{height:76px;display:flex;align-items:center;gap:12px;border-bottom:1px solid #ffffff12}.brand-mark{width:42px;height:42px;border:1px solid #69d9df88;color:var(--cyan);display:grid;place-items:center;font:500 14px 'DM Mono';transform:rotate(45deg);border-radius:9px}.brand-mark::first-letter{transform:rotate(-45deg)}.brand-copy{display:grid;gap:3px;letter-spacing:1.6px;font-size:12px}.brand-copy span,.eyebrow,.microcopy,.hero-meta,footer,.message-label{font:10px 'DM Mono',monospace;letter-spacing:1.1px;color:var(--muted)}.connection{margin-left:auto;display:flex;align-items:center;gap:7px;font:10px 'DM Mono';color:var(--muted)}.connection i,.pulse{width:7px;height:7px;border-radius:50%;background:#79cba3;display:inline-block;box-shadow:0 0 12px #79cba377}.connection.offline i{background:var(--gold);box-shadow:none}
.hero{margin:22px 0 18px;padding:24px 22px;background:linear-gradient(125deg,#14263a,#101827 70%);position:relative;overflow:hidden}.hero:after{content:"";position:absolute;width:170px;height:170px;border:1px solid #69d9df22;transform:rotate(45deg);right:-95px;top:10px}.hero h1{font-size:clamp(34px,9vw,54px);line-height:1.08;letter-spacing:-2px;margin:12px 0}.hero h1 em{font-style:normal;color:var(--cyan)}.hero p{color:#b4c1d1;line-height:1.65;font-size:13px;max-width:500px}.hero-meta{margin-top:20px;font-size:9px}.separator{padding:0 7px;color:var(--gold)}
.panel{border:1px solid var(--line);border-radius:14px;background:#111a29dd;box-shadow:0 12px 35px #0002}.tabs{display:flex;gap:5px;padding:5px;background:#0d1420;border:1px solid var(--line);border-radius:12px;margin-bottom:24px}.tab{flex:1;background:transparent;border:0;color:var(--muted);padding:11px 3px;border-radius:8px;font:600 11px Manrope}.tab.active{background:#1b2c40;color:var(--cyan)}
.view{display:none}.view.active{display:block}.section-heading{display:flex;align-items:center;justify-content:space-between;margin:0 0 14px}.section-heading h2{margin:5px 0 0;font-size:22px;letter-spacing:-.7px}.quiet-button{background:none;border:1px solid var(--line);border-radius:8px;color:var(--muted);padding:8px 12px}
.chat-box{padding:16px;min-height:270px;max-height:48vh;overflow:auto}.message{display:flex;gap:10px;margin-bottom:18px}.message:last-child{margin-bottom:0}.avatar{flex:0 0 29px;height:29px;border:1px solid #69d9df66;color:var(--cyan);border-radius:8px;display:grid;place-items:center;font:9px 'DM Mono'}.message.user .avatar{border-color:#d8b87966;color:var(--gold)}.message-label{font-size:9px;margin:2px 0 6px}.message p{font-size:13px;line-height:1.65;margin:0;color:#d4deea;white-space:pre-wrap;overflow-wrap:anywhere}.message.user p{color:#f0d9a8}
.composer{display:flex;gap:10px;align-items:end;padding:10px;margin-top:10px}.composer textarea,textarea,input,select{width:100%;background:#0b121e;border:1px solid #2a3b52;border-radius:9px;color:var(--text);padding:12px;font:13px Manrope;outline:none}.composer textarea{border:0;background:transparent;resize:vertical;min-height:44px}.composer textarea:focus,textarea:focus,input:focus,select:focus{border-color:#69d9df88}.send-button{width:42px;height:42px;flex:0 0 42px;border:0;border-radius:10px;background:var(--cyan);color:#07121b;font-size:24px}.microcopy{font-size:9px;line-height:1.6;letter-spacing:.3px;margin:9px 2px;color:#71839a}
.memory-form,.settings-card,.evolution{padding:17px;margin-bottom:12px}.memory-form label,.settings-card label{display:block;font-size:12px;font-weight:700;margin-bottom:9px}.memory-form textarea{margin-bottom:10px}.primary-button,.danger-button{border:0;border-radius:9px;padding:12px 14px;background:var(--cyan);color:#07121b;font-weight:800;font-size:12px;width:100%;margin-top:4px}.danger-button{background:#38252b;color:#f0b5b5;margin-top:10px}.danger-button.outline{background:transparent;border:1px solid #70434b;color:#e7a5a5}.memory-list{display:grid;gap:9px}.memory-item{padding:14px;border:1px solid var(--line);border-radius:11px;background:var(--panel2)}.memory-item p{font-size:13px;line-height:1.6;margin:0 0 9px;white-space:pre-wrap;overflow-wrap:anywhere}.memory-item small{font:9px 'DM Mono';color:var(--muted)}.delete-memory{float:right;border:0;background:none;color:var(--red);font-size:11px}
.count{font:10px 'DM Mono';color:var(--muted)}.module-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}.module-card{padding:15px 13px;border:1px solid var(--line);border-radius:12px;background:linear-gradient(145deg,#142033,#0f1724);min-height:150px}.module-icon{color:var(--cyan);font-size:22px}.module-card h3,.evolution h3,.settings-card h3{font-size:13px;margin:10px 0 6px}.module-card p,.evolution p,.settings-card p{font-size:11px;line-height:1.6;color:var(--muted);margin:0 0 10px}.status{display:inline-block;font:9px 'DM Mono';letter-spacing:.5px;padding:5px 7px;border-radius:5px;background:#253c36;color:#9be0bb}.status.planned{background:#332d22;color:#e0c58f}.proposal{border-top:1px solid var(--line);padding-top:13px;margin-top:13px}.settings-card select,.settings-card input{margin-bottom:15px}.status-row{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-top:1px solid #ffffff0d;font-size:11px}.status-row:first-of-type{margin-top:10px}
footer{text-align:center;padding:28px 0 8px;font-size:9px}footer span{padding:0 7px;color:var(--gold)}
@media(min-width:600px){.app-shell{padding-left:28px;padding-right:28px}.hero{padding:30px}.module-grid{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(prefers-reduced-motion:no-preference){.pulse{animation:pulse 2s infinite}@keyframes pulse{50%{opacity:.35;box-shadow:0 0 2px #79cba3}}}
const DB_KEY = "dovah_primaris_v1";
const defaults = {messages:[], memories:[], settings:{tone:"balanced",ownerTitle:""}};
let data = loadData();
const $ = (id) => document.getElementById(id);
function loadData(){try{return {...defaults,...JSON.parse(localStorage.getItem(DB_KEY)||"{}")}}catch{return structuredClone(defaults)}}
function saveData(){localStorage.setItem(DB_KEY,JSON.stringify(data))}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function addMessage(role,text,save=true){
  const node=document.createElement("article");node.className=`message ${role}`;
  node.innerHTML=`<div class="avatar">${role==="assistant"?"DP":"TÚ"}</div><div><div class="message-label">${role==="assistant"?"DOVAH PRIMARIS":"TÚ"}</div><p>${escapeHTML(text)}</p></div>`;
  $("chatMessages").append(node);$("chatMessages").scrollTop=$("chatMessages").scrollHeight;
  if(save){data.messages.push({role,text,at:Date.now()});saveData()}
}
function localReply(text){
  const t=text.toLowerCase();
  if(/hola|buenos días|buenas tardes|buenas noches/.test(t)) return "Saludos. Mi núcleo local está operativo. Todavía no tengo conectado un modelo de IA, así que mis respuestas son básicas. Puedes guardar información en el módulo Memoria.";
  if(/quién eres|quien eres|qué eres|que eres/.test(t)) return "Soy Dovah Primaris, una primera versión de un asistente personal. Mi identidad y mis datos locales están aquí, pero aún no dispongo de razonamiento avanzado ni de conexión con una IA externa.";
  if(/recuerda|memoriza|guarda/.test(t)) return "Puedo guardar esa información en Memoria. Abre la pestaña Memoria, añádela y pulsa «Guardar en este dispositivo».";
  if(/ayuda|qué puedes hacer|que puedes hacer/.test(t)) return "En esta versión puedo mantener este historial en el navegador, guardar y borrar recuerdos locales, exportar tus datos y mostrar el estado de los módulos. No puedo buscar en internet, ejecutar acciones externas ni responder con un modelo de IA todavía.";
  if(/gracias/.test(t)) return "A tu disposición. Seguimos construyendo el sistema paso a paso.";
  const tone=data.settings.tone;
  if(tone==="concise") return "Mensaje recibido. Mi IA todavía no está conectada; por ahora puedo conservar esta conversación localmente.";
  if(tone==="analytical") return "He registrado tu mensaje en el historial local. Análisis avanzado no disponible: esta versión todavía no está conectada a un modelo de IA. La conexión futura deberá realizarse mediante un servidor intermediario seguro.";
  return "He recibido tu mensaje y lo he guardado en el historial local. Todavía no puedo generar una respuesta inteligente porque no hay ningún modelo de IA conectado. Esta limitación es intencionada: no voy a fingir una conexión que no existe.";
}
function renderHistory(){
  const box=$("chatMessages");box.innerHTML="";
  if(!data.messages.length){addMessage("assistant","Estoy aquí. Esta primera versión funciona localmente: puedo conservar notas y conversaciones en este dispositivo, pero todavía no tengo conectado un modelo de IA. ¿Qué deseas hacer?",false);return}
  data.messages.forEach(m=>addMessage(m.role,m.text,false));
}
$("chatForm").addEventListener("submit",e=>{
  e.preventDefault();const text=$("chatInput").value.trim();if(!text)return;
  addMessage("user",text);$("chatInput").value="";
  addMessage("assistant",localReply(text));
});
$("clearChat").addEventListener("click",()=>{if(confirm("¿Borrar el historial de conversaciones?")){data.messages=[];saveData();renderHistory()}});
function renderMemories(){
  $("memoryCount").textContent=`${data.memories.length} ${data.memories.length===1?"recuerdo":"recuerdos"}`;
  const list=$("memoryList");list.innerHTML="";
  if(!data.memories.length){list.innerHTML='<div class="microcopy">Todavía no hay recuerdos guardados.</div>';return}
  data.memories.forEach(m=>{const el=document.createElement("article");el.className="memory-item";el.innerHTML=`<button class="delete-memory" data-id="${m.id}">Eliminar</button><p>${escapeHTML(m.text)}</p><small>${new Date(m.at).toLocaleString("es-ES")}</small>`;list.append(el)});
  list.querySelectorAll("button").forEach(b=>b.addEventListener("click",()=>{data.memories=data.memories.filter(m=>m.id!==b.dataset.id);saveData();renderMemories()}));
}
$("saveMemory").addEventListener("click",()=>{const text=$("memoryInput").value.trim();if(!text)return;data.memories.unshift({id:crypto.randomUUID(),text,at:Date.now()});saveData();$("memoryInput").value="";renderMemories()});
$("saveSettings").addEventListener("click",()=>{data.settings={tone:$("tone").value,ownerTitle:$("ownerTitle").value.trim()};saveData();alert("Configuración guardada en este dispositivo.")});
$("tone").value=data.settings.tone||"balanced";$("ownerTitle").value=data.settings.ownerTitle||"";
$("exportData").addEventListener("click",()=>{const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});const url=URL.createObjectURL(blob);const a=document.createElement("a");a.href=url;a.download="dovah-primaris-datos.json";a.click();URL.revokeObjectURL(url)});
$("deleteData").addEventListener("click",()=>{if(confirm("Esto borrará recuerdos, historial y ajustes locales. ¿Continuar?")){localStorage.removeItem(DB_KEY);data=structuredClone(defaults);renderHistory();renderMemories();$("tone").value="balanced";$("ownerTitle").value=""}});
document.querySelectorAll(".tab").forEach(tab=>tab.addEventListener("click",()=>{document.querySelectorAll(".tab").forEach(x=>x.classList.toggle("active",x===tab));document.querySelectorAll(".view").forEach(v=>{v.classList.toggle("active",v.id===`view-${tab.dataset.tab}`);v.hidden=v.id!==`view-${tab.dataset.tab}`});if(tab.dataset.tab==="memory")renderMemories()}));
function updateConnection(){const online=navigator.onLine;$("connectionDot").parentElement.classList.toggle("offline",!online);$("connectionText").textContent=online?"En línea":"Sin conexión";$("offlineStatus").textContent=online?"LISTO PARA OFFLINE":"SIN CONEXIÓN";$("offlineStatus").className=online?"status ready":"status planned"}
window.addEventListener("online",updateConnection);window.addEventListener("offline",updateConnection);
renderHistory();renderMemories();updateConnection();
if("serviceWorker" in navigator && location.protocol!=="file:"){window.addEventListener("load",()=>navigator.serviceWorker.register("./sw.js").catch(()=>{}))}
{
  "name": "Dovah Primaris",
  "short_name": "Dovah",
  "description": "Asistente personal modular con memoria local",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#090d16",
  "theme_color": "#090d16",
  "lang": "es"
}
const CACHE="dovah-primaris-v010";
const ASSETS=["./","./index.html","./styles.css","./app.js","./manifest.webmanifest","./icons/icon-192.png","./icons/icon-512.png"];
self.addEventListener("install",event=>event.waitUntil(caches.open(CACHE).then(cache=>cache.addAll(ASSETS)).then(()=>self.skipWaiting())));
self.addEventListener("activate",event=>event.waitUntil(caches.keys().then(keys=>Promise.all(keys.filter(k=>k!==CACHE).map(k=>caches.delete(k)))).then(()=>self.clients.claim())));
self.addEventListener("fetch",event=>{
  if(event.request.method!=="GET")return;
  event.respondWith(caches.match(event.request).then(cached=>cached||fetch(event.request).then(response=>{
    if(response.ok && new URL(event.request.url).origin===self.location.origin){const copy=response.clone();caches.open(CACHE).then(cache=>cache.put(event.request,copy))}
    return response;
  }).catch(()=>caches.match("./index.html"))));
});

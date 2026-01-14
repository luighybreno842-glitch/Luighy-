<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>LUIGHYBXIT MOBILE</title>

<style>
*{box-sizing:border-box;font-family:Arial,sans-serif;margin:0;padding:0}
body{background:#050812;color:#eaf7ff;height:100vh;overflow:hidden}

/* LOGIN MOBILE */
#login{
  position:fixed;inset:0;
  display:flex;flex-direction:column;
  justify-content:center;align-items:center;
  padding:20px;
}
#login h1{color:#6be6ff;letter-spacing:3px;font-size:2.8em;margin-bottom:25px}
#login input{
  width:100%;max-width:320px;padding:16px;margin:12px 0;
  background:#0b1f3f;border:none;border-radius:12px;color:#fff;font-size:1.1em
}
#login button{
  width:100%;max-width:320px;padding:16px;margin:10px 0;
  background:#6be6ff;border:none;border-radius:12px;color:#000;font-weight:bold;font-size:1.2em;cursor:pointer
}
#login .secondary{background:#0e2c63;color:#6be6ff}
#login span{color:#ff5555;margin-top:15px;font-size:0.9em}

/* ESP LAYER */
#espLayer{position:fixed;inset:0;z-index:1;pointer-events:none;display:none}

/* PAINEL MOBILE */
.panel{
  position:fixed;bottom:20px;right:15px;left:15px;
  background:linear-gradient(160deg,#0b1f3f,#050b1d);
  border-radius:20px;box-shadow:0 0 30px rgba(0,200,255,.5);
  padding:18px;z-index:10;display:none;
  max-height:70vh;overflow-y:auto
}
.header{
  display:flex;justify-content:space-between;align-items:center;
  color:#6be6ff;font-weight:bold;font-size:1.4em;letter-spacing:2px;
  cursor:grab;touch-action:manipulation;margin-bottom:15px
}
.header button{
  background:none;border:none;color:#6be6ff;font-size:1.8em;cursor:pointer
}
.block{margin:12px 0}
.block label{font-size:0.95em;color:#7fe9ff}
.block input[type=range]{width:100%;height:8px}
.switch{
  display:flex;justify-content:space-between;align-items:center;
  font-size:1em;margin:10px 0
}
.switch button{
  background:#0e2c63;border:none;color:#7fe9ff;
  padding:10px 20px;border-radius:30px;font-size:0.95em;cursor:pointer;min-width:80px
}
.switch button.off{background:#222;color:#777}

/* BOLHA MOBILE */
.bubble{
  position:fixed;bottom:30px;right:30px;
  width:70px;height:70px;border-radius:50%;
  background:#0b1f3f;border:3px solid #6be6ff;
  display:flex;justify-content:center;align-items:center;
  color:#6be6ff;font-size:2em;cursor:pointer;z-index:15;
  box-shadow:0 0 20px rgba(107,230,255,0.6);
  touch-action:manipulation
}
</style>
</head>

<body>

<canvas id="espLayer"></canvas>

<!-- LOGIN -->
<div id="login">
  <h1>LUIGHYBXIT</h1>
  <input id="user" placeholder="Usuário" autocomplete="off">
  <input id="pass" type="password" placeholder="Senha" autocomplete="off">

  <button onclick="login()">Entrar no XIT</button>
  <button class="secondary" onclick="clearFields()">Limpar</button>

  <span id="loginError"></span>
</div>

<!-- PAINEL -->
<div class="panel" id="panel">
  <div class="header" id="drag">
    LUIGHYBXIT MOBILE
    <button onclick="minimize()">−</button>
  </div>

  <div class="block switch">
    <label>ESP WALLHACK</label>
    <button onclick="toggle(this)">ON</button>
  </div>

  <div class="block switch">
    <label>Ativar FOV</label>
    <button onclick="toggle(this)">ON</button>
  </div>

  <div class="block">
    <label>FOV (visão do cu)</label>
    <input id="fov" type="range" min="0" max="100" value="100">
  </div>

  <div class="block switch">
    <label>Ativar HS</label>
    <button onclick="toggle(this)">ON</button>
  </div>

  <div class="block">
    <label>HS (headshot tesão)</label>
    <input id="hs" type="range" min="0" max="100" value="100">
  </div>

  <div class="block">
    <label>Sensibilidade (dedo voando)</label>
    <input id="sens" type="range" min="0" max="200" value="120">
  </div>
</div>

<div class="bubble" id="bubble">●</div>

<script>
// Variáveis
const loginDiv = document.getElementById("login");
const panel = document.getElementById("panel");
const bubble = document.getElementById("bubble");
const loginError = document.getElementById("loginError");

// Touch + Mouse compatível
function getPos(e) {
  return e.touches ? e.touches[0] : e;
}

// LOGIN
function login(){
  const user = document.getElementById("user");
  const pass = document.getElementById("pass");
  if(user.value === "luighy" && pass.value === "xit"){
    loginDiv.style.display = "none";
    panel.style.display = "block";
    loadConfig();
  }else{
    loginError.innerText = "Usuário ou senha errados, seu viado";
  }
}

function clearFields(){
  document.getElementById("user").value = "";
  document.getElementById("pass").value = "";
  loginError.innerText = "";
}

// TOGGLES
let espActive = false;
function toggle(btn){
  btn.classList.toggle("off");
  btn.textContent = btn.classList.contains("off") ? "OFF" : "ON";

  if(btn.previousElementSibling.innerText.includes("ESP")){
    espActive = !btn.classList.contains("off");
    toggleESP(espActive);
  }
  saveConfig();
}

// MINIMIZAR / BOLHA
function minimize(){
  panel.style.display = "none";
  bubble.style.display = "flex";
  saveConfig();
}

bubble.addEventListener("click", () => {
  bubble.style.display = "none";
  panel.style.display = "block";
  saveConfig();
});

// ARRASTAR (touch + mouse)
let dx, dy, dragging = false;
const dragEl = document.getElementById("drag");

function startDrag(e){
  e.preventDefault();
  dragging = true;
  const pos = getPos(e);
  const el = bubble.style.display === "flex" ? bubble : panel;
  dx = el.offsetLeft - pos.clientX;
  dy = el.offsetTop - pos.clientY;
}

function moveDrag(e){
  if(!dragging) return;
  e.preventDefault();
  const pos = getPos(e);
  const el = bubble.style.display === "flex" ? bubble : panel;
  el.style.left = (pos.clientX + dx) + "px";
  el.style.top = (pos.clientY + dy) + "px";
}

function endDrag(){
  dragging = false;
  saveConfig();
}

dragEl.addEventListener("mousedown", startDrag);
dragEl.addEventListener("touchstart", startDrag);
bubble.addEventListener("mousedown", startDrag);
bubble.addEventListener("touchstart", startDrag);

document.addEventListener("mousemove", moveDrag);
document.addEventListener("touchmove", moveDrag);
document.addEventListener("mouseup", endDrag);
document.addEventListener("touchend", endDrag);

// ESP VISUAL (mais boxes pro mobile)
const canvas = document.getElementById("espLayer");
const ctx = canvas.getContext("2d");

function resize(){
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resize();
window.addEventListener("resize", resize);

function drawESP(){
  if(!espActive) return;
  ctx.clearRect(0,0,canvas.width,canvas.height);
  for(let i=0;i<12;i++){ // mais boxes pro glow ficar insano na tela pequena
    ctx.strokeStyle = "rgba(0,200,255,0.7)";
    ctx.lineWidth = 3;
    ctx.shadowColor = "#00eaff";
    ctx.shadowBlur = 15;
    const x = Math.random()*canvas.width;
    const y = Math.random()*canvas.height;
    const w = 50 + Math.random()*100;
    const h = 100 + Math.random()*140;
    ctx.strokeRect(x,y,w,h);
  }
  requestAnimationFrame(drawESP);
}

function toggleESP(state){
  canvas.style.display = state ? "block" : "none";
  if(state) drawESP();
  else ctx.clearRect(0,0,canvas.width,canvas.height);
}

// SALVAR / CARREGAR
const KEY = "LUIGHYBXIT_MOBILE";
function saveConfig(){
  localStorage.setItem(KEY, JSON.stringify({
    esp: espActive,
    fov: document.getElementById("fov").value,
    hs: document.getElementById("hs").value,
    sens: document.getElementById("sens").value,
    minimized: bubble.style.display === "flex"
  }));
}

function loadConfig(){
  const data = localStorage.getItem(KEY);
  if(!data) return;
  const c = JSON.parse(data);
  document.getElementById("fov").value = c.fov;
  document.getElementById("hs").value = c.hs;
  document.getElementById("sens").value = c.sens;
  espActive = c.esp;
  toggleESP(espActive);
  if(c.minimized){
    panel.style.display = "none";
    bubble.style.display = "flex";
  }
}
</script>

</body>
</html>

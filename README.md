<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RESPAW XITER</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:#0d0d0d;
    font-family:Arial, Helvetica, sans-serif;
    color:#fff;
}

.painel{
    width:800px;
    height:600px; /* 4:3 */
    background:linear-gradient(145deg,#111,#1b1b1b);
    border-radius:15px;
    box-shadow:0 0 40px #000, inset 0 0 15px #000;
    padding:20px;
    display:flex;
    flex-direction:column;
    justify-content:space-between;
    position:relative;
}

.titulo{
    text-align:center;
    font-size:32px;
    font-weight:bold;
    letter-spacing:2px;
    color:#00ff88;
    text-shadow:0 0 10px #00ff88;
}

.botoes-topo{
    display:flex;
    justify-content:space-around;
    margin-top:15px;
}

button{
    padding:12px 25px;
    border:none;
    border-radius:8px;
    font-weight:bold;
    cursor:pointer;
    transition:0.3s;
}

.btn-start{
    background:#007bff;
    color:#fff;
}

.btn-start:hover{
    background:#0056b3;
}

.btn-injetar{
    background:#ff8800;
    color:#000;
}

.btn-injetar:hover{
    background:#cc6e00;
}

.funcoes{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:12px;
    margin-top:20px;
}

.toggle{
    background:#222;
    padding:10px;
    border-radius:8px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    box-shadow:inset 0 0 8px #000;
}

.toggle button{
    width:70px;
    background:#333;
    color:#fff;
}

.toggle button.ativo{
    background:#00ff88;
    color:#000;
    box-shadow:0 0 10px #00ff88;
}

.slider-box{
    margin-top:20px;
    background:#222;
    padding:15px;
    border-radius:8px;
    box-shadow:inset 0 0 8px #000;
}

input[type=range]{
    width:100%;
}

.status{
    text-align:center;
    font-weight:bold;
    margin-top:10px;
    color:#ff4444;
}

.insta{
    position:absolute;
    bottom:10px;
    right:15px;
    font-size:14px;
    color:#aaa;
}
</style>
</head>
<body>

<div class="painel">
    <div>
        <div class="titulo">RESPAW XITER</div>

        <div class="botoes-topo">
            <button class="btn-start" onclick="startGame()">Iniciar Free Fire</button>
            <button class="btn-injetar" id="injectBtn" onclick="injetar()">Injetar</button>
        </div>

        <div class="funcoes">
            <div class="toggle">HS Cabeça <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">HS Pescoço <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">HS Peito <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">Aimkill <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">ESP Linha <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">ESP Box <button onclick="toggle(this)">OFF</button></div>
            <div class="toggle">ESP Esqueleto <button onclick="toggle(this)">OFF</button></div>
        </div>

        <div class="slider-box">
            FOV
            <input type="range" min="0" max="100" value="0" oninput="resetStatus()">
        </div>

        <div class="status" id="status">Status: Aguardando injeção</div>
    </div>

    <div class="insta">@respaw027</div>
</div>

<script>
let status = document.getElementById("status");

function resetStatus(){
    status.innerHTML = "Status: Aguardando injeção";
    status.style.color = "#ff4444";
}

function toggle(btn){
    if(btn.classList.contains("ativo")){
        btn.classList.remove("ativo");
        btn.innerHTML = "OFF";
    } else {
        btn.classList.add("ativo");
        btn.innerHTML = "ON";
    }
    resetStatus();
}

function startGame(){
    alert("Abrindo Free Fire...");
}

function injetar(){
    let btn = document.getElementById("injectBtn");
    btn.disabled = true;
    btn.innerHTML = "Injetando códigos...";
    status.innerHTML = "Status: Injetando...";
    status.style.color = "#ffaa00";

    setTimeout(()=>{
        btn.innerHTML = "Códigos injetados com sucesso";
        status.innerHTML = "Status: Injetado com sucesso";
        status.style.color = "#00ff88";
        btn.disabled = false;
    },2000);
}
</script>

</body>
</html>

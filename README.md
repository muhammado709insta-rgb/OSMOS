<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OSMOS Secure System</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
:root{
--green:#10b981;--blue:#1e40af;--dark:#111827;--gold:#f59e0b;
}
*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI}
body{background:#f3f4f6}

/* LOGIN */
#loginPage{
height:100vh;display:flex;justify-content:center;align-items:center;
}
.login-box{
background:#fff;padding:30px;border-radius:15px;width:320px;
box-shadow:0 10px 25px rgba(0,0,0,.15);text-align:center;
}
.login-box h2{margin-bottom:20px;color:var(--blue)}
.login-box input{
width:100%;padding:12px;margin:8px 0;border-radius:8px;
border:1px solid #ddd;
}
.login-box button{
width:100%;padding:12px;margin-top:10px;
background:var(--green);color:#fff;border:none;border-radius:8px;
font-size:16px;cursor:pointer;
}

/* APP */
#app{display:none}
header{
background:var(--blue);color:#fff;padding:15px;text-align:center;
}
.lang-btn{
position:absolute;right:15px;top:15px;
background:var(--gold);border:none;color:#fff;
padding:6px 10px;border-radius:6px;cursor:pointer;
}

.card{
background:#fff;margin:15px;padding:15px;border-radius:15px;
box-shadow:0 5px 10px rgba(0,0,0,.1);
}
.big{font-size:32px;font-weight:bold;color:var(--blue)}

.btn{
padding:10px 14px;border:none;border-radius:8px;
background:var(--green);color:#fff;cursor:pointer;margin-top:8px;
}

/* GARDEN */
.progress{
background:#e5e7eb;border-radius:10px;overflow:hidden;margin-top:5px;
}
.progress div{
height:14px;background:var(--green);
}
</style>
</head>

<body>

<!-- LOGIN PAGE -->
<div id="loginPage">
<div class="login-box">
<h2>🔐 OSMOS LOGIN</h2>
<input id="login" placeholder="Login">
<input id="password" type="password" placeholder="Parol">
<button onclick="checkLogin()">Kirish</button>
<p id="loginError" style="color:red;margin-top:8px"></p>
</div>
</div>

<!-- APP -->
<div id="app">

<header>
<h2 id="title">OSMOS ECO SYSTEM</h2>
<button class="lang-btn" onclick="switchLang()">UZ / RU</button>
</header>

<div class="card">
<p id="tokenText">Mening tokenlarim</p>
<div class="big"><i class="fas fa-coins"></i> <span id="balance">1000</span> ET</div>
<button class="btn" onclick="addToken()">+ Daraxt ekdim</button>
</div>

<div class="card">
<h3 id="gardenTitle">🌱 Mening bog‘im</h3>
<p id="daysText">Oxirgi sug‘orishdan beri: <b><span id="days">3</span> kun</b></p>

<p id="waterNeed">Kerakli suv: <b><span id="need">20</span> L</b></p>
<div class="progress"><div id="waterBar" style="width:40%"></div></div>

<button class="btn" onclick="water()">Sug‘orish</button>

<p id="usedText">Ishlatilgan suv: <b><span id="used">40</span> L</b></p>
</div>

<div class="card">
<h3 id="marketTitle">🛒 Eco Market</h3>
<button class="btn" onclick="buy(300)">📶 Internet (300 ET)</button>
<button class="btn" onclick="buy(100)">🚌 Transport (100 ET)</button>
</div>

</div>

<script>
/* LOGIN */
function checkLogin(){
const l=document.getElementById("login").value;
const p=document.getElementById("password").value;

if(l==="MM" && p==="1111"){
document.getElementById("loginPage").style.display="none";
document.getElementById("app").style.display="block";
}else{
document.getElementById("loginError").innerText="Login yoki parol xato!";
}
}

/* DATA */
let balance=1000;
let usedWater=40;
let needWater=20;
let days=3;
let lang="uz";

/* FUNCTIONS */
function addToken(){
balance+=200;
update();
alert(lang==="uz"?"200 ET qo‘shildi":"200 ET добавлено");
}

function water(){
usedWater+=needWater;
days=0;
needWater=10;
update();
}

function buy(cost){
if(balance>=cost){
balance-=cost;
update();
alert("OK");
}else{
alert(lang==="uz"?"Yetarli emas":"Недостаточно");
}
}

function update(){
document.getElementById("balance").innerText=balance;
document.getElementById("used").innerText=usedWater;
document.getElementById("need").innerText=needWater;
document.getElementById("days").innerText=days;
document.getElementById("waterBar").style.width=Math.min(100,usedWater)+"%";
}

/* LANGUAGE */
function switchLang(){
if(lang==="uz"){
lang="ru";
document.getElementById("title").innerText="OSMOS ЭКО СИСТЕМА";
document.getElementById("tokenText").innerText="Мои токены";
document.getElementById("gardenTitle").innerText="Мой сад";
document.getElementById("daysText").innerText="Дней после полива:";
document.getElementById("waterNeed").innerText="Нужно воды:";
document.getElementById("usedText").innerText="Использовано воды:";
document.getElementById("marketTitle").innerText="Эко рынок";
}else{
lang="uz";
document.getElementById("title").innerText="OSMOS ECO SYSTEM";
document.getElementById("tokenText").innerText="Mening tokenlarim";
document.getElementById("gardenTitle").innerText="Mening bog‘im";
document.getElementById("daysText").innerText="Oxirgi sug‘orishdan beri:";
document.getElementById("waterNeed").innerText="Kerakli suv:";
document.getElementById("usedText").innerText="Ishlatilgan suv:";
document.getElementById("marketTitle").innerText="Eco Market";
}
}
</script>

</body>
</html>
# OSMOS

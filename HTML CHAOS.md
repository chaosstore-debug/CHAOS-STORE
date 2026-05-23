<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHAOS STORE FINAL</title>

<style>

/* =============================== */
/* RESET */
/* =============================== */

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
scroll-behavior:smooth;
}

body{
background:#090011;
color:white;
overflow-x:hidden;
}

/* =============================== */
/* LOADING */
/* =============================== */

#loadingScreen{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:#090011;
display:flex;
align-items:center;
justify-content:center;
z-index:999999999;
transition:
opacity .8s ease,
visibility .8s ease;
}

.loaderWrap{
text-align:center;
}

.circleLoader{
position:relative;
width:180px;
height:180px;
margin:auto;
}

.progressRing{
transform:rotate(-90deg);
}

.bg{
fill:none;
stroke:rgba(255,255,255,.08);
stroke-width:10;
}

.progress{
fill:none;
stroke:url(#gradient);
stroke-width:10;
stroke-linecap:round;
stroke-dasharray:440;
stroke-dashoffset:440;
transition:stroke-dashoffset .2s linear;
filter:drop-shadow(
0 0 12px #a855f7
);
}

.percentText{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
font-size:34px;
font-weight:900;
color:white;
}

.loadingTitle{
margin-top:28px;
font-size:52px;
font-weight:900;
background:
linear-gradient(
90deg,
#d8b4fe,
#ec4899
);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.loadingSub{
margin-top:10px;
font-size:16px;
color:#cbd5e1;
}

.loadingHide{
opacity:0;
visibility:hidden;
pointer-events:none;
}

/* =============================== */
/* HEADER */
/* =============================== */

header{
padding:35px;
text-align:center;
background:#12051f;
border-bottom:1px solid rgba(255,255,255,.08);
}

header h1{
font-size:62px;
font-weight:900;
background:
linear-gradient(
90deg,
#d8b4fe,
#ec4899
);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

header p{
margin-top:12px;
font-size:18px;
color:#cbd5e1;
}

/* =============================== */
/* CONTAINER */
/* =============================== */

.container{
max-width:1300px;
margin:auto;
padding:30px;
}

/* =============================== */
/* GRID */
/* =============================== */

.grid{
display:grid;
grid-template-columns:
repeat(auto-fit,minmax(280px,1fr));
gap:20px;
}

/* =============================== */
/* CARD */
/* =============================== */

.card{
background:#12051f;
padding:24px;
border-radius:28px;
border:1px solid rgba(255,255,255,.05);
margin-bottom:22px;
box-shadow:0 0 25px rgba(0,0,0,.25);
}

.card h2{
font-size:32px;
margin-bottom:18px;
}

/* =============================== */
/* PRODUCT */
/* =============================== */

.product{
background:#1b0c2b;
padding:20px;
border-radius:22px;
}

.product h3{
font-size:28px;
}

.product p{
margin-top:10px;
color:#cbd5e1;
}

/* =============================== */
/* BUTTON */
/* =============================== */

.btn{
width:100%;
padding:15px;
margin-top:16px;
border:none;
border-radius:18px;
font-weight:900;
cursor:pointer;
font-size:15px;
color:white;
background:
linear-gradient(
90deg,
#9333ea,
#ec4899
);
transition:.3s;
}

.btn:hover{
transform:scale(1.03);
}

/* =============================== */
/* INPUT */
/* =============================== */

.input{
width:100%;
padding:15px;
margin-top:12px;
border:none;
border-radius:18px;
background:#1b0c2b;
color:white;
font-size:15px;
outline:none;
}

/* =============================== */
/* TOP MEMBER */
/* =============================== */

.topBox{
display:flex;
justify-content:space-between;
padding:18px;
border-radius:20px;
background:#1b0c2b;
margin-top:12px;
}

/* =============================== */
/* SOCIAL */
/* =============================== */

.socials{
display:flex;
gap:14px;
flex-wrap:wrap;
margin-top:18px;
}

.socials a{
text-decoration:none;
padding:14px 20px;
border-radius:16px;
background:#1b0c2b;
color:white;
font-weight:900;
transition:.3s;
}

.socials a:hover{
background:#2b1147;
transform:scale(1.05);
}

/* =============================== */
/* FOOTER */
/* =============================== */

footer{
text-align:center;
padding:35px;
color:#94a3b8;
}

/* =============================== */
/* ADMIN BUTTON */
/* =============================== */

#openAdminBtn{
position:fixed;
bottom:25px;
right:25px;
padding:16px 24px;
border:none;
border-radius:18px;
background:
linear-gradient(
90deg,
#9333ea,
#ec4899
);
color:white;
font-weight:900;
cursor:pointer;
z-index:9999;
box-shadow:
0 0 25px rgba(168,85,247,.4);
}

/* =============================== */
/* ADMIN PANEL */
/* =============================== */

#adminPanel{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,.78);
backdrop-filter:blur(10px);
display:none;
z-index:999999999;
}

#adminPanel.active{
display:flex;
}

.adminSidebar{
width:320px;
height:100%;
background:#0f0519;
padding:25px;
display:flex;
flex-direction:column;
gap:16px;
border-right:1px solid rgba(255,255,255,.06);
}

.adminLogo{
font-size:38px;
font-weight:900;
margin-bottom:20px;
background:
linear-gradient(
90deg,
#d8b4fe,
#ec4899
);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.adminTabBtn{
padding:16px;
border:none;
border-radius:18px;
background:#1a0d2b;
color:white;
font-weight:900;
cursor:pointer;
text-align:left;
transition:.3s;
}

.adminTabBtn:hover{
background:#2b1147;
}

.activeAdmin{
background:
linear-gradient(
90deg,
#9333ea,
#ec4899
);
}

.closeAdmin{
margin-top:auto;
padding:16px;
border:none;
border-radius:18px;
background:#dc2626;
color:white;
font-weight:900;
cursor:pointer;
}

.adminContent{
flex:1;
padding:35px;
overflow:auto;
}

.adminTab{
display:none;
}

.activeTab{
display:block;
}

.adminTitle{
font-size:42px;
font-weight:900;
margin-bottom:25px;
}

.adminCard{
background:#12051f;
padding:24px;
border-radius:24px;
margin-bottom:20px;
border:1px solid rgba(255,255,255,.05);
}

.adminCard h2{
font-size:28px;
}

.adminCard p{
margin-top:12px;
color:#cbd5e1;
}

.adminNote{
width:100%;
height:120px;
margin-top:18px;
padding:16px;
border:none;
border-radius:18px;
background:#1b0c2b;
color:white;
resize:none;
}

.adminActions{
display:flex;
gap:14px;
margin-top:18px;
}

.approveBtn,
.rejectBtn,
.proofBtn{
flex:1;
padding:16px;
border:none;
border-radius:18px;
font-weight:900;
cursor:pointer;
color:white;
}

.approveBtn{
background:#16a34a;
}

.rejectBtn{
background:#dc2626;
}

.proofBtn{
background:#2563eb;
margin-top:16px;
}

/* =============================== */
/* MOBILE */
/* =============================== */

@media(max-width:900px){

#adminPanel.active{
flex-direction:column;
}

.adminSidebar{
width:100%;
height:auto;
}

header h1{
font-size:42px;
}

.loadingTitle{
font-size:36px;
}

}

</style>
</head>

<body>

<!-- =============================== -->
<!-- LOADING -->
<!-- =============================== -->

<div id="loadingScreen">

<div class="loaderWrap">

<div class="circleLoader">

<svg class="progressRing" width="180" height="180">

<circle class="bg"
cx="90"
cy="90"
r="70"></circle>

<circle class="progress"
cx="90"
cy="90"
r="70"
id="progressCircle"></circle>

</svg>

<div class="percentText"
id="percentText">
0%
</div>

</div>

<h1 class="loadingTitle">
CHAOS STORE
</h1>

<p class="loadingSub">
Loading Website...
</p>

</div>

</div>

<!-- =============================== -->
<!-- HEADER -->
<!-- =============================== -->

<header>

<h1>
CHAOS STORE
</h1>

<p>
Premium Roblox Top Up Website
</p>

</header>

<!-- =============================== -->
<!-- CONTENT -->
<!-- =============================== -->

<div class="container">

<div class="grid">

<div class="card">

<h2>
💰 SALDO SAYA
</h2>

<h1 style="font-size:48px;">
Rp 0
</h1>

</div>

<div class="card">

<h2>
🛒 TOTAL ORDER
</h2>

<h1 style="font-size:48px;">
0
</h1>

</div>

</div>

<div class="card">

<h2>
💸 ROBUX VIA LOGIN
</h2>

<div class="grid">

<div class="product">
<h3>500 ROBUX</h3>
<p>Rp 64.000</p>
<button class="btn">BELI SEKARANG</button>
</div>

<div class="product">
<h3>1000 ROBUX</h3>
<p>Rp 133.000</p>
<button class="btn">BELI SEKARANG</button>
</div>

<div class="product">
<h3>1500 ROBUX</h3>
<p>Rp 202.000</p>
<button class="btn">BELI SEKARANG</button>
</div>

<div class="product">
<h3>2000 ROBUX</h3>
<p>Rp 260.000</p>
<button class="btn">BELI SEKARANG</button>
</div>

</div>

</div>

<div class="grid">

<div class="card">

<h2>
💰 TOP UP SALDO
</h2>

<input class="input"
placeholder="Nominal Deposit">

<select class="input">
<option>DANA</option>
<option>GOPAY</option>
<option>QRIS</option>
</select>

<input class="input"
type="file">

<button class="btn">
TOP UP SEKARANG
</button>

</div>

<div class="card">

<h2>
🏧 WITHDRAW
</h2>

<input class="input"
placeholder="Nominal Withdraw">

<input class="input"
placeholder="Nomor DANA / GOPAY">

<button class="btn">
AJUKAN WITHDRAW
</button>

</div>

</div>

<div class="card">

<h2>
👑 TOP MEMBER
</h2>

<div class="topBox">
<span>🥇 RizkyGaming</span>
<span>120 Order</span>
</div>

<div class="topBox">
<span>🥈 ChaosPlayer</span>
<span>92 Order</span>
</div>

<div class="topBox">
<span>🥉 RobloxStore</span>
<span>76 Order</span>
</div>

</div>

<div class="card">

<h2>
🌐 SOCIAL MEDIA
</h2>

<div class="socials">

<a href="#">DISCORD</a>
<a href="#">WHATSAPP</a>
<a href="#">INSTAGRAM</a>
<a href="#">TIKTOK</a>

</div>

</div>

</div>

<footer>

© CHAOS STORE FINAL WEBSITE

</footer>

<!-- =============================== -->
<!-- ADMIN BUTTON -->
<!-- =============================== -->

<button id="openAdminBtn"
onclick="openAdminPanel()">

⚙ ADMIN PANEL

</button>

<!-- =============================== -->
<!-- ADMIN PANEL -->
<!-- =============================== -->

<div id="adminPanel">

<div class="adminSidebar">

<h1 class="adminLogo">
CHAOS ADMIN
</h1>

<button class="adminTabBtn activeAdmin"
onclick="showAdminTab('orderTab',this)">
🛒 PEMBELIAN
</button>

<button class="adminTabBtn"
onclick="showAdminTab('depositTab',this)">
💰 DEPOSIT
</button>

<button class="adminTabBtn"
onclick="showAdminTab('withdrawTab',this)">
🏧 WITHDRAW
</button>

<button class="adminTabBtn"
onclick="showAdminTab('historyTab',this)">
📜 HISTORY
</button>

<button class="adminTabBtn"
onclick="showAdminTab('proofTab',this)">
📂 FILE PEMBELI
</button>

<button class="closeAdmin"
onclick="closeAdminPanel()">
✕ TUTUP PANEL
</button>

</div>

<div class="adminContent">

<div id="orderTab"
class="adminTab activeTab">

<h1 class="adminTitle">
DATA PEMBELIAN
</h1>

<div id="orderList"></div>

</div>

<div id="depositTab"
class="adminTab">

<h1 class="adminTitle">
DATA DEPOSIT
</h1>

<div id="depositList"></div>

</div>

<div id="withdrawTab"
class="adminTab">

<h1 class="adminTitle">
DATA WITHDRAW
</h1>

<div id="withdrawList"></div>

</div>

<div id="historyTab"
class="adminTab">

<h1 class="adminTitle">
HISTORY PUBLIK
</h1>

<div id="historyList"></div>

</div>

<div id="proofTab"
class="adminTab">

<h1 class="adminTitle">
FILE & DOKUMEN PEMBELI
</h1>

<div id="proofList"></div>

</div>

</div>

</div>

<!-- =============================== -->
<!-- SVG -->
<!-- =============================== -->

<svg width="0" height="0">

<defs>

<linearGradient
id="gradient"
x1="0%"
y1="0%"
x2="100%"
y2="100%">

<stop offset="0%"
stop-color="#a855f7"/>

<stop offset="100%"
stop-color="#ec4899"/>

</linearGradient>

</defs>

</svg>

<!-- =============================== -->
<!-- SCRIPT -->
<!-- =============================== -->

<script>

/* LOADING */

const circle =
document.getElementById(
'progressCircle'
);

const text =
document.getElementById(
'percentText'
);

const loading =
document.getElementById(
'loadingScreen'
);

const radius = 70;

const circumference =
2 * Math.PI * radius;

circle.style.strokeDasharray =
circumference;

circle.style.strokeDashoffset =
circumference;

let percent = 0;

const interval =
setInterval(()=>{

percent++;

const offset =
circumference -
(percent / 100)
* circumference;

circle.style.strokeDashoffset =
offset;

text.innerText =
percent + '%';

if(percent >= 100){

clearInterval(interval);

setTimeout(()=>{

loading.classList.add(
'loadingHide'
);

},700);

}

},28);

/* =============================== */
/* ADMIN DATA */
/* =============================== */

let transactions = [

{
type:'Pembelian',
user:'RizkyGaming',
product:'1000 ROBUX',
status:'MENUNGGU',
proof:'https://example.com/bukti1.jpg'
},

{
type:'Deposit',
user:'ChaosPlayer',
product:'Deposit Rp100.000',
status:'MENUNGGU',
proof:'https://example.com/bukti2.jpg'
},

{
type:'Withdraw',
user:'RobloxStore',
product:'Withdraw Rp50.000',
status:'MENUNGGU',
proof:'https://example.com/bukti3.jpg'
}

];

/* OPEN */

function openAdminPanel(){

document
.getElementById(
'adminPanel'
)
.classList.add('active');

renderAdmin();

}

/* CLOSE */

function closeAdminPanel(){

document
.getElementById(
'adminPanel'
)
.classList.remove('active');

}

/* TAB */

function showAdminTab(id,btn){

document
.querySelectorAll('.adminTab')
.forEach(tab=>{

tab.classList.remove(
'activeTab'
);

});

document
.getElementById(id)
.classList.add(
'activeTab'
);

document
.querySelectorAll('.adminTabBtn')
.forEach(b=>{

b.classList.remove(
'activeAdmin'
);

});

btn.classList.add(
'activeAdmin'
);

}

/* RENDER */

function renderAdmin(){

renderSection(
'Pembelian',
'orderList'
);

renderSection(
'Deposit',
'depositList'
);

renderSection(
'Withdraw',
'withdrawList'
);

renderProofs();

renderHistory();

}

/* SECTION */

function renderSection(type,id){

const container =
document.getElementById(id);

container.innerHTML='';

transactions
.filter(t=>t.type===type)
.forEach((t,index)=>{

container.innerHTML += `

<div class="adminCard">

<h2>
${t.user}
</h2>

<p>
${t.product}
</p>

<p>
STATUS : ${t.status}
</p>

<button
class="proofBtn"
onclick="openProof('${t.proof}')">

LIHAT FILE / DOKUMEN

</button>

<textarea
class="adminNote"
id="note${index}"
placeholder="Alasan penolakan admin...">
</textarea>

<div class="adminActions">

<button
class="approveBtn"
onclick="approveTransaction(${index})">

ACC

</button>

<button
class="rejectBtn"
onclick="rejectTransaction(${index})">

TOLAK

</button>

</div>

</div>

`;

});

}

/* FILE */

function renderProofs(){

const proof =
document.getElementById(
'proofList'
);

proof.innerHTML='';

transactions.forEach((t)=>{

proof.innerHTML += `

<div class="adminCard">

<h2>
${t.user}
</h2>

<p>
${t.product}
</p>

<button
class="proofBtn"
onclick="openProof('${t.proof}')">

BUKA FILE PEMBELI

</button>

</div>

`;

});

}

/* HISTORY */

function renderHistory(){

const history =
document.getElementById(
'historyList'
);

history.innerHTML='';

transactions.forEach((t)=>{

history.innerHTML += `

<div class="adminCard">

<h2>
${t.user}
</h2>

<p>
${t.product}
</p>

<p>
STATUS : ${t.status}
</p>

</div>

`;

});

}

/* OPEN FILE */

function openProof(url){

window.open(
url,
'_blank'
);

}

/* APPROVE */

function approveTransaction(index){

transactions[index].status =
'BERHASIL';

renderAdmin();

alert(
'Pesanan berhasil di ACC'
);

}

/* REJECT */

function rejectTransaction(index){

const reason =
document.getElementById(
'note'+index
).value
||
'Ditolak admin';

transactions[index].status =
'DITOLAK : ' + reason;

renderAdmin();

alert(
'Pesanan berhasil ditolak'
);

}

</script>

</body>
</html>

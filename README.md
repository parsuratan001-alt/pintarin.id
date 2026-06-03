<!DOCTYPE html>
<html lang="id">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Belajar Bareng Kuyy Gas</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Arial,sans-serif;
background:#08120b;
color:white;
overflow-x:hidden;
}

/* LANGIT */

.sky{
position:fixed;
top:0;
left:0;
width:100%;
height:260px;
background:linear-gradient(to bottom,#2563eb,#38bdf8);
clip-path:polygon(0 0,100% 0,100% 70%,0 100%);
z-index:-2;
}

/* GUNUNG */

.mountain{
position:fixed;
bottom:0;
left:0;
width:100%;
height:320px;
background:linear-gradient(to top,#173b22,#2d6a3f);
clip-path:polygon(
0 100%,
0 60%,
15% 75%,
35% 40%,
50% 65%,
70% 35%,
85% 55%,
100% 45%,
100% 100%
);
z-index:-1;
}

/* HEADER */

.topbar{
padding:18px;
display:flex;
justify-content:space-between;
align-items:center;
background:rgba(0,0,0,.35);
backdrop-filter:blur(10px);
position:sticky;
top:0;
}

.brand{
display:flex;
align-items:center;
gap:14px;
}

.logo{
width:70px;
height:70px;
border-radius:22px;
background:linear-gradient(135deg,#ffb347,#ff8c42);
display:flex;
align-items:center;
justify-content:center;
font-size:38px;
box-shadow:0 0 20px rgba(255,140,66,.5);
}

/* CONTAINER */

.container{
max-width:1000px;
margin:auto;
padding:20px;
padding-bottom:120px;
}

/* CARD */

.card{
background:rgba(20,20,20,.55);
backdrop-filter:blur(15px);
padding:22px;
border-radius:28px;
margin-bottom:20px;
border:1px solid rgba(255,255,255,.08);
box-shadow:0 0 20px rgba(0,0,0,.3);
}

/* UPLOAD */

.upload-box{
background:#13221a;
border:2px dashed #ffb347;
padding:28px;
border-radius:24px;
text-align:center;
}

/* TEXTAREA */

textarea{
width:100%;
height:150px;
padding:15px;
border:none;
border-radius:20px;
margin-top:15px;
font-size:16px;
background:#17212b;
color:white;
outline:none;
}

/* BUTTON */

button{
width:100%;
background:linear-gradient(90deg,#ff8c42,#ffb347);
border:none;
padding:15px;
border-radius:16px;
margin-top:15px;
font-weight:bold;
cursor:pointer;
font-size:16px;
color:white;
transition:0.3s;
}

button:hover{
transform:scale(1.02);
}

/* HASIL AI */

#hasil{
margin-top:20px;
padding:18px;
background:#17212b;
border-radius:18px;
white-space:pre-wrap;
line-height:1.7;
}

/* BOTTOM NAV */

.bottomnav{
position:fixed;
bottom:0;
left:0;
right:0;
background:rgba(0,0,0,.6);
backdrop-filter:blur(12px);
display:flex;
justify-content:space-around;
padding:14px;
}

.nav{
text-align:center;
font-size:13px;
}

</style>

</head>

<body>

<div class="sky"></div>
<div class="mountain"></div>

<div class="topbar">

<div class="brand">

<div class="logo">📚</div>

<div>
<h1>Belajar Bareng Kuyy Gas</h1>
<p style="font-size:12px;">
AI Browser Belajar Modern
</p>
</div>

</div>

</div>

<div class="container">

<div class="card">

<h2>📸 Upload Foto / PDF</h2>

<div class="upload-box">

<input type="file" multiple>

</div>

</div>

<div class="card">

<h2>🤖 AI Belajar</h2>

<textarea
id="soal"
placeholder="Masukkan soal atau materi..."
></textarea>

<button onclick="analisisAI()">
🚀 Analisis AI
</button>

<div id="hasil"></div>

</div>

</div>

<div class="bottomnav">

<div class="nav">
🏠<br>Home
</div>

<div class="nav">
🤖<br>AI
</div>

<div class="nav">
🎧<br>Podcast
</div>

<div class="nav">
📚<br>Belajar
</div>

</div>

<script>

/* ========================= */
/* MASUKKAN API KEY DI SINI */
/* ========================= */

const API_KEY = "Isi_di_vercel;

/* ========================= */
/* AI FUNCTION */
/* ========================= */

async function analisisAI() {

const teks =
document.getElementById("soal").value;

const hasil =
document.getElementById("hasil");

hasil.innerHTML =
"🤖 AI sedang menganalisis pelajaran kamu...";

try {

const response = await fetch(
"https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash-latest:generateContent?key=" + API_KEY,
{
method: "POST",

headers: {
"Content-Type": "application/json"
},

body: JSON.stringify({

contents: [
{
parts: [
{
text:
"Jawab dan jelaskan dengan lengkap dan mudah dipahami:\n" + teks
}
]
}
]

})

}
);

const data = await response.json();

console.log(data);

if (
data.candidates &&
data.candidates.length > 0
) {

hasil.innerHTML =
data.candidates[0]
.content.parts[0]
.text;

} else {

hasil.innerHTML =
"❌ API Error / API belum aktif";

}

} catch(error) {

hasil.innerHTML =
"❌ ERROR: " + error;

}

}

</script>

</body>
</html>

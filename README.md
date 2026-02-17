# Mobile-Legends-Bang-Bang-MLBB-Website.com
MLBB 
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ML Hero Guide</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg,#141e30,#243b55,#0f2027);
    color: white;
    text-align: center;
}

/* HEADER */
header {
    padding: 50px 20px;
}

header h1 {
    font-size: 42px;
    background: linear-gradient(45deg,#00f5ff,#00ff87);
    -webkit-background-clip: text;
    color: transparent;
}

/* BUTTON STYLE */
.menu {
    margin-top: 20px;
}

button {
    padding: 15px 30px;
    margin: 10px;
    font-size: 17px;
    border-radius: 12px;
    border: none;
    cursor: pointer;
    background: linear-gradient(45deg,#ff512f,#dd2476);
    color: white;
    transition: 0.3s;
    box-shadow: 0 0 20px rgba(255,80,80,0.6);
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 0 40px rgba(255,80,80,1);
}

/* CONTENT BOX */
.content {
    max-width: 600px;
    margin: 30px auto;
    padding: 25px;
    border-radius: 15px;
    background: rgba(255,255,255,0.05);
    backdrop-filter: blur(10px);
    display: none;
    animation: fade 0.5s ease;
}

@keyframes fade {
    from {opacity:0; transform: translateY(20px);}
    to {opacity:1; transform: translateY(0);}
}

h2 {
    color: #00ffd5;
}

ul {
    text-align: left;
    line-height: 1.8;
}
</style>
</head>

<body>

<header>
    <h1>⚔ HERO GUIDE ⚔</h1>
    <p>Pilih informasi yang kamu mau lihat</p>
</header>

<div class="menu">
    <button onclick="showCounter()">COUNTER HERO</button>
    <button onclick="showGuide()">CARA BERMAIN</button>
</div>

<!-- COUNTER HERO -->
<div id="counter" class="content">
    <h2>🔥 Counter Hero</h2>
    <ul>
        <li>Gunakan hero dengan **crowd control** untuk menghentikan dash.</li>
        <li>Pilih hero **range jauh** agar tidak mudah didekati.</li>
        <li>Gunakan item **defense + anti burst**.</li>
        <li>Jangan duel 1 vs 1 di early game.</li>
        <li>Serang saat skill utama lawan cooldown.</li>
    </ul>
</div>

<!-- CARA BERMAIN -->
<div id="guide" class="content">
    <h2>⚡ Cara Bermain Hero</h2>
    <ul>
        <li>Fokus farming cepat sampai level 4.</li>
        <li>Gunakan combo skill secara berurutan untuk burst maksimal.</li>
        <li>Masuk teamfight dari samping, jangan dari depan.</li>
        <li>Timing adalah kunci — jangan spam skill sembarangan.</li>
        <li>Prioritaskan backline musuh (marksman / mage).</li>
    </ul>
</div>

<script>
function showCounter() {
    document.getElementById("counter").style.display = "block";
    document.getElementById("guide").style.display = "none";
}

function showGuide() {
    document.getElementById("guide").style.display = "block";
    document.getElementById("counter").style.display = "none";
}
</script>

</body>
</html>

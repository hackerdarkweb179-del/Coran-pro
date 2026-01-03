<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Al-Coran Pro</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root { --primary: #6c5ce7; --accent: #00d2d3; --bg: #f7f7f7; --card: #ffffff; --text: #2d3436; }
        .dark-mode { --bg: #000000; --card: #1c1c1e; --text: #ffffff; }

        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; margin: 0; background: var(--bg); color: var(--text); font-weight: 800; overflow: hidden; }

        /* ANIMATION SPLASH */
        #splash { position: fixed; inset: 0; background: #000; display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 10000; transition: 0.8s cubic-bezier(0.7, 0, 0.3, 1); }
        .splash-logo { font-size: 100px; filter: drop-shadow(0 0 20px var(--primary)); margin-bottom: 20px; }

        header { padding: 50px 25px 30px; background: linear-gradient(135deg, #6c5ce7, #a29bfe); color: white; border-radius: 0 0 35px 35px; box-shadow: 0 10px 30px rgba(108, 92, 231, 0.2); }

        main { height: calc(100vh - 180px); overflow-y: auto; padding: 20px; -webkit-overflow-scrolling: touch; }
        .container { display: none; animation: fadeIn 0.4s ease; }
        .active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .card { background: var(--card); border-radius: 22px; padding: 20px; margin-bottom: 15px; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
        .perm-info { font-size: 11px; opacity: 0.6; margin-top: 5px; font-weight: 500; display: block; }

        /* LECTEUR */
        #quran-text { background: var(--card); border-radius: 25px; padding: 25px; text-align: center; font-size: 22px; line-height: 1.8; margin-bottom: 20px; border: 3px solid var(--primary); max-height: 300px; overflow-y: auto; }
        .btn-play { width: 70px; height: 70px; border-radius: 50%; background: var(--primary); color: white; border: none; font-size: 25px; }

        nav { position: fixed; bottom: 0; width: 100%; background: var(--card); display: flex; padding: 15px 0 35px; border-top: 1px solid rgba(0,0,0,0.05); }
        .nav-item { flex: 1; text-align: center; color: #b2bec3; font-size: 11px; cursor: pointer; }
        .nav-item.active-nav { color: var(--primary); }
        .nav-item i { font-size: 24px; display: block; margin-bottom: 5px; }

        .ios-switch { appearance: none; width: 45px; height: 25px; background: #dfe6e9; border-radius: 20px; position: relative; transition: 0.3s; }
        .ios-switch:checked { background: #4cd964; }
        .ios-switch::before { content: ""; position: absolute; width: 21px; height: 21px; background: white; border-radius: 50%; top: 2px; left: 2px; transition: 0.3s; }
        .ios-switch:checked::before { transform: translateX(20px); }
    </style>
</head>
<body>

<div id="splash">
    <div class="splash-logo">📖</div>
    <h1 style="color:white; letter-spacing: 5px;">BISMILLAH</h1>
</div>

<header>
    <h2 id="view-title" style="margin:0;">Al-Coran</h2>
    <div id="city-tag" style="opacity: 0.9; font-size: 14px;"><i class="fas fa-location-arrow"></i> Meximieux, FR</div>
</header>

<main>
    <div id="p-home" class="container active">
        <input type="text" id="search" style="width:100%; padding:18px; border-radius:18px; border:none; margin-bottom:20px; box-shadow:0 5px 15px rgba(0,0,0,0.05);" placeholder="🔍 Chercher une sourate..." oninput="searchS(this.value)">
        <div id="surah-list">Chargement...</div>
    </div>

    <div id="p-guide" class="container">
        <img src="https://www.nospetitsmusulmans.com/wp-content/uploads/2019/02/les-ablutions-etapes.jpg" style="width:100%; border-radius:25px; margin-bottom:20px;">
        <div class="card"><b>1. L'intention & Mains</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
        <div class="card"><b>2. Bouche & Nez (3x)</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
        <div class="card"><b>3. Visage (3x)</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
        <div class="card"><b>4. Bras (3x)</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
        <div class="card"><b>5. Tête & Oreilles (1x)</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
        <div class="card"><b>6. Pieds (3x)</b><i class="fas fa-check-circle" style="color:var(--accent)"></i></div>
    </div>

    <div id="p-time" class="container">
        <div class="card"><b>Fajr</b><span id="t1" style="color:var(--primary)">--:--</span></div>
        <div class="card" style="background: #f0edff;"><b>Dhuhr</b><span id="t2" style="color:var(--primary)">--:--</span></div>
        <div class="card"><b>Asr</b><span id="t3" style="color:var(--primary)">--:--</span></div>
        <div class="card"><b>Maghrib</b><span id="t4" style="color:var(--primary)">--:--</span></div>
        <div class="card"><b>Isha</b><span id="t5" style="color:var(--primary)">--:--</span></div>
    </div>

    <div id="p-read" class="container">
        <div id="quran-text">Sélectionnez une sourate</div>
        <div style="display:flex; justify-content:center; align-items:center; gap:30px;">
            <button onclick="skipS(-1)" style="background:none; border:none; font-size:30px; color:var(--text);"><i class="fas fa-backward"></i></button>
            <button class="btn-play" id="play-btn" onclick="toggleAud()"><i class="fas fa-play"></i></button>
            <button onclick="skipS(1)" style="background:none; border:none; font-size:30px; color:var(--text);"><i class="fas fa-forward"></i></button>
        </div>
    </div>

    <div id="p-settings" class="container">
        <div class="card" style="display:block">
            <b>📍 Changer de Ville</b>
            <input type="text" id="city-in" placeholder="Ex: Lyon" style="width:100%; padding:12px; margin-top:10px; border-radius:12px; border:2px solid #eee;" onchange="getTimes()">
        </div>
        <div class="card">
            <div><b>🔔 Notifications</b><span class="perm-info">Crédit : Autorise les alertes Adhan.</span></div>
            <input type="checkbox" class="ios-switch" checked>
        </div>
        <div class="card">
            <div><b>🌍 Localisation</b><span class="perm-info">Crédit : Calcul précis des horaires.</span></div>
            <input type="checkbox" class="ios-switch" checked>
        </div>
        <div class="card"><b>🌙 Mode Sombre</b><input type="checkbox" class="ios-switch" onchange="document.body.classList.toggle('dark-mode')"></div>
    </div>
</main>

<nav>
    <div class="nav-item active-nav" onclick="tab('home', this)"><i class="fas fa-book"></i>Coran</div>
    <div class="nav-item" onclick="tab('guide', this)"><i class="fas fa-faucet"></i>Ablutions</div>
    <div class="nav-item" onclick="tab('time', this)"><i class="fas fa-clock"></i>Heures</div>
    <div class="nav-item" onclick="tab('settings', this)"><i class="fas fa-gear"></i>Réglages</div>
</nav>

<audio id="player"></audio>

<script>
    let sCache = []; let curId = 1; const aud = document.getElementById('player');

    window.onload = () => {
        setTimeout(() => { document.getElementById('splash').style.transform = 'translateY(-100%)'; }, 2000);
        getTimes(); loadS();
    };

    function tab(n, el) {
        document.querySelectorAll('.container').forEach(c => c.classList.remove('active'));
        document.getElementById('p-' + n).classList.add('active');
        document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active-nav'));
        el.classList.add('active-nav');
        document.getElementById('view-title').innerText = el.innerText;
    }

    async function getTimes() {
        const c = document.getElementById('city-in').value || "Meximieux";
        document.getElementById('city-tag').innerHTML = `<i class="fas fa-location-arrow"></i> ${c}, FR`;
        const r = await fetch(`https://api.aladhan.com/v1/timingsByCity?city=${c}&country=France&method=2`);
        const d = await r.json();
        const t = d.data.timings;
        document.getElementById('t1').innerText = t.Fajr; document.getElementById('t2').innerText = t.Dhuhr;
        document.getElementById('t3').innerText = t.Asr; document.getElementById('t4').innerText = t.Maghrib;
        document.getElementById('t5').innerText = t.Isha;
    }

    async function loadS() {
        const r = await fetch('https://api.alquran.cloud/v1/surah');
        const d = await r.json(); sCache = d.data;
        renderS(sCache);
    }

    function renderS(list) {
        let h = "";
        list.forEach(s => {
            h += `<div class="card" onclick="playS(${s.number},'${s.englishName}')">
                    <span>${s.number}. ${s.englishName}</span><i class="fas fa-play" style="color:var(--primary)"></i>
                  </div>`;
        });
        document.getElementById('surah-list').innerHTML = h;
    }

    function searchS(v) {
        renderS(sCache.filter(s => s.englishName.toLowerCase().includes(v.toLowerCase())));
    }

    async function playS(id, name) {
        curId = id; tab('read', document.querySelectorAll('.nav-item')[0]);
        document.getElementById('view-title').innerText = name;
        aud.src = `https://server8.mp3quran.net/afs/${id.toString().padStart(3, '0')}.mp3`;
        aud.play();
        document.getElementById('play-btn').innerHTML = '<i class="fas fa-pause"></i>';
        const r = await fetch(`https://api.alquran.cloud/v1/surah/${id}/fr.hamidullah`);
        const d = await r.json();
        document.getElementById('quran-text').innerHTML = d.data.ayahs.map(a => a.text).join("<br><br>");
    }

    function toggleAud() {
        if(aud.paused) { aud.play(); document.getElementById('play-btn').innerHTML = '<i class="fas fa-pause"></i>'; }
        else { aud.pause(); document.getElementById('play-btn').innerHTML = '<i class="fas fa-play"></i>'; }
    }

    function skipS(d) {
        curId += d; if(curId<1) curId=114; if(curId>114) curId=1;
        const s = sCache.find(x => x.number === curId);
        playS(curId, s.englishName);
    }
</script>
</body>
</html>

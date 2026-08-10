# Naswadi-information-Portal-
આ પોર્ટલ નસવાડી ગામની  કોઈપણ જાણકારી  મેળવવા માટે બનાવવામાં આવેલ છે
<!DOCTYPE html>
<html lang="gu">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>નસવાડી માહિતી પોર્ટલ</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, "Noto Sans Gujarati", sans-serif;
    }

    body {
      background: #f5f7fb;
      color: #222;
    }

    /* Header */
    header {
      background: linear-gradient(135deg, #075e54, #0b8f68);
      color: white;
      padding: 18px 16px 28px;
      border-radius: 0 0 25px 25px;
    }

    .top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 22px;
    }

    .logo {
      font-size: 22px;
      font-weight: bold;
    }

    .menu {
      font-size: 25px;
      cursor: pointer;
    }

    .hero h1 {
      font-size: 28px;
      margin-bottom: 8px;
    }

    .hero p {
      font-size: 15px;
      opacity: .9;
    }

    /* Search */
    .search-box {
      margin: -22px 16px 20px;
      background: white;
      padding: 6px;
      border-radius: 15px;
      box-shadow: 0 5px 20px rgba(0,0,0,.12);
      display: flex;
    }

    .search-box input {
      width: 100%;
      border: none;
      outline: none;
      padding: 13px;
      font-size: 15px;
    }

    .search-box button {
      border: none;
      background: #0b8f68;
      color: white;
      border-radius: 11px;
      padding: 0 16px;
      font-size: 18px;
    }

    /* Main */
    main {
      padding: 0 16px 90px;
    }

    .section-title {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 22px 0 12px;
    }

    .section-title h2 {
      font-size: 19px;
    }

    .section-title span {
      color: #0b8f68;
      font-size: 13px;
    }

    /* Cards */
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .card {
      background: white;
      border-radius: 17px;
      padding: 18px 12px;
      text-align: center;
      box-shadow: 0 3px 12px rgba(0,0,0,.06);
      transition: .2s;
    }

    .card:active {
      transform: scale(.97);
    }

    .icon {
      width: 48px;
      height: 48px;
      margin: auto;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 25px;
      background: #e7f7f1;
      margin-bottom: 10px;
    }

    .card h3 {
      font-size: 15px;
      margin-bottom: 4px;
    }

    .card p {
      color: #777;
      font-size: 12px;
    }

    /* News */
    .news {
      background: white;
      border-radius: 16px;
      margin-bottom: 12px;
      padding: 14px;
      box-shadow: 0 3px 12px rgba(0,0,0,.06);
    }

    .news-top {
      display: flex;
      gap: 10px;
    }

    .news-img {
      width: 75px;
      height: 65px;
      background: linear-gradient(135deg,#0b8f68,#72d6ae);
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 28px;
      flex-shrink: 0;
    }

    .news h3 {
      font-size: 15px;
      line-height: 1.4;
      margin-bottom: 6px;
    }

    .news small {
      color: #888;
    }

    /* Important contacts */
    .contact {
      background: white;
      border-radius: 15px;
      padding: 14px;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 13px;
      box-shadow: 0 3px 12px rgba(0,0,0,.05);
    }

    .contact-icon {
      width: 45px;
      height: 45px;
      background: #fff0e5;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
    }

    .contact h3 {
      font-size: 15px;
    }

    .contact p {
      font-size: 13px;
      color: #777;
      margin-top: 3px;
    }

    /* Bottom Navigation */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      height: 68px;
      background: white;
      display: flex;
      justify-content: space-around;
      align-items: center;
      box-shadow: 0 -3px 15px rgba(0,0,0,.1);
      z-index: 10;
    }

    .nav-item {
      text-align: center;
      color: #777;
      font-size: 11px;
    }

    .nav-item div {
      font-size: 21px;
      margin-bottom: 3px;
    }

    .nav-item.active {
      color: #0b8f68;
      font-weight: bold;
    }

    footer {
      text-align: center;
      color: #888;
      font-size: 12px;
      padding: 15px;
    }

    @media (min-width: 700px) {
      main {
        max-width: 900px;
        margin: auto;
      }

      .grid {
        grid-template-columns: repeat(4, 1fr);
      }

      header {
        padding-left: calc((100% - 900px)/2);
        padding-right: calc((100% - 900px)/2);
      }

      .search-box {
        max-width: 700px;
        margin-left: auto;
        margin-right: auto;
      }
    }
  </style>
</head>

<body>

<header>
  <div class="top">
    <div class="logo">🏹 નસવાડી</div>
    <div class="menu">☰</div>
  </div>

  <div class="hero">
    <h1>નસવાડી માહિતી પોર્ટલ</h1>
    <p>નસવાડીની તમામ જરૂરી માહિતી એક જ જગ્યાએ</p>
  </div>
</header>

<div class="search-box">
  <input type="text" id="search" placeholder="માહિતી શોધો...">
  <button onclick="searchData()">🔍</button>
</div>

<main>

  <!-- Categories -->
  <div class="section-title">
    <h2>મુખ્ય વિભાગો</h2>
    <span>બધું જુઓ</span>
  </div>

  <div class="grid">

    <div class="card">
      <div class="icon">📰</div>
      <h3>સ્થાનિક સમાચાર</h3>
      <p>નસવાડીના તાજા સમાચાર</p>
    </div>

    <div class="card">
      <div class="icon">🏛️</div>
      <h3>સરકારી કચેરી</h3>
      <p>કચેરી અને અધિકારીઓ</p>
    </div>

    <div class="card">
      <div class="icon">🏫</div>
      <h3>શાળા & કોલેજ</h3>
      <p>શૈક્ષણિક માહિતી</p>
    </div>

    <div class="card">
      <div class="icon">🏥</div>
      <h3>આરોગ્ય</h3>
      <p>હોસ્પિટલ અને દવાખાના</p>
    </div>

    <div class="card">
      <div class="icon">📋</div>
      <h3>સરકારી યોજનાઓ</h3>
      <p>યોજના અને લાભ</p>
    </div>

    <div class="card">
      <div class="icon">🛍️</div>
      <h3>સ્થાનિક વ્યવસાય</h3>
      <p>દુકાન અને બિઝનેસ</p>
    </div>

    <div class="card">
      <div class="icon">📍</div>
      <h3>મહત્વના સ્થળો</h3>
      <p>Google Map માહિતી</p>
    </div>

    <div class="card">
      <div class="icon">📞</div>
      <h3>મહત્વના નંબર</h3>
      <p>જરૂરી સંપર્ક માહિતી</p>
    </div>

  </div>

  <!-- News -->
  <div class="section-title">
    <h2>📰 તાજા સમાચાર</h2>
    <span>બધા સમાચાર</span>
  </div>

  <div class="news">
    <div class="news-top">
      <div class="news-img">📰</div>
      <div>
        <h3>નસવાડીના સ્થાનિક સમાચાર અહીં જોવા મળશે</h3>
        <small>આજે • નસવાડી</small>
      </div>
    </div>
  </div>

  <div class="news">
    <div class="news-top">
      <div class="news-img">📢</div>
      <div>
        <h3>સરકારી યોજના અને મહત્વની જાહેરાતો</h3>
        <small>અપડેટ • નસવાડી</small>
      </div>
    </div>
  </div>

  <!-- Contacts -->
  <div class="section-title">
    <h2>📞 મહત્વના સંપર્ક</h2>
  </div>

  <div class="contact">
    <div class="contact-icon">🚓</div>
    <div>
      <h3>પોલીસ</h3>
      <p>નસવાડી પોલીસ સ્ટેશન</p>
    </div>
  </div>

  <div class="contact">
    <div class="contact-icon">🏥</div>
    <div>
      <h3>આરોગ્ય કેન્દ્ર</h3>
      <p>નસવાડી આરોગ્ય સેવા</p>
    </div>
  </div>

  <div class="contact">
    <div class="contact-icon">🏛️</div>
    <div>
      <h3>સરકારી કચેરી</h3>
      <p>નસવાડી તાલુકા કચેરી</p>
    </div>
  </div>

  <footer>
    © 2026 Neswadi Information Portal
    <br>
    નસવાડીની માહિતી • નસવાડી માટે
  </footer>

</main>

<!-- Bottom Navigation -->
<div class="bottom-nav">

  <div class="nav-item active">
    <div>🏠</div>
    હોમ
  </div>

  <div class="nav-item">
    <div>📰</div>
    સમાચાર
  </div>

  <div class="nav-item">
    <div>📍</div>
    સ્થળો
  </div>

  <div class="nav-item">
    <div>📞</div>
    સંપર્ક
  </div>

</div>

<script>
  function searchData() {
    const query = document.getElementById("search").value.trim();

    if (query === "") {
      alert("કૃપા કરીને કંઈક શોધો.");
    } else {
      alert("🔍 તમે શોધ્યું: " + query);
    }
  }
</script>

</body>
</html>

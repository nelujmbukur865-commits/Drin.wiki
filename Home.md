<!DOCTYPE html>
<html lang="sq">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Projekti im ne TIK</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
      color: #333;
    }
    header {
      background: linear-gradient(135deg, #1abc9c, #3498db);
      color: white;
      padding: 25px;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    .hero {
      background: linear-gradient(135deg, #2980b9, #6dd5fa);
      color: white;
      padding: 60px 20px;
      text-align: center;
    }
    .hero img {
      margin-top: 20px;
      max-width: 220px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    .content {
      padding: 40px 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }
    .card:hover {
      transform: scale(1.03);
    }
    footer {
      background-color: #2c3e50;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Projekti im ne TIK</h1>
    <p style="margin-top:10px; max-width:800px; margin-left:auto; margin-right:auto; font-size:16px;">
      Matematika eshte nje lende shume e rendesishme qe na ndihmon te zhvillojme mendimin logjik dhe aftesine per te zgjidhur probleme. Ne klasen e 7-te, nxenesit mesojne tema te reja qe perdoren si ne shkolle ashtu edhe ne jeten e perditshme.
    </p>
    <nav>
      <a href="#">Kreu</a>
      <a href="#rreth">Rreth Nesh</a>
      <a href="#">Kontakt</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Homepage e thjeshte ne HTML</h2>
    <p>Kjo faqe eshte krijuar si projekt per lenden TIK ne klasen e 7-te.</p>
    <button onclick="document.getElementById('meso').scrollIntoView({ behavior: 'smooth' });" style="padding:10px 20px; font-size:16px; border:none; border-radius:20px; cursor:pointer;">Meso me shume</button>
    <br />
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Internet_of_Things.jpg/320px-Internet_of_Things.jpg" alt="Teknologjia dhe Interneti" />
    <div style="margin-top:15px; font-size:18px;">💻 📱 🌐</div>
  </section>

  <section id="meso" class="content">
    <div class="card">
      <h3>Pyetje rreth Internetit</h3>
      <ol>
        <li>Çfare eshte Interneti?</li>
        <li>Çfare eshte nje website?</li>
        <li>Çfare eshte browser-i?</li>
        <li>Per cfare sherben email-i?</li>
        <li>Çfare eshte nje link?</li>
      </ol>
      <p><strong>Ploteso fjaline:</strong></p>
      <ul>
        <li>Interneti perdoret per ________________________.</li>
        <li>Per te hapur faqe interneti perdorim __________________.</li>
      </ul>
    </div>
    </div>

    <div class="card">
      <h3>Terma te Internetit</h3>
      <ul style="padding-left:18px;">
        <li><strong>Server</strong> – kompjuter qe ruan dhe dergon faqe interneti</li>
        <li><strong>IP Address</strong> – numer identifikues i nje pajisjeje ne internet</li>
        <li><strong>Wi-Fi</strong> – lidhje pa kabllo me internetin</li>
        <li><strong>Cloud</strong> – ruajtje e te dhenave online</li>
        <li><strong>Download</strong> – shkarkim i materialeve nga interneti</li>
      </ul>
    </div>
    <div class="card">
      <h3>Ushtrime me alternativa</h3>
      <p><strong>1. Cili nga keto eshte browser?</strong></p>
      <p>A) Word &nbsp;&nbsp; B) Chrome &nbsp;&nbsp; C) Excel</p>

      <p><strong>2. Cila pajisje perdoret per tu lidhur ne internet?</strong></p>
      <p>A) Printer &nbsp;&nbsp; B) Monitor &nbsp;&nbsp; C) Modem</p>

      <p><strong>3. Cili sherbim perdoret per dergimin e mesazheve elektronike?</strong></p>
      <p>A) Email &nbsp;&nbsp; B) Kamera &nbsp;&nbsp; C) Llogaritese</p>

      <p><strong>4. Cili nga keto eshte rrjet pa kabllo?</strong></p>
      <p>A) USB &nbsp;&nbsp; B) Wi-Fi &nbsp;&nbsp; C) DVD</p>
    </div>

  <section class="content" id="rreth">
    <div class="card">
      <h3>Rreth Nesh</h3>
      <p>Kjo homepage eshte krijuar nga nje nxenes i klases se 7-te per lenden TIK.</p>
      <ul style="padding-left:18px;">
        <li>✔ HTML per strukture</li>
        <li>✔ CSS per dizajn</li>
        <li>✔ Ide edukative</li>
      </ul>
    </div>
    <div class="card">
      <h3>Pse eshte i rendesishem Interneti?</h3>
      <p>Interneti na ndihmon te mesojme, te komunikojme dhe te gjejme informacion shpejt.</p>
    </div>
    <div class="card">
      <h3>HTML</h3>
      <p>HTML perdoret per te krijuar strukturen e faqes se internetit.</p>
    </div>
    <div class="card">
      <h3>CSS</h3>
      <p>CSS perdoret per ngjyrat, formatimin dhe pamjen e faqes.</p>
    </div>
    <div class="card">
      <h3>Homepage</h3>
      <p>Homepage eshte faqja kryesore e nje website-i.</p>
    </div>
  </section>

  <footer>
    <p>Punoi: Berti | Klasa: VII | Lenda: TIK</p>
  </footer>

</body>
</html>


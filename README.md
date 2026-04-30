<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meri Website</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Segoe UI', sans-serif;
      background: #ffffff;
      color: #222;
    }

    /* NAVBAR */
    nav {
      background: #fff;
      padding: 18px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 15px rgba(0,0,0,0.08);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    nav .logo {
      font-size: 22px;
      font-weight: 700;
      color: #6c63ff;
    }
    nav ul {
      list-style: none;
      display: flex;
      gap: 30px;
    }
    nav ul a {
      text-decoration: none;
      color: #555;
      font-size: 15px;
      transition: color 0.3s;
    }
    nav ul a:hover { color: #6c63ff; }

    /* HERO */
    .hero {
      min-height: 90vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 40px 20px;
      background: linear-gradient(135deg, #f5f3ff 0%, #ffffff 100%);
    }
    .hero h1 {
      font-size: 52px;
      font-weight: 800;
      color: #1a1a2e;
      line-height: 1.2;
      animation: fadeUp 0.8s ease forwards;
    }
    .hero h1 span { color: #6c63ff; }
    .hero p {
      font-size: 18px;
      color: #666;
      margin: 20px 0 35px;
      max-width: 500px;
      animation: fadeUp 1s ease forwards;
    }
    .btn {
      background: #6c63ff;
      color: white;
      padding: 14px 36px;
      border-radius: 50px;
      text-decoration: none;
      font-size: 16px;
      font-weight: 600;
      transition: all 0.3s;
      box-shadow: 0 8px 25px rgba(108,99,255,0.3);
      animation: fadeUp 1.2s ease forwards;
    }
    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 30px rgba(108,99,255,0.4);
    }

    /* CARDS SECTION */
    .cards {
      padding: 80px 40px;
      text-align: center;
      background: #fff;
    }
    .cards h2 {
      font-size: 36px;
      color: #1a1a2e;
      margin-bottom: 50px;
    }
    .card-grid {
      display: flex;
      gap: 25px;
      justify-content: center;
      flex-wrap: wrap;
    }
    .card {
      background: #fafafa;
      border-radius: 20px;
      padding: 35px 25px;
      width: 260px;
      transition: all 0.3s;
      border: 1px solid #eee;
    }
    .card:hover {
      transform: translateY(-8px);
      box-shadow: 0 20px 50px rgba(0,0,0,0.08);
    }
    .card .icon { font-size: 40px; margin-bottom: 15px; }
    .card h3 { color: #1a1a2e; margin-bottom: 10px; }
    .card p { color: #888; font-size: 14px; line-height: 1.6; }

    /* FOOTER */
    footer {
      background: #1a1a2e;
      color: #aaa;
      text-align: center;
      padding: 30px;
      font-size: 14px;
    }

    /* ANIMATION */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to   { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <nav>
    <div class="logo">✦ MyBrand</div>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <section class="hero" id="home">
    <h1>Namaste! Main Hun <span>Aapka Naam</span></h1>
    <p>Yahan aap apna kaam, portfolio ya business showcase kar sakte ho</p>
    <a href="#services" class="btn">Explore Karo →</a>
  </section>

  <section class="cards" id="services">
    <h2>Meri Services</h2>
    <div class="card-grid">
      <div class="card">
        <div class="icon">🎨</div>
        <h3>Design</h3>
        <p>Clean aur modern design jo aapke brand ko represent kare</p>
      </div>
      <div class="card">
        <div class="icon">💻</div>
        <h3>Development</h3>
        <p>Fast aur responsive websites jo har device pe acchi lage</p>
      </div>
      <div class="card">
        <div class="icon">📈</div>
        <h3>Growth</h3>
        <p>Digital presence badhao aur apna business grow karo</p>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2025 MyBrand — Banaya gaya ❤️ se</p>
  </footer>

</body>
</html>

# Bihari-Thekuee-Wala
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bihari Thekuee Wala</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Kalam:wght@400;700&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box;}
    body{
      font-family:'Poppins',sans-serif;
      background:#fff7ee;
      color:#3b2a1a;
    }
    header{
      background:linear-gradient(135deg,#8d3c1d,#d97706);
      color:#fff;
      padding:60px 20px;
      text-align:center;
    }
    header h1{
      font-family:'Kalam',cursive;
      font-size:3rem;
      margin-bottom:10px;
    }
    header p{font-size:1.2rem;}

    nav{
      background:#3b2a1a;
      display:flex;
      justify-content:center;
      gap:30px;
      padding:15px;
    }
    nav a{
      color:#fff;
      text-decoration:none;
      font-weight:500;
    }

    section{padding:60px 20px;max-width:1200px;margin:auto;}
    .section-title{
      text-align:center;
      font-family:'Kalam',cursive;
      font-size:2.2rem;
      margin-bottom:40px;
      color:#8d3c1d;
    }

    .items{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:30px;
      justify-items:center;
    }

    .card{
      background:#fff;
      width:220px;
      height:220px;
      border-radius:25px;
      box-shadow:0 10px 25px rgba(0,0,0,0.15);
      padding:15px;
      display:flex;
      flex-direction:column;
      align-items:center;
      justify-content:space-between;
      transition:transform 0.3s, box-shadow 0.3s;
    }
    .card:hover{
      transform:translateY(-8px);
      box-shadow:0 18px 35px rgba(0,0,0,0.25);
    }
    .card img{
      width:100%;
      height:120px;
      object-fit:cover;
      border-radius:18px;
      border:2px dashed #d97706;
    }
    .card h3{
      font-family:'Kalam',cursive;
      font-size:1.3rem;
      margin-top:8px;
    }

    .upload-box{
      margin-top:15px;
      font-size:0.8rem;
    }

    .about{
      background:#fff1e0;
      border-radius:30px;
      padding:40px;
      line-height:1.8;
      box-shadow:0 8px 20px rgba(0,0,0,0.1);
    }

    footer{
      background:#3b2a1a;
      color:#fff;
      text-align:center;
      padding:20px;
      margin-top:60px;
    }

    .tagline{
      font-family:'Kalam',cursive;
      font-size:1.1rem;
      margin-top:8px;
    }

    button{
      background:#d97706;
      border:none;
      color:#fff;
      padding:8px 16px;
      border-radius:20px;
      cursor:pointer;
      font-size:0.9rem;
    }
    button:hover{background:#b45309;}
  </style>
</head>
<body>

<header>
  <div style="background:#ffd700;color:#3b2a1a;padding:10px;border-radius:20px;display:inline-block;margin-bottom:15px;font-family:'Kalam',cursive;">
    🪔 Chhath Puja Special – Shuddh Desi Ghee Thekua 🪔
  </div>
  <h1>Bihari Thekuee Wala</h1>
  <p class="tagline">"Bihar ke swaad, ghar jaisa pyaar"</p>
  <div style="margin-top:15px;">
    <button onclick="setLang('hi')">हिंदी</button>
    <button onclick="setLang('en')">English</button>
  </div>
</header>

<nav>
  <a href="#items">Hamaar Special</a>
  <a href="#contact">Order Now</a>
</nav>

<section id="items">
  <h2 class="section-title">Hamaar Special – Bihari Thekua</h2>
  <div class="items">

    <div class="card">
      <img src="thekua.jpg" alt="Cheeni Wala Thekua" />
      <h3>Cheeni Wala Thekua</h3>
      <p style="font-size:0.85rem;color:#8d3c1d;">₹400 / Kg</p>
    </div>

    <div class="card">
      <img src="thekua2.jpg" alt="Gud Wala Thekua" />
      <h3>Gud Wala Thekua</h3>
      <p style="font-size:0.85rem;color:#8d3c1d;">₹500 / Kg</p>
    </div>

    <div class="card">
      <img src="bihari-food.jpg" alt="Bihari Food" />
      <h3>All India Delivery</h3>
      <p style="font-size:0.8rem;">Safe Packing • Fresh Taste</p>
    </div>

  </div>
</section>



<section id="contact">
  <h2 class="section-title">Order Thekua on WhatsApp</h2>
  <div class="about" style="text-align:center;">
    <p style="font-size:1.1rem;">📞 WhatsApp: +91 9548127351</p>
    <p style="margin:10px 0;font-weight:600;">🚚 All India Delivery Available</p>
    <a href="https://wa.me/919548127351?text=Namaste%20Bihari%20Thekuee%20Wala,%20mujhe%20Thekua%20order%20karna%20hai" target="_blank">
      <button style="font-size:1rem;padding:12px 24px;">📲 Order on WhatsApp</button>
    </a>
  </div>
</section>

<section id="reviews">
  <h2 class="section-title">Customer Reviews</h2>
  <div class="items">
    <div class="card"><p>⭐⭐⭐⭐⭐</p><p>"Bilkul ghar jaisa swaad. Best Thekua!"</p><p>- Ramesh, Patna</p></div>
    <div class="card"><p>⭐⭐⭐⭐⭐</p><p>"Packing aur taste dono superb."</p><p>- Pooja, Delhi</p></div>
    <div class="card"><p>⭐⭐⭐⭐⭐</p><p>"Chhath ke liye perfect Thekua."</p><p>- Amit, Mumbai</p></div>
  </div>
</section>

<footer>
  <p>© 2025 Bihari Thekuee Wala | Made with ❤️ in Bihar</p>
  <p style="font-size:0.85rem;margin-top:5px;">Owner / Admin: Arpit Bala Saini (Known as Entertainer Vlogger)</p>
</footer>

<script>
  function setLang(lang){
    if(lang==='hi'){
      document.querySelector('.tagline').innerText='"बिहार के स्वाद, घर जैसा प्यार"';
    }else{
      document.querySelector('.tagline').innerText='"Taste of Bihar, love of home"';
    }
  }
</script>

</body>
</html>

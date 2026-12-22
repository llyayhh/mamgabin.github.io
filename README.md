<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gabin Manis - Cookies & Cream dan Chocolate</title>
  
  <!-- Memuat Font Lucu dari Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Nunito', sans-serif;
      background-color: #F5EBE0; /* Coklat soft utama */
      color: #4A3525;            /* Coklat tua untuk teks agar jelas terbaca */
      line-height: 1.6;
    }

    h1, h2, h3 {
      font-family: 'Bagel Fat One', cursive;
      letter-spacing: 0.5px;
      font-weight: 400;
    }

    /* Navbar */
    .navbar {
      background-color: #D5BDAF; /* Soft Mocha */
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 2rem;
      padding: 1rem;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 6px rgba(74, 53, 37, 0.1);
    }

    .navbar a {
      color: #4A3525; /* Teks coklat tua agar kontras (bukan putih) */
      text-decoration: none;
      font-weight: 700;
      font-size: 16px;
      transition: color 0.3s;
    }

    .navbar a:hover {
      color: #FFFFFF;
    }

    /* Container Utama */
    .container {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem 1.5rem;
    }

    .section-title {
      font-size: 28px;
      margin-bottom: 1.5rem;
      text-align: center;
      color: #4A3525;
    }

    /* Grid Produk */
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }

    .product {
      background-color: #FFFFFF;
      border: 2px solid #D5BDAF;
      border-radius: 16px;
      padding: 1.25rem;
      text-align: center;
      box-shadow: 0 4px 12px rgba(74, 53, 37, 0.08);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .product-image {
      width: 100%;
      height: 220px;
      object-fit: cover;
      border-radius: 12px;
      margin-bottom: 1rem;
      background-color: #EDE0D4;
    }

    .product h3 {
      font-size: 22px;
      margin-bottom: 0.5rem;
      color: #4A3525;
    }

    .description {
      font-size: 14px;
      color: #6B4F3B;
      margin-bottom: 1rem;
    }

    .price {
      font-size: 20px;
      font-weight: 700;
      color: #8C5A3C;
      margin-bottom: 1rem;
    }

    /* Tombol */
    .buttons {
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .btn-wa {
      padding: 0.75rem 1rem;
      font-family: 'Nunito', sans-serif;
      font-size: 15px;
      font-weight: 700;
      color: #FFFFFF;
      background-color: #6F4E37; /* Coffee Brown gelap agar menonjol */
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: background-color 0.3s;
    }

    .btn-wa:hover {
      background-color: #4A3525;
    }

    .btn-cart {
      padding: 0.65rem 1rem;
      font-family: 'Nunito', sans-serif;
      font-size: 14px;
      font-weight: 700;
      color: #4A3525;
      background-color: #DDB892; /* Caramel Soft */
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: background-color 0.3s;
    }

    .btn-cart:hover {
      background-color: #D5BDAF;
    }

    /* Footer */
    footer {
      background-color: #D5BDAF;
      color: #4A3525;
      padding: 1.5rem;
      text-align: center;
      margin-top: 3rem;
      font-weight: 600;
    }

    footer a {
      color: #4A3525;
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <header>
    <nav class="navbar">
      <a href="#home">Home</a>
      <a href="#menu">Menu Gabin</a>
      <a href="#tentang">Tentang</a>
      <a href="#kontak">Kontak</a>
    </nav>
  </header>

  <!-- Katalog Produk -->
  <div class="container" id="menu">
    <h2 class="section-title">Menu Gabin Favorit</h2>
    
    <div class="products">
      <!-- Produk 1: Cookies and Cream -->
      <div class="product">
        <div>
          <!-- Ganti 'gabin-oreo.jpg' sesuai nama file foto di foldermu -->
          <img src="gabin-oreo.jpg" alt="Cookies and Cream Gabin" class="product-image">
          <h3>Cookies & Cream Gabin</h3>
          <p class="description">
            Renyah di luar, lumer di dalam! Gabin dengan isian fla susu creamy dan melimpahnya remahan biskuit cookies & cream.
          </p>
        </div>
        <div>
          <p class="price">Rp10.000</p>
          <div class="buttons">
            <button class="btn-wa" onclick="pesanWA('Cookies & Cream Gabin', 10000)">Pesan via WhatsApp</button>
            <button class="btn-cart" onclick="tambahKeranjang('Cookies & Cream Gabin')">+ Keranjang</button>
          </div>
        </div>
      </div>

      <!-- Produk 2: Chocolate Choco -->
      <div class="product">
        <div>
          <!-- Ganti 'gabin-coklat.jpg' sesuai nama file foto di foldermu -->
          <img src="gabin-coklat.jpg" alt="Chocolate Choco Gabin" class="product-image">
          <h3>Chocolate Choco Gabin</h3>
          <p class="description">
            Dobel cokelatnya, dobel nikmatnya! Biskuit gabin renyah dengan isian krim cokelat lembut, ditambah topping wafer Chocolatos.
          </p>
        </div>
        <div>
          <p class="price">Rp10.000</p>
          <div class="buttons">
            <button class="btn-wa" onclick="pesanWA('Chocolate Choco Gabin', 10000)">Pesan via WhatsApp</button>
            <button class="btn-cart" onclick="tambahKeranjang('Chocolate Choco Gabin')">+ Keranjang</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer id="kontak">
    <p>&copy; 2026 Gabin Manis. All rights reserved. | <a href="#">Syarat & Ketentuan</a></p>
  </footer>

  <!-- Script Tombol WhatsApp -->
  <script>
    function pesanWA(namaProduk, harga) {
      const nomorWA = "6281929770840"; // Ganti dengan nomor WA-mu (awali 62)
      const teks = `Halo kak, saya mau pesan *${namaProduk}* (Rp${harga.toLocaleString('id-ID')}).`;
      window.open(`https://wa.me{nomorWA}?text=${encodeURIComponent(teks)}`, '_blank');
    }

    function tambahKeranjang(namaProduk) {
      alert(namaProduk + " berhasil ditambahkan ke keranjang!");
    }
  </script>

</body>
</html>

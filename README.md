<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MamGabin - Cookies & Cream dan Chocolate</title>
  
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Nunito', sans-serif;
      background-color: #F5EBE0;
      color: #4A3525;
      line-height: 1.6;
    }
    h1, h2, h3 {
      font-family: 'Bagel Fat One', cursive;
      font-weight: 400;
      letter-spacing: 0.5px;
    }

    /* Navbar */
    .navbar {
      background-color: #D5BDAF;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 1.5rem;
      padding: 1rem;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 6px rgba(74, 53, 37, 0.1);
    }
    .navbar a {
      color: #4A3525;
      text-decoration: none;
      font-weight: 700;
      font-size: 16px;
    }
    .navbar a:hover { color: #FFFFFF; }

    /* Header Toko */
    .hero {
      text-align: center;
      padding: 2.5rem 1.5rem 1rem;
    }
    .hero h1 { font-size: 36px; color: #4A3525; }
    .hero p { color: #6B4F3B; margin-top: 0.5rem; }

    /* Container & Produk */
    .container { max-width: 960px; margin: 0 auto; padding: 1.5rem; }
    .section-title { font-size: 26px; margin-bottom: 1.5rem; text-align: center; }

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
    .product h3 { font-size: 22px; margin-bottom: 0.5rem; }
    .description { font-size: 14px; color: #6B4F3B; margin-bottom: 1rem; }
    .price { font-size: 20px; font-weight: 700; color: #8C5A3C; margin-bottom: 1rem; }

    /* Tombol */
    .buttons { display: flex; flex-direction: column; gap: 0.5rem; }
    button {
      font-family: 'Nunito', sans-serif;
      font-weight: 700;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.2s;
    }
    .btn-wa { padding: 0.75rem; font-size: 15px; color: #FFF; background-color: #6F4E37; }
    .btn-wa:hover { background-color: #4A3525; }
    .btn-cart { padding: 0.65rem; font-size: 14px; color: #4A3525; background-color: #DDB892; }
    .btn-cart:hover { background-color: #D5BDAF; }

    /* Kotak Keranjang & Tentang */
    .box-section {
      background-color: #EDE0D4;
      border: 2px solid #D5BDAF;
      border-radius: 16px;
      padding: 1.5rem;
      margin-top: 2rem;
      text-align: center;
    }
    #daftar-keranjang { margin: 1rem 0; font-weight: 700; }

    footer {
      background-color: #D5BDAF;
      color: #4A3525;
      padding: 1.5rem;
      text-align: center;
      margin-top: 3rem;
      font-weight: 700;
    }
  </style>
</head>
<body>

  <header>
    <nav class="navbar">
      <a href="#home">Home</a>
      <a href="#menu">Menu Gabin</a>
      <a href="#keranjang">Keranjang (<span id="jumlah-item">0</span>)</a>
      <a href="#tentang">Tentang</a>
    </nav>
  </header>

  <div class="hero" id="home">
    <h1>MamGabin</h1>
    <p>Renyah di luar, lumer di dalam — camilan gabin manis homemade!</p>
  </div>

  <div class="container" id="menu">
    <h2 class="section-title">Menu Gabin Favorit</h2>
    
    <div class="products">
      <!-- Produk 1 -->
      <div class="product">
        <div>
          <img src="gabin-oreo.jpg" alt="Cookies and Cream Gabin" class="product-image">
          <h3>Cookies & Cream Gabin</h3>
          <p class="description">
            Renyah di luar, lumer di dalam! Gabin dengan isian fla susu creamy dan melimpahnya remahan biskuit cookies & cream.
          </p>
        </div>
        <div>
          <p class="price">Rp10.000</p>
          <div class="buttons">
            <button class="btn-wa" onclick="pesanLangsung('Cookies & Cream Gabin', 10000)">Pesan via WhatsApp</button>
            <button class="btn-cart" onclick="tambahKeranjang('Cookies & Cream Gabin', 10000)">+ Keranjang</button>
          </div>
        </div>
      </div>

      <!-- Produk 2 -->
      <div class="product">
        <div>
          <img src="gabin-coklat.jpg" alt="Chocolate Choco Gabin" class="product-image">
          <h3>Chocolate Choco Gabin</h3>
          <p class="description">
            Dobel cokelatnya, dobel nikmatnya! Biskuit gabin renyah dengan isian krim cokelat lembut, ditambah topping wafer Chocolatos.
          </p>
        </div>
        <div>
          <p class="price">Rp10.000</p>
          <div class="buttons">
            <button class="btn-wa" onclick="pesanLangsung('Chocolate Choco Gabin', 10000)">Pesan via WhatsApp</button>
            <button class="btn-cart" onclick="tambahKeranjang('Chocolate Choco Gabin', 10000)">+ Keranjang</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Bagian Keranjang Belanja -->
    <div class="box-section" id="keranjang">
      <h3>Keranjang Belanja</h3>
      <div id="daftar-keranjang">Belum ada produk di keranjang.</div>
      <button class="btn-wa" style="padding: 0.75rem 1.5rem;" onclick="checkoutKeranjang()">Checkout Semua via WhatsApp</button>
    </div>

    <!-- Bagian Tentang -->
    <div class="box-section" id="tentang">
      <h3>Tentang MamGabin</h3>
      <p style="margin-top: 0.5rem;">Dibuat fresh setiap hari dengan bahan pilihan dan isian melimpah. Cocok untuk teman ngopi, ngeteh, atau camilan santai.</p>
    </div>
  </div>

  <footer>
    <p>&copy; 2026 MamGabin. Terima kasih sudah jajan!</p>
  </footer>

  <script>
    // GANTI NOMOR WA DI BAWAH INI (format 628xxx tanpa tanda + atau spasi)
    const nomorWA = "6281929770840";
    let keranjang = [];

    function pesanLangsung(namaProduk, harga) {
      const teks = `Halo kak, saya mau pesan *${namaProduk}* (Rp${harga.toLocaleString('id-ID')}).`;
      window.open(`https://wa.me{6281929770840}?text=${encodeURIComponent(teks)}`, '_blank');
    }

    function tambahKeranjang(namaProduk, harga) {
      keranjang.push({ nama: namaProduk, harga: harga });
      updateTampilanKeranjang();
    }

    function updateTampilanKeranjang() {
      document.getElementById('jumlah-item').innerText = keranjang.length;
      const wadah = document.getElementById('daftar-keranjang');
      if (keranjang.length === 0) {
        wadah.innerText = "Belum ada produk di keranjang.";
        return;
      }
      let total = 0;
      let listTeks = keranjang.map((item, i) => {
        total += item.harga;
        return `${i + 1}. ${item.nama} (Rp${item.harga.toLocaleString('id-ID')})`;
      }).join('<br>');
      wadah.innerHTML = `${listTeks}<br><br>Total: Rp${total.toLocaleString('id-ID')}`;
    }

    function checkoutKeranjang() {
      if (keranjang.length === 0) {
        alert("Keranjang masih kosong, pilih rasa gabin dulu ya!");
        return;
      }
      let total = 0;
      let rincian = keranjang.map((item, i) => {
        total += item.harga;
        return `${i + 1}. ${item.nama}`;
      }).join('\n');
      const teks = `Halo kak, saya mau pesan:\n${rincian}\n\nTotal: Rp${total.toLocaleString('id-ID')}`;
      window.open(`https://wa.me{6281929770840}?text=${encodeURIComponent(teks)}`, '_blank');
    }
  </script>

</body>
</html>

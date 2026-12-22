<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Template</title>
    
    <!-- Link to external CSS file -->
    <link rel="stylesheet" href="style_home.css">
    
    <!-- Google Fonts for Roboto -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
</head>

<header>
    <nav class="navbar">
        <a href="#">Home</a>
        <a href="#">Shop</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </nav>
</header>
<header>
    <nav class="navbar">
        <a href="#">Home</a>
        <a href="#">Shop</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </nav>
</header>
<div class="categories-container">
    <h2>Shop by Category</h2>
    <div class="categories">
        <div class="category">
            <img src="kategori/cookies_and_cream.jpg" alt="Product Image" class="product-image">
            <h3>Cookies and Cream</h3>
        </div>
        <div class="category">
            <img src="kategori/chocolate_choco.jpg" alt="Product Image" class="product-image">
            <h3>Chocolate Choco</h3>
        </div>
    </div>
</div>
<div class="products-container">
    <h2>Make Up</h2>
    <div class="products">
        <div class="product">
            <img src="cookies_and_cream/gabin.jpg" alt="Product Image" class="product-image">
            <h3>Cookies and Cream Gabin</h3>
            <p>Rp10.000</p>
            <button class="add-to-cart">Tambah ke keranjang</button>
        </div>
        <div class="product">
            <img src="chocolate_choco/gabin" alt="Product Image" class="product-image">
            <h3>Chocolate Choco Gabin</h3>
            <p>Rp10.000</p>
            <button class="add-to-cart">Tambah ke keranjang</button><!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Detail Produk</title>
    
    <!-- External CSS link for styling -->
    <link rel="stylesheet" href="style_detailproduk.css">
    
    <!-- Google Fonts link for Roboto font -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
</head>

<body>
    <!-- Navbar -->
    <header>
        <nav class="navbar">
            <a href="#">Home</a>
            <a href="#">Shop</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </nav>
    </header>
    <!-- Product Details Section -->
    <div class="product-container">
        <div class="product-image">
            <img src="cookies_and_cream/gabin.png" alt="Product Image">
        </div>
        <div class="product-details">
            <h1>Cookies and Cream</h1>
            <p class="price">Rp10.000</p>
            <p class="description">
                Renyah di luar, lumer di dalam! Gabin dengan isian fla susu creamy dan melimpahnya remahan biskuit cookies & cream.
                Pas banget buat teman ngopi atau camilan manis penunda lapar.
            </p>
            <div class="buttons">
                <button class="add-to-cart">Tambah ke keranjang</button>
                <button class="buy-whatsapp">Beli Lewat WhatsApp</button>
                    <div class="product-details">
            <h2>Chocolate Choco</h2>
            <p class="price">Rp10.000</p>
            <p class="description">
                Dobel cokelatnya, dobel nikmatnya!
                Biskuit gabin renyah dengan isian krim cokelat lembut yang nyoklat banget, ditambah topping remahan wafer Chocolatos yang kriuk di setiap gigitan.
            </p>
            <div class="buttons">
                <button class="add-to-cart">Tambah ke keranjang</button>
                <button class="buy-whatsapp">Beli Lewat WhatsApp</button>
            </div>
        </div>
    </div>
   <!-- Footer Section -->
    <footer>
        <p>&copy; 2024. All rights reserved. <a href="#">Syarat & Ketentuan</a>.</p>
    </footer>
</body>

</html>
        </div>
    </div>
</div>

<div class="load-more-container" style="text-align: center; margin-top: 2rem; margin-bottom: 4rem;">
    <button 
        class="load-more-btn"
        style="background-color: #F5EBE0; color: #fff; padding: 0.8rem 2rem; font-size: 16px; border: none; border-radius: 5px; cursor: pointer; transition: background-color 0.3s;"
        onclick="tampilkanLebihBanyak()">Tampilkan Lebih Banyak
    </button>
</div>
body {
  font-family: "Bagel Fat One", Nunito;
  margin: 0;
  padding: 0;
}

/* Navbar styling */
.navbar {
  background-color: #F5EBE0;
  color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1.5rem;
  padding: 1rem;
}

.navbar a {
  color: #fff;
  text-decoration: none;
  font-size: 16px;
  transition: color 0.3s;
}

.navbar a:hover {
  color: #ddd;
}

/* Hero image styling */
.hero-image-container {
  width: 100%;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
}

.hero-image {
  width: 100%;
  height: auto; 
}

/* Categories styling */
.categories-container {
  text-align: left;
  padding: 2rem;
}

.categories-container h2 {
  margin-bottom: 1rem;
  font-size: 24px;
  color: #333;
}

.categories {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.5rem; 
}

.category {
  width: 200px;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
  background-color: #fff;
}

.product-image {
  width: 100%;
  height: auto;
  margin-bottom: 1rem;
  border-radius: 5px;
}

.category h3 {
  margin: 0.5rem 0;
  font-size: 16px;
  color: #333;
}

.category p {
  font-size: 14px;
  color: #666;
  margin: 0.5rem 0;
}

.add-to-cart {
  display: inline-block;
  padding: 0.5rem 1rem;
  font-size: 14px;
  color: #fff;
  background-color: #DDB892;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.add-to-cart:hover {
  background-color: #EDE0D4;
}

/* Footer styling */
footer {
  background-color: #D5BDAF;
  color: #fff;
  padding: 2rem;
  text-align: center;
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.footer-icons {
  display: flex;
  gap: 1rem;
}

.footer-icons img {
  width: 50px;
  height: 50px;
  object-fit: contain;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
  font-size: 14px;
}

.footer-socials {
  margin-top: 1rem;
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.footer-socials a {
  color: #fff;
  font-size: 18px;
  text-decoration: none;
}

.footer-socials a:hover {
  color: #ddd;
}

/* Products styling */
.products-container {
  text-align: left;
  padding: 2rem;
}

.products-container h2 {
  margin-bottom: 1rem;
  font-size: 24px;
  color: #333;
}

.products {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.5rem; /* Reduced gap */
}

.product {
  width: 200px;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
  background-color: #fff;
}

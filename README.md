<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SLINGKINI | Comfort & Confidence, Illuminated</title>
<meta name="description" content="Premium lingerie crafted with luxury fabrics for ultimate comfort and confidence">
<meta name="keywords" content="lingerie, bra, panty, luxury, comfort, confidence">
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-dark: #050505;
  --secondary-dark: #0b0b0b;
  --accent-color: #d4a186;
  --light-accent: #e4b39c;
  --text-light: #ddd;
  --border-color: rgba(255, 255, 255, 0.08);
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--primary-dark);
  color: white;
  font-family: 'Poppins', sans-serif;
  overflow-x: hidden;
}

a {
  text-decoration: none;
}

/* Topbar */
.topbar {
  background: linear-gradient(90deg, #3c000f, #6b1023);
  padding: 12px;
  display: flex;
  justify-content: space-around;
  font-size: 13px;
  color: #f7d5c6;
  flex-wrap: wrap;
}

.topbar div {
  padding: 5px 10px;
}

/* Header */
header {
  background: #000;
  padding: 20px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
  flex-wrap: wrap;
}

.logo {
  font-family: 'Cinzel', serif;
  font-size: 42px;
  letter-spacing: 8px;
  color: var(--light-accent);
  transition: 0.3s;
}

.logo:hover {
  color: var(--accent-color);
  text-shadow: 0 0 10px rgba(212, 161, 134, 0.3);
}

nav {
  display: flex;
  gap: 30px;
}

nav a {
  color: white;
  font-size: 14px;
  transition: 0.3s;
  position: relative;
}

nav a:hover {
  color: var(--accent-color);
}

nav a::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--accent-color);
  transition: width 0.3s;
}

nav a:hover::after {
  width: 100%;
}

.search-cart {
  display: flex;
  gap: 20px;
  align-items: center;
}

.search-bar {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  padding: 8px 15px;
  border-radius: 20px;
  color: white;
  font-size: 12px;
}

.search-bar::placeholder {
  color: rgba(255, 255, 255, 0.5);
}

.cart-icon, .wishlist-icon {
  cursor: pointer;
  transition: 0.3s;
  font-size: 18px;
}

.cart-icon:hover, .wishlist-icon:hover {
  color: var(--accent-color);
}

/* Hero Section */
.hero {
  min-height: 90vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  padding: 0 8%;
  background: linear-gradient(rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1581044777550-4cfa60707c03?q=80&w=1600&auto=format&fit=crop');
  background-size: cover;
  background-position: center;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -10%;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(212, 161, 134, 0.1) 0%, transparent 70%);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(30px); }
}

.hero-content {
  position: relative;
  z-index: 2;
}

.hero-content h4 {
  letter-spacing: 5px;
  color: #d9a287;
  margin-bottom: 20px;
  font-weight: 500;
  animation: slideInLeft 0.8s ease;
}

.hero-content h1 {
  font-family: 'Cinzel', serif;
  font-size: 72px;
  line-height: 1.1;
  margin-bottom: 25px;
  animation: slideInLeft 0.8s ease 0.2s both;
}

.hero-content span {
  color: #d69c87;
  display: block;
}

.hero-content p {
  max-width: 500px;
  line-height: 1.8;
  color: var(--text-light);
  margin-bottom: 35px;
  animation: slideInLeft 0.8s ease 0.4s both;
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.btn {
  display: inline-block;
  padding: 16px 40px;
  border: 2px solid var(--accent-color);
  color: var(--accent-color);
  transition: 0.3s ease;
  cursor: pointer;
  font-weight: 500;
  letter-spacing: 2px;
  border-radius: 50px;
}

.btn:hover {
  background: var(--accent-color);
  color: black;
  box-shadow: 0 10px 30px rgba(212, 161, 134, 0.3);
  transform: translateY(-2px);
}

.btn.primary {
  background: var(--accent-color);
  color: black;
}

.btn.primary:hover {
  background: #e4b39c;
}

/* Features Section */
.features {
  background: var(--secondary-dark);
  padding: 40px 8%;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
}

.feature {
  text-align: center;
  padding: 20px;
  transition: 0.3s;
}

.feature:hover {
  background: rgba(212, 161, 134, 0.05);
  border-radius: 10px;
}

.feature i {
  font-size: 40px;
  color: var(--accent-color);
  margin-bottom: 15px;
}

.feature h3 {
  color: var(--accent-color);
  margin-bottom: 10px;
  font-size: 16px;
}

.feature p {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
}

/* Categories Section */
.categories {
  padding: 80px 8%;
}

.section-title {
  font-family: 'Cinzel', serif;
  font-size: 42px;
  text-align: center;
  margin-bottom: 50px;
  color: #e6b79e;
  position: relative;
}

.section-title::after {
  content: '';
  display: block;
  width: 80px;
  height: 3px;
  background: var(--accent-color);
  margin: 20px auto 0;
}

.category-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
}

.card {
  background: #111;
  overflow: hidden;
  border: 1px solid var(--border-color);
  transition: 0.3s ease;
  border-radius: 5px;
  cursor: pointer;
  position: relative;
}

.card:hover {
  border-color: var(--accent-color);
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(212, 161, 134, 0.2);
}

.card img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  transition: 0.3s;
}

.card:hover img {
  transform: scale(1.05);
  filter: brightness(0.8);
}

.card-content {
  padding: 25px;
  text-align: center;
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.95));
  transform: translateY(50px);
  transition: 0.3s;
}

.card:hover .card-content {
  transform: translateY(0);
}

.card-content h3 {
  font-family: 'Cinzel', serif;
  margin-bottom: 15px;
}

/* Products Section */
.products {
  padding: 80px 8%;
  background: var(--secondary-dark);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
}

.product {
  background: #111;
  border: 1px solid var(--border-color);
  transition: 0.3s ease;
  border-radius: 5px;
  overflow: hidden;
  position: relative;
}

.product:hover {
  border-color: var(--accent-color);
  box-shadow: 0 15px 35px rgba(212, 161, 134, 0.2);
}

.product-image-wrapper {
  position: relative;
  overflow: hidden;
  height: 320px;
}

.product img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: 0.3s;
}

.product:hover img {
  transform: scale(1.1);
}

.product-badge {
  position: absolute;
  top: 15px;
  right: 15px;
  background: var(--accent-color);
  color: black;
  padding: 8px 15px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  z-index: 10;
}

.product-body {
  padding: 20px;
  text-align: center;
}

.product-body h4 {
  margin-bottom: 10px;
  font-size: 16px;
  color: white;
}

.product-rating {
  color: #ffc107;
  font-size: 12px;
  margin-bottom: 10px;
}

.price {
  color: var(--accent-color);
  font-size: 22px;
  margin-bottom: 15px;
  font-weight: 600;
}

.price-original {
  text-decoration: line-through;
  color: rgba(255, 255, 255, 0.5);
  font-size: 14px;
  margin-right: 10px;
}

/* Amazon Banner */
.amazon-banner {
  padding: 100px 8%;
  text-align: center;
  background: linear-gradient(rgba(65, 0, 15, 0.8), rgba(0, 0, 0, 0.8)), url('https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=1600');
  background-size: cover;
  background-attachment: fixed;
  position: relative;
}

.amazon-banner h2 {
  font-family: 'Cinzel', serif;
  font-size: 56px;
  margin-bottom: 25px;
}

.amazon-banner p {
  font-size: 18px;
  color: var(--text-light);
  max-width: 600px;
  margin: 0 auto 35px;
}

/* Footer */
footer {
  background: #000;
  padding: 60px 8%;
  text-align: center;
  border-top: 1px solid var(--border-color);
}

footer .logo {
  font-size: 36px;
  margin-bottom: 20px;
}

footer p {
  color: #aaa;
  margin-top: 10px;
  line-height: 1.8;
}

.footer-links {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin: 20px 0;
  flex-wrap: wrap;
}

.footer-links a {
  color: #aaa;
  font-size: 14px;
  transition: 0.3s;
}

.footer-links a:hover {
  color: var(--accent-color);
}

.social-icons {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin: 20px 0;
}

.social-icons a {
  width: 40px;
  height: 40px;
  background: rgba(212, 161, 134, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-color);
  transition: 0.3s;
}

.social-icons a:hover {
  background: var(--accent-color);
  color: black;
}

/* Responsive Design */
@media(max-width: 1200px) {
  .product-grid, .category-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media(max-width: 900px) {
  header {
    flex-direction: column;
    gap: 15px;
  }

  .hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 80px 5%;
  }

  .hero h1 {
    font-size: 48px;
  }

  .features, .category-grid, .product-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  nav {
    flex-direction: column;
    gap: 10px;
  }

  .logo {
    font-size: 32px;
  }

  .amazon-banner h2 {
    font-size: 36px;
  }

  .section-title {
    font-size: 32px;
  }
}

@media(max-width: 600px) {
  .topbar {
    font-size: 11px;
    padding: 8px;
  }

  .topbar div {
    padding: 3px 5px;
  }

  .logo {
    font-size: 24px;
    letter-spacing: 4px;
  }

  .hero {
    min-height: 70vh;
    padding: 40px 5%;
  }

  .hero h1 {
    font-size: 32px;
  }

  .hero-content p {
    font-size: 14px;
  }

  .features {
    grid-template-columns: 1fr;
    padding: 30px 5%;
  }

  .categories, .products {
    padding: 40px 5%;
  }

  .category-grid, .product-grid {
    grid-template-columns: 1fr;
  }

  .section-title {
    font-size: 24px;
  }

  .amazon-banner {
    padding: 50px 5%;
  }

  .amazon-banner h2 {
    font-size: 24px;
  }

  footer {
    padding: 40px 5%;
  }

  .search-bar {
    display: none;
  }

  nav {
    width: 100%;
  }
}

/* Loading Animation */
@keyframes shimmer {
  0% { background-position: -1000px 0; }
  100% { background-position: 1000px 0; }
}

.loading {
  animation: shimmer 2s infinite;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  background-size: 1000px 100%;
}

/* Scroll to Top Button */
.scroll-to-top {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 50px;
  height: 50px;
  background: var(--accent-color);
  color: black;
  border-radius: 50%;
  display: none;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: 0.3s;
  z-index: 99;
  font-size: 20px;
}

.scroll-to-top:hover {
  background: #e4b39c;
  transform: translateY(-5px);
}

.scroll-to-top.show {
  display: flex;
}

</style>
</head>

<body>

<div class="topbar">
  <div>✨ FREE SHIPPING ON PREPAID ORDERS</div>
  <div>🎁 10% OFF FIRST ORDER</div>
  <div>📦 DISCREET PACKAGING</div>
</div>

<header>
  <div class="logo">SLINGKINI</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#collections">Collections</a>
    <a href="#products">Products</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>

  <div class="search-cart">
    <input type="text" class="search-bar" placeholder="Search products...">
    <i class="far fa-heart wishlist-icon"></i>
    <i class="fas fa-shopping-bag cart-icon"></i>
  </div>
</header>

<section class="hero" id="home">
  <div class="hero-content">
    <h4>NEW COLLECTION</h4>
    <h1>
      DESIGNED TO
      <span>EMPOWER YOU</span>
    </h1>
    <p>
      Exquisite lingerie crafted with luxury fabrics,
      ultimate comfort, confidence and feminine elegance.
    </p>
    <a href="#products" class="btn">SHOP NOW</a>
  </div>
</section>

<section class="features">
  <div class="feature">
    <i class="fas fa-crown"></i>
    <h3>Premium Quality</h3>
    <p>Finest fabrics for comfort</p>
  </div>

  <div class="feature">
    <i class="fas fa-box"></i>
    <h3>Discreet Packaging</h3>
    <p>Private & secure delivery</p>
  </div>

  <div class="feature">
    <i class="fas fa-undo"></i>
    <h3>Easy Returns</h3>
    <p>Hassle free shopping</p>
  </div>

  <div class="feature">
    <i class="fas fa-lock"></i>
    <h3>Secure Payments</h3>
    <p>Trusted transactions</p>
  </div>
</section>

<section class="categories" id="collections">
  <h2 class="section-title">SHOP COLLECTIONS</h2>

  <div class="category-grid">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1581044777550-4cfa60707c03" alt="Bra Collection">
      <div class="card-content">
        <h3>BRA COLLECTION</h3>
        <a href="#products" class="btn">SHOP NOW</a>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348" alt="Panty Collection">
      <div class="card-content">
        <h3>PANTY COLLECTION</h3>
        <a href="#products" class="btn">SHOP NOW</a>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1618932260643-eee4a2f652a6" alt="Matching Sets">
      <div class="card-content">
        <h3>MATCHING SETS</h3>
        <a href="#products" class="btn">SHOP NOW</a>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1564257631407-4deb1f99d992" alt="Non-Padded">
      <div class="card-content">
        <h3>NON-PADDED</h3>
        <a href="#products" class="btn">SHOP NOW</a>
      </div>
    </div>
  </div>
</section>

<section class="products" id="products">
  <h2 class="section-title">NEW ARRIVALS</h2>

  <div class="product-grid">
    <div class="product">
      <div class="product-image-wrapper">
        <img src="https://images.unsplash.com/photo-1581044777550-4cfa60707c03" alt="Wine Lace Set">
        <span class="product-badge">NEW</span>
      </div>
      <div class="product-body">
        <h4>Wine Lace Set</h4>
        <div class="product-rating">⭐⭐⭐⭐⭐ (124 reviews)</div>
        <div>
          <span class="price-original">₹999</span>
          <span class="price">₹799</span>
        </div>
        <a href="#" class="btn">ADD TO CART</a>
      </div>
    </div>

    <div class="product">
      <div class="product-image-wrapper">
        <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348" alt="Black Lace Set">
        <span class="product-badge">SALE</span>
      </div>
      <div class="product-body">
        <h4>Black Lace Set</h4>
        <div class="product-rating">⭐⭐⭐⭐⭐ (89 reviews)</div>
        <div>
          <span class="price-original">₹899</span>
          <span class="price">₹699</span>
        </div>
        <a href="#" class="btn">ADD TO CART</a>
      </div>
    </div>

    <div class="product">
      <div class="product-image-wrapper">
        <img src="https://images.unsplash.com/photo-1618932260643-eee4a2f652a6" alt="Luxury Set">
        <span class="product-badge">NEW</span>
      </div>
      <div class="product-body">
        <h4>Luxury Set</h4>
        <div class="product-rating">⭐⭐⭐⭐⭐ (156 reviews)</div>
        <div>
          <span class="price-original">₹1099</span>
          <span class="price">₹799</span>
        </div>
        <a href="#" class="btn">ADD TO CART</a>
      </div>
    </div>

    <div class="product">
      <div class="product-image-wrapper">
        <img src="https://images.unsplash.com/photo-1564257631407-4deb1f99d992" alt="Premium Lace">
        <span class="product-badge">FEATURED</span>
      </div>
      <div class="product-body">
        <h4>Premium Lace</h4>
        <div class="product-rating">⭐⭐⭐⭐⭐ (203 reviews)</div>
        <div>
          <span class="price-original">₹999</span>
          <span class="price">₹799</span>
        </div>
        <a href="#" class="btn">ADD TO CART</a>
      </div>
    </div>
  </div>
</section>

<section class="amazon-banner">
  <h2>DISCOVER SLINGKINI ON AMAZON</h2>
  <p>Explore our bestselling lingerie collections with fast shipping and easy returns.</p>
  <a href="https://amazon.in" class="btn primary">VISIT AMAZON STORE</a>
</section>

<footer id="contact">
  <div class="logo">SLINGKINI</div>
  <p><strong>Comfort & Confidence, Illuminated</strong></p>

  <div class="footer-links">
    <a href="#">Privacy Policy</a>
    <a href="#">Terms & Conditions</a>
    <a href="#">Shipping Info</a>
    <a href="#">Returns</a>
    <a href="#">Contact Us</a>
    <a href="#">FAQ</a>
  </div>

  <div class="social-icons">
    <a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i></a>
    <a href="https://facebook.com" target="_blank"><i class="fab fa-facebook"></i></a>
    <a href="https://twitter.com" target="_blank"><i class="fab fa-twitter"></i></a>
    <a href="https://youtube.com" target="_blank"><i class="fab fa-youtube"></i></a>
  </div>

  <p style="margin-top: 30px; font-size: 12px; color: #666;">
    © 2026 SLINGKINI. All Rights Reserved. | Made with ❤️ for Comfort & Confidence
  </p>
</footer>

<div class="scroll-to-top" id="scrollToTop">
  <i class="fas fa-arrow-up"></i>
</div>

<script>
  // Scroll to Top Functionality
  const scrollToTop = document.getElementById('scrollToTop');
  
  window.addEventListener('scroll', () => {
    if (window.pageYOffset > 300) {
      scrollToTop.classList.add('show');
    } else {
      scrollToTop.classList.remove('show');
    }
  });

  scrollToTop.addEventListener('click', () => {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });

  // Smooth scroll for navigation links
  document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
      e.preventDefault();
      const target = document.querySelector(this.getAttribute('href'));
      if (target) {
        target.scrollIntoView({ behavior: 'smooth' });
      }
    });
  });

  // Cart and Wishlist functionality (basic)
  const cartIcon = document.querySelector('.cart-icon');
  const wishlistIcon = document.querySelector('.wishlist-icon');

  cartIcon.addEventListener('click', () => {
    alert('Shopping Cart: Coming Soon!');
  });

  wishlistIcon.addEventListener('click', () => {
    wishlistIcon.style.color = wishlistIcon.style.color === 'rgb(212, 161, 134)' ? 'white' : '#d4a186';
  });

  // Search functionality (basic)
  const searchBar = document.querySelector('.search-bar');
  searchBar.addEventListener('keypress', (e) => {
    if (e.key === 'Enter') {
      alert('Search for: ' + searchBar.value);
    }
  });
</script>

</body>
</html>

# index.html
Product catalog website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MIM Collections — Hotel Amenities & Uniforms | Islamabad</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --gold: #c9a84c;
    --gold-light: #e8c97a;
    --dark: #0f0e0c;
    --dark2: #1a1814;
    --dark3: #242118;
    --cream: #f5f0e8;
    --cream2: #ede6d6;
    --text: #d4cfc5;
    --text-muted: #8a8070;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--dark);
    color: var(--text);
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; width: 100%; z-index: 100;
    padding: 1.2rem 3rem;
    display: flex; justify-content: space-between; align-items: center;
    background: rgba(15,14,12,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(201,168,76,0.15);
  }
  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.6rem; font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.05em;
  }
  .logo span { color: var(--cream); font-weight: 300; }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    color: var(--text-muted); text-decoration: none;
    font-size: 0.82rem; letter-spacing: 0.12em; text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--gold); }
  .nav-cta {
    background: var(--gold); color: var(--dark);
    padding: 0.55rem 1.4rem; border-radius: 2px;
    font-size: 0.8rem; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase;
    text-decoration: none; transition: background 0.3s;
  }
  .nav-cta:hover { background: var(--gold-light); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center; align-items: flex-start;
    padding: 8rem 3rem 4rem;
    position: relative; overflow: hidden;
    background: linear-gradient(135deg, #0f0e0c 0%, #1a1610 60%, #0f0e0c 100%);
  }
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 80% 60% at 70% 50%, rgba(201,168,76,0.07) 0%, transparent 70%);
  }
  .hero-tag {
    font-size: 0.72rem; letter-spacing: 0.25em; text-transform: uppercase;
    color: var(--gold); margin-bottom: 1.5rem;
    display: flex; align-items: center; gap: 0.8rem;
  }
  .hero-tag::before { content: ''; width: 2rem; height: 1px; background: var(--gold); }
  .hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 7vw, 6rem);
    font-weight: 300; line-height: 1.05;
    color: var(--cream);
    max-width: 700px; margin-bottom: 1.8rem;
  }
  .hero h1 em { font-style: italic; color: var(--gold); }
  .hero p {
    font-size: 1rem; line-height: 1.7;
    color: var(--text-muted); max-width: 480px;
    margin-bottom: 3rem;
  }
  .hero-btns { display: flex; gap: 1.2rem; flex-wrap: wrap; }
  .btn-primary {
    background: var(--gold); color: var(--dark);
    padding: 0.85rem 2.2rem; font-weight: 500;
    font-size: 0.85rem; letter-spacing: 0.1em; text-transform: uppercase;
    border: none; cursor: pointer; text-decoration: none;
    transition: background 0.3s, transform 0.2s;
  }
  .btn-primary:hover { background: var(--gold-light); transform: translateY(-1px); }
  .btn-outline {
    background: transparent; color: var(--gold);
    padding: 0.85rem 2.2rem;
    font-size: 0.85rem; letter-spacing: 0.1em; text-transform: uppercase;
    border: 1px solid rgba(201,168,76,0.4); cursor: pointer; text-decoration: none;
    transition: border-color 0.3s, color 0.3s;
  }
  .btn-outline:hover { border-color: var(--gold); color: var(--gold-light); }

  .hero-stats {
    position: absolute; right: 4rem; bottom: 4rem;
    display: flex; gap: 3rem;
  }
  .stat { text-align: center; }
  .stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.5rem; font-weight: 600; color: var(--gold); line-height: 1;
  }
  .stat-lbl { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted); margin-top: 0.3rem; }

  /* ── DIVIDER ── */
  .divider { width: 100%; height: 1px; background: linear-gradient(90deg, transparent, rgba(201,168,76,0.3), transparent); }

  /* ── SECTION ── */
  section { padding: 6rem 3rem; }
  .section-label {
    font-size: 0.72rem; letter-spacing: 0.25em; text-transform: uppercase;
    color: var(--gold); margin-bottom: 1rem;
    display: flex; align-items: center; gap: 0.8rem;
  }
  .section-label::before { content: ''; width: 2rem; height: 1px; background: var(--gold); }
  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 300; color: var(--cream);
    margin-bottom: 1rem; line-height: 1.15;
  }
  .section-sub { color: var(--text-muted); font-size: 0.95rem; line-height: 1.7; max-width: 500px; }

  /* ── CATEGORIES ── */
  .categories { background: var(--dark2); }
  .cat-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5px;
    margin-top: 4rem;
    background: rgba(201,168,76,0.1);
  }
  .cat-card {
    background: var(--dark2);
    padding: 3rem 2.5rem;
    position: relative; overflow: hidden;
    cursor: pointer; transition: background 0.4s;
  }
  .cat-card::after {
    content: '';
    position: absolute; bottom: 0; left: 0;
    width: 0; height: 2px;
    background: var(--gold);
    transition: width 0.4s ease;
  }
  .cat-card:hover { background: var(--dark3); }
  .cat-card:hover::after { width: 100%; }
  .cat-icon {
    font-size: 2.8rem; margin-bottom: 1.5rem;
    display: block;
    filter: grayscale(0.3);
  }
  .cat-card h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem; font-weight: 600;
    color: var(--cream); margin-bottom: 0.8rem;
  }
  .cat-card p { font-size: 0.88rem; color: var(--text-muted); line-height: 1.65; }
  .cat-count {
    position: absolute; top: 2rem; right: 2rem;
    font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--gold); opacity: 0.7;
  }

  /* ── PRODUCTS ── */
  .products { background: var(--dark); }
  .prod-header {
    display: flex; justify-content: space-between;
    align-items: flex-end; flex-wrap: wrap; gap: 1.5rem;
    margin-bottom: 3rem;
  }
  .filter-tabs { display: flex; gap: 0.5rem; flex-wrap: wrap; }
  .tab {
    padding: 0.45rem 1.1rem;
    font-size: 0.78rem; letter-spacing: 0.08em;
    border: 1px solid rgba(201,168,76,0.2);
    background: transparent; color: var(--text-muted);
    cursor: pointer; transition: all 0.3s;
  }
  .tab.active, .tab:hover {
    border-color: var(--gold); color: var(--gold);
    background: rgba(201,168,76,0.06);
  }
  .prod-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.5rem;
  }
  .prod-card {
    background: var(--dark2);
    border: 1px solid rgba(201,168,76,0.08);
    overflow: hidden; transition: border-color 0.3s, transform 0.3s;
  }
  .prod-card:hover { border-color: rgba(201,168,76,0.35); transform: translateY(-4px); }
  .prod-img {
    width: 100%; aspect-ratio: 4/3;
    display: flex; align-items: center; justify-content: center;
    font-size: 4rem;
    background: linear-gradient(135deg, var(--dark3), var(--dark2));
    position: relative; overflow: hidden;
  }
  .prod-img::after {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(to bottom, transparent 40%, rgba(0,0,0,0.4));
  }
  .prod-badge {
    position: absolute; top: 1rem; left: 1rem;
    font-size: 0.6rem; letter-spacing: 0.15em; text-transform: uppercase;
    padding: 0.25rem 0.6rem;
    background: var(--gold); color: var(--dark); font-weight: 500;
    z-index: 1;
  }
  .prod-body { padding: 1.5rem; }
  .prod-cat {
    font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--gold); margin-bottom: 0.5rem;
  }
  .prod-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.25rem; font-weight: 600;
    color: var(--cream); margin-bottom: 0.5rem;
  }
  .prod-desc { font-size: 0.82rem; color: var(--text-muted); line-height: 1.6; margin-bottom: 1.2rem; }
  .prod-footer { display: flex; justify-content: space-between; align-items: center; }
  .prod-moq { font-size: 0.72rem; color: var(--text-muted); }
  .prod-moq span { color: var(--gold); font-weight: 500; }
  .prod-btn {
    font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase;
    padding: 0.4rem 0.9rem;
    border: 1px solid rgba(201,168,76,0.4);
    color: var(--gold); background: transparent; cursor: pointer;
    transition: all 0.3s;
  }
  .prod-btn:hover { background: var(--gold); color: var(--dark); }

  /* ── WHY US ── */
  .why { background: var(--dark2); }
  .why-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1px; background: rgba(201,168,76,0.1);
    margin-top: 4rem;
  }
  .why-item {
    background: var(--dark2); padding: 3rem;
    display: flex; gap: 1.5rem;
  }
  .why-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3.5rem; font-weight: 700;
    color: rgba(201,168,76,0.15); line-height: 1;
    flex-shrink: 0;
  }
  .why-item h4 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem; color: var(--cream); margin-bottom: 0.6rem;
  }
  .why-item p { font-size: 0.85rem; color: var(--text-muted); line-height: 1.7; }

  /* ── CONTACT ── */
  .contact { background: var(--dark); }
  .contact-inner {
    display: grid; grid-template-columns: 1fr 1fr; gap: 5rem;
    align-items: start;
  }
  .contact-info h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.8rem; font-weight: 300;
    color: var(--cream); margin-bottom: 1.5rem; line-height: 1.1;
  }
  .contact-info p { color: var(--text-muted); line-height: 1.7; margin-bottom: 2.5rem; }
  .contact-detail {
    display: flex; gap: 1rem; align-items: flex-start;
    margin-bottom: 1.5rem;
  }
  .c-icon { font-size: 1.3rem; flex-shrink: 0; margin-top: 0.1rem; }
  .c-text h5 { color: var(--cream); font-size: 0.85rem; margin-bottom: 0.2rem; }
  .c-text p { color: var(--text-muted); font-size: 0.82rem; line-height: 1.5; }
  .contact-form { display: flex; flex-direction: column; gap: 1rem; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .field {
    display: flex; flex-direction: column; gap: 0.4rem;
  }
  .field label { font-size: 0.72rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--text-muted); }
  .field input, .field textarea, .field select {
    background: var(--dark2); border: 1px solid rgba(201,168,76,0.15);
    color: var(--cream); padding: 0.8rem 1rem;
    font-family: 'DM Sans', sans-serif; font-size: 0.88rem;
    outline: none; transition: border-color 0.3s;
    width: 100%;
  }
  .field input:focus, .field textarea:focus, .field select:focus { border-color: var(--gold); }
  .field textarea { resize: vertical; min-height: 100px; }
  .field select option { background: var(--dark2); }
  .submit-btn {
    background: var(--gold); color: var(--dark);
    padding: 1rem 2.5rem; font-size: 0.85rem;
    letter-spacing: 0.1em; text-transform: uppercase;
    font-weight: 500; border: none; cursor: pointer;
    transition: background 0.3s; align-self: flex-start;
  }
  .submit-btn:hover { background: var(--gold-light); }

  /* ── FOOTER ── */
  footer {
    background: var(--dark2);
    border-top: 1px solid rgba(201,168,76,0.12);
    padding: 2rem 3rem;
    display: flex; justify-content: space-between;
    align-items: center; flex-wrap: gap;
    gap: 1rem;
  }
  .foot-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem; color: var(--gold);
  }
  footer p { font-size: 0.78rem; color: var(--text-muted); }
  .foot-links { display: flex; gap: 1.5rem; }
  .foot-links a { font-size: 0.78rem; color: var(--text-muted); text-decoration: none; transition: color 0.3s; }
  .foot-links a:hover { color: var(--gold); }

  /* ── TOAST ── */
  .toast {
    position: fixed; bottom: 2rem; right: 2rem;
    background: var(--gold); color: var(--dark);
    padding: 1rem 1.8rem; font-weight: 500; font-size: 0.88rem;
    transform: translateY(4rem); opacity: 0;
    transition: all 0.4s; z-index: 999;
  }
  .toast.show { transform: translateY(0); opacity: 1; }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .hero-tag { animation: fadeUp 0.6s ease both; }
  .hero h1 { animation: fadeUp 0.7s 0.1s ease both; }
  .hero p { animation: fadeUp 0.7s 0.2s ease both; }
  .hero-btns { animation: fadeUp 0.7s 0.3s ease both; }
  .hero-stats { animation: fadeUp 0.7s 0.4s ease both; }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links, .hero-stats { display: none; }
    section, .hero { padding: 4rem 1.5rem; }
    .hero { padding-top: 6rem; }
    .why-grid, .contact-inner { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    footer { flex-direction: column; text-align: center; }
    .foot-links { flex-wrap: wrap; justify-content: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">MIM <span>Collections</span></div>
  <ul class="nav-links">
    <li><a href="#categories">Products</a></li>
    <li><a href="#catalogue">Catalogue</a></li>
    <li><a href="#why">Why Us</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Get Quote</a>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-tag">Islamabad · Est. E-18 Gulshan-e-Sehat</div>
  <h1>Premium Hospitality<br>Supplies & <em>Uniforms</em></h1>
  <p>Manufacturer & supplier of hotel amenities, staff uniforms, and professional kitchen articles. Trusted by hotels, restaurants, and institutions across Pakistan.</p>
  <div class="hero-btns">
    <a href="#catalogue" class="btn-primary">View Products</a>
    <a href="#contact" class="btn-outline">Request Catalogue</a>
  </div>
  <div class="hero-stats">
    <div class="stat"><div class="stat-num">500+</div><div class="stat-lbl">Products</div></div>
    <div class="stat"><div class="stat-num">200+</div><div class="stat-lbl">Clients</div></div>
    <div class="stat"><div class="stat-num">10+</div><div class="stat-lbl">Years</div></div>
  </div>
</section>

<div class="divider"></div>

<!-- CATEGORIES -->
<section class="categories" id="categories">
  <div class="section-label">What We Offer</div>
  <h2 class="section-title">Three Core<br>Product Lines</h2>
  <p class="section-sub">End-to-end hospitality supplies crafted for hotels, restaurants, and corporate clients across Pakistan.</p>

  <div class="cat-grid">
    <div class="cat-card">
      <span class="cat-count">Line 01</span>
      <span class="cat-icon">🏨</span>
      <h3>Hotel Amenities</h3>
      <p>Toiletries, bath sets, slippers, robes, minibar kits, welcome amenities, tissue boxes, and complete guest room supplies.</p>
    </div>
    <div class="cat-card">
      <span class="cat-count">Line 02</span>
      <span class="cat-icon">👔</span>
      <h3>Uniforms & Workwear</h3>
      <p>Custom-tailored uniforms for front desk, housekeeping, kitchen staff, security, restaurant, and banquet teams. Bulk orders welcome.</p>
    </div>
    <div class="cat-card">
      <span class="cat-count">Line 03</span>
      <span class="cat-icon">🍳</span>
      <h3>Kitchen & Restaurant</h3>
      <p>Professional cookware, crockery, cutlery, table linen, serving dishes, chef tools, and complete HORECA kitchen solutions.</p>
    </div>
  </div>
</section>

<!-- PRODUCTS -->
<section class="products" id="catalogue">
  <div class="prod-header">
    <div>
      <div class="section-label">Our Catalogue</div>
      <h2 class="section-title">Featured Products</h2>
    </div>
    <div class="filter-tabs">
      <button class="tab active" onclick="filterProducts('all', this)">All</button>
      <button class="tab" onclick="filterProducts('amenities', this)">Amenities</button>
      <button class="tab" onclick="filterProducts('uniforms', this)">Uniforms</button>
      <button class="tab" onclick="filterProducts('kitchen', this)">Kitchen</button>
    </div>
  </div>

  <div class="prod-grid" id="prodGrid"></div>
</section>

<!-- WHY US -->
<section class="why" id="why">
  <div class="section-label">Our Advantage</div>
  <h2 class="section-title">Why Hotels Choose<br>MIM Collections</h2>

  <div class="why-grid">
    <div class="why-item">
      <div class="why-num">01</div>
      <div>
        <h4>Direct Manufacturer</h4>
        <p>We manufacture many products in-house, cutting out middlemen and passing savings directly to our clients. No markup chains.</p>
      </div>
    </div>
    <div class="why-item">
      <div class="why-num">02</div>
      <div>
        <h4>Custom Branding</h4>
        <p>Hotel logo on amenities, embroidered uniforms, custom packaging — we handle complete branded hospitality solutions.</p>
      </div>
    </div>
    <div class="why-item">
      <div class="why-num">03</div>
      <div>
        <h4>Bulk Orders Welcome</h4>
        <p>Competitive pricing for large orders. Whether you're a boutique guesthouse or a 5-star chain, we scale to your needs.</p>
      </div>
    </div>
    <div class="why-item">
      <div class="why-num">04</div>
      <div>
        <h4>Nationwide Delivery</h4>
        <p>Serving clients across all major cities in Pakistan. Fast dispatch from our Islamabad warehouse directly to your property.</p>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="contact-inner">
    <div class="contact-info">
      <div class="section-label">Get In Touch</div>
      <h2>Request a Quote or Visit Us</h2>
      <p>We're happy to discuss your requirements, arrange samples, or provide a custom quote. Walk-ins welcome at our Islamabad showroom.</p>

      <div class="contact-detail">
        <div class="c-icon">📍</div>
        <div class="c-text">
          <h5>Showroom Address</h5>
          <p>E-18 Block G, Gulshan-e-Sehat<br>Islamabad, Pakistan 44000</p>
        </div>
      </div>
      <div class="contact-detail">
        <div class="c-icon">📞</div>
        <div class="c-text">
          <h5>Phone / WhatsApp</h5>
          <p>Contact via Google Maps listing<br>or send us a message below</p>
        </div>
      </div>
      <div class="contact-detail">
        <div class="c-icon">🕐</div>
        <div class="c-text">
          <h5>Business Hours</h5>
          <p>Mon – Sat: 9:00 AM – 7:00 PM<br>Sunday: 10:00 AM – 4:00 PM</p>
        </div>
      </div>
    </div>

    <div class="contact-form">
      <div class="form-row">
        <div class="field">
          <label>Your Name</label>
          <input type="text" id="fname" placeholder="Muhammad Ali">
        </div>
        <div class="field">
          <label>Phone / WhatsApp</label>
          <input type="tel" id="fphone" placeholder="+92 300 0000000">
        </div>
      </div>
      <div class="field">
        <label>Email Address</label>
        <input type="email" id="femail" placeholder="you@example.com">
      </div>
      <div class="field">
        <label>Product Category</label>
        <select id="fcat">
          <option value="">Select category…</option>
          <option>Hotel Amenities</option>
          <option>Uniforms & Workwear</option>
          <option>Kitchen & Restaurant Supplies</option>
          <option>Multiple / Full Package</option>
        </select>
      </div>
      <div class="field">
        <label>Message / Requirements</label>
        <textarea id="fmsg" placeholder="Describe your requirements, quantity needed, custom branding, etc."></textarea>
      </div>
      <button class="submit-btn" onclick="sendInquiry()">Send Inquiry →</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="foot-logo">MIM Collections</div>
  <p>© 2025 MIM Collections · E-18 Gulshan-e-Sehat, Islamabad</p>
  <div class="foot-links">
    <a href="#categories">Products</a>
    <a href="#why">About</a>
    <a href="#contact">Contact</a>
    <a href="https://maps.app.goo.gl/fbXgcaQMFRpCksoS9" target="_blank">Google Maps</a>
  </div>
</footer>

<div class="toast" id="toast">✓ Inquiry sent! We'll contact you shortly.</div>

<script>
const products = [
  { cat: 'amenities', icon: '🧴', name: 'Guest Toiletry Set', desc: 'Shampoo, conditioner, shower gel & soap. Custom hotel branding available.', badge: 'Bestseller' },
  { cat: 'amenities', icon: '🛁', name: 'Bath Robe & Slippers', desc: 'Plush cotton robes and non-slip slippers for guest room comfort.', badge: null },
  { cat: 'amenities', icon: '🪥', name: 'Dental & Shaving Kit', desc: 'Complete personal care kits packaged for hotel rooms and suites.', badge: null },
  { cat: 'amenities', icon: '🧻', name: 'Tissue & Tissue Box', desc: 'Branded tissue boxes and individual packs for guestrooms and washrooms.', badge: null },
  { cat: 'amenities', icon: '🧴', name: 'Minibar Amenities', desc: 'Coffee sachets, tea bags, sugar, cream — complete minibar supplies.', badge: 'Popular' },
  { cat: 'uniforms', icon: '👔', name: 'Front Desk Uniform', desc: 'Formal blazer & trouser sets for reception staff. Custom logo embroidery.', badge: 'Custom' },
  { cat: 'uniforms', icon: '🧹', name: 'Housekeeping Uniform', desc: 'Durable, easy-care uniforms for housekeeping teams. Bulk pricing available.', badge: null },
  { cat: 'uniforms', icon: '👨‍🍳', name: 'Chef Coat & Apron', desc: 'Professional chef whites, coloured coats, aprons and kitchen headwear.', badge: 'New' },
  { cat: 'uniforms', icon: '🍽️', name: 'Restaurant Waiter Set', desc: 'Complete waiter uniforms including shirt, trousers, tie and service apron.', badge: null },
  { cat: 'uniforms', icon: '🛡️', name: 'Security Uniform', desc: 'Smart security staff uniforms with epaulettes, caps and ID badge holders.', badge: null },
  { cat: 'kitchen', icon: '🍳', name: 'Professional Cookware', desc: 'Heavy-duty pots, pans and woks for commercial kitchen use. SS & non-stick.', badge: 'HORECA' },
  { cat: 'kitchen', icon: '🥄', name: 'Cutlery & Flatware', desc: 'Hotel-grade stainless steel forks, knives, spoons and serving sets.', badge: null },
  { cat: 'kitchen', icon: '🫙', name: 'Crockery & Dinnerware', desc: 'White & custom printed plates, bowls, cups and saucers for restaurants.', badge: 'Popular' },
  { cat: 'kitchen', icon: '🍷', name: 'Glassware Set', desc: 'Wine, water and juice glasses. Durable commercial grade for daily use.', badge: null },
  { cat: 'kitchen', icon: '🪡', name: 'Table Linen', desc: 'Tablecloths, napkins, runners and chair covers. Custom sizing available.', badge: null },
  { cat: 'kitchen', icon: '🔪', name: 'Chef Knife Set', desc: 'Professional kitchen knives, peelers, ladles and complete chef tool kits.', badge: 'New' },
];

let currentFilter = 'all';

function renderProducts(filter) {
  const grid = document.getElementById('prodGrid');
  const filtered = filter === 'all' ? products : products.filter(p => p.cat === filter);
  grid.innerHTML = filtered.map(p => `
    <div class="prod-card">
      <div class="prod-img">
        ${p.badge ? `<div class="prod-badge">${p.badge}</div>` : ''}
        <span style="font-size:4rem;z-index:1;position:relative">${p.icon}</span>
      </div>
      <div class="prod-body">
        <div class="prod-cat">${p.cat === 'amenities' ? 'Hotel Amenities' : p.cat === 'uniforms' ? 'Uniforms' : 'Kitchen & Restaurant'}</div>
        <div class="prod-name">${p.name}</div>
        <div class="prod-desc">${p.desc}</div>
        <div class="prod-footer">
          <div class="prod-moq">MOQ: <span>Bulk Orders</span></div>
          <button class="prod-btn" onclick="inquire('${p.name}')">Enquire</button>
        </div>
      </div>
    </div>
  `).join('');
}

function filterProducts(cat, btn) {
  currentFilter = cat;
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  renderProducts(cat);
}

function inquire(product) {
  document.getElementById('fcat').value = '';
  document.getElementById('fmsg').value = `I'm interested in: ${product}. Please share product details and pricing.`;
  document.getElementById('contact').scrollIntoView({ behavior: 'smooth' });
}

function sendInquiry() {
  const name = document.getElementById('fname').value.trim();
  const phone = document.getElementById('fphone').value.trim();
  if (!name || !phone) {
    alert('Please enter your name and phone number.');
    return;
  }
  const toast = document.getElementById('toast');
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 3500);
  document.getElementById('fname').value = '';
  document.getElementById('fphone').value = '';
  document.getElementById('femail').value = '';
  document.getElementById('fmsg').value = '';
  document.getElementById('fcat').value = '';
}

renderProducts('all');
</script>
</body>
</html>

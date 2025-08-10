<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>CleanShop — Demo Store</title>
  <meta name="description" content="Demo storefront for selling cleaning products" />
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#9aa4b2;
      --accent:#38bdf8;
      --accent-2:#60a5fa;
      --glass: rgba(255,255,255,0.03);
      --radius:12px;
      --max-width:1100px;
      color-scheme: dark;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(1200px 600px at 10% 10%, rgba(56,189,248,0.06), transparent),
                  linear-gradient(180deg, #071029 0%, #071021 100%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      display:flex;
      align-items:flex-start;
      justify-content:center;
      padding:28px;
    }

    .container{
      width:100%;
      max-width:var(--max-width);
    }

    header{
      display:flex;
      gap:16px;
      align-items:center;
      justify-content:space-between;
      margin-bottom:18px;
    }

    .brand{
      display:flex;
      gap:12px;
      align-items:center;
    }
    .logo{
      width:48px;height:48px;border-radius:10px;
      background:linear-gradient(135deg,var(--accent),var(--accent-2));
      display:flex;align-items:center;justify-content:center;font-weight:700;color:#022;
      box-shadow:0 6px 20px rgba(56,189,248,0.08), inset 0 -6px 16px rgba(255,255,255,0.02);
    }
    .brand h1{font-size:18px;margin:0}
    .brand p{margin:0;font-size:12px;color:var(--muted)}

    .controls{display:flex;gap:8px;align-items:center}
    .search{
      background:var(--glass);border:1px solid rgba(255,255,255,0.03);
      backdrop-filter: blur(6px);
      padding:8px 12px;border-radius:10px;color:var(--muted);min-width:220px;
      display:flex;gap:8px;align-items:center;
    }
    .search input{
      background:transparent;border:none;outline:none;color:inherit;font-size:14px;width:160px;
    }

    .btn{
      background:linear-gradient(180deg,rgba(255,255,255,0.03), rgba(255,255,255,0.01));
      border:1px solid rgba(255,255,255,0.04);
      padding:10px 12px;border-radius:10px;color:inherit;cursor:pointer;font-weight:600;
    }
    .btn.primary{
      background:linear-gradient(90deg,var(--accent),var(--accent-2));
      color:#022;border:none;box-shadow:0 8px 30px rgba(90,200,255,0.08);
    }

    main{display:grid;grid-template-columns: 220px 1fr; gap:20px;align-items:start;}

    /* sidebar filters */
    .sidebar{
      background:var(--card);padding:16px;border-radius:12px;border:1px solid rgba(255,255,255,0.02);
    }
    .filter h3{margin:0 0 8px 0;font-size:14px}
    .categories{display:flex;flex-direction:column;gap:6px}
    .chip{
      background:transparent;border:1px solid rgba(255,255,255,0.02);padding:8px;border-radius:8px;cursor:pointer;font-size:13px;color:var(--muted)
    }
    .chip.active{background:rgba(56,189,248,0.08);border-color:rgba(56,189,248,0.18);color:var(--accent)}

    /* product grid */
    .products{
      display:grid;
      grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
      gap:18px;
    }
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px;padding:12px;border:1px solid rgba(255,255,255,0.02);
      display:flex;flex-direction:column;gap:8px;min-height:220px;
    }
    .imgwrap{
      height:120px;border-radius:8px;overflow:hidden;display:flex;align-items:center;justify-content:center;
      background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));
    }
    .imgwrap img{max-width:100%; max-height:100%; object-fit:contain}

    .title{font-weight:600;font-size:15px}
    .desc{font-size:13px;color:var(--muted);flex:1}
    .price-row{display:flex;align-items:center;justify-content:space-between;gap:8px}

    .price{font-weight:700}
    .small{font-size:13px;color:var(--muted)}

    /* cart drawer */
    .cart-btn{
      position:relative;
    }
    .cart-count{
      position:absolute;right:-8px;top:-8px;background:#ff6b6b;color:#062;min-width:22px;height:22px;border-radius:999px;font-size:12px;display:flex;align-items:center;justify-content:center;padding:0 6px;font-weight:700;
    }

    .drawer{
      position:fixed;right:20px;top:80px;width:360px;max-width:calc(100% - 40px);
      background:linear-gradient(180deg, rgba(7,10,16,0.95), rgba(6,9,16,0.97));
      border-radius:12px;padding:16px;border:1px solid rgba(255,255,255,0.04);
      box-shadow:0 20px 60px rgba(2,6,23,0.6);transform:translateX(20px);opacity:0;pointer-events:none;
      transition:all .22s ease;
      z-index:60;
    }
    .drawer.open{transform:none;opacity:1;pointer-events:auto}
    .cart-list{display:flex;flex-direction:column;gap:12px;max-height:380px;overflow:auto;padding-right:8px}
    .cart-item{display:flex;gap:12px;align-items:center}
    .cart-item img{width:60px;height:60px;border-radius:8px;object-fit:cover}
    .qty{display:flex;gap:6px;align-items:center}
    .qty button{padding:6px 8px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--muted);cursor:pointer}

    footer{margin-top:20px;color:var(--muted);font-size:13px;text-align:center}

    /* responsive */
    @media (max-width:880px){
      main{grid-template-columns: 1fr; }
      .sidebar{order:2}
      .drawer{top:auto;bottom:20px;right:20px;width:320px}
    }
  </style>
</head>
<body>
  <div class="container" role="main">
    <header>
      <div class="brand">
        <div class="logo">CS</div>
        <div>
          <h1>CleanShop</h1>
          <p>Eco cleaning products — demo store</p>
        </div>
      </div>

      <div class="controls">
        <div class="search" aria-label="Search products">
          🔎
          <input id="searchInput" placeholder="Search products, e.g. window cleaner" />
        </div>

        <div class="cart-btn">
          <button id="openCartBtn" class="btn">
            🛒 Cart
          </button>
          <div id="cartCount" class="cart-count" style="display:none">0</div>
        </div>

        <button id="clearBtn" class="btn" title="Clear demo cart">Clear</button>
      </div>
    </header>

    <main>
      <aside class="sidebar" aria-label="Filters">
        <div class="filter">
          <h3>Categories</h3>
          <div id="categories" class="categories">
            <!-- buttons injected via JS -->
          </div>
        </div>

        <div style="height:12px"></div>
        <div class="filter">
          <h3>Price</h3>
          <p class="small">Demo prices only — hook up payment gateway for real checkout.</p>
        </div>
      </aside>

      <section>
        <div id="products" class="products" aria-live="polite">
          <!-- product cards injected by JS -->
        </div>

        <footer>
          Tip: This is a static demo. To actually process orders wire a server and payment provider (Stripe/PayPal) and send order emails.
        </footer>
      </section>
    </main>

    <!-- Cart Drawer -->
    <div id="cartDrawer" class="drawer" aria-hidden="true">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:8px">
        <h3 style="margin:0">Your cart</h3>
        <div><button id="closeCartBtn" class="btn">Close</button></div>
      </div>

      <div id="cartList" class="cart-list">
        <!-- items -->
      </div>

      <div style="border-top:1px dashed rgba(255,255,255,0.03);padding-top:12px;margin-top:12px;display:flex;flex-direction:column;gap:8px">
        <div style="display:flex;justify-content:space-between">
          <div class="small">Subtotal</div>
          <div id="subtotal" class="price">0.00 SAR</div>
        </div>
        <div style="display:flex;justify-content:space-between">
          <div class="small">Delivery</div>
          <div id="delivery" class="small">Free</div>
        </div>

        <button id="checkoutBtn" class="btn primary">Checkout — Pay (demo)</button>
        <div class="small" style="opacity:0.8">Clicking checkout will show a demo confirmation (no real payment).</div>
      </div>
    </div>
  </div>

  <script>
    /***** Demo product dataset - replace with API fetch in real project *****/
    const PRODUCTS = [
      {id: 'p1', title: 'Citrus Multi-Surface Cleaner', price: 28.00, category: 'All-Purpose', img: svgData('#FDEDCC', 'Citrus') , desc: 'Concentrated citrus cleaner — streak-free.'},
      {id: 'p2', title: 'Eco Glass Spray', price: 22.50, category: 'Glass', img: svgData('#D6F7FF', 'Glass') , desc: 'Leaves glass shimmering, no residue.'},
      {id: 'p3', title: 'Bamboo Scrub Brush', price: 35.00, category: 'Tools', img: svgData('#DFF7E1', 'Brush') , desc: 'Durable natural-fiber brush.'},
      {id: 'p4', title: 'Lavender Floor Wash', price: 30.00, category: 'Floor', img: svgData('#F3E8FF', 'Floor') , desc: 'Gentle on wood and tile.'},
      {id: 'p5', title: 'Dish Soap — Concentrate', price: 18.00, category: 'Kitchen', img: svgData('#FFF6D9', 'Dish') , desc: 'Leaves dishes clean and fresh.'},
      {id: 'p6', title: 'Bathroom Foaming Cleaner', price: 26.75, category: 'Bathroom', img: svgData('#FFE9F2', 'Bath') , desc: 'Foaming action, fights soap scum.'},
    ];

    // --- Utility: create SVG data URL for placeholder images ---
    function svgData(bg, label){
      const svg = `<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 180'>
        <rect width='100%' height='100%' fill='${bg}'/>
        <text x='50%' y='50%' dominant-baseline='middle' text-anchor='middle' font-family='Arial' font-size='20' fill='#0b1220'>${label}</text>
      </svg>`;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    // --- App state & localStorage persistence ---
    const CART_KEY = 'cleanshop_cart_v1';
    let cart = JSON.parse(localStorage.getItem(CART_KEY) || '{}'); // { productId: qty }

    // --- DOM refs ---
    const productsEl = document.getElementById('products');
    const categoriesEl = document.getElementById('categories');
    const searchInput = document.getElementById('searchInput');
    const cartCountEl = document.getElementById('cartCount');
    const cartDrawer = document.getElementById('cartDrawer');
    const cartList = document.getElementById('cartList');
    const subtotalEl = document.getElementById('subtotal');

    // --- Init ---
    renderCategories();
    renderProducts();
    updateCartUI();

    // --- Filters / search ---
    let activeCategory = 'All';
    searchInput.addEventListener('input', debounce(() => renderProducts(), 200));

    function renderCategories(){
      const cats = ['All', ...Array.from(new Set(PRODUCTS.map(p => p.category)))];
      categoriesEl.innerHTML = '';
      cats.forEach(c => {
        const btn = document.createElement('button');
        btn.className = 'chip' + (c === activeCategory ? ' active' : '');
        btn.textContent = c;
        btn.onclick = () => {
          activeCategory = c;
          document.querySelectorAll('.chip').forEach(el => el.classList.remove('active'));
          btn.classList.add('active');
          renderProducts();
        };
        categoriesEl.appendChild(btn);
      });
    }

    function renderProducts(){
      const q = (searchInput.value || '').trim().toLowerCase();
      const filtered = PRODUCTS.filter(p => {
        if(activeCategory !== 'All' && p.category !== activeCategory) return false;
        if(q && !(p.title.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q) || p.category.toLowerCase().includes(q))) return false;
        return true;
      });

      productsEl.innerHTML = '';
      if(filtered.length === 0){
        productsEl.innerHTML = `<div style="grid-column:1/-1;padding:40px;text-align:center;color:var(--muted)">No products found.</div>`;
        return;
      }

      filtered.forEach(p => {
        const card = document.createElement('article');
        card.className = 'card';
        card.innerHTML = `
          <div class="imgwrap"><img src="${p.img}" alt="${escapeHtml(p.title)}" /></div>
          <div class="title">${escapeHtml(p.title)}</div>
          <div class="desc">${escapeHtml(p.desc)}</div>
          <div class="price-row">
            <div>
              <div class="price">${p.price.toFixed(2)} SAR</div>
              <div class="small">${escapeHtml(p.category)}</div>
            </div>
            <div style="display:flex;flex-direction:column;gap:8px">
              <button class="btn primary add-btn">Add</button>
              <button class="btn view-btn">View</button>
            </div>
          </div>
        `;
        // add event listeners
        card.querySelector('.add-btn').addEventListener('click', () => addToCart(p.id));
        card.querySelector('.view-btn').addEventListener('click', () => showProductModal(p));
        productsEl.appendChild(card);
      });
    }

    // --- Cart functions ---
    function addToCart(productId, qty = 1){
      cart[productId] = (cart[productId] || 0) + qty;
      saveCart();
      updateCartUI();
      flashButton(document.getElementById('openCartBtn'));
    }

    function removeFromCart(productId){
      delete cart[productId];
      saveCart();
      updateCartUI();
    }

    function changeQty(productId, newQty){
      if(newQty <= 0) removeFromCart(productId);
      else cart[productId] = newQty;
      saveCart();
      updateCartUI();
    }

    function saveCart(){
      localStorage.setItem(CART_KEY, JSON.stringify(cart));
    }

    function updateCartUI(){
      const items = Object.entries(cart);
      const totalCount = items.reduce((s,[_id,q]) => s + q, 0);
      if(totalCount === 0){
        cartCountEl.style.display = 'none';
      } else {
        cartCountEl.style.display = 'flex';
        cartCountEl.textContent = totalCount;
      }

      // render cart drawer items
      cartList.innerHTML = '';
      let subtotal = 0;
      items.forEach(([id,qty]) => {
        const product = PRODUCTS.find(p => p.id === id);
        if(!product) return;
        const lineTotal = product.price * qty;
        subtotal += lineTotal;

        const item = document.createElement('div');
        item.className = 'cart-item';
        item.innerHTML = `
          <img src="${product.img}" alt="${escapeHtml(product.title)}" />
          <div style="flex:1">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div style="font-weight:700">${escapeHtml(product.title)}</div>
              <div class="small">${(lineTotal).toFixed(2)} SAR</div>
            </div>
            <div style="display:flex;align-items:center;justify-content:space-between;margin-top:6px">
              <div class="qty">
                <button class="dec">−</button>
                <div style="min-width:28px;text-align:center">${qty}</div>
                <button class="inc">+</button>
              </div>
              <button class="btn" style="padding:6px 8px">Remove</button>
            </div>
          </div>
        `;
        item.querySelector('.inc').addEventListener('click', () => changeQty(id, qty + 1));
        item.querySelector('.dec').addEventListener('click', () => changeQty(id, qty - 1));
        item.querySelector('.btn').addEventListener('click', () => removeFromCart(id));

        cartList.appendChild(item);
      });

      subtotalEl.textContent = subtotal.toFixed(2) + ' SAR';
    }

    // --- Drawer open/close / checkout ---
    document.getElementById('openCartBtn').addEventListener('click', () => {
      cartDrawer.classList.add('open');
      cartDrawer.setAttribute('aria-hidden', 'false');
    });
    document.getElementById('closeCartBtn').addEventListener('click', () => {
      cartDrawer.classList.remove('open');
      cartDrawer.setAttribute('aria-hidden', 'true');
    });

    document.getElementById('checkoutBtn').addEventListener('click', () => {
      // Demo checkout: show a friendly confirmation and clear cart.
      if(Object.keys(cart).length === 0){
        alert('Your cart is empty.');
        return;
      }
      // Normally: send cart to server -> create order -> process payment with Stripe/PayPal SDK
      alert('Demo checkout complete — Thank you! (No real payment was processed)');
      cart = {};
      saveCart();
      updateCartUI();
      cartDrawer.classList.remove('open');
    });

    document.getElementById('clearBtn').addEventListener('click', () => {
      if(confirm('Clear cart and demo localStorage?')){
        cart = {};
        saveCart();
        updateCartUI();
      }
    });

    // --- Small utilities / UI niceties ---
    function showProductModal(p){
      // simple quick modal using window.prompt for demo (replace with nicer modal)
      const want = prompt(`Buy "${p.title}" — price ${p.price.toFixed(2)} SAR.\nQuantity?`, "1");
      const q = parseInt(want,10);
      if(Number.isFinite(q) && q>0) addToCart(p.id, q);
    }

    function escapeHtml(s){ return (s+'').replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c])); }

    function debounce(fn, t=200){
      let tm;
      return (...a)=>{ clearTimeout(tm); tm=setTimeout(()=>fn(...a), t); };
    }

    function flashButton(el){
      el.animate([{ transform:'scale(1)' },{ transform:'scale(1.08)' },{ transform:'scale(1)' }], { duration:250 });
    }

    // small helper to show product details in console (demo)
    window.showCatalog = () => console.table(PRODUCTS);

    // accessibility: close drawer on Esc
    window.addEventListener('keydown', (e) => { if(e.key === 'Escape'){ cartDrawer.classList.remove('open'); }})

    // initial helper: pre-add one product for demo if cart empty (comment out if undesired)
    // if(Object.keys(cart).length === 0) addToCart('p1');

  </script>
</body>
</html>

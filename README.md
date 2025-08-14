
[index.html](https://github.com/user-attachments/files/21776970/index.html)
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>PasarKu — Marketplace Demo</title>
<style>
  :root{
    --bg:#f4f7fb;
    --card:#ffffff;
    --brand:#0f9d58; /* hijau Tokopedia-lite */
    --accent:#34a853;
    --muted:#6b7280;
    --radius:12px;
    --maxw:1200px;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;background:var(--bg);color:#0b1220}
  /* Login screen (full) */
  #login-screen{
    position:fixed;inset:0;background:linear-gradient(180deg,rgba(15,157,88,0.95),rgba(52,168,83,0.95));display:flex;align-items:center;justify-content:center;z-index:2000;
  }
  #login-box{background:white;padding:28px;border-radius:12px;width:320px;box-shadow:0 10px 30px rgba(11,18,32,0.2);text-align:center}
  #login-box h2{margin:0 0 10px}
  #login-box input{width:100%;padding:10px;margin:8px 0;border-radius:8px;border:1px solid #e6e6e6}
  #login-box button{width:100%;padding:10px;margin-top:8px;border-radius:8px;border:none;background:var(--brand);color:white;font-weight:700;cursor:pointer}

  header{background:linear-gradient(90deg,var(--brand),var(--accent));color:white;padding:14px 18px;display:flex;gap:12px;align-items:center;position:sticky;top:0;z-index:100}
  .logo{font-weight:800;font-size:20px;margin-right:6px}
  .search{flex:1;display:flex;align-items:center}
  .search input{width:100%;padding:10px 14px;border-radius:999px;border:none;outline:none;font-size:14px}
  .header-actions{display:flex;gap:12px;align-items:center}
  .cart-icon{position:relative;cursor:pointer}
  .badge{position:absolute;top:-8px;right:-8px;background:#ff3b30;color:white;border-radius:50%;font-size:12px;padding:2px 6px}

  .container{max-width:var(--maxw);margin:18px auto;padding:0 18px}
  nav.categories{display:flex;gap:10px;flex-wrap:wrap;margin:6px 0}
  nav.categories button{background:var(--card);border:none;padding:10px 14px;border-radius:10px;cursor:pointer;box-shadow:0 4px 14px rgba(11,18,32,0.06);font-weight:600}
  nav.categories button.active{outline:3px solid rgba(15,157,88,0.12);transform:translateY(-3px)}

  .hero{display:flex;gap:18px;align-items:center;margin-top:8px}
  .hero .banner{flex:1;background:linear-gradient(180deg,rgba(255,255,255,0.3),transparent);padding:18px;border-radius:var(--radius);box-shadow:0 6px 18px rgba(11,18,32,0.06)}
  .hero h1{margin:0 0 8px;font-size:22px}
  .hero p{margin:0;color:var(--muted)}

  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:18px;margin-top:18px}
  .product{background:var(--card);padding:12px;border-radius:12px;box-shadow:0 8px 20px rgba(11,18,32,0.06);display:flex;flex-direction:column;transition:transform .18s,box-shadow .18s;cursor:pointer;overflow:hidden}
  .product:hover{transform:translateY(-6px);box-shadow:0 18px 40px rgba(11,18,32,0.12)}
  .product .imgwrap{position:relative;border-radius:8px;overflow:hidden}
  .product img{width:100%;height:160px;object-fit:cover;display:block}
  .label{position:absolute;top:8px;left:8px;background:#ff6b6b;color:white;padding:4px 7px;border-radius:6px;font-size:12px}
  .free{position:absolute;top:8px;right:8px;background:#0f9d58;color:white;padding:4px 7px;border-radius:6px;font-size:12px}
  .product h3{font-size:15px;margin:10px 0 6px;line-height:1.2;height:38px;overflow:hidden}
  .price{font-weight:800;color:var(--brand);font-size:15px}
  .meta{display:flex;justify-content:space-between;align-items:center;margin-top:auto;gap:8px}
  .btn{background:var(--brand);color:white;padding:8px 12px;border:none;border-radius:8px;cursor:pointer;font-weight:700}
  .btn.secondary{background:transparent;border:1px solid rgba(0,0,0,0.06);color:var(--brand)}
  .rating{font-size:13px;color:#f5a623}

  /* cart drawer */
  .cart-drawer{position:fixed;right:20px;bottom:20px;background:var(--card);padding:12px;border-radius:12px;box-shadow:0 12px 30px rgba(11,18,32,0.12);min-width:320px;max-width:360px;z-index:120}
  .cart-drawer h4{margin:0 0 8px;font-size:16px}
  .cart-items{max-height:320px;overflow:auto}
  .cart-row{display:flex;gap:8px;align-items:center;border-bottom:1px dashed rgba(0,0,0,0.05);padding:10px 0}
  .cart-row img{width:56px;height:56px;object-fit:cover;border-radius:8px}
  .cart-footer{display:flex;justify-content:space-between;align-items:center;margin-top:12px}

  /* modal */
  .modal-backdrop{position:fixed;inset:0;background:rgba(11,18,32,0.45);display:none;align-items:center;justify-content:center;padding:20px;z-index:130}
  .modal{background:var(--card);padding:18px;border-radius:12px;max-width:840px;width:100%;box-shadow:0 18px 40px rgba(11,18,32,0.2)}
  .modal .grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .modal img{width:100%;border-radius:8px;object-fit:cover}

  footer{margin:40px 0 80px;color:var(--muted);text-align:center}

  /* responsive */
  @media (max-width:900px){ .grid{grid-template-columns:repeat(auto-fill,minmax(160px,1fr))} .product img{height:140px} .modal .grid{grid-template-columns:1fr} .cart-drawer{right:12px;left:12px;min-width:auto;max-width:none}}
</style>
</head>
<body>

<!-- LOGIN SCREEN -->
<div id="login-screen">
  <div id="login-box" role="dialog" aria-modal="true">
    <h2>Selamat datang di PasarKu</h2>
    <p style="color:var(--muted);margin-bottom:12px">Masuk dulu supaya pengalaman lebih personal (demo: isi apa saja)</p>
    <input id="username" placeholder="Username" />
    <input id="password" placeholder="Password" type="password"/>
    <button onclick="doLogin()">Masuk</button>
    <div style="margin-top:10px;color:var(--muted);font-size:13px">Atau klik 'Masuk' untuk lanjut sebagai tamu.</div>
  </div>
</div>

<!-- HEADER -->
<header>
  <div style="display:flex;align-items:center;gap:8px">
    <div class="logo">PasarKu</div>
    <div style="font-size:12px;color:rgba(255,255,255,0.9)">Marketplace Demo</div>
  </div>

  <div class="search" style="margin-left:12px;margin-right:12px;">
    <input id="searchInput" placeholder="Cari produk, contoh: smartphone, sepatu..." />
  </div>

  <div class="header-actions">
    <div style="color:white;font-weight:700;margin-right:6px" id="welcomeLabel">Tamu</div>
    <div class="cart-icon" onclick="toggleCart()" title="Lihat keranjang">🛒
      <div class="badge" id="cartBadge">0</div>
    </div>
  </div>
</header>

<!-- MAIN -->
<main class="container">
  <section class="hero">
    <div class="banner">
      <h1>Belanja cepat, aman, dan lengkap</h1>
      <p>Cari produk favoritmu. Pilih kategori di bawah — setiap kategori memiliki banyak produk untuk dicoba.</p>
    </div>
  </section>

  <nav class="categories" id="categoryNav" aria-label="Kategori"></nav>

  <section>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-top:12px">
      <h2 style="margin:0">Produk</h2>
      <div style="color:var(--muted)">Menampilkan <span id="productCount">0</span> produk</div>
    </div>

    <div class="grid" id="productGrid" aria-live="polite"></div>
  </section>
</main>

<!-- CART DRAWER -->
<div class="cart-drawer" id="cartDrawer" style="display:none">
  <h4>Keranjang Saya</h4>
  <div class="cart-items" id="cartItems"></div>
  <div class="cart-footer">
    <div><strong>Total:</strong> Rp <span id="cartTotal">0</span></div>
    <div style="display:flex;gap:8px">
      <button class="btn secondary" onclick="clearCart()">Kosongkan</button>
      <button class="btn" onclick="checkout()">Checkout</button>
    </div>
  </div>
</div>

<!-- MODAL -->
<div class="modal-backdrop" id="modalBackdrop">
  <div class="modal" role="dialog" aria-modal="true">
    <div id="modalContent"></div>
    <div style="text-align:right;margin-top:12px">
      <button class="btn" onclick="closeModal()">Tutup</button>
    </div>
  </div>
</div>

<footer>Demo PasarKu — Hanya untuk pembelajaran. Tidak terhubung ke server.</footer>

<script>
/* ---------- DATA ---------- */
/* images from unsplash with queries to vary images */
const DATA = {
  "Elektronik": [
    {id: 1001, name:"Smartphone X Pro", price:5500000, img:"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=60", freeShip:true, discount:10},
    {id: 1002, name:"Laptop Ultra 14\"", price:12500000, img:"https://images.unsplash.com/photo-1518779578993-ec3579fee39f?auto=format&fit=crop&w=800&q=60", freeShip:false, discount:0},
    {id: 1003, name:"Headphone Noise-Cancelling", price:850000, img:"https://images.unsplash.com/photo-1518444029232-9a9d6d5e3dfb?auto=format&fit=crop&w=800&q=60", freeShip:true, discount:15},
    {id: 1004, name:"Smartwatch Series 6", price:2200000, img:"https://images.unsplash.com/photo-1526378722987-5a8b8d18b3d9?auto=format&fit=crop&w=800&q=60", freeShip:true, discount:5},
    {id: 1005, name:"Kamera Mirrorless", price:8200000, img:"https://images.unsplash.com/photo-1495427513699-cc8a4a9c4f99?auto=format&fit=crop&w=800&q=60", freeShip:false, discount:12},
    {id: 1006, name:"Speaker Bluetooth", price:350000, img:"https://images.unsplash.com/photo-1544197150-b99a580bb7a8?auto=format&fit=crop&w=800&q=60", freeShip:true, discount:0},
    {id: 1007, name:"Powerbank 20000mAh", price:175000, img:"https://images.unsplash.com/photo-1511988617509-a57c8a288659?auto=format&fit=crop&w=800&q=60", freeShip:false, discount:8}
  ],
  "Fashion": [
    {id:2001,name:"Kaos Basic Lengan Pendek",price:75000,img:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:2002,name:"Jaket Bomber",price:250000,img:"https://images.unsplash.com/photo-1520975911214-49f6b3d9c1d0?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:20},
    {id:2003,name:"Rok Midi",price:120000,img:"https://images.unsplash.com/photo-1520975698516-2b4f066e5f28?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:0},
    {id:2004,name:"Sepatu Sneakers Classic",price:320000,img:"https://images.unsplash.com/photo-1528701800489-5c2f57b7a2d3?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:10},
    {id:2005,name:"Tas Selempang Kulit",price:420000,img:"https://images.unsplash.com/photo-1519744792095-2f2205e87b6f?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:15},
    {id:2006,name:"Topi Baseball",price:65000,img:"https://images.unsplash.com/photo-1542060749-6f6c2f1b6b1b?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0}
  ],
  "Olahraga": [
    {id:3001,name:"Sepatu Lari Pro",price:480000,img:"https://images.unsplash.com/photo-1528701800489-5c2f57b7a2d3?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:5},
    {id:3002,name:"Baju Olahraga QuickDry",price:100000,img:"https://images.unsplash.com/photo-1520975698516-2b4f066e5f28?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:3003,name:"Matras Yoga",price:150000,img:"https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:10},
    {id:3004,name:"Dumbbell Set 10kg",price:350000,img:"https://images.unsplash.com/photo-1599058917763-9c1f6d9f3f7d?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:0},
    {id:3005,name:"Bola Sepak Futsal",price:95000,img:"https://images.unsplash.com/photo-1571019613914-85f342c52a3e?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:3006,name:"Sepeda Lipat",price:2200000,img:"https://images.unsplash.com/photo-1518444029232-9a9d6d5e3dfb?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:7}
  ],
  "Makanan": [
    {id:4001,name:"Keripik Singkong Gurih",price:25000,img:"https://images.unsplash.com/photo-1604908177237-3f0f6b3b9d10?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:4002,name:"Kopi Bubuk Arabika 250g",price:85000,img:"https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:5},
    {id:4003,name:"Mie Instan Premium (1 pack)",price:12000,img:"https://images.unsplash.com/photo-1604152135912-04a9a3b3c1d8?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:0},
    {id:4004,name:"Sate Ayam Midi (Paket)",price:45000,img:"https://images.unsplash.com/photo-1604908177221-5ec7d8d8d4b1?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:10},
    {id:4005,name:"Kue Kering Coklat",price:40000,img:"https://images.unsplash.com/photo-1547924232-cd3f4f7f8b4b?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0}
  ],
  "Kecantikan": [
    {id:5001,name:"Lipstik Matte",price:85000,img:"https://images.unsplash.com/photo-1572378244721-4d7a6be1f08b?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:5002,name:"Serum Wajah 30ml",price:175000,img:"https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:12},
    {id:5003,name:"Paket Perawatan Kulit",price:320000,img:"https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:15},
    {id:5004,name:"Masker Wajah 10pcs",price:60000,img:"https://images.unsplash.com/photo-1581581443201-9e6c1e0a6c9a?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0}
  ],
  "Rumah Tangga": [
    {id:6001,name:"Set Panci 3 pcs",price:420000,img:"https://images.unsplash.com/photo-1586201375761-83865001e5a0?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:8},
    {id:6002,name:"Blender Multifungsi",price:350000,img:"https://images.unsplash.com/photo-1503602642458-232111445657?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:6003,name:"Set Peralatan Makan",price:220000,img:"https://images.unsplash.com/photo-1524594154908-2b8e7e0b2a9f?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:0},
    {id:6004,name:"Vacuum Cleaner Mini",price:480000,img:"https://images.unsplash.com/photo-1581606122042-7a1a1a7d7f1b?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:10}
  ],
  "Aksesoris": [
    {id:7001,name:"Jam Tangan Elegan",price:250000,img:"https://images.unsplash.com/photo-1518549631780-9b2e8a5b7b35?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:7002,name:"Kacamata Hitam",price:125000,img:"https://images.unsplash.com/photo-1491553895911-0055eca6402d?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:5},
    {id:7003,name:"Gelang Kulit",price:90000,img:"https://images.unsplash.com/photo-1520975911214-49f6b3d9c1d0?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:7004,name:"Case HP Premium",price:65000,img:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=800&q=60",freeShip:true,discount:0},
    {id:7005,name:"Headband Sport",price:25000,img:"https://images.unsplash.com/photo-1520975698516-2b4f066e5f28?auto=format&fit=crop&w=800&q=60",freeShip:false,discount:0}
  ]
};

/* ---------- STATE & PERSISTENCE ---------- */
const CART_KEY = 'pasarku_cart_v2';
let state = {
  currentCategory: null,
  productsFiltered: [],
  cart: loadCart(),
  user: null
};

function loadCart(){ try{ return JSON.parse(localStorage.getItem(CART_KEY)) || []; } catch(e){ return []; } }
function saveCart(){ localStorage.setItem(CART_KEY, JSON.stringify(state.cart)); renderCart(); }

/* ---------- UTIL ---------- */
function formatRp(n){ if(typeof n !== 'number') n = Number(n)||0; return n.toString().replace(/\B(?=(\d{3})+(?!\d))/g, "."); }
function getAllCategories(){ return Object.keys(DATA); }

/* ---------- RENDER FUNCTIONS ---------- */
function renderCategoryNav(){
  const nav = document.getElementById('categoryNav'); nav.innerHTML = '';
  getAllCategories().forEach(cat=>{
    const btn = document.createElement('button');
    btn.innerText = cat;
    if(state.currentCategory === cat) btn.classList.add('active');
    btn.onclick = ()=>{ setCategory(cat); };
    nav.appendChild(btn);
  });
  // "Semua" button
  const allBtn = document.createElement('button');
  allBtn.innerText = 'Semua';
  if(state.currentCategory === null) allBtn.classList.add('active');
  allBtn.onclick = ()=>{ setCategory(null); };
  nav.insertBefore(allBtn, nav.firstChild);
}

function renderProducts(){
  const grid = document.getElementById('productGrid'); grid.innerHTML = '';
  const list = state.productsFiltered;
  document.getElementById('productCount').innerText = list.length;
  list.forEach(p=>{
    const card = document.createElement('div'); card.className = 'product';
    // image + labels
    const imgwrap = document.createElement('div'); imgwrap.className='imgwrap';
    const img = document.createElement('img'); img.src = p.img; img.alt = p.name;
    imgwrap.appendChild(img);
    if(p.discount && p.discount>0){
      const lab = document.createElement('div'); lab.className='label'; lab.innerText = `-${p.discount}%`; imgwrap.appendChild(lab);
    }
    if(p.freeShip){
      const free = document.createElement('div'); free.className='free'; free.innerText = 'Gratis Ongkir'; imgwrap.appendChild(free);
    }
    card.appendChild(imgwrap);
    // body
    const body = document.createElement('div'); body.className='product-body';
    const h = document.createElement('h3'); h.innerText = p.name; body.appendChild(h);
    const pr = document.createElement('div'); pr.className='price'; pr.innerText = 'Rp ' + formatRp(p.price); body.appendChild(pr);
    // rating demo
    const rating = document.createElement('div'); rating.className='rating'; rating.innerText='⭐ ' + ( (Math.floor(Math.random()*2)+4) + '.' + Math.floor(Math.random()*9) ); body.appendChild(rating);
    // meta
    const meta = document.createElement('div'); meta.className='meta';
    const btnView = document.createElement('button'); btnView.className='btn secondary'; btnView.innerText='Lihat'; btnView.onclick=(e)=>{ e.stopPropagation(); openDetail(p); };
    const btnAdd = document.createElement('button'); btnAdd.className='btn'; btnAdd.innerText='Tambah'; btnAdd.onclick=(e)=>{ e.stopPropagation(); addToCart(p); showToast('Ditambahkan ke keranjang'); };
    meta.appendChild(btnView); meta.appendChild(btnAdd);
    body.appendChild(meta);
    card.appendChild(body);
    // click to detail
    card.onclick = ()=> openDetail(p);
    grid.appendChild(card);
  });
}

function renderCart(){
  // update badge + drawer
  const badge = document.getElementById('cartBadge'); const count = state.cart.reduce((s,i)=>s+i.qty,0);
  badge.innerText = count || 0;
  const itemsEl = document.getElementById('cartItems'); itemsEl.innerHTML = '';
  let total = 0;
  state.cart.forEach(it=>{
    total += it.price * it.qty;
    const row = document.createElement('div'); row.className='cart-row';
    row.innerHTML = `
      <img src="${it.img}" alt="${it.name}">
      <div style="flex:1">
        <div style="font-weight:700">${it.name}</div>
        <div style="color:var(--muted);font-size:13px">Rp ${formatRp(it.price)} × ${it.qty}</div>
      </div>
      <div style="display:flex;flex-direction:column;gap:6px">
        <button class="btn" style="padding:6px 8px" onclick="changeQty(${it.id},1)">+</button>
        <button class="btn secondary" style="padding:6px 8px" onclick="changeQty(${it.id},-1)">-</button>
      </div>
    `;
    itemsEl.appendChild(row);
  });
  document.getElementById('cartTotal').innerText = formatRp(total);
}

/* ---------- ACTIONS ---------- */
function setCategory(cat){
  state.currentCategory = cat;
  if(!cat) {
    // all
    state.productsFiltered = Object.values(DATA).flat();
  } else {
    state.productsFiltered = (DATA[cat] || []).map(x=>({...x}));
  }
  // apply search if any
  const q = document.getElementById('searchInput').value.trim().toLowerCase();
  if(q) state.productsFiltered = state.productsFiltered.filter(p=>p.name.toLowerCase().includes(q));
  renderCategoryNav();
  renderProducts();
}

function openDetail(product){
  document.getElementById('modalBackdrop').style.display = 'flex';
  const modal = document.getElementById('modalContent');
  modal.innerHTML = `
    <div class="grid">
      <div>
        <img src="${product.img}" alt="${product.name}">
      </div>
      <div>
        <h2 style="margin-top:0">${product.name}</h2>
        <div style="font-weight:800;color:var(--brand);font-size:18px">Rp ${formatRp(product.price)}</div>
        <div style="color:var(--muted);margin:8px 0">Kategori: ${getCategoryOfProduct(product.id)}</div>
        <p style="margin:8px 0;color:var(--muted)">Deskripsi singkat produk demo. Tambahkan detail lebih lengkap bila diperlukan (ukuran, warna, spesifikasi).</p>
        <div style="display:flex;gap:8px;margin-top:12px">
          <button class="btn" onclick="addToCartById(${product.id});closeModal();showToast('Ditambahkan ke keranjang')">Tambah ke Keranjang</button>
          <button class="btn secondary" onclick="closeModal()">Tutup</button>
        </div>
      </div>
    </div>
  `;
}

function closeModal(){ document.getElementById('modalBackdrop').style.display = 'none'; }

function addToCart(product){
  const exists = state.cart.find(i=>i.id===product.id);
  if(exists){ exists.qty++; } else { state.cart.push({id:product.id,name:product.name,price:product.price,img:product.img,qty:1}); }
  saveCart();
}
function addToCartById(id){
  for(const cat of Object.keys(DATA)){
    const found = DATA[cat].find(p=>p.id===id);
    if(found){ addToCart(found); break; }
  }
}
function changeQty(id, delta){
  const it = state.cart.find(x=>x.id===id); if(!it) return;
  it.qty += delta; if(it.qty<=0) state.cart = state.cart.filter(x=>x.id!==id);
  saveCart();
}
function clearCart(){ state.cart = []; saveCart(); showToast('Keranjang dikosongkan'); }

function toggleCart(){
  const drawer = document.getElementById('cartDrawer');
  drawer.style.display = (drawer.style.display === 'none' || drawer.style.display === '') ? 'block' : 'none';
  renderCart();
}

function checkout(){
  if(state.cart.length === 0){ alert('Keranjang kosong'); return; }
  // open checkout in modal
  document.getElementById('modalBackdrop').style.display = 'flex';
  const modal = document.getElementById('modalContent');
  modal.innerHTML = `
    <h3>Checkout</h3>
    <div style="display:flex;flex-direction:column;gap:8px">
      <input id="c_name" placeholder="Nama lengkap" style="padding:8px;border-radius:8px;border:1px solid #eee">
      <input id="c_address" placeholder="Alamat lengkap" style="padding:8px;border-radius:8px;border:1px solid #eee">
      <input id="c_phone" placeholder="No. HP" style="padding:8px;border-radius:8px;border:1px solid #eee">
      <div style="display:flex;justify-content:flex-end;gap:8px;margin-top:6px">
        <button class="btn" onclick="placeOrder()">Bayar Sekarang</button>
        <button class="btn secondary" onclick="closeModal()">Batal</button>
      </div>
    </div>
  `;
}

function placeOrder(){
  const name = document.getElementById('c_name').value.trim();
  const addr = document.getElementById('c_address').value.trim();
  const phone = document.getElementById('c_phone').value.trim();
  if(!name || !addr || !phone){ alert('Lengkapi data pengiriman'); return; }
  const total = state.cart.reduce((s,i)=>s+i.price*i.qty,0);
  // simulate order
  const orderId = 'ORD' + Date.now();
  state.cart = []; saveCart(); closeModal();
  alert(`Pesanan berhasil! ID: ${orderId}\nTotal: Rp ${formatRp(total)}\nTerima kasih, ${name}.`);
}

/* ---------- SEARCH ---------- */
document.getElementById('searchInput').addEventListener('input', (e)=>{
  const q = e.target.value.trim().toLowerCase();
  if(!q){
    // restore current category listing
    setCategory(state.currentCategory);
    return;
  }
  // search everywhere
  const all = Object.values(DATA).flat();
  state.productsFiltered = all.filter(p => p.name.toLowerCase().includes(q));
  renderProducts();
});

/* ---------- HELPER ---------- */
function getCategoryOfProduct(id){
  for(const cat of Object.keys(DATA)){
    if(DATA[cat].some(p=>p.id===id)) return cat;
  }
  return 'Lainnya';
}

/* ---------- TOAST ---------- */
let toastTimer = null;
function showToast(msg){
  if(toastTimer) clearTimeout(toastTimer);
  const t = document.createElement('div');
  t.innerText = msg;
  t.style = 'position:fixed;left:50%;transform:translateX(-50%);bottom:90px;background:#111;color:white;padding:10px 14px;border-radius:10px;box-shadow:0 8px 20px rgba(0,0,0,0.2);z-index:160';
  document.body.appendChild(t);
  toastTimer = setTimeout(()=>{ t.remove(); toastTimer = null; },1500);
}

/* ---------- LOGIN ---------- */
function doLogin(){
  const u = document.getElementById('username').value.trim() || 'Tamu';
  // in demo, we don't validate password
  state.user = {name: u};
  document.getElementById('welcomeLabel').innerText = u;
  document.getElementById('login-screen').style.display = 'none';
  // initialize view: show all
  setCategory(null);
  renderCart();
}

/* ---------- INITIALIZE ---------- */
(function init(){
  renderCategoryNav();
  // default: all products
  state.productsFiltered = Object.values(DATA).flat();
  renderProducts();
  renderCart();
})();

/* Utility: hide modal on backdrop click */
document.getElementById('modalBackdrop').addEventListener('click', (e)=>{
  if(e.target.id === 'modalBackdrop') closeModal();
});
</script>

</body>
</html>

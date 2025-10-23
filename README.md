<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>BAROKAH KONVEKSI</title>
  <style>
    :root{--accent:#0f766e;--muted:#6b7280}
    body{font-family:Inter,ui-sans-serif,system-ui,Arial, sans-serif;margin:0;background:#f8fafc;color:#0f172a}
    header{background:linear-gradient(90deg,#06b6d4, #0ea5a4);color:#fff;padding:32px 20px;text-align:center}
    .container{max-width:1000px;margin:24px auto;padding:0 16px}
    h1{margin:0;font-size:28px;letter-spacing:1px}
    p.lead{margin:8px 0 0;opacity:.95}
    .hero{display:flex;gap:20px;align-items:center;flex-wrap:wrap;margin-top:20px}
    .card{background:#fff;border-radius:12px;box-shadow:0 6px 20px rgba(2,6,23,0.07);padding:18px;flex:1;min-width:260px}
    .product-img{width:100%;height:220px;border-radius:8px;display:block;object-fit:cover;background:linear-gradient(180deg,#fff,#f3f4f6);}
    .price{font-weight:700;color:var(--accent);font-size:20px}
    .muted{color:var(--muted);font-size:14px}
    .btn{display:inline-block;padding:10px 14px;border-radius:8px;border:0;cursor:pointer;font-weight:600}
    .btn-primary{background:var(--accent);color:#fff}
    .btn-outline{background:transparent;border:2px solid #e6eef0;color:var(--accent)}
    footer{margin:40px 0 60px;text-align:center;color:var(--muted)}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
    .info{background:#fff;padding:16px;border-radius:12px}
    .actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    .small{font-size:13px}
    .chip{display:inline-block;padding:6px 10px;background:#eef7f6;border-radius:999px;font-weight:600;color:var(--accent)}
    /* modal */
    .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.5);display:none;align-items:center;justify-content:center}
    .modal{background:#fff;padding:18px;border-radius:12px;max-width:420px;width:90%;box-shadow:0 10px 40px rgba(2,6,23,0.2)}
    .close{background:#eee;border-radius:8px;padding:6px 8px;border:0;cursor:pointer}
    .toast{position:fixed;right:20px;bottom:20px;background:#111827;color:#fff;padding:10px 14px;border-radius:10px;display:none}
  </style>
</head>
<body>
  <header>
    <h1>BAROKAH KONVEKSI</h1>
    <p class="lead">Pakaian kualitas rapi — Harga terjangkau di bawah Rp 20.000</p>
  </header>

  <main class="container">
    <section class="hero">
      <div class="card">
        <!-- Embedded SVG as the product image so file is standalone -->
        <img class="product-img" alt="Contoh produk - kaos konveksi" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 520'><defs><linearGradient id='g' x1='0' x2='1'><stop offset='0' stop-color='%2306b6d4'/><stop offset='1' stop-color='%230ea5a4'/></linearGradient></defs><rect width='100%' height='100%' fill='%23f8fafc'/><g transform='translate(100,60)'><rect width='600' height='400' rx='24' fill='url(%23g)' opacity='0.13'/><g transform='translate(120,40)'><path d='M80 0c18 0 26 22 44 22 18 0 26-22 44-22s46 18 46 18v210c0 40-38 40-38 40H76s-38 0-38-40V18s28-18 46-18z' fill='%23ffffff' stroke='%230e6b66' stroke-width='6'/><rect x='68' y='138' width='120' height='14' rx='6' fill='%230e6b66' opacity='0.06'/></g></g><text x='18' y='496' font-family='Arial, Helvetica, sans-serif' font-size='20' fill='%236b7280'>BAROKAH KONVEKSI — Contoh gambar produk</text></svg>"/>

        <h2 style="margin:12px 0 6px">Kaos Polos - Jahit Rapi</h2>
        <div class="price">Rp 19.900</div>
        <div class="muted small">Harga sudah di bawah Rp 20.000 — (murah & rapih)</div>

        <div class="actions">
          <button class="btn btn-primary" id="orderBtn">Pesan Sekarang</button>
          <button class="btn btn-outline" id="callBtn">Telepon</button>
          <button class="btn" id="waBtn">WhatsApp</button>
        </div>
      </div>

      <aside class="card" style="min-width:300px">
        <h3>Kontak & Alamat</h3>
        <div class="info">
          <div><strong>Telepon / WhatsApp</strong></div>
          <div class="chip">081222540579</div>
          <div style="margin-top:10px"><strong>Alamat</strong></div>
          <div class="muted small">Jalan Cibaligo Timur RT 01 RW 29 No 110</div>

          <div style="margin-top:12px">
            <a id="mapLink" class="small" href="#">Buka di Peta</a>
          </div>

          <div style="margin-top:16px">
            <button class="btn btn-primary" id="copyBtn">Salin Kontak</button>
            <button class="btn" id="directionsBtn">Arahkan</button>
          </div>
        </div>
      </aside>
    </section>

    <section style="margin-top:18px">
      <h3>Kenapa memilih kami?</h3>
      <div class="grid">
        <div class="info">
          <strong>Harga Terjangkau</strong>
          <p class="muted small">Model sederhana, bahan nyaman, dan harga di bawah Rp 20.000.</p>
        </div>
        <div class="info">
          <strong>Jahit Rapi</strong>
          <p class="muted small">Pengrajin berpengalaman — kualitas jahitan diperhatikan.</p>
        </div>
        <div class="info">
          <strong>Pesan Mudah</strong>
          <p class="muted small">Klik tombol WhatsApp atau Telepon untuk pesan cepat.</p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    &copy; <span id="year"></span> BAROKAH KONVEKSI — Harga di bawah Rp 20.000 • Kontak: 081222540579
  </footer>

  <!-- modal & toast -->
  <div id="modal" class="modal-backdrop" role="dialog" aria-hidden="true">
    <div class="modal" role="document">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <strong>Form Pesanan</strong>
        <button class="close" id="closeModal">✕</button>
      </div>
      <p class="small muted">Isi data singkat — pesanan akan dikonfirmasi lewat WhatsApp / telepon.</p>
      <form id="orderForm">
        <div style="margin-top:8px">
          <label class="small">Nama</label>
          <input required name="name" style="width:100%;padding:8px;margin-top:6px;border-radius:8px;border:1px solid #e6eef0" />
        </div>
        <div style="margin-top:8px">
          <label class="small">Jumlah</label>
          <input required name="qty" type="number" min="1" value="1" style="width:100%;padding:8px;margin-top:6px;border-radius:8px;border:1px solid #e6eef0" />
        </div>
        <div style="margin-top:12px;display:flex;gap:8px;justify-content:flex-end">
          <button type="button" class="btn" id="cancelOrder">Batal</button>
          <button type="submit" class="btn btn-primary">Kirim Pesanan</button>
        </div>
      </form>
    </div>
  </div>

  <div id="toast" class="toast">Tersalin ke clipboard</div>

  <script>
    // populate year
    document.getElementById('year').textContent = new Date().getFullYear();

    // address -> maps link (Google Maps search URL)
    const address = encodeURIComponent('Jalan Cibaligo Timur RT 01 RW 29 No 110');
    const mapHref = 'https://www.google.com/maps/search/?api=1&query=' + address;
    const mapLink = document.getElementById('mapLink');
    mapLink.href = mapHref;
    mapLink.target = '_blank';

    // buttons
    const orderBtn = document.getElementById('orderBtn');
    const modal = document.getElementById('modal');
    const closeModal = document.getElementById('closeModal');
    const orderForm = document.getElementById('orderForm');
    const cancelOrder = document.getElementById('cancelOrder');
    const toast = document.getElementById('toast');

    orderBtn.addEventListener('click', ()=>{ modal.style.display='flex'; modal.setAttribute('aria-hidden','false'); });
    closeModal.addEventListener('click', ()=>{ modal.style.display='none'; modal.setAttribute('aria-hidden','true'); });
    cancelOrder.addEventListener('click', ()=>{ modal.style.display='none'; modal.setAttribute('aria-hidden','true'); });

    orderForm.addEventListener('submit', (e)=>{
      e.preventDefault();
      const data = new FormData(orderForm);
      const name = data.get('name');
      const qty = data.get('qty');
      // open WhatsApp with prefilled message
      const waNumber = '6281222540579'; // +62 812-2254-0579
      const message = encodeURIComponent(`Halo Barokah Konveksi, saya ${name}. Saya pesan ${qty} kaos. Mohon konfirmasi.`);
      const waUrl = `https://wa.me/${waNumber}?text=${message}`;
      window.open(waUrl, '_blank');
      modal.style.display='none';
    });

    // telephone button
    document.getElementById('callBtn').addEventListener('click', ()=>{
      window.location.href = 'tel:081222540579';
    });

    // whatsapp direct
    document.getElementById('waBtn').addEventListener('click', ()=>{
      const waNumber = '6281222540579';
      window.open(`https://wa.me/${waNumber}`, '_blank');
    });

    // copy contact
    document.getElementById('copyBtn').addEventListener('click', async ()=>{
      try{
        await navigator.clipboard.writeText('081222540579');
        toast.style.display='block';
        setTimeout(()=>{ toast.style.display='none'; },1800);
      }catch(e){ alert('Gagal menyalin. Silakan salin secara manual: 081222540579'); }
    });

    // directions button opens google maps directions
    document.getElementById('directionsBtn').addEventListener('click', ()=>{
      window.open('https://www.google.com/maps/dir/?api=1&destination='+address, '_blank');
    });
  </script>
</body>
</html>

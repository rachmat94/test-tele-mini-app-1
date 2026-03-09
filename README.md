# 🚀 CodeStore — Telegram Mini App

Toko digital source code berbasis Telegram Mini App (Web App).

## 📁 Struktur Project

```
telegram-miniapp/
├── index.html          ← File utama Mini App
└── README.md           ← Dokumentasi ini
```

## ✨ Fitur

- 🏠 **Beranda** — Hero banner, kategori filter, produk featured & grid
- 🛒 **Keranjang** — Tambah/hapus produk, total harga, checkout
- 📦 **Pesanan** — Riwayat transaksi
- 👤 **Profil** — Info user dari Telegram, menu pengaturan
- 🎨 **Dark UI** premium — Animasi smooth, font modern
- 📱 **Full Mobile** — Dioptimasi untuk Telegram WebApp

## 🔧 Cara Deploy

### 1. Host file HTML

Upload `index.html` ke salah satu platform:
- **Vercel**: `vercel deploy`
- **Netlify**: Drag & drop folder
- **GitHub Pages**: Aktifkan di repo settings

### 2. Buat Bot Telegram

```
1. Buka @BotFather di Telegram
2. Ketik /newbot
3. Ikuti instruksi, catat TOKEN bot
```

### 3. Daftarkan Mini App ke Bot

```
1. Di @BotFather, ketik /newapp atau /mybots
2. Pilih bot kamu
3. Pilih "Bot Settings" → "Menu Button" atau "Web App"
4. Masukkan URL hosting kamu
```

### 4. Test Mini App

```
1. Buka bot kamu di Telegram
2. Klik tombol menu / kirim /start
3. Mini App akan terbuka!
```

## 🛠️ Kustomisasi Produk

Edit array `products` di dalam `<script>` pada `index.html`:

```javascript
const products = [
  {
    id: 1,
    name: "Nama Produk",
    emoji: "🛒",
    cat: "ecommerce",        // web | mobile | bot | api | ecommerce
    lang: "Next.js",
    price: 299000,           // Harga dalam Rupiah
    oldPrice: 499000,        // null jika tidak ada harga coret
    badge: "HOT",            // HOT | NEW | SALE | null
    stars: "★★★★★",
    bg: "thumb-bg-1",        // thumb-bg-1 s/d thumb-bg-6
    desc: "Deskripsi produk...",
    features: ["Fitur 1", "Fitur 2"],
    featured: true           // Tampil di bagian Editor's Pick
  },
  // tambah produk lainnya...
];
```

## 💳 Integrasi Pembayaran (Production)

Untuk payment gateway nyata, integrasikan:

- **Midtrans** — [midtrans.com](https://midtrans.com)
- **Xendit** — [xendit.co](https://xendit.co)
- **Telegram Stars** — Native payment via Telegram

Tambahkan endpoint backend untuk:
1. Buat invoice/payment link
2. Handle webhook konfirmasi bayar
3. Kirim file source code ke user

## 🤖 Backend Minimal (Node.js)

```javascript
// server.js
const express = require('express');
const TelegramBot = require('node-telegram-bot-api');
const app = express();
const bot = new TelegramBot(process.env.BOT_TOKEN, { webhook: true });

// Handle setelah pembayaran sukses
app.post('/payment/success', async (req, res) => {
  const { userId, productId } = req.body;
  // Kirim file ke user
  await bot.sendDocument(userId, `./files/${productId}.zip`, {
    caption: '✅ Pembelian berhasil! Source code terlampir.'
  });
  res.json({ ok: true });
});

app.listen(3000);
```

## 📊 Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Frontend | HTML, CSS, Vanilla JS |
| Telegram API | Telegram Web App JS SDK |
| Font | Space Mono + Syne (Google Fonts) |
| Hosting | Vercel / Netlify / GitHub Pages |

## 📝 Lisensi

MIT License — bebas digunakan dan dimodifikasi.

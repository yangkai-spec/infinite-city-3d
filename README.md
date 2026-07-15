<p align="center">
  <img src="banner.svg" alt="Infinite City 3D banner" width="100%">
</p>

<h1 align="center">🌆 INFINITE CITY 3D</h1>
<p align="center"><i>a.k.a. "Mini GTA 3D" — kota terbuka tanpa akhir, dibangun 100% lewat prompt</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r128-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js r128">
  <img src="https://img.shields.io/badge/Built%20with-Claude%20Sonnet%205-D97757?style=flat-square" alt="Built with Claude Sonnet 5">
  <img src="https://img.shields.io/badge/Kode%20Manual-0%25-4fc3f7?style=flat-square" alt="0 percent manual code">
  <img src="https://img.shields.io/badge/License-MIT-2f3640?style=flat-square" alt="MIT License">
</p>

---

## Nol baris kode diketik manual

Serius. Setiap fisika tabrakan, setiap AI polisi yang ngejar sampai ujung kota, setiap gedung yang berdiri di kota prosedural tak berujung ini — semuanya lahir dari kalimat, bukan dari keyboard yang mengetik `function` satu per satu.

Satu file HTML. **1.128 baris kode. ~58KB.** Ditulis sepenuhnya oleh **Claude Sonnet 5** (Anthropic), diarahkan lewat percakapan dan *prompt* dalam Bahasa Indonesia — bukan satu karakter pun disentuh lewat text editor.

## ✨ Apa Ini?

**Infinite City 3D** adalah sandbox kota terbuka 3D yang jalan langsung di browser: nyetir bebas, bikin onar, dikejar polisi, dan sistem buron yang makin ganas seiring kamu makin ugal-ugalan — semua lewat WebGL, tanpa install apa pun.

> Proyek ini fan-made, untuk pembelajaran & portofolio. Tidak berafiliasi dengan Rockstar Games / Take-Two Interactive. Semua kota, kendaraan, dan karakter di dalamnya digenerate prosedural dari nol — bukan aset dari game manapun.

## 🎮 Fitur

- 🏙️ **Kota prosedural tanpa batas** — dunia digenerate per-*chunk* saat kamu berkendara, jadi nggak pernah benar-benar habis dijelajahi
- 🚗 **8 tipe kendaraan** — dari motor yang gesit sampai bus & truk kargo yang berat dan lambat, masing-masing dengan bobot dan kecepatan sendiri
- 🚔 **Sistem buron dinamis (⭐1–5)** — bikin onar di jalan, polisi akan mengejar sampai menembak
- 🚶 **Pejalan kaki hidup** — NPC dengan variasi warna kulit, baju, sampai warna rambut ala karakter anime
- 🚂 **Kereta yang melintas** di rel tetap — menambah bahaya (dan kehidupan) ke kota
- 🏥 **Ekonomi & rumah sakit** — pulihkan nyawa dengan uang hasil "kerja keras" di jalanan ($10/HP)
- 🗺️ **Minimap real-time** — lacak posisi polisi, kendaraan, kereta, dan rumah sakit terdekat
- 🌆 **Pencahayaan atmosferik** — shadow dinamis, fog kedalaman, lampu jalan yang bikin kota terasa hidup pas malam
- 📱 **Zero install** — 1 file HTML, buka di browser, langsung main

## 🕹️ Cara Main

| Tombol | Aksi |
|---|---|
| `W A S D` | Gerak / Nyetir |
| `F` | Masuk / Keluar mobil |
| `H` | Beli HP di rumah sakit ($10/HP) |
| `Shift` | Lari / Turbo |
| `Space` | Rem tangan |
| Mouse (klik + tahan) | Putar kamera |

## 🤖 Dibangun 100% Lewat Prompt

Ini bukan template yang dipoles dikit lalu diklaim buatan sendiri. Dari kanvas kosong sampai kota 3D dengan AI polisi, ekonomi, dan minimap real-time — semuanya ditulis oleh **Claude Sonnet 5**, murni dari instruksi bahasa natural.

Peran saya di sini sutradara, bukan penulis kode: mendeskripsikan dunia yang saya mau, meminta fitur, menguji hasilnya di browser, lalu meminta perbaikan lagi — berulang-ulang — sampai setiap detail (dari cara mobil menabrak sampai kapan lampu jalan menyala) terasa pas. Jejak proses itu bahkan masih menempel di nama file aslinya: `index__6_fixed__13_.html`.

Proyek kecil ini adalah bukti soal ke mana arah pengembangan software bisa bergerak — dari *menulis kode*, jadi *mengarahkan kode yang menulis dirinya sendiri*.

## 🛠️ Teknologi

- **[Three.js](https://threejs.org/) r128** — rendering 3D & WebGL
- **Vanilla JavaScript** — tanpa framework, tanpa build step
- **HTML5 Canvas** — untuk minimap & tekstur noise prosedural
- **CSS** — HUD bergaya glassmorphism
- **Claude Sonnet 5 (Anthropic)** — menulis 100% dari kode di atas, lewat prompt

## 🚀 Menjalankan

**Lokal:**

```bash
git clone https://github.com/yangkai-spec/infinite-city-3d.git
cd infinite-city-3d
```

Lalu buka `index.html` langsung di browser (Chrome/Edge/Firefox versi terbaru — butuh WebGL).

**GitHub Pages (rekomendasi untuk portofolio):**

1. Push repo ini ke GitHub
2. Buka **Settings → Pages**
3. Pilih branch `main`, folder `/ (root)`
4. Tunggu 1–2 menit → game live di `https://yangkai-spec.github.io/infinite-city-3d/`

## 📦 Struktur Proyek

```
infinite-city-3d/
├── index.html      → game utuh (HTML + CSS + JS dalam 1 file)
├── banner.svg      → banner repo ini
├── README.md
├── LICENSE
└── .gitignore
```

## 📜 Lisensi

Kode di repo ini dirilis di bawah lisensi **MIT** — lihat [LICENSE](LICENSE). "GTA" adalah trademark milik Take-Two Interactive/Rockstar Games; proyek ini hanya terinspirasi gaya genre-nya dan tidak berafiliasi dengan mereka.

## 🙌 Kredit

Dibuat oleh **[yangkai-spec](https://github.com/yangkai-spec)**, diarahkan sepenuhnya lewat *prompt* ke **Claude Sonnet 5** (Anthropic). Digerakkan oleh [Three.js](https://threejs.org/).

---

<p align="center"><i>Kalau kamu masih mikir "AI cuma bisa bikin to-do list app" — coba jalanin ini dulu.</i></p>

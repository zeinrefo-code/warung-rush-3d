# Warung Rush 3D 🛵

Game 3D untuk **Meshy Z-Axis Awards — Gaming track**. Kamu kurir skuter
antar-order: gas menyusuri jalanan Indonesia yang dipenuhi warung, ambil
crate pesanan sebanyak-banyaknya, dan hindari cone serta barrier.

Semua visual saat ini **prosedural** (geometri Three.js buatan sendiri —
tanpa aset eksternal/berhak cipta, tanpa pembayaran). Placeholder-nya
sengaja dibuat terstruktur supaya model GLB hasil Meshy bisa langsung
ditukar masuk (lihat bagian *Mengganti aset dengan Meshy GLB*).

## Cara main

| Aksi | Keyboard | Sentuh (HP) |
|---|---|---|
| Belok kiri / kanan | `◀` `▶` atau `A` / `D` | Tahan tombol ◀ ▶, atau geser jari di layar |
| Gas / rem | `▲` / `▼` atau `W` / `S` (Shift = gas) | — |
| Jeda | `P` / `Esc` | Tombol ⏸ |
| Suara on/off | `M` | Tombol 🔊 |
| Main lagi (setelah selesai) | `R` / `Enter` | Tombol ANTAR LAGI |

### Aturan

- **60 detik** per ronde, **3 nyawa**.
- 📦 **Crate order** = 100 poin × pengali combo. Combo naik tiap crate
  beruntun (pengali sampai ×6), hangus kalau 4 detik tanpa crate,
  kelewatan crate saat combo ≥ 4, atau nabrak.
- 🔥 Setiap combo kelipatan 8 = bonus **+250**.
- 🚧 Nabrak **cone/barrier** = −1 nyawa, combo reset, skuter melambat
  sesaat dan kebal 1,4 detik. Nyawa habis = ronde selesai.
- Kecepatan naik bertahap; skor juga bertambah dari jarak tempuh.
- Skor terbaik tersimpan di `localStorage` browser.

## Menjalankan

Game ini satu file `index.html` (Three.js dimuat dari CDN lewat
importmap, jadi butuh koneksi internet saat pertama dibuka).

Cara paling gampang — buka `index.html` langsung di browser. Kalau
browser memblokir module dari `file://`, jalankan server lokal:

```bash
cd game
python3 -m http.server 8000
# buka http://localhost:8000
```

## Struktur file

```
game/
├── index.html   # seluruh game: HTML + CSS + JS (Three.js via CDN importmap)
├── README.md    # file ini
└── assets/      # taruh GLB Meshy di sini (lihat di bawah)
```

Di dalam `index.html`, bagian-bagian pentingnya ditandai komentar:

- `ASSET_MANIFEST` + `USE_MESHY_ASSETS` — konfigurasi aset GLB.
- `PROCEDURAL_BUILDERS` — builder placeholder: `buildScooter`,
  `buildWarung`, `buildCrate`, `buildCone`, `buildBarrier`,
  `buildCustomer` (plus `buildBuilding`, `buildTree`, `buildLamp`
  untuk scenery).
- `loadTemplate()` — loader GLB dengan fallback prosedural.
- `CONFIG` — tuning gameplay (durasi, kecepatan, lajur, nyawa, dll).
- `spawnPattern()` — pola spawn crate/rintangan (selalu ada lajur bebas).

## Mengganti aset dengan Meshy GLB

1. Generate model di Meshy, ekspor sebagai **GLB**, lalu simpan ke
   folder `assets/` dengan nama berikut:

   | File | Menggantikan | Catatan orientasi |
   |---|---|---|
   | `assets/scooter.glb` | Skuter + pengendara + box antar | Menghadap −Z (arah jalan), origin di tanah |
   | `assets/warung-stall.glb` | Warung pinggir jalan | Bagian depan menghadap +Z, origin di tanah |
   | `assets/order-crate.glb` | Crate pesanan | Origin di tengah crate |
   | `assets/traffic-cone.glb` | Cone lalu lintas | Origin di tanah |
   | `assets/barrier.glb` | Barrier jalan | Lebar ±2,5 unit, origin di tanah |
   | `assets/customer.glb` | Pelanggan di trotoar | Menghadap +Z, origin di tanah |

2. Di `index.html`, ubah `const USE_MESHY_ASSETS = false;` menjadi `true`.
3. Kalau ukuran/arah model belum pas, sesuaikan `scale`, `rotationY`,
   dan `yOffset` per aset di `ASSET_MANIFEST` (satuan dunia: lebar jalan
   11 unit, tinggi pengendara prosedural ±2,4 unit).

Kalau file GLB tidak ada atau gagal dimuat, game otomatis memakai
placeholder prosedural untuk aset itu — tidak akan crash. Aset sebagian
juga boleh: misalnya hanya `scooter.glb` yang ada, sisanya tetap
prosedural.

Catatan animasi: roda berputar, box antar bergoyang, pelanggan
melambai, dan cincin cahaya crate hanya ada di versi prosedural
(dicari lewat `userData`/`getObjectByName` dan dilewati dengan aman
kalau model GLB tidak punya bagian itu).

## Teknologi

- [Three.js](https://threejs.org/) r160 via CDN (importmap, module).
- Suara prosedural WebAudio — tanpa file audio.
- Tanpa aset eksternal, tanpa pembayaran, tanpa login.

## Update 30 Dec 2026 — Meshy GLBs integrated
6 Meshy GLBs in `assets/` (scooter, warung-stall, customer, barrier, traffic-cone, order-crate), `USE_MESHY_ASSETS=true`. Meshy Lite downloads are untextured position-only geometry: loader computes normals, auto ground-aligns/centers by bounding box, and applies in-engine palette colors by height band (barrier striped by width). Scales tuned in ASSET_MANIFEST. Procedural fallback retained if a GLB fails to load.

# App Kantin KVKS

## Spesifikasi app

| Medan | Nilai |
| --- | --- |
| Nama penuh | Menu Kantin KVKS Kuala Selangor |
| Nama pendek | Kantin KVKS |
| Warna tema | `#0175c2` |
| ID pakej | `io.github.kvks.kantin` |
| Bahasa | Melayu (`ms`) |

## Struktur projek

```text
kantin/
├── index.html
├── manifest.json
├── README.md
├── sw.js
├── css/
│   └── style.css
├── img/
│   ├── logo.png
│   ├── icon-192.png
│   └── icon-512.png
└── js/
    └── app.js
```

## Menjalankan app

Buka folder ini dalam VS Code dan jalankan `index.html` menggunakan Live Server. Untuk menyemak PWA, buka DevTools > Application > Manifest dan Service Workers. Service worker menyimpan fail app supaya halaman yang pernah dibuka boleh dimuat semula ketika luar talian.

## Menukar menu

Edit senarai `senaraiMenu` dalam `js/app.js`. Setiap item menggunakan medan `nama` dan `harga`. Simpan fail dan muat semula halaman.

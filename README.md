# ScienCalc

[![License: MIT](https://img.shields.io/badge/License-MIT-00f5d4?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)

**ScienCalc** — kalkulator ilmiah satu file dengan **input teks yang bisa diedit** (kursor di tengah ekspresi), UI futuristik (dark default, neon), mode Basic/Scientific, pintasan keyboard, dan **smart layer** berbasis aturan (perbaikan ekspresi, prediksi error, riwayat + frekuensi, tutor opsional). Tanpa framework, tanpa backend, tanpa API key.

Buka **`index.html`** langsung di browser — lihat bagian [Cara menjalankan](#cara-menjalankan).

---

## Fitur utama

| Area | Detail |
|------|--------|
| **UI/UX** | Riwayat + **input satu baris bisa diedit** (klik/kursor di angka mana pun), tema **Dark/Light** halus, glass + glow neon, responsif |
| **Mode** | **Basic** ↔ **Scientific** (grid tombol berubah), **° / rad** untuk trig |
| **Operasi** | `+ − × ÷ % ± . ( )`, scientific lengkap (trig, log, pangkat, akar, `n!`, `π`, `e`, `mod`, `ANS`, `root(y,x)`) |
| **Keyboard** | Angka & operator, `Enter` (=), `Esc` (clear), `Backspace`; `s/c/t/l/n` → `sin/cos/tan/log10/ln` |
| **Smart / “AI”** | Tombol **AI** memperbaiki ekspresi (implisit ×, `sin30`→`sin(30)`, tutup kurung, `√`, faktorial); **prediksi error** saat mengetik; **top-3** ekspresi sering (localStorage); **AI Tutor** menjelaskan hasil (toggle) |
| **Evaluasi** | [math.js](https://mathjs.org/) (CDN) + **evaluator fallback** bila library tidak termuat (offline setelah cache / tanpa jaringan pertama kali) |

---

## Cara menjalankan

### Lokal

1. Clone atau unduh repo ini.
2. Buka `index.html` di browser (Chrome, Firefox, Edge, dll.).

Atau pakai server statis opsional:

```bash
# Python 3
python -m http.server 8080
# lalu buka http://localhost:8080
```

```bash
# Node (npx)
npx --yes serve .
```

### GitHub Pages

1. Repo → **Settings** → **Pages**.
2. **Build and deployment**: *Deploy from a branch*.
3. Branch **main** (atau `master`), folder **`/` (root)**.
4. Simpan; setelah build, URL akan seperti `https://<user>.github.io/<repo>/`.

> **Catatan:** math.js diambil dari CDN jsDelivr; koneksi pertama kali ke internet membantu memuat library. Fallback evaluator tetap berjalan jika CDN gagal.

---

## Struktur repo

```
Scientific_Calculator/
├── index.html    # Seluruh aplikasi (HTML + CSS + JS)
├── README.md
├── LICENSE
└── .gitignore
```

---

## Pintasan keyboard (ringkas)

| Tombol | Aksi |
|--------|------|
| `Enter` | Hitung (`=`) |
| `Escape` | Hapus semua |
| `Backspace` | Hapus satu karakter |
| `s` `c` `t` | Sisipkan `sin(` `cos(` `tan(` |
| `l` | Sisipkan `log10(` |
| `n` | Sisipkan `ln(` |

---

## Teknologi

- HTML5, CSS3 (custom properties, grid, backdrop-filter)
- JavaScript (IIFE, tanpa build step)
- math.js 12.x (CDN) — opsional saat runtime

---

## Lisensi

MIT — lihat [LICENSE](LICENSE).

---

## Kontribusi & demo

Proyek **dummy / portofolio**: silakan fork, modifikasi tema, atau ganti salinan math.js lokal untuk pengalaman 100% offline. Pull request dipersilakan untuk perbaikan bug atau aksesibilitas kecil.

**Dibuat sebagai contoh aplikasi klien-murni yang rapi dan siap dipublikasikan.**

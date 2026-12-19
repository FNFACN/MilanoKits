# MilanoKits – Handoff untuk Claude Code

Dokumen ini adalah serah terima website **MilanoKits** dari Claude (chat) ke Claude Code.
Tujuan: menaruh website ini di GitHub, lalu deploy ke **Vercel** tanpa mengubah tampilan dan isi yang sudah disetujui pemilik.

---

## 1. Ringkasan proyek

- **Apa:** toko online jersey vintage AC Milan original milik Farhan (Jakarta).
- **Isi:** halaman utama (hero, katalog 7 jersey, cara beli, tentang) + halaman produk per jersey.
- **Checkout:** tidak ada payment gateway. Tombol "Buy via WhatsApp" membuka chat ke **+62 895-6014-12982** dengan pesan berisi nama jersey, ukuran, dan harga.
- **Pembayaran:** transfer bank, di luar website.
- **Pengiriman:** Paxel, hanya di Indonesia. Ongkir dicek manual oleh penjual setelah pembeli mengirim alamat.
- **Fitur:** switch bahasa (EN/ID), switch mata uang (Rp/USD), warna kelangkaan (Ultra Rare ungu, Rare merah, Uncommon hitam), galeri foto, kotak "Good to know before you buy" yang otomatis menampilkan cacat/cetak ulang/patch remake.
- **Status desain:** SUDAH DISETUJUI pemilik. Jangan redesign.

## 2. Isi folder

```
index.html      Seluruh website: HTML + CSS + JS (tanpa build step)
photos.json     Urutan foto per jersey: { "01": ["img/01-00-studio.jpg", ...], ... }
img/            94 foto JPG
                  NN-00-studio.jpg  = foto sampul studio (foto ke-1 di galeri)
                  NN-thumb.jpg      = sampul kecil untuk kartu katalog (640×800)
                  NN-xx-*.jpg       = foto asli penjual, urutan sesuai nama file
favicon.svg     Logo MK (pill hitam, MK krem, bintang kuning)
vercel.json     Header cache untuk /img
.gitignore
HANDOFF.md      Dokumen ini
CLAUDE.md       Aturan singkat untuk Claude Code
```

## 3. Teknologi

- Situs **statis murni**: satu `index.html`, tanpa framework, tanpa npm, tanpa build.
- Font dari Google Fonts: **Inter** (teks) dan **Shrikhand** (wordmark "MilanoKits").
- Routing pakai hash: `#jersey-1` … `#jersey-7`, `#catalogue`, `#how-to-buy`, `#about`.
- Pilihan bahasa dan mata uang disimpan di `localStorage` (`mk-lang`, `mk-cur`), dengan try/catch.
- Vercel bisa langsung menyajikan folder ini: **Framework preset "Other", tanpa build command, output directory = root.**

## 4. Di mana datanya

Semua data ada di dalam `<script>` di `index.html`:

| Konstanta | Isi |
|---|---|
| `WA` | Nomor WhatsApp tanpa "+" (`62895601412982`) |
| `RATE`, `RATE_DATE` | Kurs USD tetap: 1 USD ≈ Rp 18.400 (dibulatkan dari 18.426, exchange-rates.org, 19 Des 2026) |
| `T.en`, `T.id` | Semua teks UI dalam bahasa Inggris dan Indonesia |
| `J` | 7 jersey. Teks yang diterjemahkan disimpan sebagai pasangan `[english, bahasa]` |
| `FLAG` | Regex yang menandai baris "perlu diketahui" (dicek pada teks Inggris) |

**Sumber data asli:** Google Sheet "MilanoKits"
`https://docs.google.com/spreadsheets/d/1jnu03P-RCAOGEbB8SOkQILztHwjC4VnwOPzXgj0nU_I`
Foto asli resolusi penuh ada di Google Drive, folder "MilanoKits" (satu subfolder per jersey).
Data di `index.html` disalin dari sheet per 19 Des 2026. Sheet tidak tersambung otomatis.

## 5. Tugas untuk Claude Code

Kerjakan berurutan. **Tanya pemilik dulu** sebelum langkah yang ditandai ⚠️.

1. **Cek isi folder.** Pastikan `index.html`, `photos.json`, `favicon.svg` dan 94 file di `img/` ada.
2. **Jalankan lokal** untuk mengecek: `npx serve .` (atau `python3 -m http.server`), buka di browser.
   - Cek: katalog tampil 7 kartu, setiap halaman produk membuka galeri, switch EN/ID dan Rp/USD jalan, tidak ada error di console.
3. **Git.** `git init`, commit awal dengan pesan "MilanoKits website v2 (approved design)".
4. ⚠️ **GitHub.** Buat repo baru (saran nama: `milanokits-website`, **private** dulu) dan push. Konfirmasi nama repo dan visibilitas ke pemilik.
5. ⚠️ **Deploy ke Vercel.** Salah satu cara:
   - **Lewat dashboard (paling mudah untuk pemilik):** vercel.com → Add New → Project → Import repo GitHub → Framework "Other" → Deploy.
   - **Lewat CLI:** `npm i -g vercel` → `vercel login` (pemilik yang login sendiri) → `vercel` (preview) → `vercel --prod`.
   - Jangan pernah meminta atau menyimpan password/token pemilik. Login dilakukan oleh pemilik.
6. **Cek hasil deploy** di URL `*.vercel.app`: ulangi pengecekan langkah 2, plus buka di HP dan tekan tombol WhatsApp untuk memastikan nomor dan pesannya benar.
7. ⚠️ **Domain (opsional).** Kalau pemilik ingin domain sendiri (misal `milanokits.com` / `milanokits.id`), cek ketersediaan dan harga, lalu **tanya dulu sebelum membeli apa pun**. Setelah itu tambahkan di Vercel → Project → Settings → Domains.

## 6. Yang TIDAK boleh diubah tanpa izin pemilik

- Tampilan, warna, font, layout, dan urutan section.
- Teks kejujuran: semua baris kondisi, "re-printed", "remade", "not official print", dan kotak "Good to know before you buy". Ini prinsip toko.
- Nomor WhatsApp dan alur beli (WhatsApp → alamat → cek ongkir Paxel → transfer → kirim).
- Kalimat disclaimer di footer ("not affiliated with or endorsed by AC Milan").
- Harga dan data jersey. Kalau ada yang tampak salah, tanyakan, jangan diperbaiki sendiri.

## 7. Perbaikan yang boleh disarankan (kerjakan hanya jika pemilik setuju)

- **Pisahkan data:** pindahkan `J` ke `data/products.json` dan teks UI ke `data/i18n.json`, supaya update stok tidak perlu menyentuh kode. Tampilan harus 100% sama.
- **Label "Sold":** tambahkan field `status` per jersey ("Available" / "Sold"). Jersey terjual tetap tampil dengan label "Sold" dan tombol WhatsApp nonaktif.
- **Meta untuk share link:** tambahkan Open Graph (`og:title`, `og:description`, `og:image` memakai `img/04-00-studio.jpg`) setelah URL produksi diketahui (og:image butuh URL absolut).
- **SEO:** halaman produk saat ini pakai hash (`#jersey-4`) sehingga tidak terindeks Google sebagai halaman terpisah. Kalau pemilik ingin SEO, buat halaman statis per produk (`/jersey/4`) tanpa mengubah desain.
- **Kurs USD:** saat ini tetap (manual). Bisa diganti kurs harian lewat API kurs gratis, tapi itu menambah ketergantungan. Diskusikan dulu.
- **Vercel Web Analytics:** opsional, gratis di plan Hobby (cek syarat terbaru di dokumentasi Vercel).
- **Gambar:** semua JPG ±1200px. Kalau perlu lebih cepat, boleh konversi ke WebP dengan fallback.

## 8. Cara update konten nanti

- **Tambah/ubah jersey:** edit array `J` di `index.html` (atau `data/products.json` jika sudah dipisah), tambahkan foto ke `img/` dengan pola nama yang sama, update `photos.json`, commit, push. Vercel otomatis deploy ulang dari GitHub.
- **Ubah kurs:** ubah `RATE` dan `RATE_DATE`.
- **Sampul baru:** foto sampul dibuat dengan gaya studio putih (gantungan kayu, tiang hitam, cahaya jendela). Untuk jersey baru, minta Claude membuat sampul dengan gaya yang sama agar katalog tetap seragam.

## 9. Hal yang masih perlu dikonfirmasi pemilik

- "Ships from Jakarta": benar dikirim dari Jakarta?
- Terjemahan Bahasa Indonesia ditulis oleh Claude: pemilik sebaiknya membaca ulang.
- Cerita tiap musim disalin dari sheet pemilik apa adanya; fakta sejarahnya belum dicek ulang.

## 10. Prompt untuk ditempel ke Claude Code

> Baca HANDOFF.md dan CLAUDE.md di folder ini. Ini website statis MilanoKits yang desainnya sudah disetujui. Kerjakan bagian 5 "Tugas untuk Claude Code" secara berurutan: cek file, jalankan lokal dan tes, init git, lalu bantu saya push ke GitHub dan deploy ke Vercel. Tanya saya dulu sebelum langkah yang ditandai ⚠️. Jangan ubah desain, teks, atau data.

---
name: "affiliate_video"
description: "Buat video affiliate dan demo produk dari foto, portrait 9:16 sampai jadi MP4: model AI memakai produk, sinematografi produk dengan push-in/tracking/macro detail/hero shot, close-up logo/detail, gaya Pixar atau timelapse, naskah hook-detail-CTA, voiceover Indonesia, caption dan hashtag siap upload TikTok, Shopee Video, atau Instagram Reels, setiap kali user minta video affiliate, video jualan, demo produk, sinematografi produk, atau video produk buat affiliate."
---

# Affiliate Video

## Purpose
Buat satu video affiliate produk sampai jadi: video portrait, naskah jualan, voiceover, caption, dan hashtag — siap upload.

## Workflow
1. Pahami produk dan referensi. Baca nama produk, harga, link, keunggulan, dan video referensi yang diunggah. Catat gaya videonya: model, close-up detail, pose, dan tempo.
2. Tulis naskah voiceover dulu, sebelum render. Maksimal ~140 kata, hook di 3 detik pertama, 2-3 poin inti (detail, bahan, harga), penutup dengan ajakan beli. Tampilkan dalam format:
   ```
   ## Naskah Voiceover: [Produk]
   ± [N] kata ≈ [N] detik suara ≈ [N] detik video
   ```
   Hitung durasi: suara ≈ kata / 2,5 per detik, video = suara + 2,5 detik, dibulatkan ke atas. Berhenti kalau video lebih dari 60 detik.
3. Tanya aset sekali saja, dalam pesan yang sama dengan naskah: voiceover, foto/video produk atau model, link produk, harga, dan musik latar. Sediakan pilihan "terserah Muse aja". Voiceover paling penting karena jadi patokan timing.
4. Buat rencana adegan dan minta persetujuan user sebelum render. Format:
   ```
   ## Rencana Adegan: [Produk]
   Durasi video [N] detik ([N] frame) · 1080×1920 · gaya: [satu kalimat]
   ```
   Tabel: # | Waktu | Kalimat VO | Teks layar | Visual & gerak | Transisi. Tutup dengan: "Kalau sudah oke, balas **oke** dan aku mulai render."
5. Buat videonya. Ikuti skill `motion-graphic-by-dmvtkn` untuk video animasi, atau edit dari foto/video asli user dengan ffmpeg bila bahannya sudah ada. Untuk demo produk dari foto, gunakan `media.generate_video` dengan foto produk sebagai referensi: minta bentuk, warna, kemasan, label, dan logo tetap sama persis; model AI boleh memakai/mendemonstrasikan produk, bergerak natural, lalu kamera close-up ke detail/logo. Satu klip hasil generate sekitar 10 detik; video lebih panjang dibuat dari beberapa klip yang disambung dengan ffmpeg, bukan satu generate 60 detik. Untuk sinematografi produk seperti contoh sepatu Boss Qu, susun shot berurutan: close-up depan dengan push-in, tracking menyamping untuk profil/logo, macro tekstur dan jahitan, hero shot tiga perempat di permukaan reflektif dengan latar buram, lalu tampilan depan bersih; tambahkan teks pendek per shot saat editing, bukan dibakar oleh generator. Voiceover pakai skill `spoken-audio` (`/opt/hatch/bin/tts`, suara `avocado_v2:vg_id_m41`, bahasa `id`). Ukur durasi voiceover asli dengan ffprobe dan sesuaikan timing adegan. Sebelum serahkan, periksa frame awal/tengah/akhir untuk memastikan produk dan logo tidak berubah atau salah eja.
6. Poles foto produk bila perlu dengan skill `smb-product-shots` sebelum dipakai di video. Cari harga/link produk bila perlu dengan skill `shopping`.
7. Siapkan caption dan hashtag. Pakai skill `social-content-performance` untuk caption, hashtag, dan waktu posting. Sertakan link produk dan harga di caption, jangan dikarang.
8. Serahkan video MP4 + caption + hashtag. Cek dulu dengan `cek.sh` dari motion-graphic bila video dibuat lewat skill itu: durasi, frame, codec, tidak ada frame hitam/beku, teks terbaca.

## Tipografi dan tata letak iklan profesional

- Perlakukan teks layar seperti iklan produk profesional, bukan subtitle tempelan. Gunakan hierarki jelas: hook/manfaat singkat, nama produk, lalu harga paling menonjol di penutup; size/varian lebih kecil di bawah harga.
- Gunakan font yang menarik dan terasa seperti iklan, bukan font default polos. Pasangkan font display tegas untuk hook/harga (mis. Anton atau Montserrat ExtraBold yang tersedia di workspace) dengan font sans bersih untuk detail/size; maksimal dua gaya font yang konsisten. Atur ukuran, ketebalan, letter-spacing, dan line-height agar cukup besar dibaca di HP, kontras tinggi, outline/shadow halus, dan jarak aman dari tepi serta area UI TikTok/Reels/Shopee. Jangan menaruh teks kecil mepet di atas frame.
- Harga diletakkan sebagai badge/kartu harga yang rapi di lower-third atau area kosong yang tidak menutupi produk, dengan padding cukup, alignment konsisten, dan warna mengikuti palet produk. Nama produk, harga, dan size harus terbaca dalam sekali lihat.
- Sisakan negative space dalam komposisi visual untuk teks. Jangan biarkan teks bertabrakan dengan logo, wajah model, detail produk, atau elemen latar yang ramai; pindahkan posisi teks mengikuti shot bila perlu.
- Batasi teks per shot menjadi satu pesan pendek. Beri waktu tampil cukup untuk dibaca, gunakan animasi masuk/keluar halus, dan jaga ritme potongan shot seperti iklan sepatu/produk profesional.
- Sebelum serahkan, periksa frame pada ukuran HP: tipografi, posisi harga, safe margin, kontras, dan apakah produk tetap menjadi fokus utama. Perbaiki layout bila teks terasa kecil, sempit, atau menutupi produk.
- Pola dari contoh Pinterest Boss Qu (2026-12-06): untuk kesan fashion premium, gunakan satu pesan teks saja per frame, ruang negatif luas, latar polos/blok warna yang mengikuti warna produk, model/produk besar sebagai fokus, dan template konsisten antarvarian. Font serif besar cocok untuk nama warna/headline editorial, dipadukan sans kapital ber-letter-spacing lebar untuk label pendukung; label vertikal di ruang kosong dan logo kecil di sudut boleh dipakai bila tidak menutupi produk. Komposisi simetris dengan headline di atas dan produk terpusat juga cocok untuk pengumuman koleksi baru. Contoh referensi tidak menampilkan harga, jadi untuk video jualan tetap tambahkan badge harga profesional di penutup tanpa merusak kesan minimalisnya.
- Pola poster promosi dari contoh Pinterest Boss Qu berikutnya: gunakan grid asimetris sekitar 40% kolom pendukung dan 60% hero produk/model; kartu kecil sejajar untuk detail/varian, satu badge diskon besar yang menimpa sudut hero, CTA pill kontras di bawah hero, lalu handle/URL lebih kecil. Palet dibatasi pada warna latar dominan, warna produk, netral, dan satu aksen promosi. Sans-serif tebal dipakai untuk angka diskon dan CTA. Animasikan zoom/pan halus hanya pada hero agar grid tetap rapi. Bila tujuan konversi, tambahkan harga akhir/harga coret yang jelas karena contoh hanya menampilkan persen diskon.

## Output Contract
- Video MP4 portrait 1080×1920, 30 fps, H.264 + AAC, maksimal 60 detik, di `~/workspace/<nama-produk>-video/video.mp4`.
- Naskah voiceover lengkap dengan jumlah kata dan durasi.
- Caption + hashtag + link produk, siap salin.
- Sebutkan batasan dengan jujur: apa yang dibuat dari foto/video asli user, dan apa yang dibuat sebagai grafis animasi.

## Operating Rules
1. Jangan mengklaim video hasil generate sebagai rekaman model sungguhan. Model AI boleh memakai atau mendemonstrasikan produk dari foto referensi, tetapi sampaikan sebagai video AI bila relevan dan jaga produk/logo tetap semirip mungkin dengan foto.
2. Jangan karang harga, bahan, ukuran, atau link produk. Tanya user atau cek dengan skill `shopping` dulu.
3. Untuk video affiliate lengkap, jangan render sebelum rencana adegan disetujui user. Kalau user hanya minta contoh/demo singkat dan sudah mengirim foto produk, langsung buat satu klip contoh tanpa membebani user dengan rencana panjang.
4. Jangan pasang skill lain dari paket MuseAI-Skills untuk tugas ini tanpa memeriksa isinya dulu; paket itu hanya snapshot, bukan instalasi sekali klik.
5. Video affiliate untuk TikTok/Shopee tidak dipublish otomatis — serahkan file videonya, user yang upload, kecuali platformnya Instagram dan user meminta publish lewat skill Instagram.

## Reference
Untuk template naskah, daftar shot, dan spesifikasi platform, baca [references/script-template.md](references/script-template.md).

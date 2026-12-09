# Gaya Visual

Baca sebelum membangun adegan. Ini arah bawaan, bukan cetakan. Sesuaikan dengan aset user dan topiknya.

## Isi
1. Memakai video referensi
2. Gaya bawaan
3. Teks yang bergerak (kinetic typography)
4. Menghidupkan aset
5. Transisi
6. Sinkron dengan suara
7. Musik dan mixing
8. Teknik baru: comparison, count-up, flip card, impact shake, pictogram, line chart

## 1. Memakai video referensi

Dari referensi yang diambil adalah *alasan* video itu enak ditonton: palet warna, hierarki huruf, cara teks dan gambar bertumpuk, ritme potongan, jenis transisi, bayangan dan kedalaman, serta cara gerak mengikuti suara.

Yang tidak diambil: adegan yang sama, komposisi yang sama, posisi teks yang sama, atau urutan animasi frame demi frame. Targetnya video orisinal yang terasa serapi atau lebih rapi dari referensinya.

## 2. Gaya bawaan (tanpa referensi)

Editorial modern yang bersih, minimalis, dan berani, disusun untuk layar tegak 1080×1920:

- Jaga bagian penting di area aman: kira-kira 120 px dari atas, 300 px dari bawah, dan 60 px dari sisi kiri-kanan. Bagian bawah dan kanan layar biasanya tertutup caption serta tombol aplikasi.

- Latar putih, abu muda, atau satu warna polos yang kontras dengan aset.
- Huruf hitam tebal dengan tingkatan ukuran yang tegas.
- Satu warna aksen terang (misalnya kuning) yang cocok dengan aset. Aksen boleh berganti antaradegan asal masih satu keluarga warna.
- Teks besar, komposisi tidak simetris, ruang kosong yang disengaja, lapisan yang saling menimpa.
- Gambar cut-out, ilustrasi, dan ikon menyatu dengan tata letak, bukan ditempel di samping teks.
- Bayangan, kedalaman, masking, motion blur, dan perubahan skala dipakai secukupnya.

Jauhi kesan slideshow: gambar diam di sebelah teks yang muncul pakai fade atau slide yang sama terus-menerus. Tiap adegan punya satu ide visual sendiri, tapi seluruh video tetap terasa satu keluarga.

Tanpa gambar dari user, visual dibangun dari bentuk geometris, ikon vektor, diagram, angka besar, garis, dan tipografi. Karena semuanya grafis kode, kekuatannya harus ada di komposisi dan gerak.

## 3. Teks yang bergerak

Teks ikut bercerita, bukan cuma subtitle.

Teknik yang bisa dipilih sesuai isi: teks muncul tepat saat katanya diucapkan, reveal lewat mask, kata atau huruf muncul bergantian, skala dengan sedikit pantulan (overshoot), spasi huruf yang merenggang, teks keluar dari balik objek, potongan dan lapisan yang kreatif, penekanan lewat tebal, warna, atau ukuran.

Pegangan:
- Pakai font modern yang tebal dan gampang dibaca, digambar lewat kode. Jangan pakai teks hasil generate gambar karena hurufnya bisa rusak atau jadi kata palsu.
- Ejaan dan makna harus persis seperti naskah.
- Pecah jadi frasa pendek. Jangan tampilkan satu paragraf sekaligus, cukup sorot kata kuncinya.
- Bedakan dengan jelas: judul, kata kunci, teks pendukung, label kecil.
- Hindari huruf kapital acak, font yang susah dibaca, dan hiasan berlebihan.
- Ukur lebar teks dengan fungsi pengukur font sebelum menaruhnya. Kata Bahasa Indonesia sering panjang dan gampang terpotong di tepi layar.

## 4. Menghidupkan aset

Aset penting jangan dibiarkan diam, kecuali memang ada jeda yang disengaja.

Teknik: scale in/out, gerak terarah dan rotasi halus, parallax berlapis, reveal dengan mask, zoom kamera pelan, cropping kreatif, gerak melayang, motion blur, bayangan lembut, dan hubungan gerak antara aset dan teks.

Pakai easing (mulai pelan lalu cepat, melambat di akhir, sedikit pantulan, ancang-ancang, lalu diam dengan mantap), bukan kecepatan rata. Variasikan tekniknya per adegan.

Aset user boleh dipotong, diubah ukuran, digeser, dimasking, dan ditumpuk selama detail pentingnya tetap terlihat. Jangan memotong objek utama, jangan meregangkan gambar, jangan biarkan elemen bertabrakan.

Kalau alat penghapus latar tidak tersedia, pakai masking manual atau bingkai yang tetap menarik, dan jangan menjanjikan cut-out yang tidak bisa dibuat.

## 5. Transisi

Pilihan: match cut, whip, wipe searah, reveal lewat mask, bentuk yang berubah, transisi skala, transisi yang digerakkan teks, parallax berlapis, motion blur, dan elemen yang berpindah dari satu adegan ke adegan berikutnya.

Ini menu, bukan daftar wajib. Pilih yang cocok dengan isi, dan sebisa mungkin sambungkan elemen antaradegan supaya alurnya tidak terasa putus.

Hindari glitch berlebihan, putaran asal, dan kilatan tanpa alasan. Transisi juga tidak boleh menutupi penjelasan. Semua transisi harus muat di dalam durasi yang sudah dihitung, jadi transisi tidak boleh membuat video jadi lebih panjang.

## 6. Sinkron dengan suara

Suara adalah patokan timing. Untuk tiap frasa penting:
- tampilkan teksnya saat kata itu diucapkan,
- munculkan aset saat relevan,
- tekankan kata kunci lewat skala, warna, tebal, posisi, atau gerak,
- beri jeda visual singkat kalau penonton perlu waktu mencerna,
- samakan kecepatan animasi dengan ritme bicara.

Gerak harus terasa menjawab suara. Efek tidak boleh mengalihkan perhatian dari informasinya.

## 7. Musik dan mixing

- Suara narator paling jelas. Turunkan musik saat narator bicara (ducking), terutama di bagian penting.
- Beberapa transisi atau aksen boleh jatuh di ketukan musik kalau memang pas dengan narasi.
- Efek suara secukupnya dan tidak bersaing dengan narator.
- Jangan mempercepat suara atau memotong kata demi durasi. Ritme dan jeda asli dipertahankan.
- Musik turun pelan di akhir. Audio selesai tepat di detik terakhir, tanpa ekor dan tanpa terpotong mendadak.
- Jaga dari clipping, distorsi, lonjakan volume, dan keheningan yang tidak direncanakan.

Kalau user tidak punya musik, buat musik latar sederhana (`scripts/musik_latar.py`) dan bilang terus terang bahwa itu musik sintetis sederhana. Pilihan lain: tanpa musik, dan sarankan user menambah musik bebas royalti sendiri.

## 8. Teknik baru: comparison, count-up, flip card, impact shake, pictogram, line chart

Ditambahkan 2026-12-05 atas permintaan Boss Qu (untuk video laporan Matahari). Tawarkan keenamnya saat user minta variasi gaya, dan catat pilihan yang dipakai di rencana adegan (Langkah 4).

### 8.1 Comparison (VS)

Layout dua sisi berhadapan dengan "VS" di tengah: kiri lawan kanan, angka lawan angka, supaya penonton langsung melihat mana yang menang dan mana yang tertinggal. Cocok untuk DP vs CV, Divisi 2 vs Divisi 4, Top 5 vs 5 brand terbawah.

- Sisi pemenang: warna aksen terang (teal/hijau) + label (misalnya "JUARA"); sisi tertinggal: merah + label.
- Skor besar di tengah, detail kecil (penjualan, ACH) di bawahnya.
- Angka di kedua sisi muncul berbarengan (count-up bersamaan, lihat 8.2) supaya perbandingannya langsung terasa.
- Pegangan: satu perbandingan per adegan, maksimal 2–3 pasang angka per sisi, jangan menumpuk semua data sekaligus.

### 8.2 Count-up (angka menghitung naik)

Angka mulai dari 0 dan menghitung naik ke nilai akhir dengan easing (cepat di awal, melambat di akhir), selesai tepat saat kalimat VO menyebut angka itu.

- Dipakai untuk: total penjualan (Rp23,69 M), persentase (72%), jumlah brand (44 dari 102).
- Sudah terbukti di video laporan Matahari (Video 1A/1B, Des 2026): count-up YTD, donat 72%, dan kartu "44 dari 102".
- Pegangan: angka akhir harus sama persis dengan data; format ribuan konsisten (Rp1,03 M, 124,6%); jangan count-up angka yang bukan angka ukur (misalnya tahun).

### 8.3 Flip card (kartu membalik)

Kartu berputar membalik — disimulasikan lewat kompresi scaleX di tengah putaran, lalu isi kartu berganti: depan berisi satu sisi info, belakang berisi sisi lainnya. Contoh: depan nama brand, belakang penjualan + ACH; depan "Top 5", belakang daftarnya.

- Satu kartu satu ide; flip terjadi sekali per kartu, searah, dengan easing. Jangan flip bolak-balik tanpa alasan.
- Flip terjadi tepat saat VO menyebut angka di sisi belakang.
- Pegangan: teks di kedua sisi harus muat penuh di dalam kartu (ukur lebar font dulu, seperti di bagian 3); jangan menaruh teks yang terpotong di tepi kartu.

### 8.4 Impact shake (goyangan saat angka besar mendarat)

Saat angka atau teks besar mendarat (misalnya "72%", "Rp23,69 M", "TURUN 6 KILO!"), seluruh frame bergoyang singkat — offset acak kecil yang mengecil dengan cepat (sekitar 8–12 px, 0,3–0,4 detik) tepat di momen angka itu muncul penuh.

- Dipakai hanya untuk momen paling penting, maksimal 2–3 kali per video, supaya efeknya tetap terasa dan tidak mengganggu.
- Goyangan disinkronkan dengan selesainya count-up (lihat 8.2): angka berhenti menghitung, lalu frame bergoyang sekali.
- Pegangan: goyangkan frame-nya, bukan teksnya saja, supaya teks tetap terbaca; amplitudo mengecil ke nol (decaying), jangan goyang terus-menerus; jangan pakai bersamaan dengan flip card di adegan yang sama.

### 8.5 Pictogram (ikon mewakili jumlah)

Jumlah divisualkan sebagai deretan ikon, satu ikon mewakili satu satuan yang jelas — misalnya 1 ikon = 10 brand, atau 1 ikon = 1 brand untuk jumlah kecil. Cocok untuk jumlah brand per status: 98 merah, 62 hijau, 6 kuning; atau 38 brand nol penjualan.

- Ikon berwarna sesuai status (merah/hijau/kuning), muncul satu per satu mengikuti VO, lalu angka totalnya muncul di samping deretan (boleh pakai count-up, lihat 8.2).
- Tulis satuannya dengan jelas di layar ("1 ikon = 10 brand") supaya penonton tidak salah baca.
- Pegangan: jumlah ikon harus sama persis dengan data (pembulatan ditulis apa adanya, misalnya "≈10 ikon"); kalau jumlahnya terlalu besar untuk ditampilkan satu per satu, pakai satuan yang lebih besar, jangan memadatkan ikon sampai tidak terbaca.

### 8.6 Line chart (grafik garis)

Garis tren yang menggambar dirinya sendiri dari kiri ke kanan mengikuti VO, dengan titik-titik data yang muncul di momen yang disebut. Cocok untuk tren YTD, perbandingan antarperiode, atau naik-turunnya satu angka dari waktu ke waktu.

- Sudah dipakai di video laporan Matahari (Video 1A, Des 2026): garis tren YTD di bawah kartu Rp23,69 M.
- Garis hanya boleh memakai titik data yang benar-benar ada. Kalau rincian per bulannya tidak ada di sumber data, beri label jujur di layar ("ilustratif") atau pakai hanya titik yang diketahui (misalnya target vs realisasi).
- Pegangan: sumbu dan label nilainya harus terbaca (angka di titik penting, bukan semua titik); garis naik diberi warna aksen terang, garis turun merah; jangan menggambar tren yang datanya tidak ada.

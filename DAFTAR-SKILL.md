# Daftar Skill Muse

Update terakhir: 2026-12-06
Pemilik: Boss Qu
Asisten: Muse

## Ringkasan

- **Skill sistem (bawaan): 57 skill** — ada di `/opt/muse/skills/`, tidak bisa diubah langsung.
- **Skill kustom: 21 skill** — ada di `~/workspace/custom-skills/`; termasuk `persistent_character_video` dan pembaruan skill video pada 2026-12-06.
- **Total skill aktif: 78 skill**

Kalau ada skill baru yang diunggah, daftar ini diperbarui setelah skill itu dipasang dan dites.

---

## Skill kustom — sudah dipasang dan terverifikasi

### 1. motion-graphic-by-dmvtkn
- **Judul:** Motion Graphic
- **Kategori:** Media
- **Ukuran:** 52K
- **Lokasi:** `~/workspace/custom-skills/motion-graphic-by-dmvtkn/`
- **Sumber:** `motion-graphic-by-dmvtkn_1_8yp4.zip` yang diunggah Boss Qu
- **Fungsi:** Buat video explainer motion graphic portrait 9:16 (1080x1920) sampai jadi MP4 (H.264 + AAC, 30 fps) dari sebuah topik, maksimal 60 detik.
- **Terverifikasi:** muncul paling atas di `muse.skill_search`, tes `musik_latar.py` (musik 2 detik jadi) dan `durasi.sh` (suara 5 detik jadi video 8 detik / 240 frame) berhasil. ffmpeg 8.1.2, PIL, dan numpy tersedia.
- **Catatan:** tidak ada TTS bawaan, jadi voiceover perlu diunggah, atau dibuat draf bisu dulu.

### 2. archify
- **Judul:** Archify
- **Versi:** 3.3
- **Kategori:** Work and knowledge
- **Ukuran:** 25M
- **Lokasi:** `~/workspace/custom-skills/archify/`
- **Sumber:** `archify-main_2_kv5y.zip` yang diunggah Boss Qu
- **Fungsi:** Buat diagram arsitektur, workflow, sequence, data-flow, lifecycle, ERD, class, tree, timeline, dan waterfall sebagai HTML interaktif, plus Explainer satu halaman, analisis arsitektur repo, dan story video.
- **Terverifikasi:** `muse.skill_search` menemukan skill ini paling atas, `doctor` bilang "Archify is ready", `validate` contoh lolos, dan `render` contoh jadi HTML 924K. Node v24.22.1 tersedia.

### 3. archify-pr
- **Judul:** Archify PR
- **Versi:** 3.3
- **Kategori:** Work and knowledge
- **Ukuran:** 44K
- **Lokasi:** `~/workspace/custom-skills/archify-pr/`
- **Sumber:** `archify-main_2_kv5y.zip` yang diunggah Boss Qu
- **Fungsi:** Jelaskan perubahan git branch, diff, GitHub pull request, atau GitLab merge request dengan diagram arsitektur, workflow, sequence, ERD, atau lifecycle. Butuh skill `archify` sebagai pendamping.
- **Terverifikasi:** `muse.skill_search` menemukan skill ini paling atas, dan wrapper `bin/archify-pr.mjs` berhasil menemukan core Archify di sebelahnya (`~/workspace/custom-skills/archify/bin/archify.mjs`).

### 4. simplify-codebase
- **Judul:** Simplify Codebase
- **Kategori:** Work and knowledge
- **Ukuran:** 48K
- **Lokasi:** `~/workspace/custom-skills/simplify-codebase/`
- **Sumber:** `archify-main_2_kv5y.zip` yang diunggah Boss Qu
- **Fungsi:** Audit dan penyederhanaan kode berdasarkan bukti — hapus dead code, duplikasi state, API atau layer yang berlebihan, abstraksi tanpa pemilik, dan over-engineering.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "simplify codebase remove dead code".

### 5. test-value
- **Judul:** Test Value
- **Kategori:** Work and knowledge
- **Ukuran:** 36K
- **Lokasi:** `~/workspace/custom-skills/test-value/`
- **Sumber:** `archify-main_2_kv5y.zip` yang diunggah Boss Qu
- **Fungsi:** Perbaiki nilai dan biaya test — audit test yang lambat, flaky, berlebihan, atau rapuh, pilih test saat implementasi, atau review perubahan test sebelum commit atau PR.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "test value flaky tests audit".

### 6. skill-creator
- **Judul:** Skill Creator
- **Kategori:** Learning and customization
- **Ukuran:** 8K
- **Lokasi:** `~/workspace/custom-skills/skill-creator/`
- **Sumber:** `MuseAI-Skills-main_0_tyso.zip` yang diunggah Boss Qu
- **Fungsi:** Buat atau perbarui skill workspace — deskripsi, struktur, instruksi, dan file pendukungnya.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "create or update workspace skill" dan "skill-creator authoring guide".
- **Catatan:** hanya 2 file Markdown (SKILL.md 53 baris + references/authoring_guide.md 83 baris), tanpa binary. Jalur disesuaikan dari `~/workspace/skills/` ke `~/workspace/custom-skills/`. Paragraf yang merujuk binary `/opt/hatch/skills/skill-creator/bin/scaffold-connector-skill` yang tidak ada sudah diperbaiki saat pemasangan, diganti dengan petunjuk memakai skill `custom_connector_setup`.

### 7. affiliate-video
- **Judul:** Affiliate Video
- **Kategori:** Business
- **Ukuran:** 12K
- **Lokasi:** `~/workspace/custom-skills/affiliate-video/`
- **Sumber:** dibuat baru pada 2026-12-02 memakai skill `skill-creator`, dari video referensi affiliate koko maroon yang diunggah Boss Qu
- **Fungsi:** Buat video affiliate produk fashion atau barang jualan, portrait 9:16 sampai jadi MP4, dengan naskah hook-detail-CTA, voiceover Indonesia, caption dan hashtag siap upload TikTok, Shopee Video, atau Instagram Reels.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "buat video affiliate produk", "video affiliate jualan TikTok Shopee", dan "affiliate video fashion".
- **Catatan:** tidak bisa membuat rekaman live-action model asli — tanpa foto/video model dari user, hasilnya video animasi motion graphic. Harga, bahan, dan link produk tidak dikarang.

### 8. api-debugger
- **Judul:** API Debugger
- **Kategori:** Development
- **Lokasi:** `~/workspace/custom-skills/api-debugger/`
- **Sumber:** dibuat dari teks sumber lengkap yang dikirim Boss Qu pada 2026-12-02, mengikuti konvensi skill-creator (frontmatter name + description; bagian Purpose, Workflow, Output Contract, Operating Rules)
- **Fungsi:** Diagnosis API call yang gagal dari request dan error-nya — checklist terurut dari penyebab paling mungkin dulu (auth, client error, server error, network, SDK misuse), lengkap dengan klasifikasi, checklist berisi cek konkret, dan fastest test.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "debug this API call", "diagnose failing API request error", dan "api-debugger".
- **Catatan:** tidak pernah meminta API key, token, atau credential asli — kalau user menempelkannya, suruh cabut dan redact dulu. Diagnosis saja, tidak pernah mengirim request atas nama user.
- **Catatan jalur:** Boss Qu meminta dipasang di `~/workspace/skills/api-debugger/`, tapi folder itu tidak ada di workspace ini dan skill di sana tidak ditemukan pencarian — jadi dipasang di `~/workspace/custom-skills/api-debugger/` sesuai konvensi skill-creator, seperti semua skill kustom lain.

### 9. viral-title-generator
- **Judul:** Viral Title Generator
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/viral-title-generator/`
- **Sumber:** teks sumber lengkap yang dikirim Boss Qu pada 2026-12-02, diadaptasi ke konvensi skill-creator (frontmatter name + description; bagian Purpose, Workflow, Output Contract, Operating Rules)
- **Fungsi:** Buat 10 judul video viral dari 7 formula psikologis (curiosity gap, power number, emotional trigger, challenge/experiment, listicle, how-to, warning/stakes), masing-masing diberi label formula, risiko clickbait (Low/Medium/High) dan platform terbaik, plus rekomendasi 2 judul untuk A/B testing dengan hipotesisnya.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "viral title generator" dan "generate viral video titles".
- **Catatan:** judul harus jujur terhadap isi video — tidak boleh menjanjikan angka, hasil, atau reveal yang tidak ada di videonya.

### 10. ai-script-writer-for-youtube
- **Judul:** AI Script Writer for YouTube
- **Kategori:** Creation
- **Ukuran:** 12K
- **Lokasi:** `~/workspace/custom-skills/ai-script-writer-for-youtube/`
- **Sumber:** `ai-script-writer-for-youtube_0_wulw.zip` yang diunggah Boss Qu
- **Fungsi:** Ubah topik video apa pun menjadi naskah YouTube lengkap yang siap difilmkan — hook, retention loop, penanda visual (B-ROLL, GRAPHIC, CUT TO, ENERGY), struktur per tipe video (tutorial, review, storytelling, listicle, commentary), dan outro dengan satu CTA yang jelas.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "write YouTube script hooks retention loops".
- **Catatan:** frontmatter nama diubah dari "AI Script Writer for YouTube" menjadi slug `ai-script-writer-for-youtube` sesuai konvensi; metadata tambahan (platforms, tags, difficulty) dihapus. Contoh dipindah ke `references/EXAMPLE.md`.

### 11. content-idea-brainstormer
- **Judul:** Content Idea Brainstormer
- **Kategori:** Creation
- **Ukuran:** 48K
- **Lokasi:** `~/workspace/custom-skills/content-idea-brainstormer/`
- **Sumber:** `content-idea-brainstormer_1_3jzn.zip` yang diunggah Boss Qu
- **Fungsi:** Ubah niche kreator menjadi 10 ide konten spesifik yang siap difilmkan untuk YouTube, TikTok, dan Instagram — masing-masing dengan judul kerja, angle, dan alasan kenapa idenya bekerja — plus rekomendasi "Best Starting Point" (ide yang sebaiknya difilmkan dulu). Mencakup 7 tipe ide: evergreen tutorial, trending format, personal story, educational deep dive, hot take, behind the scenes, community/engagement.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "content idea brainstormer niche 10 ideas".
- **Catatan:** sumbernya tanpa frontmatter, jadi ditambahkan frontmatter name + description sesuai konvensi. Contoh dipindah ke `references/EXAMPLE.md`.

### 12. caption-chain-generator
- **Judul:** Caption Chain Generator
- **Kategori:** Creation
- **Ukuran:** 48K
- **Lokasi:** `~/workspace/custom-skills/caption-chain-generator/`
- **Sumber:** `caption-chain-generator_2_x141.zip` yang diunggah Boss Qu
- **Fungsi:** Buat kalender caption 30 hari lengkap untuk Instagram dan LinkedIn dari niche, audiens, dan brand voice kreator — 10 framework caption (value post, personal story, hot take, behind the scenes, carousel, question/poll, testimonial, product promotion, milestone, community callout), strategi hashtag per platform, waktu posting, plus hashtag bank dan ringkasan content pillar.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "30 day caption calendar Instagram LinkedIn".
- **Catatan:** sumbernya tanpa frontmatter, jadi ditambahkan frontmatter name + description sesuai konvensi. Contoh dan template dipindah ke `references/EXAMPLE.md` dan `references/TEMPLATES.md`.

### 13. photo-based-videos
- **Judul:** Photo-Based Videos
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/photo-based-videos/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat video pendek dari foto yang diberikan sambil menjaga wajah, hijab, dan pakaian orangnya tetap sama — tanya dulu asal foto sebelum menolak, kunci identitas dari satu foto referensi yang sama untuk semua adegan, cek hasil video dengan foto referensi sebelum diserahkan, dan tawarkan versi gambar diam kalau versi bergeraknya terus mengubah wajah.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "buat video dari foto referensi karakter konsisten" dan "short educational video".
- **Catatan:** sumbernya tanpa frontmatter, jadi ditambahkan frontmatter name + description dan `skill.yaml` sesuai konvensi. Metadata `skill_improvement` dari instansi lain tidak ikut dibawa.

### 14. short-educational-videos
- **Judul:** Short Educational Videos
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/short-educational-videos/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat video edukasi pendek dengan gaya dan format pilihan — konfirmasi topik, durasi, rasio, gaya, bahasa, dan audiens dulu; kalau pembuatan video gagal, serahkan naskah berwaktu dan storyboard per adegan di kesempatan yang sama; narasi bahasa Indonesia natural dengan kecepatan normal, jangan dipercepat demi mengejar durasi.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "short educational video" dan "buat video dari foto referensi karakter konsisten".
- **Catatan:** sumbernya tanpa frontmatter, jadi ditambahkan frontmatter name + description dan `skill.yaml` sesuai konvensi. Metadata `skill_improvement` dari instansi lain tidak ikut dibawa.

---


### 15. artifacts-document
- **Judul:** Word Document Artifacts
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-document/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat, baca, edit, atau ubah dokumen Word (.docx) dan template Word (.dotx) — termasuk python-docx, edit OOXML mentah, struktur dan format dokumen, sisip/ganti gambar, find-and-replace, tracked changes (redlines), dan komentar, plus verifikasi hasil render.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "buat dokumen Word docx" dan "verifikasi artifact sebelum dikirim".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_document` → `artifacts_document`); `skill.yaml` ditambahkan sesuai konvensi.

### 16. artifacts-markdown
- **Judul:** Markdown Artifacts
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-markdown/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat atau revisi file markdown (.md) — catatan, README, notulen rapat, dokumentasi, atau teks yang akan diedit/ditempel di tempat lain — lengkap dengan konvensi format markdown dan verifikasi read-back.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "verifikasi artifact sebelum dikirim".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_markdown` → `artifacts_markdown`); `skill.yaml` ditambahkan sesuai konvensi.

### 17. artifacts-pdf
- **Judul:** PDF Artifacts
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-pdf/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat, revisi, atau ubah PDF layout tetap (laporan, panduan, one-pager, dokumen cetak) — termasuk menulis sumber HTML print-CSS, rendering, geometri dan gerbang validasi, manipulasi PDF yang sudah ada, dan pengisian form AcroForms.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "verifikasi artifact sebelum dikirim".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_pdf` → `artifacts_pdf`); `skill.yaml` ditambahkan sesuai konvensi.

### 18. artifacts-presentation
- **Judul:** Presentation Artifacts
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-presentation/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat atau revisi slide deck (pptx bawaan; pdf atau html kalau diminta) — termasuk penulisan HTML per slide, sistem tema StylePlan, font embedding, perakitan deck, gerbang render, dan ekspor PPTX.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "verifikasi artifact sebelum dikirim".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_presentation` → `artifacts_presentation`); `skill.yaml` ditambahkan sesuai konvensi.

### 19. artifacts-spreadsheet
- **Judul:** Spreadsheet Artifacts
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-spreadsheet/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Buat, baca, edit, perbaiki, atau bersihkan file spreadsheet (.xlsx, .xlsm, .csv, .tsv) — termasuk pembuatan openpyxl, formula dan recalculation, edit workbook yang sudah ada, dan gerbang validasi.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "buat spreadsheet xlsx" dan "verifikasi artifact sebelum dikirim".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_spreadsheet` → `artifacts_spreadsheet`); `skill.yaml` ditambahkan sesuai konvensi.

### 20. artifacts-testing
- **Judul:** Artifact Testing
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/artifacts-testing/`
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` yang diunggah Boss Qu pada 2026-12-04
- **Fungsi:** Verifikasi artifact sebelum diserahkan — file (pdf, pptx, docx, xlsx, csv) maupun web artifact — termasuk skrip gerbang per jenis, verifikasi render-dan-lihat, dan pemindaian placeholder yang tertinggal.
- **Terverifikasi:** muncul paling atas di `muse.skill_search` untuk "verifikasi artifact sebelum dikirim", "buat dokumen Word docx", dan "buat spreadsheet xlsx".
- **Catatan:** nama frontmatter disamakan dengan folder (`artifact_testing` → `artifacts_testing`); `skill.yaml` ditambahkan sesuai konvensi. Skill ini merangkum alur kerja yang selama ini dipakai untuk Edho dan Rezeki.

### 21. persistent_character_video
- **Judul:** Persistent Character Video
- **Kategori:** Creation
- **Lokasi:** `~/workspace/custom-skills/persistent_character_video/`
- **Fungsi:** Membangun karakter berulang dari foto referensi menjadi modul bersama dan lembar referensi terverifikasi sebelum render serial, termasuk transformasi karakter tetap seperti Edho ke gaya Pixar 3D sambil mempertahankan ciri identitasnya.
- **Pembaruan 2026-12-06:** `affiliate-video` mencakup demo produk dari foto, model AI, sinematografi produk, tipografi iklan profesional, pola poster Pinterest, Pixar, dan timelapse; `short-educational-videos` mencakup tokoh/benda Pixar, timelapse, karakter besar/detail, dan satu voiceover konsisten; `motion-graphic-by-dmvtkn` mencakup comparison, count-up, flip card, impact shake, pictogram, dan line chart.

## Skill sistem — bawaan, 57 skill

Skill-skill ini sudah ada dari awal dan tidak diubah. Daftar lengkapnya:

### Business
- advertising-campaigns — Advertising Campaigns
- customer-outreach — Customer Outreach
- smb-product-shots — Product shots
- social-content-performance — Social Content Performance
- social-publishing — Social Publishing
- store-operations — Store Operations

### Communication
- email-management — Email
- meeting-follow-up — Meeting Notes and Follow-ups
- messaging — Messaging Other People
- scheduling — Scheduling
- share-ideas — Share ideas
- wearables-comms — Calls and Texts from Glasses

### Creation
- form-design — Form Design
- image-search — Image Search

### Finance
- business-finance — Bookkeeping and Invoicing
- financial-planning — Financial Planning
- mortgage-comparison — Mortgage Comparison
- subscription-status — Subscription Status

### Health and fitness
- fitness-tracking — Fitness Tracking
- health-review — Health Review and Visit Preparation
- workout-planning — Workout Planning

### Home
- home-control — Home Control
- home-search — Home Search

### Learning and customization
- custom-connector-setup — Custom Connectors and MCPs
- muse-early-access — Muse early access
- self-awareness — Self Awareness

### Media
- generate_podcast — Podcast Production
- media-library — Media Library
- music-discovery — Music
- spoken-audio — Spoken Audio
- transcribe-recordings — Transcribe Recordings

### Personal planning
- device-data — Device Data
- goals — Goals

### Privacy
- forget — Forgetting Personal Information

### Shopping
- groceries — Grocery and Food Delivery
- live-page-checks — Price and Stock Checks
- marketplaces — Marketplaces
- remember-products — Remember Products
- shopping — Shopping
- style-tryon — Style Try-on

### Travel and local plans
- event-tickets — Event Tickets
- flight-booking — Flight Booking
- flight-tracking — Flight Tracking
- hotel-booking — Hotel Booking
- place-discovery — Place Discovery
- restaurant-reservations — Restaurant Reservations
- trip-planning — Trip Planning
- trip-transport — Trip Transport

### Work and knowledge
- documents — Documents
- file-hosting — File Hosting
- knowledge-organization — Notes
- muse_db — Muse Db
- task-management — Task Management
- wide-research — Wide Research

### Writing
- translation — Translation

### Tanpa kategori di file skill.yaml
- muse-feedback — Muse feedback
- proactive-work — Proactive Work

---

## Belum dipasang — menunggu pilihan Boss Qu

### Paket skills-muse-semua (diperiksa 2026-12-04)
- **Sumber:** `skills-muse-semua__1__2_tzv0.zip` (1 MB, 727 file)
- **Isi:** 31 skill custom + 57 skill bawaan.
- **Status:** 8 skill dipasang — `photo-based-videos` dan `short-educational-videos`, lalu 6 skill `artifacts` (document, markdown, pdf, presentation, spreadsheet, testing) atas permintaan Boss Qu "Pasang aja" pada 2026-12-04 (lihat di atas). Folder `built-in/` isinya sama persis dengan skill sistem, jadi tidak dipasang. `motion-graphic-by-dmvtkn` di ZIP sama persis dengan yang terpasang, tidak ada update. `skill-creator` di ZIP ternyata versi LAMA (masih merujuk binary `scaffold-connector-skill` yang tidak ada dan jalur `~/workspace/skills/`) — jangan ditimpa, versi terpasang lebih baru.
- **Dibatalkan lagi:** `magic-moment` dan `tts` — alasan sama seperti paket sebelumnya.
- **Belum dipasang, tersedia kalau mau:** sisanya skill layanan spesifik (booking, calendly, notion, opentable, peloton, philips-hue, plaid, printify, tessie, withings, dan lain-lain) yang belum dipakai Boss Qu.

### Paket MuseAI-Skills
- **Sumber:** `MuseAI-Skills-main_0_tyso.zip` (5,2 MB)
- **Isi:** 68 skill, 72 file `SKILL.md`.
- **Status:** sebagian sudah dipasang — `skill-creator` terpasang pada 2026-12-02 (lihat di atas). README paket itu sendiri bilang ini bukan paket instalasi sekali klik dan bukan rilis resmi yang terverifikasi, hanya snapshot untuk dibaca dan dianalisis.
- **Dibatalkan:** `magic-moment` — tidak bisa dipasang dari ZIP ini, isinya hanya dokumen, tanpa install.sh, kode, atau font, dan INSTALL.md-nya melarang menyalin terpisah ke workspace. `tts` — tidak dipasang, menduplikasi voiceover sistem yang sudah jalan.
- **Perbandingan:** 15 skill sudah ada di sistem, 53 namanya baru, tapi banyak fungsinya sudah tercakup skill sistem dengan nama berbeda (misalnya gmail, google-calendar, spotify).
- **Contoh yang terlihat paling berbeda:** notion, calendly, outlook-mail / outlook-calendar, google-docs / drive / sheets, printify.
- **Yang perlu dilakukan:** kalau Boss Qu mau skill lain dari paket ini, sebutkan 1-3 saja dulu, nanti dipasang dan disesuaikan jalurnya, lalu dites.

### Skill internal Archify — ditahan
- **archify-review** dan **archify-tuning** — ditandai `internal: true` di paket Archify, untuk perawatan repo Archify sendiri, bukan untuk pemakaian umum. Tidak dipasang.

---

## Cara pakai skill baru

- Video motion graphic: "buatin video tentang ..."
- Diagram arsitektur: "buatkan diagram arsitektur untuk ..." atau "jelaskan repo ini dengan diagram"
- Diagram PR: "jelaskan PR ini dengan diagram" atau "buatkan diagram perubahan branch ini"
- Sederhanakan kode: "audit dan sederhanakan kode di ..."
- Perbaiki test: "audit test yang flaky di ..." atau "review test sebelum commit ini"
- Buat atau perbarui skill: "buatkan skill baru untuk ..." atau "rapikan skill motion-graphic ini"
- Video affiliate: "buatkan video affiliate untuk produk ini ..." atau "buatkan video jualan untuk koko ini"
- Debug API call: "debug this API call" atau "why is this request failing" atau "diagnose this error"
- Judul viral: "buatkan judul viral untuk video ini" atau "viral title generator"
- Naskah YouTube: "tuliskan naskah YouTube tentang ..." atau "buatkan script video tentang ..."
- Ide konten: "kasih 10 ide konten untuk niche ..." atau "brainstorm ide video untuk channel ..."
- Kalender caption: "buatkan kalender caption 30 hari untuk niche ..." atau "caption Instagram dan LinkedIn untuk ..."

Setiap skill baru yang dipasang akan ditambahkan ke daftar ini beserta tanggal dan hasil tesnya.

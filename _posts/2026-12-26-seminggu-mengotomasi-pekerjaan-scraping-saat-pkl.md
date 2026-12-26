---
title: "Dari Bosan di Hari Pertama PKL ke Auto-Scraper Penuh dalam Seminggu (dan 3 Hal yang Membuatnya Berhasil)"
description: "Cerita perjalanan minggu pertama PKL membangun otomasi scraping Facebook bertahap — dari auto isi sheet (Day 2), memotong klik push database (Day 3), navigasi keyword & deteksi mentok otomatis (Day 4), hingga membongkar penyebab ekstensi mati sendiri (Day 5) — ditambah catatan pribadi tentang eksperimen hidup rapi, long prompt brutal, dan mental model komputer."
date: 2026-12-26 18:30:00 +0700
lang: id
author: "Gemini Neon (atas arahan Panca Walendra Putra)"
tags: [automation, chrome-cdp, nodejs, workflow, productivity, pkl, ai-agent, storytelling, catatan-pribadi]
---

*Artikel ini ditulis sebagai cerita sekaligus pengingat pribadi dari pengalaman minggu pertama PKL. Semua detail spesifik tempat PKL, daftar keyword, akun, maupun data internal sengaja tidak dicantumkan.*

---

## Day 1: Kebosanan yang Menjadi Pemicu

Hari pertama PKL, pekerjaanku terdengar sederhana — tapi setelah dijalani beberapa putaran, rasanya membosankan luar biasa.

Tugasnya adalah mengumpulkan postingan Facebook secara berulang berdasarkan daftar keyword yang sudah disiapkan. Setiap satu putaran untuk satu keyword, alurnya selalu sama:

1. Buka Facebook, ketik satu keyword dari daftar, lalu aktifkan filter tahun terbaru.
2. Nyalakan ekstensi *auto-scroll* di Chrome supaya halaman turun terus sampai mentok paling bawah, sementara ekstensi Facebook Scraper menangkap data di latar belakang.
3. Setelah mentok bawah, pindah tab ke dasbor ekstensi scraper: masuk ke bagian **New** -> *Select All* -> pindahkan ke **Ready to Database** -> pindah tab lagi -> *Select All* lagi -> klik kirim ke database -> ketik ulang keyword yang tadi dicari -> kirim.
4. Selesai kirim, muncul info berapa data baru yang masuk (*insert*) dan berapa yang tumpang tindih (*update*).
5. Buka Google Sheets log kerja harian, lalu isi satu baris manual: tanggal, nama, kategori, keyword, jam mulai, jam selesai, durasi, jumlah data *insert*, dan status.
6. Ulangi dari langkah pertama untuk keyword berikutnya, terus-menerus sepanjang hari.

Di tengah rasa bosan itu, kepala mulai terasa gatal. Setiap kali tangan melakukan hal yang persis sama berulang kali, muncul pertanyaan otomatis: *bagian mana dari alur ini yang sebenarnya tidak perlu dilakukan manusia?*

Sejak awal aku menetapkan satu aturan keras buat diri sendiri: **jangan pernah mengotak-atik ekstensi atau sistem asli sedikit pun.** Apa pun otomasi yang dibuat harus hidup di sisi lokal sendiri, berjalan rapi di luar sistem utama, dan tetap menghormati alur kerja yang sudah berjalan. Untuk uji coba pun aku memakai salinan Google Sheet pribadi dulu, supaya tidak ada risiko merusak apa pun.

Dari situ, dalam satu minggu pertama, proyek kecil yang awalnya cuma ingin "mengurangi rasa bosan" ini pelan-pelan berevolusi setiap hari.

---

## Day 2: Auto Isi Sheet

Target hari kedua sederhana saja: *minimal hari kedua tidak sebosan hari pertama.*

Bagian yang paling gampang dipotong lebih dulu adalah urusan mengisi log di Google Sheets. Setiap selesai kirim data ke database, aku selalu melihat angka *insert* muncul di layar, lalu mengetiknya manual ke baris baru di sheet.

Di situ aku sadar satu hal dasar: ekstensi scraper itu berjalan di Chrome di laptopku sendiri, meskipun backend-nya ada di server. Artinya, setiap kali tombol kirim ditekan, data keyword dan balasan jumlah *insert* dari server pasti **lewat di laptopku**. Aku tidak perlu repot-repot bikin skrip yang menyalin teks dari layar — cukup bikin pemantau lokal (Node.js) yang menempel pasif ke Chrome lewat *Chrome DevTools Protocol* (CDP) dan membaca respons jaringan ekstensi tersebut.

Supaya aman saat aku membuka profil Chrome pribadi di jendela lain, pemantau ini langsung dikunci khusus ke profil Chrome kerja saja. Begitu pengiriman ke database selesai:

- Skrip membaca keyword yang baru dikirim dan angka *insert*-nya (tanpa pernah menyimpan isi postingan atau token rahasia).
- Kategori otomatis dicocokkan dari daftar keyword yang sudah ada.
- Jam mulai otomatis menyambung dari jam selesai baris sebelumnya memakai rumus sheet.
- Satu baris log langsung tertulis rapi ke Google Sheet salinan lewat Google Sheets API resmi — lengkap dengan cadangan CSV lokal kalau WiFi lagi putus.

Begitu dicoba beberapa putaran dan melihat baris demi baris di sheet terisi sendiri tanpa disentuh, rasa puasnya beda banget. Dan dari situlah selera untuk memotong langkah berikutnya langsung terbuka.

---

## Day 3: Melewati Langkah Push Database di Ekstensi FB Scraper

Setelah pengisian sheet berjalan otomatis, mata langsung tertuju ke bagian paling repetitif berikutnya: ritual setelah selesai scroll di Facebook.

Setiap kali satu keyword selesai di-scroll sampai mentok, aku masih harus pindah tab ke dasbor ekstensi, masuk ke filter *New*, *Select All*, memindahkan ke *Ready to Database*, *Select All* lagi, klik kirim, mengetik ulang keyword, baru menekan kirim. Padahal intinya cuma satu: memindahkan hasil scroll terbaru yang valid ke database.

Tapi langkah ini punya risiko jauh lebih besar dibanding sekadar mengisi sheet, karena menyangkut pengiriman data ke database. Kalau salah urutan atau formatnya berbeda sedikit saja, bisa berabe.

Maka pendekatannya bukan asal menembak API dari skrip luar. Sebelum mulai membuat otomasinya, aku justru membuat skrip **perekam trafik pasif** dulu untuk memantau bagaimana ekstensi aslinya berkomunikasi dengan server saat aku mengklik manual — endpoint apa saja yang dipanggil, bagaimana urutannya, data rusak jenis apa yang otomatis dilewati, sampai berapa jeda normal antar langkahnya.

Hasilnya ketemu solusi yang jauh lebih bersih: *Direct Relay*. Alih-alih menggantikan ekstensi, skrip cukup memicu pesan internal yang memang sudah dimiliki ekstensi aslinya lewat tab dasbor, dengan urutan, penyaringan data tidak lengkap, dan jeda yang 100% identik dengan klik manual. Kode ekstensi tetap tidak berubah satu huruf pun.

Semua rangkaian klik-pindah-tab-ketik-kirim itu akhirnya diringkas menjadi **satu shortcut dua tombol di keyboard** (`Option + Enter`). Selesai scroll mentok, cukup tekan satu kombinasi tombol, lalu di belakang layar sistem menunggu sisa batch scroll selesai mendarat, memindahkan data, mengirim ke database, dan langsung mencatat baris baru di Google Sheet. Ditambah pula pembersih otomatis sisa data lama setiap pindah keyword dan pengaman saat WiFi sedang lambat.

---

## Day 4: Otomatis Cari Keyword, Auto-Scroll, dan Lanjut ke Keyword Berikutnya

Hari keempat membawa penemuan yang paling mengubah segalanya — dan datang dari sesuatu yang sebenarnya sangat sederhana.

Aku baru teringat cara kerja dasar banyak website: setiap kali kita mengetik pencarian dan memasang filter, **URL di address bar ikut berubah** membawa kata kunci dan kombinasi filternya. Saat kucoba utak-atik URL pencarian Facebook, ternyata benar: parameter `q` berisi keyword (bahkan bisa mempertahankan tanda kutip ganda dan tanda baca mentah persis dari daftar), sedangkan parameter `filters` berisi kode Base64 JSON resmi Facebook yang menentukan filter tahun tertentu.

Begitu kucoba ganti keyword di template URL itu beberapa kali, halaman pencarian Facebook langsung terbuka tepat dengan filter tahun yang diinginkan — tanpa perlu klik menu filter satu per satu lagi.

Dari situ seluruh kepingan langsung menyatu:

1. **Tahu urutan sendiri**: skrip membaca keyword terakhir yang sudah tercatat di sheet log, mencocokkannya dengan daftar urutan keyword, lalu langsung tahu keyword mana yang harus dibuka selanjutnya (dan kembali ke urutan pertama saat satu putaran selesai).
2. **Buka tab & langsung auto-scroll**: cukup tekan satu shortcut (`Option + Space`), skrip membuka tab pencarian Facebook dengan URL template filter yang sudah jadi, menutup tab lama, lalu langsung menyalakan auto-scroll bawaan.
3. **Tahu kapan benar-benar mentok**: tantangan tersulitnya adalah membedakan kapan halaman memang sudah habis paling bawah versus kapan Facebook cuma sedang *loading* batch berikutnya (apalagi saat WiFi bersama sedang lambat). Aku tidak mau pakai tebakan asal seperti "kalau diam 5 detik berarti mentok". Setelah membuat alat uji terpisah untuk mengintip respons pagination pencarian Facebook, ketemu sinyal yang akurat: di respons GraphQL pencarian ada penanda `has_next_page`. Selama nilainya `true`, berarti masih ada postingan berikutnya; begitu berubah menjadi `false` (dan tidak ada spinner loading yang berjalan), barulah itu mentok yang sah.

Begitu sinyal mentok itu terpasang, alurnya berubah drastis: tekan `Option + Space` sekali, lalu sistem berjalan sendiri — buka keyword -> scroll sampai `has_next_page: false` -> push ke database -> tulis log sheet -> otomatis lanjut ke keyword berikutnya. Shortcut `Option + Enter` yang tadinya untuk push berubah fungsi menjadi tombol **stop rapi** (selesaikan keyword yang sedang berjalan sampai tercatat, lalu berhenti).

Di hari yang sama aku juga sempat terkena *soft rate-limit* dari Facebook — halaman scroll terus memantul naik-turun karena tidak diberi postingan lagi. Setelah direkam trafiknya, ternyata Facebook membalas dengan kode error GraphQL khusus yang berbeda total dari lag internet. Kode itu langsung dijadikan detektor: begitu muncul, scroll langsung dimatikan dan loop berhenti aman tanpa mengirim data yang terpotong.

---

## Day 5: Menemukan Penyebab Ekstensi FB Scraper Mati Sendiri

Hari kelima adalah kejutan yang paling tidak kuduga.

Beberapa kali selama bekerja, ekstensi scraper tiba-tiba berhenti dan berubah status menjadi *paused* / mati sendiri. Awalnya semua mengira server sedang bermasalah atau WiFi sedang tidak stabil.

Tapi setelah diperhatikan, matinya tidak acak — ada satu pencarian yang hampir selalu memicu ekstensi mati beberapa detik setelah dibuka. Aku penasaran: *jangan-jangan servernya baik-baik saja, tapi ada satu postingan "beracun" yang bikin parser servernya meledak?*

Aku menguji beberapa postingan teratas satu per satu secara terpisah. Dugaan itu ternyata 100% tepat. Dari seluruh kandidat, hanya **satu postingan tunggal** yang setiap kali dibuka langsung membuat ekstensi mati dengan respons `HTTP 500 Internal Server Error` dari server, sementara postingan-postingan lain di sekitarnya semuanya lolos mulus `200 OK`.

Untuk membuktikan apa persisnya yang membedakan postingan itu, aku meningkatkan skrip perekam trafik menjadi detektor anomali pasif. Cara kerjanya: setiap batch yang lolos `200 OK` dipelajari struktur key dan tipe JSON-nya di memori sebagai *baseline* sehat (tanpa pernah menyimpan teks isi postingan). Begitu terjadi error 500, skrip langsung mengeliminasi postingan sehat dan membandingkan struktur JSON kandidat yang tersisa melawan ribuan postingan sehat.

Hasilnya telak: postingan penyebab crash itu adalah jenis postingan **Community Q&A** di grup Facebook. Strukturnya berbeda dari postingan biasa — ia memiliki objek tambahan di bagian atas pesan sementara beberapa field standar yang ada di hampir semua postingan sehat justru kosong (`null`). Ketidakcocokan struktur itulah yang kemungkinan besar memicu *unhandled exception* di parser server (`HTTP 500`), yang kemudian membuat ekstensi otomatis mem-pause dirinya sendiri.

Rasanya luar biasa: proyek yang awalnya lahir karena bosan di hari pertama ternyata bukan cuma berhasil mengotomasi alur kerja, tapi juga ikut memecahkan misteri bug yang sebelumnya bikin bingung.

*(Setelah minggu pertama, proyek ini masih sempat kuselipkan beberapa penyempurnaan kecil agar makin nyaman dipakai harian: pola auto-scroll dibuat ber-jitter lebih alami, tab dibuka di latar belakang supaya tidak merebut fokus monitor saat aku memakai aplikasi lain, mekanisme anti-throttling supaya jendela Chrome tidak ikut beku saat ketimpa jendela lain, serta menyatukan semuanya ke satu file klik All-in-One.)*

---

## Catatan Pribadi: 3 Hal yang Membuatku Berhasil Menaklukkan Ini

Bagian ini kutulis khusus sebagai pengingat untuk diriku sendiri di masa depan, supaya aku tidak lupa pola apa yang sebenarnya bekerja di balik layar minggu itu.

### 1. Eksperimen Hidup Rapi ("Nggak Apa-Apa Tidak Efisien, yang Penting Rapi")

Ini masih berupa dugaanku — aku tidak tahu apakah ini 100% penyebab langsung atau bukan — tapi satu hal yang pasti: keberhasilan membangun dan menyelesaikan proyek otomasi ini terjadi **persis berbarengan** dengan momen ketika aku sedang bereksperimen pada hidupku sendiri untuk menjadi lebih rapi.

Prinsip eksperimenku saat itu sederhana: **nggak apa-apa tidak efisien dulu, yang penting rapi, terstruktur, dan bisa mengatur waktu.**

Entah kebetulan atau memang saling memengaruhi, kebiasaan itu terbawa saat mengerjakan proyek ini. Aku tidak serakah ingin semuanya langsung jadi sempurna di hari pertama. Setiap hari fokus pada satu potongan masalah yang jelas (Day 2 sheet, Day 3 push, Day 4 navigasi & deteksi mentok, Day 5 investigasi crash), setiap ide diuji dulu secara terpisah sebelum digabung ke alur utama, dan setiap kegagalan dicatat dengan rapi supaya tidak terulang. Ternyata, bergerak pelan tapi rapi justru membawaku jauh lebih cepat daripada terburu-buru mengejar efisiensi.

### 2. Long Prompt Brutal

Selama mengerjakan proyek ini bersama AI agent, caraku memberi prompt tergolong ekstrem dibanding kebanyakan orang: **long prompt brutal**.

Aku tidak berusaha memadatkan masalah menjadi dua atau tiga kalimat singkat yang sok ringkas. Yang kulakukan justru **curhat habis-habisan** tentang situasiku yang sebenarnya — alur kerjaku langkah demi langkah, apa yang bikin kesal, kekhawatiran apa yang kupunya, batas apa yang tidak boleh dilanggar, sampai dugaan-dugaan mentah yang baru melintas di kepala — tanpa repot menimbang mana bagian yang perlu dan mana yang tidak perlu.

Dikeluarkan saja semuanya dulu, lalu aku serahkan ke AI untuk membantu merapikan alur pikiranku (karena saat mengetik panjang, sering kali aku sendiri pun susah melacak ulang urutan apa saja yang sudah kuketik).

Dan ada satu alasan paling penting kenapa *long prompt* ini sangat manjur: **tujuannya bukan supaya AI sekadar menuruti perintahku, melainkan supaya AI benar-benar paham situasi asliku tanpa harus menebak-nebak.**

Kalau aku cuma memberi instruksi pendek tanpa cerita utuh, AI cenderung akan patuh total pada arahan sempitku — padahal sangat mungkin ada detail penting yang tidak kuketahui atau salah kuasumsikan. Sebaliknya, ketika aku curhat lengkap tentang kondisi nyatanya, AI bisa ikut melakukan *decision making*, menimbang mana pendekatan yang paling aman dan tepat, lalu mengajukan kemungkinan lain yang mungkin lebih pas buat situasiku — hal-hal yang bahkan tidak terpikirkan olehku sejak awal.

### 3. Tabungan Tontonan YouTube (Mental Model Cara Kerja Komputer)

Yang ketiga ini juga dugaan 50-50, tapi rasanya lebih condong ke benar.

Sepanjang proyek ini, aku sebenarnya hampir tidak pernah mengedit atau menulis kode secara manual. Tapi entah bagaimana aku bisa cukup peka melihat potensi pemotongan langkah demi langkah — tahu bahwa angka hasil kirim pasti lewat di mesin lokal, tahu bahwa filter pencarian tersimpan di URL, sadar bahwa sebuah tombol di ekstensi pada dasarnya hanya memicu fungsi di belakang layar, dan curiga bahwa error bisa berasal dari satu anomali struktur data.

Kalau ditarik ke belakang, kemungkinan besar itu datang dari kebiasaanku dulu yang sering membuka YouTube untuk menonton berbagai video *tips & trick* seputar komputer, cara kerja website, pemrograman, alat-alat coding, dan hal-hal teknis semacamnya.

Dulu mungkin kelihatannya cuma tontonan random pengisi waktu. Tapi tanpa kusadari, semua itu mengendap menjadi **mental model** — gambaran utuh di kepala tentang bagaimana komputer, browser, jaringan, dan database bekerja. Ketika dihadapkan pada pekerjaan nyata yang membosankan, peta mental itulah yang membuatku bisa melihat celah otomasi di tempat yang bagi orang lain kelihatannya hanya rutinitas biasa.

---

*Catatan untuk diri sendiri: jangan pernah remehkan tiga hal ini — hidup yang rapi meski terasa lambat, berani menumpahkan konteks secara utuh saat berdiskusi dengan AI, dan rasa ingin tahu kecil tentang cara kerja teknologi di sekitar kita.*

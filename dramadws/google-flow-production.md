# DRAMA DWS — GOOGLE FLOW PRODUCTION GUIDE

> Standar teknis untuk memproduksi klip DRAMA DWS di Google Flow.
> Tujuan: menghasilkan klip yang konsisten, mudah dievaluasi, dan dapat dirangkai sesuai urutan tanpa harus memperbaiki teks atau elemen visual secara manual.
> Status: Standar kerja awal. Pengaturan model dan fitur dapat disesuaikan dengan ketersediaan di akun Google Flow.

## 1. Prinsip Produksi

1. Cerita dan akting karakter menjadi prioritas utama.
2. Setiap adegan dibuat sebagai prompt/klip terpisah.
3. Gunakan Ref Char DWS sebagai acuan identitas karakter.
4. Jangan menambahkan karakter, dialog, tulisan, subtitle, logo, atau properti penting yang tidak diminta.
5. Pertahankan lokasi, pakaian, posisi, properti, pencahayaan, dan suasana antar-klip yang berkesinambungan.
6. Buat aksi sesederhana mungkin agar hasil generasi lebih stabil.
7. Setiap klip harus memiliki awal dan akhir yang jelas untuk memudahkan penyambungan.
8. Jangan menganggap hasil generasi otomatis benar. Periksa wajah, suara, dialog, gerakan, dan kontinuitas sebelum menetapkan klip final.

## 2. Model Produksi

### Standar awal

- **Model utama yang direkomendasikan:** Omni Flash 1.2 untuk adegan utama yang membutuhkan kontrol dan kesinambungan lebih banyak.
- **Alternatif hemat:** Veo 3.1 Lite untuk adegan sederhana, establishing shot, suasana lokasi, dan klip pendukung.
- **Catatan:** Ketersediaan fitur, durasi, resolusi, referensi, dan biaya dapat berubah sesuai versi produk, wilayah, serta paket akun. Periksa opsi aktual yang muncul di Flow sebelum produksi.

### Pemilihan model berdasarkan adegan

| Jenis adegan | Pilihan awal |
|---|---|
| Dialog dua karakter | Omni Flash 1.2 |
| Reaksi wajah dan akting | Omni Flash 1.2 |
| Interaksi dengan blocking sederhana | Omni Flash 1.2 |
| Establishing shot kota atau lokasi | Veo 3.1 Lite |
| Suasana kafe, kantor, apartemen tanpa dialog | Veo 3.1 Lite |
| Adegan pendukung sederhana | Veo 3.1 Lite |

Lakukan tes perbandingan pada adegan yang sama sebelum mengubah standar model. Nilai konsistensi identitas, ekspresi, sinkronisasi dialog, kualitas suara, gerakan, dan kemudahan penyambungan.


## 2A. Durasi Generate dan Kredit — Catatan Pengguna

Berdasarkan opsi yang pengguna lihat di Google Flow:

| Model | Durasi output | Biaya kredit |
|---|---:|---:|
| Omni 1.2 Flash | 5 detik | 15 kredit |
| Omni 1.2 Flash | 6 detik | 18 kredit |
| Omni 1.2 Flash | 7 detik | 21 kredit |
| Omni 1.2 Flash | 8 detik | 24 kredit |
| Omni 1.2 Flash | 9 detik | 27 kredit |
| Omni 1.2 Flash | 10 detik | 30 kredit |
| Veo 3.1 Lite | Otomatis 10 detik | 10 kredit per generate |

Catatan: pengguna menyatakan Omni 1.2 Flash menyediakan pilihan durasi 3–10 detik. Biaya yang sudah dikonfirmasi dan dicatat di tabel ini adalah durasi 5–10 detik; untuk durasi 3–4 detik, periksa angka yang tampil di Flow sebelum generate.

### Aturan perencanaan kredit
- Catat durasi klip yang benar-benar dibutuhkan sebelum memilih model.
- Gunakan Omni 1.2 Flash ketika durasi pendek 3–10 detik membantu menghindari bagian video yang tidak terpakai.
- Gunakan Veo 3.1 Lite dengan asumsi output tetap 10 detik dan biaya 10 kredit; pilih untuk klip yang memang dapat memanfaatkan durasi tersebut.
- Jangan mengasumsikan biaya Omni 1.2 Flash sama dengan biaya Veo 3.1 Lite. Biaya Omni belum ditetapkan dalam catatan ini.
- Sebelum satu episode digenerate, buat estimasi jumlah klip, model, durasi output, dan total kredit berdasarkan harga yang tampil di akun saat itu.
- Jika satu klip Veo 3.1 Lite hanya membutuhkan beberapa detik dalam edit akhir, pertimbangkan Omni 1.2 Flash agar tidak membayar output 10 detik yang sebagian besar tidak digunakan, selama kualitasnya sesuai.
- Catatan durasi dan kredit ini berasal dari opsi yang dilaporkan pengguna dan perlu diperbarui jika pilihan di Google Flow berubah.


## 3. Persiapan Sebelum Generate

Sebelum membuat prompt:
- Tetapkan judul dan tujuan adegan.
- Tentukan karakter yang benar-benar tampil.
- Siapkan gambar referensi karakter yang tepat.
- Tetapkan lokasi dan deskripsi visualnya.
- Tetapkan dialog final beserta pembicaranya.
- Tentukan posisi awal dan akhir karakter.
- Tentukan durasi klip yang realistis untuk aksi dan dialog.
- Tentukan rasio video sesuai kebutuhan TikTok; standar publikasi serial adalah vertikal 9:16 kecuali ada keputusan khusus.

Jangan mulai generate sebelum dialog dan pembagian adegan cukup jelas.

## 4. Sistem Referensi Karakter

Untuk setiap karakter yang muncul:
1. Gunakan gambar Ref Char DWS yang sesuai.
2. Sebutkan nick karakter secara eksplisit di prompt.
3. Tegaskan bahwa referensi menentukan identitas wajah, rambut, ciri khas, pakaian, dan proporsi.
4. Jangan mengganti pakaian atau penampilan kecuali naskah memang meminta perubahan.
5. Jangan menambahkan senjata atau perlengkapan tempur.
6. Jangan mengubah karakter menjadi orang lain atau membuat versi alternatif.
7. Jika dua atau lebih karakter tampil, jelaskan identitas dan posisi masing-masing secara terpisah.

Jika Flow menyediakan fitur referensi gambar atau elemen karakter, gunakan referensi yang sama untuk seluruh klip terkait. Jangan mengandalkan nama karakter saja untuk menjaga identitas.


## 4A. Penggunaan Ref Char DWS di Google Flow

Jika pengguna akan mengunggah gambar Ref Char DWS langsung ke Google Flow, prompt tidak perlu mendeskripsikan ulang penampilan fisik karakter. Jangan menebak atau mengarang warna rambut, wajah, pakaian, aksesori, atau ciri visual karakter.

Cukup cantumkan nama karakter dan instruksi agar Google Flow mengikuti gambar referensi karakter yang diunggah secara tepat. Pertahankan identitas visual sesuai referensi tersebut.

Namun, prompt tetap wajib menjelaskan hal-hal yang tidak dijamin oleh gambar: kepribadian, ekspresi, bahasa tubuh, blocking, gaya bicara, energi suara, dan intonasi setiap dialog.

## 5. Kunci Lokasi dan Properti

Setiap lokasi yang berulang harus mempunyai deskripsi dasar yang konsisten.

Catat:
- Nama lokasi.
- Interior atau eksterior.
- Tata ruang dan posisi pintu/jendela.
- Furnitur dan properti penting.
- Warna dominan dan material.
- Waktu, cuaca, dan pencahayaan.
- Suasana dan ambience.

Untuk adegan lanjutan:
- Ulangi deskripsi inti lokasi dalam prompt.
- Pertahankan properti yang sudah ada.
- Jangan memindahkan meja, kursi, pintu, atau benda penting tanpa alasan.
- Pastikan posisi karakter masuk akal terhadap akhir klip sebelumnya.



## 5A. Referensi Latar Tempat dan Kunci Kontinuitas Visual

Karena latar tempat dapat berubah antar-generate, setiap lokasi penting harus memiliki gambar referensi latar tersendiri.

### Aturan referensi latar
1. Siapkan gambar referensi khusus untuk setiap lokasi yang berulang, misalnya DWS Cafe, DWS Office, Apartemen DWS, dan DWS Mall.
2. Sertakan gambar referensi lokasi tersebut pada setiap prompt yang mengambil tempat di lokasi yang sama, jika fitur referensi gambar tersedia.
3. Gunakan gambar yang sama untuk seluruh klip dalam satu rangkaian adegan agar tata ruang tidak berubah.
4. Gambar referensi lokasi mengunci desain lingkungan, bukan identitas karakter. Tetap sertakan Ref Char DWS untuk setiap karakter yang tampil.
5. Jika sudut kamera berubah, pertahankan tata ruang yang masuk akal berdasarkan gambar referensi. Jangan menciptakan layout, furnitur, jendela, pintu, dekorasi, atau palet warna baru.
6. Bila gambar referensi hanya menunjukkan satu sudut, jangan meminta kamera berpindah ke sisi ruangan yang tidak terlihat secara ekstrem. Gunakan framing yang masih sesuai dengan informasi visual yang tersedia.

### Instruksi pengunci latar yang wajib dimasukkan ke prompt
"Use the provided location reference image as the exact visual reference for this environment. Preserve the same room layout, architecture, furniture placement, wall colors, windows, doors, lighting direction, materials, decorations, and overall color palette. Do not redesign, replace, relocate, add, or remove major background elements. Keep the environment visually consistent with the reference image and with the previous clips. Only change the camera framing or character positions when explicitly instructed; the location itself must not change."

## 5B. Suasana dan Emosi Adegan

Setiap prompt wajib menyebutkan suasana utama (mood) adegan secara eksplisit. Jangan hanya menyebut "cinematic".

Contoh mood yang dapat dipilih sesuai kebutuhan cerita:
- **Santai / casual:** percakapan ringan, akrab, tempo alami, gestur tidak berlebihan.
- **Lucu / playful:** ekspresi dan timing komedi ringan, jangan berubah menjadi slapstick kecuali diminta.
- **Canggung / awkward:** jeda kecil, tatapan ragu, bahasa tubuh sedikit kaku.
- **Mencengangkan / shocking:** perubahan suasana yang terasa mendadak, reaksi kuat tetapi tetap realistis.
- **Misterius / suspenseful:** rasa ingin tahu dan ketegangan halus; jangan otomatis membuat karakter bersikap menyeramkan.
- **Mengharukan / emotional:** ekspresi lembut, tempo lebih pelan, reaksi tulus.
- **Tegang / tense:** gestur tertahan, fokus pada konflik, dialog tegas tanpa berteriak berlebihan.
- **Hangat / welcoming:** senyum natural, bahasa tubuh terbuka, suasana ramah.

Tentukan mood dominan untuk setiap klip dan, bila perlu, perubahan mood selama klip. Mood harus sesuai dengan karakter dan cerita. Untuk Dajja, jangan membuat mood misterius pada akting pribadinya jika yang dimaksud hanya misteri bagi penonton.


## 5C. Konsistensi Kepribadian dan Gaya Bicara Karakter

Setiap prompt klip wajib memuat arahan karakter untuk semua tokoh yang tampil. Jangan hanya mengandalkan gambar referensi atau nama karakter; identitas visual dan karakterisasi harus sama-sama dijaga. Tuliskan sifat inti, energi sosial, ekspresi, bahasa tubuh, serta gaya bicara setiap tokoh. Arahan harus mengikuti personality bible dan keputusan yang sudah disetujui; jangan menciptakan sifat baru.

### Arahan khusus Dajja
- Dajja adalah ekstrovert, playful, enjoyable, humble, dan mudah bergaul.
- Energinya hidup, ekspresif, spontan, dan antusias secara natural. Ia mudah mencairkan suasana dan nyaman berinteraksi.
- Sisi kalemnya tetap ada, tetapi biasanya hampir tertutupi oleh sifat ekstrovert dan playful. Kalem bukan berarti pendiam, pasif, datar, dingin, atau selalu berbicara pelan.
- Gaya bicaranya jelas, luwes, cukup bertenaga, ekspresif, dan punya ritme percakapan natural. Jangan membuat suaranya terlalu pelan, lembek, lesu, atau seperti berbisik.
- Ia boleh bercanda dan bereaksi spontan tanpa terkesan sombong atau mencari perhatian. Keramahan dan energi playful tidak menghapus kerendahan hatinya.
- Jangan membuat Dajja selalu tenang dengan ekspresi datar. Dalam adegan yang membutuhkan ketenangan, ia boleh menurunkan energi secara wajar, tetapi suaranya tetap jelas dan tidak dibuat lemah.

## 5D. Intonasi dan Delivery Setiap Dialog

Setiap baris dialog wajib memiliki arahan delivery tersendiri, bukan hanya satu arahan emosi umum untuk seluruh klip. Untuk setiap kalimat cantumkan: emosi/intensi (santai, marah tertahan, kesal, antusias, menggoda, ragu, meremehkan, tulus), intonasi (naik/turun, tegas, ringan, sinis), tempo, volume/energi suara, serta penekanan kata atau jeda penting. Contoh: **Dajja:** "Serius? Lo yakin?" — *playful dan penasaran; tempo lincah, intonasi naik di kata "serius", volume normal dengan energi cerah, bukan berbisik.*

Arahan harus sesuai konteks dan kepribadian. Marah tidak otomatis berarti berteriak; santai tidak berarti lesu; kalem tidak berarti lembek. Jangan mengubah teks dialog yang sudah disetujui saat menambahkan arahan delivery.

## 5E. Musik, Backsound, Ambience, dan Efek Suara

Setiap prompt wajib merencanakan audio pendukung secara spesifik:
- **BGM/backsound:** genre, mood, intensitas, serta kapan musik masuk, berubah, turun, atau berhenti.
- **Ambience:** suara lingkungan yang sesuai lokasi, misalnya percakapan samar cafe, mesin kopi, lalu lintas kota, AC kantor, atau suasana apartemen.
- **SFX:** efek suara yang mendukung aksi/komedi/transisi, misalnya pintu, kursi ditarik, cangkir diletakkan, notifikasi ponsel, whoosh, impact ringan, atau sting misteri.
- **Mixing:** dialog harus selalu paling jelas; BGM dan SFX berada di bawah dialog dan tidak menutupinya.
- **Kontinuitas:** jaga ambience dan karakter musik tetap konsisten pada klip yang tersambung, kecuali transisi memang disengaja.

Gunakan musik dan efek secukupnya. Hindari SFX berlebihan, musik dramatis yang tidak sesuai, lagu berlirik, atau dialog latar yang tidak diminta. Jika tidak menginginkan musik pada bagian tertentu, tulis eksplisit "no music".

## 6. Format Prompt Wajib

Setiap scene harus diberikan sebagai prompt mandiri yang siap disalin.

Gunakan urutan berikut:

### A. FORMAT DAN DURASI
- Video vertikal 9:16.
- Durasi: [durasi yang dipilih].
- Gaya visual: realistis, sinematik, dan sesuai dunia modern DWS City.

### B. REFERENSI DAN IDENTITAS
- Karakter: [nick].
- Gunakan gambar referensi yang disediakan.
- Pertahankan wajah, rambut, pakaian, ciri khas, dan proporsi.
- Jangan menambahkan karakter lain.

### C. LOKASI DAN SUASANA
- Lokasi: [nama lokasi].
- Deskripsi lingkungan: [detail visual].
- Waktu dan pencahayaan: [detail].
- Ambience: [suara lingkungan].

### D. BLOCKING DAN AKSI
- Posisi awal setiap karakter.
- Arah pandang dan jarak antarkarakter.
- Aksi yang dilakukan, secara berurutan.
- Ekspresi dan bahasa tubuh.
- Posisi akhir saat klip selesai.

### E. DIALOG DAN SUARA
- Tulis dialog persis sesuai naskah.
- Cantumkan nick pembicara sebelum setiap kalimat.
- Jelaskan emosi/intensi, intonasi, tempo, volume, energi, dan penekanan kata untuk SETIAP baris dialog.
- Sertakan arahan personality, ekspresi, bahasa tubuh, dan gaya bicara setiap karakter yang tampil.
- Rencanakan BGM, ambience, dan SFX secara spesifik untuk setiap klip; dialog harus tetap paling jelas.
- Karakter yang tidak sedang berbicara tidak boleh mengambil alih dialog.
- Jangan menambahkan narator, improvisasi, atau kalimat tambahan.
- Gunakan bahasa gaul Jakarta gue–lo yang natural.

### F. KAMERA DAN AUDIO
- Ukuran shot dan sudut kamera.
- Gerakan kamera bila diperlukan.
- Pencahayaan dan fokus.
- BGM/backsound: mood, genre, intensitas, serta timing masuk/keluar.
- Ambience lokasi yang spesifik.
- SFX yang mendukung aksi, reaksi, komedi, atau transisi.
- Pastikan dialog tetap dominan dan jelas; jangan menutupi percakapan.

### G. BATASAN
- Tidak ada subtitle atau teks layar kecuali diminta.
- Tidak ada watermark, logo, atau tulisan acak.
- Tidak ada karakter tambahan.
- Tidak ada perubahan kostum atau identitas.
- Tidak ada senjata atau perlengkapan tempur.
- Tidak ada perpindahan lokasi yang tidak diperintahkan.

### H. KONTINUITAS AKHIR
- Jelaskan keadaan terakhir klip.
- Jelaskan arah pandang dan posisi karakter.
- Jelaskan properti yang sedang dipegang atau digunakan.
- Pastikan keadaan akhir dapat menjadi awal yang masuk akal untuk klip selanjutnya.


## 6A. Template Prompt Produksi — Format Favorit Pengguna

Gunakan struktur ini sebagai format utama saat menyiapkan prompt klip DRAMA DWS. Setiap klip dibuat dalam satu blok prompt mandiri yang siap disalin ke Google Flow. Pertahankan semua elemen berikut; detailnya disesuaikan dengan kebutuhan adegan.

### 1. Judul dan Format
- Nama serial, nomor episode, nomor klip, dan judul adegan.
- Model, durasi generate, rasio video (umumnya vertikal 9:16), dan gaya visual.
- Pastikan durasi cukup untuk aksi, dialog, dan reaksi.

### 2. Referensi
- Sebutkan nama karakter yang tampil dan instruksikan Flow untuk mengikuti gambar Ref Char DWS yang diunggah.
- Jangan mendeskripsikan ulang atau menebak penampilan fisik karakter jika pengguna mengunggah referensinya langsung ke Flow.
- Instruksikan agar identitas visual dari referensi dipertahankan dan jangan menambahkan karakter lain.
- Sebutkan gambar referensi lokasi yang digunakan dan tegaskan bahwa desain serta tata ruangnya harus dipertahankan.

### 3. Kondisi Awal Adegan
- Jelaskan kapan adegan dimulai dan apa yang sudah terjadi sebelum klip.
- Tetapkan posisi awal setiap karakter, posisi duduk/berdiri, arah tubuh dan pandangan.
- Catat properti penting dan posisi benda agar klip dapat tersambung dengan klip sebelumnya.

### 4. Mood Adegan
- Nyatakan suasana utama secara eksplisit, misalnya santai, playful, canggung, tegang, mengharukan, atau misterius.
- Jika mood berubah, jelaskan kapan dan bagaimana perubahannya.
- Bedakan mood adegan dari kepribadian masing-masing karakter.

### 5. Karakter dan Arahan Akting
- Jelaskan kepribadian, energi sosial, ekspresi, bahasa tubuh, dan sikap setiap karakter yang tampil.
- Arahan harus sesuai personality bible dan keputusan yang sudah disetujui.
- Hindari arahan generik yang bertentangan dengan karakter. Untuk Dajja, misalnya, jangan menyamakan kalem dengan pendiam, datar, atau berbicara lembek.
- Jelaskan dinamika antarkarakter: siapa yang mendukung, menentang, netral, menghindar, atau menengahi.

### 6. Dialog dan Intonasi
- Tulis setiap dialog persis sesuai naskah, dengan nama pembicara.
- Berikan arahan delivery untuk SETIAP baris dialog secara terpisah.
- Arahan per baris meliputi emosi/intensi, intonasi, tempo, volume/energi, penekanan kata, dan jeda bila diperlukan.
- Jelaskan reaksi karakter yang sedang tidak berbicara bila penting.
- Jangan menambahkan improvisasi, narator, atau dialog latar yang tidak diminta.

### 7. Kamera dan Blocking
- Tetapkan shot pembuka, framing, sudut kamera, dan pergerakan kamera.
- Tentukan kapan kamera berpindah fokus ke pembicara atau reaksi karakter.
- Jelaskan blocking dan urutan aksi secara runtut.
- Pastikan perpindahan shot tidak membuat posisi karakter atau properti berubah tanpa alasan.
- Tentukan komposisi dan kondisi visual pada akhir klip.

### 8. BGM, Ambience, dan SFX
- **BGM/backsound:** genre, mood, intensitas, dan timing musik masuk, berubah, diturunkan, atau berhenti.
- **Ambience:** suara lingkungan sesuai lokasi dan situasi.
- **SFX:** efek yang mendukung aksi, komedi, reaksi, atau transisi.
- Jelaskan perubahan audio pada momen penting.
- Dialog harus tetap dominan dan jelas. Hindari musik atau efek yang menutupi percakapan.
- Jaga kontinuitas audio dengan klip lain yang berlangsung di lokasi dan waktu yang sama.

### 9. Batasan
- Tegaskan hal yang tidak boleh berubah atau ditambahkan: dialog, identitas visual, lokasi, kostum, properti, karakter tambahan, teks layar, subtitle, logo, watermark, narator, atau efek yang tidak diminta.
- Larangan harus spesifik terhadap risiko adegan; jangan menumpuk larangan yang tidak relevan.

### 10. Kondisi Akhir dan Kontinuitas
- Jelaskan ekspresi, posisi, arah pandang, gerakan, dan properti pada akhir klip.
- Pastikan kondisi akhir dapat menjadi awal yang masuk akal untuk klip selanjutnya.
- Jika ada cliffhanger atau transisi khusus, jelaskan secara eksplisit.

### Aturan penyajian
- Gunakan heading yang jelas dan urutan bagian di atas.
- Tulis prompt dalam bahasa yang mudah dipahami Google Flow; dialog tetap dalam bahasa yang ditetapkan naskah.
- Satu blok prompt untuk satu klip, lengkap dan siap salin.
- Jangan menghilangkan elemen penting hanya demi memendekkan prompt. Namun, hindari pengulangan yang tidak perlu dan instruksi yang saling bertentangan.
- Untuk adegan tanpa dialog, bagian dialog tetap menjelaskan bahwa tidak ada dialog/narator, dan audio tetap memuat BGM, ambience, serta SFX sesuai kebutuhan.
- Template ini menjadi standar format prompt favorit pengguna untuk produksi DRAMA DWS selanjutnya.

## 7. Standar Dialog dan Audio

- Dialog harus terdengar seperti percakapan, bukan pembacaan naskah.
- Gunakan kalimat pendek dan wajar.
- Berikan jeda ketika diperlukan untuk reaksi atau punchline.
- Tentukan pembicara dengan jelas.
- Jangan menumpuk terlalu banyak dialog dalam satu klip.
- Hindari dua karakter berbicara bersamaan kecuali memang disengaja.
- Jangan menambahkan musik keras yang menutupi percakapan.
- Jika tidak ada dialog, jangan menciptakan dialog atau narasi tambahan.

## 8. Standar Kamera dan Akting

- Pilih framing yang membuat ekspresi dan aksi mudah dibaca.
- Gunakan medium shot atau close-up untuk percakapan dan reaksi bila sesuai.
- Gunakan wide shot untuk memperkenalkan lokasi atau posisi kelompok.
- Hindari gerakan kamera rumit yang tidak membantu cerita.
- Pastikan karakter yang berbicara terlihat atau jelas posisinya.
- Hindari gerakan tangan dan interaksi objek yang terlalu kompleks jika tidak diperlukan.
- Beri ruang visual untuk reaksi setelah punchline.

## 9. Sistem Penyambungan Antarklip

Rancang klip sebagai rangkaian yang berkesinambungan.

### Akhir klip sebelumnya
Catat:
- Posisi masing-masing karakter.
- Arah tubuh dan pandangan.
- Ekspresi terakhir.
- Posisi properti.
- Gerakan yang sedang berlangsung.
- Suasana audio dan lokasi.

### Awal klip berikutnya
- Mulai dari kondisi yang sama atau jelaskan transisi yang disengaja.
- Jangan mengulang aksi yang sudah selesai.
- Jangan membuat karakter berpindah tempat secara tiba-tiba.
- Pertahankan arah pandang dan posisi properti.
- Jika berpindah sudut kamera, pastikan ruang dan blocking tetap masuk akal.

Jika adegan memerlukan potongan waktu atau lokasi, tuliskan sebagai transisi yang disengaja, bukan sambungan langsung.

## 10. Aturan Output dari Assistant

Saat menyiapkan episode untuk pengguna:
1. Tampilkan ringkasan cerita dan daftar karakter terlebih dahulu.
2. Tampilkan naskah dialog final untuk diperiksa.
3. Setelah naskah disetujui, berikan prompt tiap scene secara terpisah.
4. Satu blok prompt hanya untuk satu klip.
5. Jangan gabungkan beberapa scene ke dalam satu prompt jika pengguna meminta generate terpisah.
6. Setiap prompt harus lengkap dan mandiri; jangan memakai instruksi seperti "lanjutkan seperti prompt sebelumnya" tanpa mengulang detail penting.
7. Pastikan semua dialog, nama karakter, dan aksi cocok dengan naskah yang disetujui.
8. Jangan meminta pengguna mengedit teks, subtitle, atau elemen visual setelah generate. Rancang prompt untuk menghindari kebutuhan itu sejak awal.
9. Bila hasil generasi memiliki kesalahan, identifikasi masalah spesifik dan revisi prompt terkait saja.

## 11. Pemeriksaan Hasil Generate

Periksa setiap klip:

- [ ] Wajah dan identitas karakter benar.
- [ ] Rambut, pakaian, dan ciri khas konsisten.
- [ ] Tidak ada karakter tambahan.
- [ ] Lokasi dan properti sesuai.
- [ ] Aksi dan blocking sesuai.
- [ ] Ekspresi dan bahasa tubuh sesuai.
- [ ] Dialog diucapkan oleh karakter yang benar.
- [ ] Tidak ada dialog tambahan atau kata yang hilang.
- [ ] Intonasi, emosi, tempo, volume, dan gaya bicara tiap dialog sesuai arahan.
- [ ] Kepribadian dan energi karakter konsisten dengan personality bible.
- [ ] BGM, ambience, dan SFX sesuai mood serta tidak menutupi dialog.
- [ ] Suara dan sinkronisasi cukup baik.
- [ ] Kamera dan pencahayaan sesuai.
- [ ] Tidak ada teks, subtitle, logo, atau watermark yang tidak diminta.
- [ ] Akhir klip cocok untuk sambungan berikutnya.

Status hasil:
- **FINAL:** layak digunakan.
- **REGENERATE:** ada kesalahan penting pada identitas, dialog, aksi, atau visual.
- **REVISE PROMPT:** konsep benar tetapi instruksi perlu diperjelas.
- **ALT TAKE:** hasil alternatif yang memang sengaja dibuat.

## 12. Prinsip Utama

Prompt yang baik bukan prompt yang paling panjang, tetapi prompt yang paling jelas dan tidak saling bertentangan. Utamakan satu aksi utama, dialog yang terukur, identitas karakter yang terkunci, dan sambungan klip yang direncanakan.


## 5F. Gaya Visual Real-Life Kolonial Hindia Belanda

**Status:** Gaya visual yang diminta pengguna; dapat diterapkan pada adegan/karakter tertentu, bukan otomatis menjadi latar seluruh DRAMA DWS.

### Konsep
Gaya ini mengubah tampilan karakter game menjadi manusia nyata dalam suasana pedesaan Jawa pada masa kolonial Hindia Belanda. Hasil harus terasa seperti cuplikan film live-action sejarah: realistis, natural, sinematik, dan tidak seperti ilustrasi game.

### Aturan karakter
1. Gunakan gambar Ref Char karakter sebagai acuan utama identitas, pose dasar, dan kostum.
2. Jika pengguna meminta adaptasi wajah Jawa era kolonial, ubah wajah bergaya game menjadi wajah manusia Jawa yang realistis dan sesuai konteks periode tersebut. Jangan mengubahnya menjadi wajah karakter lain yang tidak berkaitan.
3. Pertahankan pakaian utama karakter sesuai Ref Char, kecuali pengguna secara eksplisit meminta perubahan. Untuk Lucas, baju kuning tanpa lengan, sabuk, celana, sarung tangan, dan perlengkapan yang terlihat pada referensi tetap dipertahankan.
4. Jangan otomatis menambahkan atribut kolonial seperti topi, seragam Belanda, senjata, atau aksesori baru jika tidak diminta.
5. Nuansa zaman kolonial dibangun terutama melalui wajah/penampilan manusia, lingkungan pedesaan Jawa, pepohonan, material bangunan, peralatan, kendaraan, dan detail latar yang sesuai periode—bukan dengan mengganti kostum karakter yang sudah dikunci.
6. Perlakukan ini sebagai gaya visual fiksi yang terinspirasi suasana pedesaan Jawa era kolonial, bukan klaim rekonstruksi sejarah yang sepenuhnya akurat.

### Aturan kamera dan realisme
- Gunakan live-action photorealism, bukan gaya 3D game, anime, kartun, atau render karakter game.
- Wide atau medium-wide shot dapat dipilih untuk memperlihatkan karakter dan lingkungan sekaligus; jangan selalu memakai close-up.
- Gerak tubuh, berat badan, interaksi dengan benda, pencahayaan, bayangan, dan lingkungan harus tampak fisik dan natural.
- Kamera boleh handheld halus atau tripod sinematik sesuai adegan; hindari gerakan kamera game, HUD, health bar, level, menu, atau UI.
- Dialog, bila ada, memakai bahasa dan delivery sesuai karakter serta konteks cerita.

### Keselamatan aksi berisiko
Untuk adegan memanjat pohon atau menggunakan gergaji mesin, gambarkan sebagai aksi film yang dikendalikan dan dilakukan secara profesional. Gunakan perlengkapan keselamatan yang masuk akal, termasuk sistem pengaman kerja di ketinggian. Jangan memberi instruksi teknis langkah demi langkah tentang pengoperasian gergaji mesin atau cara melakukan pekerjaan berbahaya di pohon. Hindari framing yang mendorong peniruan aksi tanpa pelatihan.

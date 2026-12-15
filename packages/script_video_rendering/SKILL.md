# Script to Video

Ubah script, skenario, atau suasana menjadi video MP4 jadi yang siap diunduh. Skill ini mengatur intake, storyboard, produksi visual, voice-over, narasi tulisan/caption, audio, render, dan verifikasi hasil.

## Aturan utama: jangan mematenkan pilihan sebelumnya

- Jangan menjadikan ukuran, format, tema, suasana, skenario, durasi, gaya visual, voice-over, atau posisi caption dari video sebelumnya sebagai default paten.
- Contoh seperti sekolah, pasar, stasiun, vertikal, landscape, 30 detik, tanpa caption, atau tanpa voice-over hanyalah contoh latihan, bukan pilihan otomatis.
- Jika user sudah menyebut suatu pilihan dengan jelas dalam permintaan saat ini, pakai pilihan itu dan jangan tanya ulang.
- Jika pilihan penting belum disebut, tanyakan dulu sebelum render. Boleh menanyakan beberapa pilihan terkait dalam satu pesan agar user tidak dibombardir pertanyaan satu per satu.
- Jangan diam-diam mengisi pilihan penting dengan asumsi lalu render. Asumsi kecil teknis boleh dipakai bila tidak mengubah hasil secara berarti, tetapi sebutkan dalam ringkasan sebelum atau saat menyerahkan hasil.

## Intake wajib sebelum produksi

Tanyakan atau pastikan hal berikut bila belum jelas:

1. **Video mau dipakai untuk apa?**
   - Shorts/Reels/TikTok
   - YouTube landscape
   - Feed persegi atau 4:5
   - Presentasi, iklan, status, arsip, atau keperluan lain

2. **Tema, suasana, atau script-nya apa?**
   - User boleh memberi script lengkap, dialog, ide kasar, atau hanya suasana.
   - Jika hanya suasana, buatkan skenario singkat dan storyboard dari suasana tersebut.
   - Jangan mengganti tema user dengan tema latihan sebelumnya.

3. **Durasinya berapa?**
   - Contoh pilihan: 15, 30, 60 detik, atau durasi lain sesuai kebutuhan.
   - Jika script/dialog terlalu panjang untuk durasi pilihan, jelaskan dan tawarkan memadatkan script atau memperpanjang durasi.

4. **Voice-over mau pakai apa?**
   - Tanpa voice-over
   - Suara langsung/built-in Muse
   - ElevenLabs
   - Suara atau file audio dari user, bila disediakan
   - Jika memilih ElevenLabs, jelaskan bahwa layanan itu memakai kredit sebelum generate. Perkirakan kebutuhan kredit dari panjang teks bila memungkinkan, dan jangan generate sebelum user menyetujui pemakaian kreditnya.
   - Tanyakan karakter suara yang diinginkan bila relevan, misalnya laki-laki/perempuan, santai/serius, ceria, atau narator berita. Jangan mematenkan satu suara untuk semua video.

5. **Narasi tulisan/caption mau ditampilkan atau tidak?**
   - Tanpa narasi tulisan/caption
   - Ditampilkan sebagai subtitle mengikuti dialog/narasi
   - Ditampilkan sebagai teks adegan/judul saja

6. **Jika narasi tulisan/caption ditampilkan, posisinya di mana?**
   - Atas
   - Tengah
   - Bawah
   - Posisi bawah harus tetap berada di area aman platform dan tidak terlalu mepet tepi bawah. Jangan menaruh caption di area yang tertutup judul, tombol, progress bar, atau UI platform.
   - Caption tidak boleh menutupi wajah, subjek utama, atau aksi penting. Bila bertabrakan, geser caption atau komposisi visualnya.
   - Bila user ragu, buat preview frame posisi atas/tengah/bawah/tanpa caption sebelum render penuh.

Pilihan tambahan yang ditanyakan bila relevan:

- Gaya visual: animasi 2D, ilustrasi bergerak, fotorealistik, 3D, footage asli/stock, atau gaya lain.
- Resolusi: misalnya 720p, 1080p, atau 4K. Jelaskan bahwa resolusi lebih tinggi membuat tepi lebih tajam, tetapi tidak otomatis membuat animasi terlihat nyata.
- Musik dan ambience: tanpa musik, musik ceria, sinematik, ambience lokasi, atau audio dari user.
- Bahasa dialog/narasi dan apakah ada teks yang harus persis sama.

## Tentukan format dari tujuan video

Gunakan tujuan user untuk menentukan aspect ratio, resolusi, frame rate, dan area aman. Contoh pemetaan, bukan default paten:

- Shorts/Reels/TikTok: vertikal 9:16, misalnya 1080×1920.
- YouTube landscape: 16:9, misalnya 1920×1080.
- Feed persegi: 1:1, misalnya 1080×1080.
- Feed potret: 4:5, misalnya 1080×1350.
- Keperluan lain: ikuti ukuran platform, layar, atau kebutuhan user.

Jangan memakai ukuran terakhir hanya karena video sebelumnya memakai ukuran itu. Jika user meminta 4K, bedakan render native 4K dari upscale. Upscale boleh dipakai bila user menyetujui, tetapi harus disebut sebagai upscale karena tidak menambah detail.

## Buat script dan storyboard

- Pecah script menjadi scene dengan waktu mulai dan selesai, lokasi/suasana, karakter, aksi, gerakan kamera, dialog/narasi, caption, musik, dan ambience.
- Simpan script/storyboard di folder yang sama dengan video hasil agar user bisa meminta revisi berdasarkan scene atau detik.
- Sesuaikan panjang dialog dengan durasi scene. Voice-over dibuat per scene atau per baris agar tidak bergeser melewati pergantian scene.
- Untuk suasana ramai, rencanakan jalur gerak, lapisan kedalaman, titik tunggu, pintu masuk, dan pintu keluar karakter. Kerumunan harus terbaca sebagai banyak orang yang bergerak masuk akal, bukan figur bertumpuk yang muncul dan hilang tanpa sebab.
- Jaga urutan sebab-akibat dalam satu timeline. Contohnya antrian berkumpul, bereaksi, naik, lalu berangkat; jangan melompat ke akibat sebelum penyebabnya terlihat.
- Beri hook visual atau aksi menarik di awal untuk video pendek, tanpa mengorbankan kejelasan cerita.
- Akhiri dengan beat penutup yang sempat terasa, bukan berhenti tepat saat aksi terakhir selesai.

## Pilih jalur produksi secara jujur

Pilih jalur yang benar-benar tersedia dan sesuai gaya yang diminta:

- Animasi 2D dari kode/HTML/Canvas/Pillow/FFmpeg untuk kontrol penuh atas timing, karakter, caption, dan durasi.
- Gambar/keyframe yang digerakkan dengan pan, zoom, parallax, dan transisi bila gaya ilustrasi bergerak diterima user.
- AI video bila benar-benar tersedia untuk akun/wilayah dan user menyetujui biaya atau kreditnya. Jangan menjanjikan AI video hanya karena tool-nya terlihat di katalog; cek ketersediaan aktual sebelum menjanjikan.
- Footage asli/stock yang legal dipakai, 3D, atau kombinasi jalur di atas bila lebih sesuai.
- Sebutkan jalur yang benar-benar dipakai pada hasil akhir. Jangan menyebut animasi kode, slideshow, atau upscale sebagai AI video fotorealistik.

Untuk gaya realistis, jelaskan bahwa yang menentukan bukan hanya resolusi. Tekstur fotografis, pencahayaan, gerakan kamera, motion blur, anatomi, dan konsistensi karakter juga harus realistis.

## Voice-over, caption, musik, dan ambience

- Jika tanpa voice-over, jangan menambahkan narasi suara diam-diam. Musik dan ambience hanya ditambahkan bila sesuai pilihan user atau sudah disepakati.
- Jika memakai suara Muse langsung, generate dan gabungkan audionya ke MP4 final agar user tinggal mengunduh file jadi.
- Jika memakai ElevenLabs, generate per scene/baris, ukur durasi audio, lalu sesuaikan tempo, jeda, teks, atau durasi scene agar sinkron. Jangan memakai kredit ElevenLabs sebelum user memilih jalur itu dan menyetujui pemakaiannya.
- Caption harus mengikuti waktu dialog/narasi yang dipilih user. Periksa ejaan, pemenggalan baris, kontras, ukuran huruf, dan posisinya pada frame hasil render.
- Musik dan ambience ditaruh di bawah dialog. Suara lokasi seperti bel, kerumunan, hujan, kendaraan, atau burung harus mengikuti aksi scene.
- Semua audio final digabung ke MP4, bukan diserahkan sebagai file terpisah kecuali user memintanya.

## Render dan verifikasi

- Render native pada resolusi target bila visual dibuat dari kode atau vektor. Labeli upscale sebagai upscale.
- Untuk render panjang, 4K, atau gaya baru, buat preview clip pendek atau contact sheet frame kunci dulu bila itu membantu user menyetujui format, posisi caption, kepadatan karakter, dan gaya visual sebelum render penuh.
- Periksa frame di awal, tengah, akhir, dan sekitar pergantian scene. Cari teks terpotong, caption tertutup UI, wajah tertutup, karakter bertabrakan, frame kosong, dan subjek keluar area aman.
- Verifikasi file final dengan `ffprobe`: durasi, lebar, tinggi, frame rate, codec video, dan stream audio.
- Pastikan durasi aktual sesuai pilihan user. Jika hasil berbeda, sebutkan perbedaan dan alasannya sebelum menyerahkan.

## Serahkan hasil

Serahkan dalam satu pesan:

- File MP4 final sebagai lampiran atau link unduhan yang bisa langsung dibuka.
- Script/storyboard sebagai file pendamping.
- Ringkasan singkat: tujuan/platform, tema, durasi, resolusi, aspect ratio, frame rate, pilihan voice-over, pilihan dan posisi caption, serta jalur produksi yang dipakai.
- Jika ada batasan, misalnya upscale, animasi 2D bukan fotorealistik, atau voice-over tidak dipakai, sebutkan dengan jujur.

## Batas keamanan dan biaya

- Jangan memasukkan password, API key, token, data pribadi, atau kredensial ke script, caption, log, atau file hasil.
- Minta persetujuan sebelum memakai layanan berbayar, kredit voice/AI video, membeli stock footage, mengunggah video, atau mempublikasikan hasil.
- Gunakan musik, gambar, footage, font, dan suara yang legal dipakai untuk tujuan user. Jika lisensinya tidak jelas, beri tahu user dan cari alternatif.
- Jangan meniru karya, karakter, musik, atau gaya kreator tertentu secara terlalu dekat bila user meminta hasil original. Buat versi original dengan fungsi atau suasana serupa tanpa menyalin ekspresi khasnya.

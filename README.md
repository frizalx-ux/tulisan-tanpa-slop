# Tulisan Tanpa Slop

Metode menulis dan mengedit supaya tulisanmu terdengar seperti ditulis satu orang yang tahu masalahnya, bukan seperti hasil cetakan AI.

> English summary: a writing and editing skill for AI agents, built for Bahasa Indonesia first and usable for English. It fixes the brief before drafting, opens with a concrete scenario, demands named sources and real numbers, and then runs an edit pass that removes AI writing patterns without changing what the text claims. It is not a tool for passing AI detectors. It is a method for writing that is actually good.

## Masalahnya apa

Tulisan AI biasanya ketahuan bukan karena satu kata, tapi karena polanya: pembuka definisi, triad rapi tiga tiga, frasa seperti "di era digital" dan "penting untuk dicatat", kesimpulan kabur, contoh perusahaan khayalan, dan tidak ada satu pun angka atau nama yang bisa dicek.

Skill edit saja tidak cukup. Kalau briefnya kosong, hasil editnya bersih tapi tetap hampa. Karena itu metode ini bekerja di dua tahap:

1. **Sebelum menulis.** Brief tujuh kolom: angle, sudut pandang, masalah audiens, pertanyaan utama, sumber bernama, contoh konkret, dan daftar larangan untuk tulisan itu.
2. **Sesudah draft ada.** Edit pass yang membuang pola tulisan AI sambil melindungi isi: kutipan, angka, nama, tanggal, dan kesimpulan penulis tidak berubah diam diam.

## Yang membedakan

- **Bahasa Indonesia duluan.** Daftar frasa AI Bahasa dan pola strukturalnya disusun dari pengujian nyata, bukan terjemahan daftar Inggris.
- **Scenario first.** Pembuka adalah situasi, kegagalan, angka, atau opini. Bukan definisi.
- **Fakta wajib sumber bernama.** Editor tidak boleh menambah fakta dari ingatan. Fakta baru masuk hanya dengan sumber yang bisa dibuka pembaca, atau tidak masuk sama sekali.
- **Detail konkret atau potong.** Setiap klaim menjawab: angka berapa, sistem apa, kapan. Kalau tidak ada angka nyata, klaimnya dibuang, bukan dikarang.
- **Satu kalimat yang bisa diperdebatkan.** Tulisan yang tidak mengambil posisi tidak akan diingat dan tidak akan dikutip.

## Bukan alat lolos detektor

Jujur saja: metode ini tidak menjanjikan tulisanmu lolos detektor AI, dan memang bukan itu tujuannya. Detektor bisa salah dua arah. Tujuan metode ini adalah tulisan yang berguna, spesifik, dan enak dibaca manusia. Kalau tulisanmu bagus karena isinya nyata, urusan detektor jadi tidak penting.

## Cara pasang

Skill ini berbentuk folder berisi `SKILL.md` dan referensi Markdown. Tidak ada kode yang dijalankan dan tidak ada dependensi. Pilih satu dari tiga cara berikut.

### Cara 1, satu perintah teks, paling mudah

Kalau komputermu sudah punya Node.js dan agent yang mendukung skill, jalankan satu perintah ini di terminal:

```bash
npx skills add frizalx-ux/tulisan-tanpa-slop
```

Perintah itu mengambil skill ini dari GitHub dan memasangnya ke agent kamu. Ikuti pilihan yang muncul di layar sampai selesai. Setelah itu agent bisa memakai skill tulisan-tanpa-slop.

### Cara 2, tanpa terminal, minta agent kamu yang memasang

Kalau kamu tidak mau membuka terminal, cukup tulis kalimat ini ke agent kamu, misalnya Muse, Codex, atau agent sejenis yang bisa memasang skill dari GitHub:

> Tolong install skill frizalx-ux/tulisan-tanpa-slop dari GitHub.

Agent akan mengambil dan memasang skill ini untukmu. Setelah agent bilang selesai, lanjut ke bagian Cara pakai di bawah.

### Cara 3, manual, sebagai cadangan

Kalau dua cara di atas tidak bisa dipakai, salin folder repo ini ke folder skills agent kamu, misalnya:

```bash
git clone https://github.com/frizalx-ux/tulisan-tanpa-slop.git
cp -r tulisan-tanpa-slop ~/.claude/skills/
```

Sesuaikan folder tujuan dengan agent yang kamu pakai. Untuk agent tanpa dukungan skill, tempel isi `SKILL.md` ke instruksi sistem atau prompt awal, dan sertakan file referensi saat mengedit teks panjang.

## Cara pakai

Minta agent kamu memakai skill ini sebelum menulis, bukan sesudah:

- "Pakai tulisan-tanpa-slop. Buat brief dulu untuk artikel soal cache, baru draft."
- "Edit caption ini dengan tulisan-tanpa-slop. Jaga angka dan kutipannya persis."
- "Ini contoh tulisanku. Samakan suara editnya dengan contoh ini."

Agent akan mengisi brief, menulis dari skenario konkret, lalu menjalankan edit pass dan checklist sebelum menyerahkan hasil.

## Isi repo

- `SKILL.md`: aturan utama yang dibaca agent.
- `references/pola-tulisan.md`: brief, pembuka, struktur, dan edit pass lengkap.
- `references/frasa-ai-bahasa.md`: daftar frasa dan pola khas Bahasa yang dipotong di tempat.
- `examples/sebelum-sesudah.md`: contoh edit nyata dalam Bahasa dan Inggris, dengan penjelasan apa yang dibuang dan kenapa.

## Aturan rumah yang bisa dimatikan

Metode ini melarang em dash dan en dash di tulisan terbit, diganti kata, koma, titik dua, atau titik. Rentang angka ditulis dengan kata, misalnya "5 sampai 7". Ini aturan rumah kami, bukan hukum alam. Kalau gaya publikasimu memakai dash, matikan aturan ini di `SKILL.md` dan sisanya tetap bekerja.

## Kredit sumber

Pola edit di repo ini disusun dari metode kami sendiri, diperkuat setelah menguji [blader/humanizer](https://github.com/blader/humanizer) yang berlisensi MIT. Humanizer sendiri dibangun di atas panduan Wikipedia [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) yang dirawat WikiProject AI Cleanup. Teks di repo ini ditulis ulang dengan kata sendiri. Dua aturan upstream sengaja tidak kami ambil: dash yang masih diizinkan bersyarat, dan izin editor menambah fakta dari ingatan.

## Lisensi

MIT. Pakai, ubah, dan sebarkan, dengan mencantumkan kredit lisensi.

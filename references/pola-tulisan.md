# Pola tulisan tanpa slop

Metode lengkapnya. `SKILL.md` adalah versi ringkas yang dibaca agent setiap run. File ini adalah rujukan saat menulis teks panjang atau saat ragu apakah sebuah kalimat harus dipotong.

Ide intinya satu kalimat: slop biasanya masalah brief, bukan masalah menulis. Tentukan angle, opini, masalah audiens, pertanyaan, sumber, contoh, dan larangan sebelum draft. Tulisan yang spesifik, berpendapat, bertanggal, dan bernama penulis akan dibaca dan dikutip. Survei generik tidak dapat keduanya.

## Lima penanda slop

1. **Kepadatan frasa AI.** Frasa stok menandai tulisan mesin ke pembaca dan mesin pencari. Potong tiap frasa atau ganti dengan angka, contoh bernama, atau opini. Kalau paragrafnya tidak selamat dari pemotongan, hapus paragrafnya.
2. **Tidak ada bukti pengalaman.** Tulisan yang baik punya penulis bernama, tanggal terlihat, dan minimal satu paragraf orang pertama dari kerja nyata: "saya menjalankan ini", "ini rusak di server saya", "kami menguji". Bukan "saya percaya" yang mengambang, bukan cerita perang karangan.
3. **Spesifisitas rendah.** Setiap klaim menjawab: angka berapa, sistem apa, kapan. Targetkan sekitar 8 angka konkret per 1000 kata kalau topiknya memang mendukung: versi, hitungan, waktu, biaya, tanggal. Kalau angka nyatanya tidak ada, potong klaimnya.
4. **Contoh generik.** Tidak ada "bayangkan sebuah perusahaan". Pakai sistem bernama atau situasi yang cukup spesifik untuk jadi satu kejadian nyata: pemilik kost di Depok yang mengecek pengingat sewa di WhatsApp mengalahkan "usaha kecil".
5. **Tidak ada sudut pandang.** Setiap tulisan punya satu kalimat yang bisa diperdebatkan pembaca. "Tergantung" dilarang sebagai kesimpulan. Ambil sisi yang didukung bukti dan sebut apa yang akan mengubah keputusan itu.

## Frasa dan struktur terlarang

Frasa Inggris, potong di tempat: in today's fast-paced world, in today's digital landscape, leverage sebagai kata kerja, synergy, harness the power of, delve into, cutting-edge, world-class, best-in-class, unlock the potential, game-changer, revolutionize, seamless, robust tanpa angka, significantly improves, many companies, studies show tanpa nama, it is important to note, in conclusion, ultimately it depends, actually sebagai pengisi, deep dive sebagai kata benda, landscape untuk pasar, ecosystem untuk kumpulan produk, journey untuk memakai software.

Frasa Bahasa ada di `frasa-ai-bahasa.md`.

Struktur terlarang: membuka dengan definisi, definisi lalu penjelasan lalu contoh lalu kesimpulan, triad paralel yang rapi, judul simetris terstruktur, tiga opsi seimbang tanpa rekomendasi, bagian "apa itu X" untuk audiens yang sudah tahu, mengambang tiga kalimat sebelum poin, dan karakter em dash serta en dash di mana pun sesuai aturan rumah di `SKILL.md`.

## Brief tujuh kolom, wajib sebelum draft

Isi sebelum menulis artikel, script, post, atau landing copy.

1. **Angle.** Hook yang membedakan, bukan topiknya. Tes: apakah kalimat ini menimbulkan sedikit ketidaksetujuan saat dibaca keras?
2. **Sudut pandang.** Satu kalimat beropini dan terbatas. Bentuk contoh: "X adalah pilihan bawaan yang salah untuk tim di bawah Y, karena Z."
3. **Masalah audiens.** Rasa sakit spesifik pembaca dengan kata kata mereka, plus biayanya kalau diketahui.
4. **Pertanyaan utama.** 5 sampai 7 pertanyaan yang harus dijawab tulisan. Ini kerangkanya.
5. **Sumber yang dikutip.** Laporan, dokumen, changelog, atau sistem bernama dengan tanggal. Kalau lima sumber nyata tidak bisa disebut, riset dulu, menulis kemudian.
6. **Contoh yang dimasukkan.** Jangkar konkret, sistem bernama, kejadian nyata, kalimat yang benar benar diucapkan seseorang. Tidak ada perusahaan generik.
7. **Anti prompt.** Frasa dan struktur terlarang untuk tulisan ini, dari daftar di atas plus yang spesifik topik.

## Pembuka scenario first

Pembaca umum bingung kalau tulisan langsung masuk ke pokok teknis. Buka dengan situasi sehari hari dalam bahasa sederhana, baru masalahnya, baru istilah teknisnya setelah ada bukti terlihat.

Urutan yang bekerja untuk konten penjelasan:

1. Situasi yang dikenali pembaca.
2. Angka mengejutkan atau taruhan uang dan waktu, di awal.
3. Bukti terlihat atau demo aman.
4. Langkah persis yang bisa dilakukan pembaca.
5. Istilah teknis disebut setelah bukti, dijelaskan dengan bahasa sederhana.
6. Ajakan simpan atau kirim yang menyebut persis hal yang layak disimpan.

## Kesiapan sitasi untuk artikel

- Byline penulis bernama plus bio satu dua kalimat, tautan profil, tanggal terbit terlihat, tanggal pembaruan saat direfresh.
- Blok jawaban cepat di dekat atas: 3 sampai 5 jawaban pendek yang bisa dikutip, dengan angka kuncinya.
- Satu pertanyaan sempit dijawab dalam mengalahkan survei lebar.
- Kepadatan angka nyata dengan satuan dan tanggal, sekitar 8 per 1000 kata kalau jujur.
- Versi dan tanggal terkini disebut di badan tulisan.
- Hierarki judul jelas, tabel untuk perbandingan, daftar untuk klaim yang bisa dihitung.
- Satu paragraf bukti orang pertama dari sistem yang benar benar dijalankan penulis.

## Edit pass

Bagian ini hanya mengurus edit setelah draft ada. Brief, pembuka skenario, detail konkret, dan kesiapan sitasi di atas tetap berlaku.

Kredit sumber: pola edit di bagian ini disusun dengan kata sendiri setelah menguji blader/humanizer (lisensi MIT, github.com/blader/humanizer), yang dibangun di atas panduan Wikipedia "Signs of AI writing" dari WikiProject AI Cleanup. Dua aturan upstream sengaja ditolak. Pertama, dash bersyarat: aturan rumah kami melarang em dash dan en dash total di tulisan terbit, tanpa pengecualian jeda sengaja dan tanpa pengecualian rentang angka. Kedua, menambah fakta dari ingatan editor: dilarang. Fakta yang tidak ada di draft masuk hanya dengan sumber bernama, atau tidak masuk.

### Lindungi isi saat mengedit

Edit gaya tidak boleh diam diam mengubah klaim tulisan. Kutipan langsung disalin persis. Nama, tanggal, angka, peringkat, batas, dan atribusi dijaga seperti tertulis, kecuali sumber bernama membuktikan salah. Beda sebab dan korelasi dijaga. Kesimpulan penulis tidak dilemahkan jadi lebih aman, klaim mengambang tidak dikuatkan jadi fakta. Angka yang terlihat salah ditandai untuk fact check, bukan dibulatkan atau diganti diam diam.

Saat mengedit file, baca utuh dulu dan sentuh hanya prosa. Blok kode, perintah, path file, metadata, nilai data, dan target link tetap persis, kecuali tugasnya memang mengubah itu.

### Tiru suara dari contoh tulisan

Kalau penulis memberi contoh tulisannya sendiri, contoh itu mengalahkan aturan pola umum. Ambil ritme kalimat, pilihan kata, kebiasaan kapitalisasi, dan tanda bacanya, lalu edit menuju suara itu, bukan menuju gaya bersih yang netral. Satu pengecualian tidak ikut lentur: larangan dash tetap berlaku walau contohnya mengandung dash, kecuali penulis mematikan aturan rumah itu.

### Sinyal lemah hanya bermasalah kalau berkelompok

Beberapa tanda lemah kalau berdiri sendiri: satu kata AI stok, satu kalimat pasif, kualifikasi bertumpuk di satu tempat, satu hedge sendirian. Jangan menulis ulang kalimat yang bekerja hanya karena satu sinyal lemah. Edit saat sinyal lemah berkelompok di paragraf yang sama, atau saat kalimatnya juga punya masalah nyata seperti poin terkubur atau sumber tidak bernama.

### Pola panggung, potong panggungnya simpan poinnya

Potong kalimat yang mempertunjukkan kepentingan alih alih menyatakannya:

- Panggung kontras: "bukan sekadar X, melainkan Y" dan bentuk Inggrisnya "not just X, it is Y". Nyatakan Y langsung, dengan angka atau contohnya.
- Pemanasan sebelum poin: "here is the thing", "the truth is", basa basi yang menunda klaim nyata pertama. Mulai dari klaim atau skenarionya.
- Penutup satu baris dramatis dan tumpukan fragmen: tiga fragmen vonis pendek berturut turut, atau baris akhir yang mengumumkan kemenangan sesungguhnya. Akhiri di fakta berguna terakhir atau keputusannya.
- Kalimat terdengar dalam: kalimat yang terdengar mendalam tapi tetap cocok ditempel ke topik apa pun. Ganti dengan mekanisme spesifiknya atau potong.
- Berdebat dengan orang yang tidak ada: membantah posisi yang tidak dipegang orang bernama mana pun. Sebut siapa yang memegangnya, atau buang bantahannya dan nyatakan posisi kita.

### Sisa chatbot dan sisa draft

Buang residu asisten sebelum terbit: salam pembuka, tawaran menggali lebih dalam, disclaimer batas pengetahuan, signposting yang menceritakan dokumennya sendiri seperti "di post ini kita akan membahas", kalimat pertama yang mengulang judul, dan penutup yang merangkum ulang yang baru dibaca pembaca. Tulisan terbit bicara ke pembaca, bukan tentang dirinya sendiri.

### Jangan mengajari pembaca yang sudah mereka tahu

Potong latar yang sudah diberikan audiens atau jelas mereka punya. Post untuk pembaca umum tidak menjelaskan ulang apa itu WhatsApp. Artikel untuk praktisi tidak mendefinisikan cache sebelum insidennya. Kalau istilah memang perlu dijelaskan untuk audiens sebenarnya, jelaskan sekali, dengan kata sederhana, setelah situasi konkretnya.

### Tulisan yang sudah bekerja boleh tidak diubah

Teks informal yang sudah terdengar seperti satu orang bicara tidak butuh edit pass. Sentuh hanya kalau dua masalah tidak terkait muncul, atau ada residu chatbot. Mengedit caption alami jadi prosa netral adalah slop jenis lain.

## Checklist sebelum terbit

- [ ] Brief terisi: angle, kalimat sudut pandang, masalah audiens, 5 sampai 7 pertanyaan, sumber bernama, contoh konkret, anti prompt.
- [ ] Pembuka adalah skenario, kegagalan, angka, atau opini. Bukan definisi.
- [ ] Satu kalimat yang bisa diperdebatkan ada dan mudah ditemukan.
- [ ] Cek frasa terlarang bersih, cek dash bersih sesuai aturan rumah.
- [ ] Setiap klaim punya angka, nama, atau tanggal, atau sudah dipotong.
- [ ] Contoh adalah sistem nyata atau situasi spesifik. Tidak ada perusahaan generik.
- [ ] Sumber disebut namanya di teks, bukan "studi menunjukkan".
- [ ] Tidak ada angka, pelanggan, pendapatan, atau anekdot karangan.
- [ ] Judul asimetris dan sentence case, tidak ada triad paralel.
- [ ] Tes baca keras: terdengar seperti satu orang bicara ke orang lain.

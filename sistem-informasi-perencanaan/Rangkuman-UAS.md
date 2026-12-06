# SIP buat UAS, versi santai

> Tuton lo 96. Jadi UAS cukup dapet **sekitar 60–73** buat A (tergantung batasnya). Biar aman, usahain **benar 3 dari 4 soal**.
> Yang ada tanda ⭐ itu bukan dari tugas lo, tapi materi umum yang sering muncul.

---

## Kalo waktu mepet, hafalin 7 ini aja

1. **LQ**. Rumusnya, terus artinya kalau di atas 1, di bawah 1, atau pas 1
2. **Koordinat geografis vs UTM**
3. **Vektor vs raster**
4. **Indeks Moran**
5. **DEM, slope, aspect**
6. **TOR** dan kenapa data awal itu penting
7. **Struktur ruang vs pola ruang**

---

## 1. SIP itu apaan

Intinya **ngumpulin data, ngolah, terus nyajiin** biar bisa dipake buat ngerencanain wilayah atau kota.

**Data awal itu segalanya.** Sebelum ngerencanain apa pun, lo harus tau dulu kondisi lapangannya, misalnya
- lahannya di mana, seberapa luas, dan tanahnya kuat nggak buat fondasi
- lingkungan sekitarnya kayak apa
- penduduk, ekonomi, sama harga tanahnya
- jalan, air, dan listrik udah ada atau belum

Kalau data awalnya ngaco, rencananya ikut ngaco. Itu jawaban buat soal model *"kenapa kondisi awal penting"*.

**Cara dapet data**
- **Primer** = lo ambil sendiri (observasi, wawancara, kuesioner)
- **Sekunder** = ngambil dari instansi kayak BPS atau BIG
- **Data spasial** = ada lokasinya di peta
- **Data atribut** = keterangannya, misalnya nama desa atau jumlah penduduk

### TOR (Kerangka Acuan Kerja)
Dokumen rencana kegiatan yang jawab **apa, kenapa, siapa, kapan, di mana, gimana, sama berapa duitnya**.
Isinya latar belakang, tujuan, ruang lingkup, input, output, jadwal, dan biaya.

Contohnya Padukuhan Kowen II. Data desanya udah basi dan profil desanya nggak ada. Mereka turun lapangan, wawancara warga, datanya dirapihin, terus jadi **Buku Profil Padukuhan** yang isinya potensi, masalah, dan rekomendasi.

---

## 2. GIS

**5 komponen GIS** = hardware, software, data, orang, sama metode.

**Alur kerja GIS** ⭐ = data masuk, disimpen, dianalisis, terus jadi output.

### Vektor vs raster
| | Vektor | Raster |
|---|---|---|
| Bentuknya | titik, garis, poligon | kotak-kotak piksel |
| Contoh | batas desa (.shp), jalan, sungai | DEM, citra satelit |
| Cocok buat | batas yang jelas | data yang nyambung terus kayak ketinggian atau suhu |
| Minusnya | jelek buat data yang nyambung terus | file gede, detailnya tergantung resolusi |

- **Titik** = sekolah, sumur. **Garis** = jalan, sungai. **Poligon** = desa, danau.
- **.shp** itu vektor, biasanya datang barengan file .dbf (tabel atribut) sama .prj (info proyeksi).
- **.tif** itu raster.
- **Resolusi** = satu kotak piksel itu seberapa gede di dunia nyata. Makin kecil kotaknya, makin detail.

### DEM
- Raster yang tiap kotaknya nyimpen **angka ketinggian**.
- Di Indonesia namanya **DEMNAS** dari **BIG**.
- Yang bisa diturunin dari DEM
  - **Slope** = **seberapa curam** lerengnya
  - **Aspect** = lerengnya **menghadap ke arah mana** (0–360°, mulai dari utara)
  - **Kontur** = garis yang nyambungin titik-titik yang tingginya sama
- Slope kepake buat nentuin lahan aman atau nggak. Lereng curam itu rawan longsor, jadi nggak cocok buat perumahan.

### Tools GIS yang sering ditanya
- **Clip** = motong layer ngikutin batas wilayah (kayak cetakan kue)
- **Overlay** = numpuk beberapa layer
- **Buffer** = bikin zona jarak di sekitar objek, misalnya 50 m dari sungai
- **Dissolve** = gabungin poligon yang atributnya sama
- **Georeferensi** = ngasih koordinat ke peta hasil scan
- **Digitasi** = ngejiplak peta kertas jadi data vektor
- **Reproject** = ganti sistem koordinat

**Isi peta yang wajib ada** = judul, legenda, skala, panah utara, grid koordinat, inset, dan sumber data.

---

## 3. Koordinat (pasti keluar)

### Geografis (lintang-bujur)
- Satuannya **derajat**, bukan meter.
- **Lintang** dihitung dari khatulistiwa, 0–90° ke utara atau selatan.
- **Bujur** dihitung dari Greenwich, 0–180° ke timur atau barat.
- Datumnya **WGS 84**, sama kayak yang dipake GPS di HP lo.

### Kenapa nggak bisa langsung ngukur luas atau jarak?
1. Satuannya **derajat**. Luas sama jarak butuhnya **meter**.
2. **Bumi itu bulet**, padahal rumus luas biasa cuma berlaku buat bidang datar.
3. Jarak 1° bujur makin kecil kalau makin deket ke kutub, jadi panjangnya nggak tetap.

Solusinya, **ubah dulu ke UTM**.

### UTM
- Satuannya **meter**, jadi bisa langsung buat ngitung luas dan jarak.
- Bumi dipotong jadi **60 zona**, tiap zona **lebarnya 6°**.
- Indonesia masuk **zona 46–54**. Huruf **S** = selatan khatulistiwa, **N** = utara.
- Contoh, Bumiayu masuk **49S**.

### Proyeksi ⭐
Proyeksi itu cara bikin bumi yang bulet jadi kertas datar, dan pasti ada yang melenceng.
- Bidangnya ada **silinder** (contohnya UTM), **kerucut**, sama **datar**.
- Tiap proyeksi milih apa yang mau dijaga
  - **Konform** jaga **bentuk**
  - **Ekuivalen** jaga **luas**
  - **Ekuidistan** jaga **jarak**

### Skala ⭐
- 1:25.000 = 1 cm di peta itu 250 m aslinya.
- **Skala besar** = angka penyebutnya kecil = **lebih detail**. Jebakan klasik!

---

## 4. Analisis spasial

### Indeks Moran
Gampangnya, **"wilayah yang deketan nilainya mirip-mirip nggak?"**
- **Positif** = **ngumpul**. Yang tinggi deket yang tinggi, yang rendah deket yang rendah.
- **Negatif** = **selang-seling**. Yang tinggi tetanggaan sama yang rendah.
- **Mendekati 0** = **acak**, nggak ada pola.

Pembagian klasternya (LISA)
- **High-High** = wilayah tinggi dikelilingi wilayah tinggi. Contohnya Medan sama Deli Serdang.
- **Low-Low** = wilayah rendah dikelilingi wilayah rendah.
- **High-Low / Low-High** = wilayah yang **beda sendiri** dari tetangganya (outlier).

Tetangga itu ditentuin dari batas wilayahnya ⭐
- **Rook** = dianggap tetangga kalau nempel di sisi
- **Queen** = sisi atau pojok nempel, dua-duanya dihitung tetangga

### PDRB
PDRB = total "penghasilan" satu daerah.
- **ADHK (harga konstan)** = harganya dikunci di tahun dasar, jadi dipake buat liat **pertumbuhan beneran**.
- **ADHB (harga berlaku)** = pake harga tahun itu, jadi dipake buat liat **sektor mana yang dominan**.

---

## 5. Ekonomi wilayah

### LQ (wajib bisa ngitung)

$$LQ = \frac{\text{porsi sektor di kabupaten}}{\text{porsi sektor yang sama di provinsi}} = \frac{X_{ij}/X_j}{Y_i/Y_j}$$

| LQ | Artinya |
|---|---|
| **> 1** | **unggulan/basis**. Produksinya lebih dari kebutuhan sendiri, jadi sisanya **bisa dijual ke luar daerah** |
| **= 1** | pas buat sendiri aja. Ada yang ngitung ini basis juga (BMP hlm 7.19) |
| **< 1** | **non-basis**. Masih kurang, jadi **harus beli dari luar** |

**Sektor unggulan utama = LQ paling tinggi.**

Contoh soal. Pertanian di kabupaten nyumbang 30% PDRB, di provinsi cuma 20%. Jadi LQ = 30/20 = **1,5**, berarti basis.

Kelemahan LQ ⭐
- nganggep pola konsumsi di semua daerah sama
- cuma foto satu waktu, nggak liat perubahan
- nggak ngejelasin *kenapa* sektornya bisa unggul

### Teori basis ⭐
Sektor basis itu yang jualan ke luar dan bawa duit masuk. Duit itu muter ke sektor lokal lainnya, istilahnya **efek pengganda (multiplier)**.

### Shift Share ⭐
Analisis ini mecah pertumbuhan daerah jadi 3 bagian
1. **Ikut arus**, karena wilayah acuannya juga lagi tumbuh
2. **Sektornya emang lagi naik daun** di mana-mana (proportional shift)
3. **Daerahnya emang jago di sektor itu** (differential shift). Kalau positif, berarti daerahnya punya daya saing.

Bedanya sama LQ, **LQ = foto** (diam), **Shift Share = video** (liat perubahan dari waktu ke waktu).

### Tipologi Klassen ⭐
Daerah dibandingin sama wilayah acuannya, liat dari pertumbuhannya sama kontribusi/pendapatannya.
| | Kontribusi tinggi | Kontribusi rendah |
|---|---|---|
| **Tumbuh cepat** | Maju & cepat | Berkembang cepat |
| **Tumbuh lambat** | Maju tapi ketahan | Tertinggal |

### Analisis lain ⭐
- **Skalogram** = ngurutin mana pusat yang paling penting, diliat dari fasilitas yang dipunya.
- **Model gravitasi** = dua kota makin rame interaksinya kalau penduduknya banyak, dan makin jarang kalau jaraknya jauh, $I = k\frac{P_1P_2}{d^2}$.
- **Proyeksi penduduk** = ngira-ngira jumlah penduduk ke depan. Caranya bisa aritmatik (nambah jumlah yang sama tiap tahun), geometrik (nambah persen yang sama), atau eksponensial.

---

## 6. Tata ruang

**RTRW** isinya dua
- **Struktur ruang** = **titik-titik pusat** sama **jaringan yang nyambungin** (jalan, listrik, air, internet). Anggep aja kayak tulang sama urat nadi kota.
- **Pola ruang** = **pembagian lahan**, mana yang **dilindungi** (hutan, sempadan sungai, RTH) dan mana yang **boleh dipake** (perumahan, industri, sawah, pertokoan).

**Level pusat pelayanan di kota**
- **PPK** = pusat kota. Contoh di Tangsel ada Serpong, Pondok Aren, dan Ciputat.
- **SPK** = pusat cadangan, contohnya Serpong Utara, Ciputat Timur, Setu, dan Pamulang.
- **PL** = pusat lingkungan, skala RW atau kelurahan.

**Level di tingkat nasional** ⭐ = PKN, lalu PKW, lalu PKL.

**Urutan dokumen rencana** ⭐
- **Tata ruang** = RTRWN, lalu RTRW Provinsi, lalu RTRW Kab/Kota, lalu RDTR (yang paling detail)
- **Pembangunan** = RPJPD (20 tahun), lalu RPJMD (5 tahun, isinya visi kepala daerah), lalu RKPD (tahunan)

Tangsel itu kota **multi-pusat**, bukan satu pusat doang. Visi 2025–2029-nya "Unggul, Inklusif, Inovatif, Kolaboratif Menuju Kota Lestari".

---

## 7. Jebakan yang suka bikin salah

- **LQ = 1 bukan berarti unggulan kuat**, cuma pas buat sendiri.
- Yang langsung bisa dipake ngukur luas itu **UTM, bukan geografis**.
- **Slope = curam**, **aspect = arah**. Jangan sampe ketuker.
- **Raster** buat data yang nyambung terus (ketinggian), **vektor** buat batas yang jelas.
- **Struktur ruang** ngomongin pusat dan jaringan, **pola ruang** ngomongin pembagian lahan.
- **ADHK** buat liat pertumbuhan, **ADHB** buat liat struktur ekonomi.
- **Moran positif = ngumpul**, bukan berarti daerahnya kaya.
- **Skala besar = lebih detail.**

---

## 8. Tes kilat (tutup jawabannya dulu)

1. LQ 0,45 artinya apa? → Non-basis, masih harus beli dari luar
2. Kenapa peta lintang-bujur nggak bisa langsung buat ngitung luas? → Satuannya derajat dan bumi bulet, jadi harus diubah ke UTM dulu
3. UTM ada berapa zona, lebarnya berapa? → 60 zona, tiap zona 6°
4. DEM itu vektor atau raster? Turunannya buat lereng apa aja? → Raster. Turunannya slope sama aspect
5. Moran negatif artinya? → Selang-seling
6. High-High artinya? → Wilayah tinggi dikelilingi wilayah tinggi
7. TOR isinya apa? → Apa, kenapa, siapa, kapan, di mana, gimana, sama biayanya
8. Struktur ruang vs pola ruang? → Pusat dan jaringan vs pembagian lahan lindung dan budidaya
9. 5 komponen GIS? → Hardware, software, data, orang, metode
10. LQ sektor X 1,2 dan sektor Y 1,5. Unggulan utamanya yang mana? → Y

Kalau 8 dari 10 kejawab tanpa ngintip, aman. Gas.

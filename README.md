# Portal Sri Ayu — Student Progress Tracker

Portal pemantauan perkembangan pelajar **Kolej Teknikal Sri Ayu (KTSA)** untuk program **Three Phase Electrical Installation and Maintenance — Tahap 3**, kod **F432-005-3:2019**.

Aplikasi ini menghimpunkan pengurusan pelajar, penilaian, kehadiran, jadual latihan, catatan dan stok bengkel dalam satu fail HTML. Reka bentuk, logo, borang, katalog dan format cetakan dikekalkan daripada portal rujukan.

**Versi:** HTML setempat dengan simpanan dalam pelayar.  
**Asas data:** sumber portal yang disemak pada 25 Disember 2026.  
**Portal rujukan:** [Sri Ayu — Student Progress Tracker](https://sri-ayu-progress.zuhailc15.chatgpt.site/).

> Data permulaan ialah data demonstrasi yang terdapat dalam sumber portal. Versi HTML ini beroperasi secara setempat; rekod peribadi, sesi log masuk dan pangkalan data portal asal tidak disertakan.

## Mula guna

1. Muat turun fail `Sri_Ayu_Portal_Lengkap.html` daripada pakej projek, atau `index.html` jika fail itu telah dinamakan semula dalam repositori.
2. Buka fail tersebut menggunakan pelayar moden, seperti Chrome atau Edge.
3. Gunakan menu di sebelah kiri untuk membuka modul yang diperlukan.
4. Buka **Fail & data** untuk mengeksport data, mengimport sandaran atau memulihkan data demo.

Fail utama boleh digunakan tanpa memasang Node.js, npm atau pangkalan data. HTML, CSS, JavaScript, logo, font dan latar surat amaran terkandung dalam fail yang sama; aset paparan tidak perlu dimuat turun semasa aplikasi dibuka.

## Fungsi utama

| Modul | Fungsi |
| --- | --- |
| **Dashboard** | Ringkasan pelajar, unit kompetensi, penilaian, perkembangan dan tindakan yang memerlukan perhatian. |
| **Pelajar** | Senarai, carian, penapis batch, tambah/edit, arkib/pulih, profil dan report card. |
| **Unit Kompetensi** | Tujuh CU, jam latihan, butiran penilaian dan pemerhatian kemahiran. |
| **Penilaian** | Pemilihan kertas, komponen, markah, percubaan, penapis dan rekod semakan PPD/PPB setempat. |
| **Kehadiran** | Kalendar, slot kuliah, ringkasan CU/Core Abilities, rekod harian, cetakan dan surat amaran. |
| **Jadual Latihan** | Jadual 38 minggu, sesi harian, carta perancangan dan cetakan mingguan. |
| **Catatan & Tindakan** | Catatan pegawai, tetapan paparan penjaga, pelan tindakan dan status kemajuan. |
| **Mesej** | Paparan perbualan dan penyimpanan mesej dalam salinan setempat. |
| **Stok Bengkel** | Barang, stok masuk/keluar/pulangan, sejarah pergerakan, pesanan bahan dan laporan. |
| **Tetapan & Akses** | Rekod pegawai, pautan penjaga dan pratonton peranan dalam salinan setempat. |

### Cetakan dan laporan

- Report card perkembangan pelajar.
- Daftar kehadiran mengikut CU.
- Jadual latihan mingguan.
- Laporan stok dan penggunaan bahan bengkel.
- Borang permohonan peralatan atau bahan.
- Surat amaran kehadiran menggunakan templat asal.

Gunakan butang **Cetak / Simpan PDF** pada paparan laporan yang menyediakannya. Ikuti tetapan saiz dan orientasi kertas yang dipaparkan pada laporan.

## Simpanan, sandaran dan pemindahan data

Rekod disimpan melalui `localStorage` dalam pelayar yang digunakan. Data tidak dihantar ke pangkalan data bersama dan tidak diselaraskan secara automatik antara komputer, telefon atau pelayar berlainan.

### Membuat sandaran

1. Buka **Fail & data**.
2. Pilih **Eksport semua data JSON**.
3. Simpan fail JSON tersebut sebagai sandaran rekod semasa.

### Memindahkan rekod ke peranti lain

1. Eksport sandaran JSON daripada peranti asal.
2. Buka fail HTML pada peranti baharu.
3. Pilih **Fail & data → Import sandaran JSON** dan pilih sandaran yang sah.

Import menggantikan rekod setempat semasa dengan kandungan sandaran. Eksport rekod semasa terlebih dahulu jika ia masih diperlukan.

**Memindahkan fail HTML sahaja tidak membawa suntingan yang dibuat selepas fail itu dibuka.** Gunakan sandaran JSON apabila berpindah peranti, menukar pelayar atau berpindah daripada fail setempat ke alamat GitHub Pages.

Menu yang sama menyediakan **Data asal portal JSON**, **Lihat kehadiran lama** dan **Pulihkan demo asal**. Pemulihan demo menggantikan rekod setempat dengan data permulaan. Jika aplikasi memaparkan amaran bahawa simpanan pelayar tidak tersedia, eksport JSON sebelum menutup halaman.

## Paparan peranan

Pemilih **Pratonton** menyediakan lima paparan:

- Pegawai Penilai.
- Penjaga.
- PPD.
- PPB.
- Pegawai Penilai Lain.

Pemilih ini membantu menyemak menu dan aliran kerja bagi setiap peranan. Ia bukan sistem pengesahan identiti. Rekod mesej, pegawai dan pautan penjaga yang dimasukkan dalam HTML hanya disimpan secara setempat; ia tidak menghantar mesej atau memberi akses sebenar kepada akaun lain.

## Letak projek di GitHub

Untuk repositori minimum, sediakan fail berikut pada folder utama repositori:

| Fail | Kegunaan |
| --- | --- |
| `README.md` | Dokumentasi projek ini. |
| `index.html` | Fail `Sri_Ayu_Portal_Lengkap.html` yang dinamakan semula sebagai halaman utama. |
| `.nojekyll` | Pilihan: fail kosong untuk menggunakan kandungan statik tanpa pemprosesan Jekyll. |

Jika menggunakan pakej ZIP, ekstrak dahulu dan ambil fail HTML utama. Folder `source/` dan dokumen audit boleh dimasukkan sebagai rujukan tambahan; aplikasi utama sudah mengandungi aset dan kod yang diperlukan.

### Terbitkan menggunakan GitHub Pages

1. Pastikan `index.html` berada pada aras teratas folder yang hendak diterbitkan.
2. Buka repositori dan pilih **Settings → Pages**.
3. Di **Build and deployment**, tetapkan **Source** kepada **Deploy from a branch**.
4. Pilih branch yang mengandungi fail, contohnya `main`, dan folder **/(root)**.
5. Klik **Save**. Selepas penerbitan selesai, buka pautan **Visit site** yang diberikan GitHub.

Langkah ini berdasarkan [panduan penciptaan GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) dan [panduan sumber penerbitan](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

GitHub Pages mengehoskan fail statik. Penyimpanan aplikasi tetap berlaku dalam pelayar setiap pengguna; penerbitan ini tidak mewujudkan pangkalan data bersama atau log masuk berbilang pengguna. Untuk penerbitan awam, kekalkan data demo dalam repositori dan simpan sandaran rekod pelajar sebenar secara peribadi.

## Data demonstrasi yang disertakan

| Kandungan | Bilangan |
| --- | ---: |
| Pelajar | 11 — 8 dalam Batch 1, 3 dalam Batch 2 |
| Unit kompetensi | 7 — jumlah 800 jam CU |
| Rekod penilaian | 44 — 40 diterbitkan, 4 draf |
| Kehadiran format lama | 11 |
| Catatan pegawai | 2 |
| Pelan tindakan | 1 |
| Item dalam katalog penilaian | 60 |
| Aktiviti kerja dalam katalog | 24 |
| Jadual latihan | 38 minggu, 190 hari, 380 blok sesi |

Data stok, pesanan, mesej, pegawai dan slot kehadiran baharu tidak tersedia dalam data demonstrasi yang dieksport. Modul berkenaan disediakan dengan keadaan permulaan kosong. Keadaan ini tidak menunjukkan bahawa pangkalan data portal asal juga kosong.

### Catatan tentang data sumber

- Sebelas rekod kehadiran lama disimpan berasingan daripada slot kuliah baharu. Rekod lama tidak dicampurkan secara automatik dalam pengiraan slot.
- Penilaian demo menggunakan jenis **Teori/Amali**, manakala katalog baharu menggunakan lima komponen penilaian. Rekod lama perlu dipadankan kepada item katalog untuk dikira dalam progress marking.
- Sumber asal mempunyai perbezaan jumlah jam **1,520 berbanding 1,480**. Core Abilities pula menggunakan **40 jam** dalam pengiraan kehadiran dan **80 jam** dalam blok jadual. Nota sumber ini dikekalkan untuk semakan.
- Markah dan jam latihan tidak ditukar secara automatik kepada keputusan Kompeten.

## Teknologi

| Komponen | Pelaksanaan |
| --- | --- |
| Antara muka | HTML5 dan CSS |
| Interaksi aplikasi | JavaScript tanpa framework |
| Simpanan setempat | `localStorage` |
| Sandaran dan pemulihan | JSON |
| Cetakan | Fungsi cetakan pelayar |
| Aset | Logo, SVG surat amaran dan sembilan font terbenam |

## Fail rujukan pilihan

Fail berikut tersedia dalam pakej sumber penuh. Ia tidak diperlukan jika repositori hanya mengandungi HTML utama dan README.

| Laluan | Kandungan |
| --- | --- |
| `source/portal_public_original.html` | Salinan sumber awam asal untuk rujukan; masih mempunyai kebergantungan portal asal. |
| `source/inline_script_0.js` | Kod aplikasi asal yang diekstrak. |
| `source/DEMO.json` | Data demonstrasi asal. |
| `source/assessmentCatalog.json` | Katalog kertas, komponen dan aktiviti kerja. |
| `source/WEEKLY_SCHEDULE.json` | Jadual lengkap 38 minggu. |
| `source/asset_manifest.json` | Pemetaan aset sumber. |
| `export_manifest.json` | Skop eksport, bilangan rekod dan integriti fail. |
| `offline_static_audit.json` | Keputusan semakan sumber, aset dan kebergantungan. |
| `README_Portal.md` | Nota eksport dan pengesahan terperinci. |

## Pengesahan versi HTML

Semakan binaan eksport merangkumi:

- Pembukaan semua 10 modul dan lima pratonton peranan.
- Penyimpanan rekod yang kekal selepas halaman dimuat semula.
- Pemaparan report card, logo dan templat surat amaran.
- Eksport/import JSON yang mengekalkan data serta penolakan sandaran tidak sah sebelum rekod diganti.
- Pemeliharaan data demo, katalog, jadual, logo, SVG dan font daripada sumber asal.
- Pemulihan kepada data demo dan pemeriksaan ralat aplikasi dalam pelayar.

Rekod pengesahan ini merujuk kepada binaan eksport bertarikh **25 Disember 2026**. Selepas kod diubah, semak semula aliran kerja yang terlibat.

## Rujukan

- [Portal rujukan Sri Ayu](https://sri-ayu-progress.zuhailc15.chatgpt.site/).
- [GitHub Docs — Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).
- [GitHub Docs — Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

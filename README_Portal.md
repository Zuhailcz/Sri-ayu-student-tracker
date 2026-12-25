# Eksport Portal Sri Ayu — Student Progress Tracker

**Sumber:** https://sri-ayu-progress.zuhailc15.chatgpt.site/  
**Tarikh semakan:** 25 Disember 2026, waktu Malaysia (Asia/Kuala_Lumpur, UTC+8).

Pakej ini mengekalkan sumber awam portal, reka bentuk, borang, jadual, katalog penilaian dan data demonstrasi yang terbenam pada laman asal. Ia disediakan daripada sumber portal semasa; data contoh eksport Library terdahulu berbeza dan **tidak dimasukkan** ke dalam pakej ini.

## Cara menggunakan pakej

Buka **`index.html`** dalam pelayar moden. Logo, latar surat amaran, font, CSS, JavaScript dan data asas telah dimasukkan ke dalam satu fail itu. Folder `source/` mengandungi salinan sumber asal, aset dan data untuk rujukan serta pembangunan lanjut. `export_manifest.json` menerangkan asal, kandungan dan semakan fail.

Fail `source/portal_public_original.html` ialah tangkapan sumber awam asal, bukan fail utama luar talian. Sumber asal masih merujuk kepada log masuk dan API pada pelayan portal. Gunakan fail HTML utama untuk salinan yang berdiri sendiri.

### Simpanan dalam salinan HTML

Binaan HTML menyediakan penyimpanan rekod **dalam pelayar/peranti yang digunakan** melalui `localStorage`, bersama pilihan eksport JSON, import sandaran JSON, pemulihan data demo dan pratonton peranan. Pratonton peranan hanya mengubah paparan salinan ini; ia tidak memberi akses kepada akaun atau rekod pada pelayan asal. Mesej dan tetapan akses yang dimasukkan dalam salinan setempat juga tidak dihantar kepada pengguna lain.

Gunakan **Eksport semua data JSON** untuk membuat sandaran sebelum memindahkan fail, bertukar pelayar atau memadam data pelayar. Jika pelayar menyekat simpanan atau ruang tidak mencukupi, aplikasi menunjukkan pemberitahuan bahawa perubahan hanya kekal sepanjang sesi dan menyediakan eksport JSON.

## Sepuluh modul asal

| Modul | Kandungan yang dikekalkan daripada sumber |
|---|---|
| Dashboard | Ringkasan pelajar, CU, penilaian, perhatian dan tindakan. |
| Pelajar | Senarai, carian, profil, borang tambah/edit, paparan pelajar dipadam dan report card. |
| Unit Kompetensi | Tujuh CU, jam latihan, butiran penilaian dan pemerhatian kemahiran. |
| Penilaian | Katalog komponen/kertas, borang markah, percubaan, penapis dan paparan semakan PPD/PPB. |
| Kehadiran | Kalendar, slot kuliah, ringkasan CU/CA, borang rekod, cetakan dan surat amaran. |
| Jadual Latihan | Jadual 38 minggu, sesi harian, carta perancangan dan cetakan mingguan. |
| Catatan & Tindakan | Catatan, penerbitan kepada penjaga dan pelan tindakan. |
| Mesej | Paparan perbualan serta borang mesej dalam antara muka asal. |
| Stok Bengkel | Senarai barang, pergerakan, pesanan bahan dan borang/cetakan berkaitan. |
| Tetapan & Akses | Paparan penjaga, pegawai, peranan, permohonan akses dan tetapan asal. |

Kod paparan peranan pegawai penilai, penjaga, PPD, PPB dan pegawai penilai lain terkandung dalam sumber. Kehadiran kod/borang tidak bermakna akaun atau akses sebenar pada pelayan turut disalin.

## Data tepat yang tersedia

| Kumpulan | Bilangan | Catatan |
|---|---:|---|
| Pelajar demo | 11 | 8 dalam Batch 1 dan 3 dalam Batch 2. |
| Unit kompetensi | 7 | Jumlah 800 jam bagi tujuh CU. |
| Rekod penilaian demo | 44 | 40 diterbitkan dan 4 draf. |
| Kehadiran format lama | 11 | 9 Hadir, 1 Lewat, 1 Tidak Hadir. |
| Catatan | 2 | 1 diterbitkan untuk penjaga, 1 draf dalaman pegawai. |
| Pelan tindakan | 1 | Diterbitkan, berstatus sedang berjalan. |
| Kemahiran | 0 | Tiada rekod demonstrasi. |
| Mesej | 0 | Tiada rekod demonstrasi. |
| Pautan penjaga | 0 | Tiada rekod demonstrasi. |
| Akuan penerimaan | 0 | Tiada rekod demonstrasi. |
| Log aktiviti | 0 | Tiada rekod demonstrasi. |
| Work activities dalam katalog | 24 | Merangkumi tujuh CU. |
| Item penilaian dalam katalog | 60 | 32 Kertas Tugasan; 7 Kuiz; 7 Penilaian Pengetahuan; 7 Penilaian Prestasi; 7 Kertas Kerja. |
| Jadual latihan | 38 minggu | 190 hari, 380 sesi pagi/petang. |

### Pecahan katalog mengikut CU

| CU | Work activities | Item penilaian |
|---|---:|---:|
| CU01 | 3 | 7 |
| CU02 | 3 | 10 |
| CU03 | 3 | 7 |
| CU04 | 4 | 8 |
| CU05 | 3 | 9 |
| CU06 | 5 | 11 |
| CU07 | 3 | 8 |
| **Jumlah** | **24** | **60** |

**Sebelas rekod kehadiran lama bukan `attendance_slots`.** Portal mengekalkannya secara berasingan daripada format slot kuliah baharu. Oleh itu, paparan bilangan slot atau kadar kehadiran baharu tidak semestinya menunjukkan 11 rekod tersebut. Koleksi `attendance_slots` tidak terkandung dalam data demo yang diperoleh.

Koleksi stok (`inventory_items`, `stock_movements`), pesanan (`purchase_orders`), pegawai (`staff`), permohonan akses (`access_requests`), pelajar dipadam (`archived_students`) dan bukti kehadiran (`paper_evidence`) juga tidak terkandung dalam data demo. Tiada rekod rekaan ditambah untuk mengisi bahagian yang kosong.

## Sumber awam dan data yang belum diperoleh

Yang diperoleh ialah HTML/CSS/JavaScript awam, logo, latar surat amaran, font, katalog, jadual dan objek `DEMO` yang memang dihantar oleh laman kepada pengunjung.

Rekod sebenar berada di sebalik log masuk dan API `GET /api/state` / `POST /api/state`. Pangkalan data yang memerlukan pengesahan itu **tidak diperoleh**. Pakej ini bukan sandaran penuh pangkalan data langsung, tidak membawa sesi log masuk, dan tidak mewujudkan perkongsian data dengan pengguna lain.

Sumber portal asal menyediakan mod demo untuk paparan; fungsi simpan dalam mod tersebut menolak penulisan ke pelayan. Pakej ini tidak menyatakan bahawa akaun ChatGPT atau pelayan asal telah disambungkan.

## Fail rujukan, aset dan data

| Fail atau kumpulan | Kegunaan |
|---|---|
| `source/portal_public_original.html` | Tangkapan tepat sumber awam laman asal. |
| `source/inline_script_0.js` | Kod aplikasi utama yang diekstrak daripada HTML asal. |
| `source/DEMO.json` | Semua data demonstrasi yang terbenam dalam sumber. |
| `source/assessmentCatalog.json` | Semua work activities dan item penilaian. |
| `source/WEEKLY_SCHEDULE.json` | Jadual lengkap 38 minggu. |
| `source/ktsa-logo-transparent.png` | Logo KTSA asal. |
| `source/warning-original-layout.svg` | Latar surat amaran asal. |
| `source/google-fonts.css` | Takrif font asal. |
| `source/font_0.ttf` hingga `source/font_8.ttf` | DM Sans 400/500/600/700; Manrope 400/500/600/700/800. |
| `source/asset_manifest.json` | Pemetaan URL aset/font yang dimuat turun. |
| `source/public_source_audit.json` | Inventori teknikal sumber, modul, tindakan, data dan had eksport. |
| `export_manifest.json` | Manifest pakej, asal data, saiz dan checksum fail rujukan. |

Fail sumber asal turut mengandungi skrip infrastruktur Cloudflare. Skrip itu bukan fungsi portal dan tidak diperlukan dalam salinan HTML luar talian. Tiada audio atau muzik ditemui dalam sumber yang diperoleh.

## Perbezaan asal yang dikekalkan

1. Jadual memaparkan blok berjumlah **1,520 jam**, sedangkan label sumber menyatakan **1,480 jam**. Portal asal sudah memaparkan nota bahawa jumlah ini perlu disemak.
2. Unit Core Abilities dalam pengiraan kehadiran menggunakan **40 jam**, manakala blok Core Abilities pada jadual menggunakan **80 jam**.
3. Rekod penilaian demo menggunakan jenis **Teori/Amali**, sedangkan katalog terbaharu menggunakan lima jenis komponen penilaian yang disenaraikan di atas.
4. Markah dan jam latihan tidak ditukar secara automatik kepada keputusan Kompeten. Teks penjelasan asal dikekalkan.

Perbezaan ini tidak dibetulkan secara andaian kerana eksport perlu mengekalkan maklumat yang benar-benar terdapat pada portal.

## Pengesahan akhir

Semakan statik terhadap fail HTML utama mengesahkan perkara berikut:

- Objek `DEMO`, `assessmentCatalog` dan `WEEKLY_SCHEDULE` sama sepenuhnya dengan data sumber yang ditangkap.
- Logo, latar surat amaran dan sembilan fail font yang terbenam sepadan bait demi bait dengan aset sumber.
- Tiada `fetch`, XMLHttpRequest, WebSocket, EventSource, penghantaran beacon, URL API, import Google Fonts atau rujukan `/assets/` luar tertinggal dalam fail HTML utama.
- Skrip infrastruktur Cloudflare tidak disertakan dalam fail HTML utama.
- Pemeriksaan sintaks JavaScript binaan lulus.

Pengujian interaktif dalam pelayar turut lulus: semua sepuluh menu, lima pratonton peranan, penambahan pelajar setempat yang kekal selepas muat semula, report card dengan logo, draf surat amaran dengan SVG serta pengiraan 1 daripada 5 hari = 20%, dan pemulihan kepada 11 pelajar demo. Tiada ralat console domain aplikasi diperhatikan dalam semakan tersebut.

Pengujian kod berasingan mengesahkan simpanan, eksport/import JSON berulang dan penolakan import tidak sah sebelum data ditulis. Ciri setempat ini tidak menyelaraskan data dengan pelayan asal.

**Fail HTML akhir:** 3,355,822 bait.  
**SHA-256:** `5ff29f363966cbde52dcd5caab6e0074ef8e76c8ba058dcefb6080c04dda7e01`.


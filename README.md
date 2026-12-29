# Tanya Tanah Jakarta

**Gempanya sama, guncangannya bisa beda, tergantung tanah di bawahmu.**

Media edukasi gempa interaktif untuk masyarakat umum di Jabodetabek. Pilih lokasi di peta, lihat lapisan tanah di bawahnya, lalu bandingkan goyangan gedung yang sama di atas sedimen dan di atas batuan keras.

## Fitur

- Peta jalan dan kecamatan yang bisa digeser dan diperbesar
- Penampang endapan Cekungan Jakarta di lokasi pilihan
- Periode alami tanah dan penguatan guncangan untuk gedung 20 sampai 60 lantai
- Tanya jawab singkat, panduan kesiapsiagaan, serta mitos dan fakta

## Cara membuka

Unduh `index.html`, lalu buka di browser. Semua data sudah ada di dalam file itu, jadi tidak perlu instalasi.

Fitur tanya bebas dengan AI tidak tersedia di versi ini.

## Metode singkat

Data dasarnya adalah model kecepatan gelombang geser (Vs) dari Ry dkk. (2023) di 442 titik. Periode alami dan penguatan dihitung dengan fungsi transfer gelombang S satu dimensi (Thomson-Haskell). Di Kota Jakarta, 83% titik masuk rentang puncak HVSR 0,124–0,249 Hz dari Cipta dkk. (2018).

## Keterbatasan

- Bukan prediksi gempa dan bukan penilaian keamanan bangunan.
- Titik data berjarak sekitar 2 km, jadi hasilnya untuk kawasan, bukan satu rumah.
- Data belum cukup rinci untuk rumah dan bangunan rendah.
- Model satu dimensi belum menghitung efek tepi cekungan dan perilaku tanah nonlinear.

## Sumber

- Ry, R. V., dkk. (2023). *Geophysical Journal International*, 234(3), 1916–1932. https://doi.org/10.1093/gji/ggad176 ([data](https://github.com/rexhavry/Vs-Jakarta-Basin))
- Cipta, A., dkk. (2018). *Geophysical Journal International*, 215, 431–449. https://doi.org/10.1093/gji/ggy289
- Cipta, A., dkk. (2018). *Geosciences*, 8(4), 128. https://doi.org/10.3390/geosciences8040128
- Panduan kesiapsiagaan: [BMKG](https://www.bmkg.go.id/gempabumi/mitigasi/antisipasi-gempabumi)
- Jalan dan rel: © [kontributor OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL), lewat [traffic-map-tools](https://github.com/Zzybeanie/traffic-map-tools) dan [GoTransum](https://github.com/ItSam77/GoTransum)
- Batas kecamatan: Kemendagri, lewat [batas-administrasi-indonesia](https://github.com/Alf-Anas/batas-administrasi-indonesia)

## Tentang

Tugas kuliah Denny Wahyudi Ginting, S1 Geologi, Universitas Indonesia. Kode, hitungan, dan teks disusun dengan bantuan AI (Claude).

# Simulasi Hukum Faraday 2

Simulasi interaktif untuk memahami Hukum Faraday 2 pada elektrolisis. Dua sel dirangkai seri sehingga dialiri muatan listrik yang sama, lalu massa zat yang mengendap pada masing-masing sel dibandingkan.

## Dasar Teori

Hukum Faraday 2 menyatakan bahwa massa zat yang diendapkan oleh muatan listrik yang sama berbanding lurus dengan massa ekuivalennya.

- Perbandingan massa: m₁ : m₂ = e₁ : e₂
- Massa ekuivalen: e = Ar / n
- Massa endapan: m = (Ar / n) × (I × t / F)

Keterangan:

- m = massa zat yang mengendap (gram)
- Ar = massa atom relatif
- n = jumlah elektron yang terlibat (valensi)
- e = massa ekuivalen
- I = arus listrik (ampere)
- t = waktu (detik)
- F = konstanta Faraday, 96.500 C/mol

## Fitur

- Pilihan zat: Ag, Cu, Zn, Ni, Al, dan Au
- Input arus listrik dan waktu elektrolisis
- Visualisasi tinggi endapan pada dua tabung
- Tabel Ar, n, massa ekuivalen, dan massa endapan
- Pembuktian otomatis bahwa m₁/m₂ sama dengan e₁/e₂
- Mendukung mode terang dan gelap sesuai pengaturan perangkat
- Tampilan responsif untuk layar ponsel

## Cara Menjalankan

1. Salin kode ke sebuah file, misalnya index.html.
2. Buka file tersebut di browser (Chrome, Firefox, Edge, atau Safari).
3. Tidak perlu instalasi, server, maupun koneksi internet.

## Cara Menggunakan

1. Isi arus listrik (A) dan waktu (detik).
2. Pilih zat untuk sel 1 dan sel 2.
3. Lihat massa endapan pada tabung dan tabel hasil.
4. Baca bagian Pembuktian untuk membandingkan rasio massa dengan rasio massa ekuivalen.

## Contoh

Dengan I = 2 A dan t = 1930 detik (Q = 3860 C), perak (Ag) dan tembaga (Cu) menghasilkan:

| Zat | Ar    | n | e = Ar/n | Massa (g) |
|-----|-------|---|----------|-----------|
| Ag  | 107,9 | 1 | 107,90   | 4,3160    |
| Cu  | 63,5  | 2 | 31,75    | 1,2700    |

Rasio m(Ag)/m(Cu) = 3,3984, sama dengan e(Ag)/e(Cu) = 3,3984.

## Asumsi

- Kedua sel dirangkai seri, sehingga muatan Q = I × t sama.
- Arus konstan selama elektrolisis.
- Seluruh muatan dipakai untuk mengendapkan zat (efisiensi arus 100%).

## Struktur File

- index.html : HTML, CSS, dan JavaScript dalam satu file
- README.md : dokumentasi ini

## Lisensi

Bebas digunakan untuk keperluan belajar dan mengajar.

# Modul 14 - Method pada Class Python

Project ini berisi contoh dan latihan Python untuk mempelajari method pada class, terutama **instance method**, **class method**, dan **static method**. Materinya disusun sebagai beberapa file mandiri yang bisa dijalankan satu per satu.

## Tujuan pembelajaran

Setelah mencoba program-program di folder ini, diharapkan dapat memahami:

- Perbedaan class dan object (instance).
- Peran `self` pada instance method dan `cls` pada class method.
- Perbedaan atribut object dan atribut class.
- Kegunaan decorator `@classmethod` dan `@staticmethod`.
- Penggunaan fungsi, kondisi, perulangan, list, input pengguna, dan operasi matematika dalam contoh program.

## Daftar file

| File | Materi |
|---|---|
| `StaticMethod.py` | Contoh static method sederhana untuk menjumlahkan dua angka. |
| `PerbedaanStaticMethod_MetodeBiasa.py` | Perbandingan instance method yang menerima `self` dengan static method. |
| `ClassmethodVSstaticmethod.py` | Perbandingan class method yang menerima `cls` dengan static method. |
| `ClassMethod.py` | Atribut class untuk menghitung jumlah object `Person` dan class method untuk membacanya. |
| `CLS_PenggantiSelf.py` | Class method untuk mengubah atribut class dan membuat object dari class yang memanggilnya. |
| `Case_StaticMethod.py` | Static method untuk memeriksa tahun kabisat dan jumlah hari dalam bulan. |
| `Latihan.py` | Perhitungan luas dan keliling bangun datar, input angka, serta penghitung jumlah perhitungan. |
| `StudiKasus.py` | Contoh konfigurasi class dan pengelolaan koleksi buku sederhana. |
| `Tugas.py` | Program perpustakaan dengan menu interaktif untuk menambah, mencari, dan menampilkan buku. |
| `TUGAS2.py` | Program perhitungan luas dan keliling lingkaran serta persegi panjang. |

## Persiapan

Pastikan Python sudah terpasang. Periksa instalasi dari terminal:

```bash
python --version
```

Jika perintah `python` tidak tersedia di Windows, coba:

```bash
py --version
```

## Menjalankan program

Buka terminal di folder project, lalu jalankan file yang ingin dipelajari. Contoh:

```bash
python StaticMethod.py
```

Di Windows, perintah berikut juga dapat digunakan:

```powershell
py .\StaticMethod.py
```

Setiap file adalah contoh mandiri. Program yang meminta input akan menunggu nilai dimasukkan di terminal. Pada `Tugas.py`, pilih `4` dari menu untuk mengakhiri program.

## Urutan belajar yang disarankan

1. Mulai dari `PerbedaanStaticMethod_MetodeBiasa.py` untuk melihat bagaimana instance method menerima object melalui `self`.
2. Bandingkan dengan `ClassmethodVSstaticmethod.py` untuk memahami `cls` dan static method.
3. Pelajari `ClassMethod.py` dan `CLS_PenggantiSelf.py` untuk melihat class method bekerja dengan data class.
4. Coba `StaticMethod.py` dan `Case_StaticMethod.py` untuk contoh fungsi yang tidak memerlukan data object.
5. Lanjutkan ke `Latihan.py`, `StudiKasus.py`, dan `Tugas.py` untuk contoh yang menggabungkan beberapa konsep.
6. Gunakan `TUGAS2.py` untuk mencoba perhitungan melalui input sendiri.

## Catatan konsep

- **Instance method** menerima object secara otomatis sebagai parameter pertama, yang biasanya dinamai `self`.
- **Class method** ditandai dengan `@classmethod` dan menerima class secara otomatis sebagai parameter pertama, yang biasanya dinamai `cls`.
- **Static method** ditandai dengan `@staticmethod` dan tidak menerima object atau class secara otomatis.
- Atribut yang ditulis di dalam `__init__` menggunakan `self`, misalnya `self.title`, biasanya berbeda untuk setiap object. Atribut yang didefinisikan langsung di class dapat dibagikan oleh object-object dari class tersebut.
- Pada contoh perpustakaan, `books` adalah list pada class, sehingga daftar buku dibagikan oleh seluruh object `Library`. `validate_isbn()` hanya memeriksa apakah ISBN berisi 13 digit angka; contoh ini belum memeriksa checksum ISBN.

Selamat belajar dan bereksperimen dengan mengubah input maupun isi program.

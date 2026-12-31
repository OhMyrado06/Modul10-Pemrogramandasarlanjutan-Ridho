# Modul 10 - Magic Methods Python

Repositori ini berisi contoh, latihan, studi kasus, dan tugas praktikum Python tentang **magic methods** (dunder methods). Magic methods adalah method khusus yang dipanggil Python saat kita menggunakan operasi seperti `print()`, `len()`, `==`, `+`, atau `*` pada object.

## Persiapan

- Python 3
- Tidak memerlukan library pihak ketiga

Clone repositori, lalu masuk ke folder project:

```bash
git clone https://github.com/OhMyrado06/Modul10-Pemrogramandasarlanjutan-Ridho.git
cd Modul10-Pemrogramandasarlanjutan-Ridho
```

## Tujuan Pembelajaran

Setelah mempelajari berkas-berkas di modul ini, mahasiswa diharapkan dapat:

- Memahami class, object, atribut, method, dan parameter `self`.
- Menginisialisasi object dengan `__init__`.
- Menentukan tampilan object dengan `__str__` dan `__repr__`.
- Menentukan cara membandingkan object dengan `__eq__`.
- Mengatur perilaku operasi `+` dengan `__add__`.
- Mengatur perilaku operasi `*` dengan `__mul__`.
- Menentukan hasil `len(object)` dengan `__len__`.
- Menggabungkan beberapa magic methods dalam contoh class `Vector`, `Rectangle`, dan `Time`.

## Daftar Berkas

| Berkas | Materi |
| --- | --- |
| `MagicMethod_init.py` | Menginisialisasi atribut object dengan `__init__`. |
| `MagicMethod_str.py` | Membuat tampilan object yang mudah dibaca dengan `__str__`. |
| `MagicMethod_repr.py` | Membuat representasi object untuk pemeriksaan/debugging dengan `__repr__`. |
| `MagicMethod_eq.py` | Membandingkan atribut dua object menggunakan `__eq__`. |
| `MagicMethod_len.py` | Mengatur nilai yang dikembalikan oleh `len(object)` melalui `__len__`. |
| `MagicMethod_add.py` | Menjumlahkan dua object `Point` menggunakan `__add__`. |
| `Latihan_MagicMethod.py` | Latihan gabungan magic methods pada class `Rectangle`. |
| `Implementasi_MagicMethods.py` | Contoh class `Vector` dengan `__repr__`, `__add__`, `__mul__`, dan `__len__`. |
| `StudiKasus_ImplementasiMagicMethods.py` | Studi kasus class `Vector` yang sama. |
| `Tugas_MagicMethod.py` | Tugas class `Time` dengan tampilan, perbandingan, dan penjumlahan waktu. |

## Menjalankan Program

Setiap berkas Python dapat dijalankan secara mandiri. Buka terminal pada folder project, kemudian jalankan salah satu berkas, misalnya:

```bash
python MagicMethod_add.py
```

Jika perintah `python` tidak tersedia, gunakan Python Launcher di Windows:

```powershell
py MagicMethod_add.py
```

Untuk mencoba contoh lain, ganti nama berkas pada perintah. Contohnya:

```bash
python Tugas_MagicMethod.py
```

## Ringkasan Magic Methods

| Magic method | Operasi Python | Contoh |
| --- | --- | --- |
| `__init__(self, ...)` | Dipanggil saat object diinisialisasi | `Person("Adi", 35)` |
| `__str__(self)` | Tampilan untuk pengguna; dipakai oleh `str()` dan biasanya `print()` | `print(person)` |
| `__repr__(self)` | Representasi object yang informatif untuk pemeriksaan | `repr(person)` |
| `__eq__(self, other)` | Perbandingan kesamaan | `person1 == person2` |
| `__add__(self, other)` | Operasi penjumlahan | `point1 + point2` |
| `__mul__(self, other)` | Operasi perkalian dari sisi object | `vector * 3` |
| `__len__(self)` | Nilai panjang/ukuran object | `len(book)` |

Method-method tersebut membuat sintaks object terasa alami, tetapi perilakunya tetap ditentukan oleh isi method yang ditulis di dalam class.

## Contoh Hasil

Beberapa hasil dari program-program di modul ini:

```text
Point(4, 6)
Rectangle with length 5 and width 3
Rectangle(length=5, width=3)
Vector(9, 12)
5
13:16:10
```

Pada tugas `Time`, penjumlahan jam, menit, dan detik menerapkan perpindahan satuan. Contohnya, 70 detik menjadi 10 detik dan tambahan 1 menit.

## Catatan

- `__str__` biasanya ditujukan untuk tampilan yang mudah dibaca, sedangkan `__repr__` berguna untuk memeriksa object.
- Contoh operasi pada modul ini mengasumsikan object yang diberikan memiliki atribut yang diperlukan oleh method.
- `__len__` harus menghasilkan bilangan bulat tidak negatif. Pada contoh `Vector`, panjang dihitung dengan rumus Pythagoras lalu dikonversi ke `int`.
- `Implementasi_MagicMethods.py` dan `StudiKasus_ImplementasiMagicMethods.py` berisi contoh `Vector` yang sama.

# Modul 9 - Pemrograman Lanjutan

Repository ini berisi contoh penggunaan **operator overloading** dalam bahasa pemrograman Python. Project ini dibuat sebagai tugas praktik pada mata kuliah Pemrograman Lanjutan.

## Tentang Project

Operator overloading adalah teknik untuk menggunakan operator Python, seperti `+`, `-`, `*`, dan `/`, pada objek buatan sendiri. Sebagai contoh, operator `+` dapat digunakan untuk menjumlahkan dua objek `Vector`, atau dua objek `ComplexNumber`.

Teknik ini menggunakan *magic methods* atau *dunder methods*, yaitu method khusus yang diawali dan diakhiri dengan dua garis bawah.

## Isi Materi

| Magic Method | Kegunaan |
|---|---|
| `__add__` | Mengatur operasi penjumlahan dengan operator `+` |
| `__sub__` | Mengatur operasi pengurangan dengan operator `-` |
| `__mul__` | Mengatur operasi perkalian dengan operator `*` |
| `__truediv__` | Mengatur operasi pembagian dengan operator `/` |
| `__str__` | Mengatur tampilan objek saat dicetak menggunakan `print()` |

## Daftar File

| File | Pembahasan |
|---|---|
| `ObjekMenggunakanOperator.py` | Operasi perkalian dan pembagian pada objek `Matrix` |
| `MagicMethodsOverloadOperator.py` | Penjumlahan dan pengurangan objek `Vector` |
| `Latihan_OperatorOverloadingVektor3D.py` | Penjumlahan, pengurangan, dan perkalian objek `Vector3D` |
| `Tugas_KelasBilanganRasional.py` | Operasi penjumlahan, pengurangan, perkalian, dan pembagian bilangan rasional |
| `StudiKasus.py` | Operasi penjumlahan, pengurangan, dan perkalian bilangan kompleks |

## Persyaratan

- Python 3
- Terminal atau Command Prompt
- Text editor, seperti Visual Studio Code

## Cara Menjalankan

1. Pastikan Python sudah terpasang.
2. Buka folder project ini melalui terminal atau Command Prompt.
3. Jalankan salah satu file dengan perintah berikut:

```bash
python MagicMethodsOverloadOperator.py
```

Contoh untuk file lainnya:

```bash
python ObjekMenggunakanOperator.py
python Latihan_OperatorOverloadingVektor3D.py
python Tugas_KelasBilanganRasional.py
python StudiKasus.py
```

## Contoh Output

Untuk `MagicMethodsOverloadOperator.py`:

```text
Vector(3, 8)
Vector(1, -2)
```

## Konsep yang Dipelajari

- Membuat class atau kelas pada Python
- Membuat constructor menggunakan `__init__`
- Operator overloading
- Magic methods
- Penanganan kesalahan dengan `ValueError`
- Penyederhanaan bilangan rasional
- Operasi pada bilangan kompleks

## Pembuat

Nama: M. Rizky Daemawan

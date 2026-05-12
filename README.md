
# Tugas Mandiri Teknik Kompilasi

**Mata Kuliah:** Teknik Kompilasi  
**Topik:** Lexer, Parser (EBNF), AST, dan TAC  
**Nama:** Sebastianus Efraye Galdin  
**NIM:** 231011400220  
**Kelas:** 06TPLMP002  

---

## Deskripsi

Proyek ini merupakan implementasi sederhana dari fase-fase kompilator (Lexer, Parser, AST, dan TAC) untuk ekspresi aritmetika.  
Tugas utama adalah **menambahkan dukungan operator pangkat (`^`)** yang memiliki prioritas lebih tinggi daripada perkalian (`*`) dan pembagian (`/`).

---

## Fitur

- Analisis Leksikal (*Lexer*)
- Parsing Ekspresi dengan *Recursive Descent Parser*
- Representasi AST (*Abstract Syntax Tree*)
- Pembangkitan TAC (*Three Address Code*)
- Dukungan operator: `+`, `-`, `*`, `/`, `^` (pangkat)

---

## Struktur Kode

| Modul             | Fungsi |
|------------------|--------|
| `AST`            | Kelas untuk node pohon AST (`BinOp`, `Num`, `Var`) |
| `MiniCompiler`   | Kelas utama kompilator |
| `factor()`       | Menangani angka, variabel, dan ekspresi dalam kurung |
| `power()`        | Menangani operator pangkat `^` (prioritas tertinggi) |
| `term()`         | Menangani `*` dan `/`, serta memanggil `power()` |
| `expr()`         | Menangani `+` dan `-` |
| `generate_tac()` | Membangkitkan kode tiga alamat |

---

## Contoh Eksekusi

**Input:**
```
a ^ 2 + b * c
```

**Dengan symbol table:**
```python
{'a': 5, 'b': 10, 'c': 2}
```

**Output (TAC):**
```
t1 = a ^ 2
t2 = b * c
t3 = t1 + t2
```

---

## Cara Menjalankan

1. Buka file `Sebastianus efraye galdin_teknik kompilasi_231011400220.ipynb` di Jupyter Notebook atau Google Colab.
2. Jalankan semua *cell* secara berurutan.
3. Pada bagian **Uji Coba**, Anda dapat mengganti `source_code` dan `symbol_table` sesuai keinginan.

Contoh lain:
```python
source_code = "x ^ 3 + y * 2"
symbol_table = {'x': 2, 'y': 5}
```

---

## Pertanyaan Refleksi (Ringkasan)

### 1. Mengapa `power()` dipanggil di dalam `term()`?
Karena operator pangkat (`^`) memiliki prioritas lebih tinggi daripada `*` dan `/`. Dengan memanggil `power()` dari `term()`, ekspresi seperti `a ^ b * c` akan diparse sebagai `(a ^ b) * c`, sesuai aturan matematika.

### 2. Apa yang terjadi jika variabel tidak ada di `symbol_table`?
Kompilator akan melempar *exception* `ParserError` dengan pesan `"Semantic Error: Undefined variable 'z'"`. Proses kompilasi dihentikan.

### 3. Mengapa TAC untuk `a ^ 2` harus muncul sebelum `+`?
Karena traversal AST dilakukan secara *post-order* (rekursif), node `^` diproses lebih dulu sebelum node `+`. Urutan TAC mencerminkan ketergantungan data.

---

## Lisensi

Dokumen ini dibuat untuk keperluan akademik dalam mata kuliah Teknik Kompilasi.

--- 

**Sebastianus Efraye Galdin**  
231011400220 / 06TPLMP002
```

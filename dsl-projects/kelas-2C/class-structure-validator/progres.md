# Progres Pengembangan: Class Structure Validator DSL

- **Topik:** No. 6 — Class Structure Validator DSL (*Memvalidasi struktur class, atribut, constructor, dan method*)
- **Kelas:** 2C
- **Anggota:** Ismail Basyir Muthahhar (251524072) & Rafy Ahmad Mustawan (251524084)

---

## 1. Status Pekerjaan Saat Ini

| Komponen | Lokasi | Status | Catatan |
| :--- | :--- | :---: | :--- |
| Inspeksi template & panduan | `templates/README.md`, `docs/panduan-pengumpulan-proyek.md`, PDF EAS | Selesai | Semua ketentuan & Rubrik Poin 1 sudah dipahami |
| Identitas, Latar Belakang & Tujuan | `README.md` (Bagian 1–2) | Selesai (Revisi 1) | Bagian 3–10 masih menunggu tahap berikutnya |
| Draft Grammar DSL | `grammar.lark` | Draft Awal | Sudah lulus tes parsing dasar dengan Lark `earley`; perlu tinjauan ulang setelah finalisasi rules |
| Rancangan DSL & Standar Acuan | `docs/rancangan-dsl.md` | Belum | Menunggu keputusan final cakupan rules |
| Implementasi Semantic Analyzer & CLI | `main.py` | Belum | Mencakup `RULE-01` s.d. `RULE-10` |
| Pengujian & Hasil Aktual | `test_cases/test_cases.md` | Belum | Minimal 3 valid & 5 tidak valid |
| Finalisasi Dokumentasi & Cek PR | `README.md` (Bagian 3–10) + `git status` | Belum | Pastikan tidak ada perubahan di luar `dsl-projects/kelas-2C/class-structure-validator/` |

---

## 2. Catatan Keputusan yang Di-Keep (Belum Diputuskan)

### Keputusan `RULE-01` (Potensi Irisan dengan Topik 2: *Java Naming Convention DSL*)
Berdasarkan tabel pembagian topik Kelas 2C, **Topik 2** (*Java Naming Convention DSL* — Sulthan) secara khusus memvalidasi penamaan *class*, *method*, *variable*, dan *constant*. Oleh karena itu, keputusan terkait `RULE-01` disimpan dulu dengan dua opsi:

- **Opsi 1 (Disarankan — Murni Struktur Class, Bebas Overlap):**
  - Menghapus validasi gaya penamaan (`UpperCamelCase`, `lowerCamelCase`, `CONSTANT_CASE`) dari ruang lingkup DSL ini.
  - Mengganti `RULE-01` dengan **Validasi Struktur Deklarasi & Pewarisan (*Inheritance*) Class (Oracle JLS §8.1)**:
    1. Top-level *class* hanya boleh memakai *access modifier* `public` atau *package-private* (tidak boleh `private`, `protected`, atau `static` — JLS §8.1.1).
    2. *Class* tidak boleh `extends` dirinya sendiri (`class A extends A` — JLS §8.1.4).
    3. Daftar `implements` tidak boleh memiliki *interface* duplikat (`implements Serializable, Serializable` — JLS §8.1.5).
  - *Konsekuensi:* Jika dipilih, teks di `README.md` Bagian 2 (poin konvensi penamaan) juga perlu disesuaikan agar konsisten.

- **Opsi 2 (Tetap Sesuai Instruksi Awal):**
  - Mempertahankan `RULE-01` untuk pengecekan `UpperCamelCase` (*class*), `lowerCamelCase` (*field* & *method*), dan `CONSTANT_CASE` (konstanta `static final`) mengacu pada Google Java Style Guide §5.2.
  - Posisikan secara eksplisit di dokumentasi bahwa fokus utama tetap pada struktur & organisasi *class* (`RULE-02` s.d. `RULE-10`), sedangkan `RULE-01` hanya pengecekan dasar pendukung.

---

## 3. Pengingat Batas Ruang Lingkup terhadap Topik Lain (Kelas 2C)

Agar proyek tetap tajam dan tidak tumpang tindih dengan kelompok lain:
- **vs Topik 1 (Clean Code Analyzer):** Fokus kita pada struktur formal & tata letak deklarasi *class*, bukan prinsip Clean Code umum.
- **vs Topik 2 (Java Naming Convention):** Lihat catatan keputusan `RULE-01` di atas.
- **vs Topik 3 (Method Complexity Analyzer):** Tidak menganalisis jumlah parameter, statement, atau percabangan di dalam *body method* (hanya mengecek keberadaan `{ ... }` dan *signature*).
- **vs Topik 4 (Code Documentation Validator):** Tidak memvalidasi kelengkapan Javadoc/komentar dokumentasi (komentar diabaikan oleh *lexer*).
- **vs Topik 5 (Code Formatting Validator):** Tidak memvalidasi indentasi, panjang baris, atau *whitespace*.
- **vs Topik 7 (Code Smell Detection):** Tidak memvalidasi metrik *Long Method*, *Large Class*, atau *Duplicate Code* di dalam *body*, melainkan duplikasi deklarasi/signature sesuai JLS.

---

## 4. Langkah Berikutnya
- [ ] Putuskan **Opsi 1** atau **Opsi 2** untuk `RULE-01`.
- [ ] Lengkapi Bagian 3 (`Praktik atau Standar Acuan`) di `README.md` dan tulis `docs/rancangan-dsl.md` sesuai Rubrik Poin 1 kategori **Sangat Baik**.
- [ ] Finalisasi `grammar.lark` dan implementasikan `main.py`.
- [ ] Jalankan pengujian dan dokumentasikan output aktual di `test_cases/test_cases.md`.
- [ ] Lengkapi seluruh bagian `README.md` dan verifikasi `git status` sebelum Pull Request.

# Class Structure Validator DSL

## 1. Identitas Proyek
- **Nama DSL:** Class Structure Validator DSL (`class-structure-validator`)
- **Anggota Kelompok:**
  - `Ismail Basyir Muthahhar  (251524072)`
  - `Rafy Ahmad Mustawan      (251524084)`
- **Kelas:** 2C
- **Topik DSL:** Validasi struktur, urutan deklarasi, konvensi penamaan, modifier, enkapsulasi, dan aturan semantik pada definisi *class* berorientasi objek (bergaya Java).

---

## 2. Latar Belakang dan Tujuan

### Latar Belakang
Dalam pengembangan perangkat lunak berorientasi objek (*Object-Oriented Programming*), khususnya pada bahasa bergaya Java, kualitas dan keterbacaan kode sangat dipengaruhi oleh keteraturan struktur *class*. Dalam praktik pengembangan perangkat lunak, permasalahan struktur *class* umumnya terbagi ke dalam dua lapisan utama:

1. **Kepatuhan terhadap konvensi organisasi dan gaya struktur *class*:**
   - Urutan deklarasi anggota *class* yang tidak konsisten (pencampuran antara `static` field, *instance* field, *constructor*, dan *method*).
   - Ketidakteraturan urutan visibilitas field (`public`, `protected`, *package-private*, `private`) serta pelanggaran enkapsulasi berupa field non-konstanta yang dideklarasikan `public`.
   - Ketidaksesuaian konvensi penamaan untuk *class* (`UpperCamelCase`), field dan *method* (`lowerCamelCase`), serta konstanta `static final` (`CONSTANT_CASE`).
   - *Overloaded methods* yang tersebar dan tidak dikelompokkan secara berurutan.
   Aturan konvensi semacam ini tidak diperiksa oleh *compiler* standar dan rawan terlewat apabila hanya mengandalkan *code review* manual.

2. **Validitas struktural dan semantik statis formal:**
   - Kesalahan penggunaan *modifier* (duplikasi *modifier*, kombinasi *access modifier* ganda, urutan *modifier* yang menyalahi konvensi, serta konflik semantik antara `abstract` dan `final`).
   - Kesalahan deklarasi anggota, seperti nama *constructor* yang tidak cocok dengan nama *class*, duplikasi nama field atau *signature* *constructor*/*method*, serta *method* `abstract` yang berada di *class* non-`abstract` atau justru memiliki *body*.
   Apabila struktur *class* ingin diperiksa secara ringan dan mandiri (*standalone*) tanpa harus menjalankan kompilasi penuh menggunakan JDK/`javac`, aturan formal tersebut tetap harus ditegakkan langsung oleh validator.

Dari sudut pandang **Programming Language Pragmatics (PLP)**, permasalahan di atas sangat tepat diselesaikan dengan membangun sebuah **Domain-Specific Language (DSL)** khusus validasi struktur *class*. Dengan pendekatan DSL, ruang lingkup bahasa dapat difokuskan secara sempit pada struktur deklarasi *class* (tanpa harus menganalisis logika eksekusi di dalam *body method*). Selain itu, pendekatan ini memisahkan secara tegas antara **aturan sintaks** yang didefinisikan melalui *Context-Free Grammar* (CFG) dan **aturan semantik statis/kontekstual** yang tidak dapat diungkapkan oleh CFG murni (seperti duplikasi pengenal, kesesuaian nama *constructor* dengan *class*, maupun keterurutan antar-anggota), sehingga ditangani secara terstruktur pada tahap *Semantic Analysis*.

### Tujuan
Pengembangan **Class Structure Validator DSL** ini bertujuan untuk:
1. Merancang *grammar* DSL yang ringkas dan terstruktur untuk memodelkan deklarasi struktur *class* bergaya Java beserta anggotanya (field, *constructor*, dan *method*).
2. Menerapkan tahap *Semantic Analysis* mandiri berbasis Python dan Lark yang menyatukan validasi aturan formal struktur *class* dan konvensi organisasi kode berdasarkan standar industri yang dapat dipertanggungjawabkan.
3. Menyediakan validator berbasis CLI (*Command-Line Interface*) yang mampu mendeteksi kesalahan sintaks maupun pelanggaran semantik secara otomatis beserta keterangan aturan dan nomor baris untuk membantu proses pemeriksaan kode.
4. Memverifikasi ketepatan *grammar* dan aturan validasi melalui serangkaian kasus uji (*test cases*) valid dan tidak valid yang merepresentasikan berbagai skenario pelanggaran struktur *class*.

---

## 3. Praktik atau Standar Acuan

Penyusunan *grammar* dan aturan validasi pada DSL ini mengacu pada empat sumber resmi di ekosistem Java. Masing-masing dipakai untuk bagian aturan yang berbeda, mulai dari susunan anggota *class*, gaya penulisan, aturan formal bahasa, sampai cara pengecekannya pada *static analysis*.

### 3.1 Oracle Code Conventions for the Java Programming Language (§3.1.3 & §10.1)
- **Nama standar/praktik:** Code Conventions for the Java Programming Language, bagian *Class and Interface Declarations* (§3.1.3) dan *Providing Access to Instance and Class Variables* (§10.1).
- **Sumber referensi:**
  - https://www.oracle.com/java/technologies/javase/codeconventions-fileorganization.html
  - https://www.oracle.com/java/technologies/javase/codeconventions-programmingpractices.html
- **Ruang lingkup & prinsip:** Mengatur tata letak isi berkas dan deklarasi *class* Java supaya kode lebih konsisten saat dibaca, serta menjaga prinsip enkapsulasi pada pemrograman berorientasi objek.
- **Ketentuan yang digunakan:**
  - Urutan deklarasi anggota *class* (§3.1.3): `static` field, lalu *instance* field, lalu *constructor*, kemudian *method*.
  - Urutan visibilitas field (§3.1.3): `public`, `protected`, *package-private* (tanpa modifier akses), lalu `private`.
  - Enkapsulasi field (§10.1): field yang bukan konstanta (`static final`) tidak boleh menggunakan `public` agar akses data tetap lewat *method*.
- **Alasan pemilihan acuan:** Dokumen ini adalah konvensi resmi dari pembuat bahasa Java (Sun Microsystems/Oracle). Aturan urutan anggota *class* dan enkapsulasi di dalamnya masih dipakai sebagai rujukan utama di banyak proyek Java dan *linter*.

### 3.2 Google Java Style Guide (§3.4.2 & §5.2)
- **Nama standar/praktik:** Google Java Style Guide, bagian *Ordering Class Contents* (§3.4.2) dan *Rules by Identifier Type* (§5.2).
- **Sumber referensi:** https://google.github.io/styleguide/javaguide.html
- **Ruang lingkup & prinsip:** Panduan penulisan kode Java modern yang digunakan Google pada proyek tim berskala besar, dengan fokus pada kerapian pengelompokan anggota *class* dan konsistensi penamaan.
- **Ketentuan yang digunakan:**
  - Pengelompokan *overloads* (§3.4.2.1 *Overloads: never split*): *constructor* dan *overloaded methods* (nama sama, parameter berbeda) harus ditulis berurutan tanpa diselingi anggota *class* lain.
  - Konvensi penamaan (§5.2): nama *class* memakai `UpperCamelCase` (§5.2.2), nama *method* dan *field* memakai `lowerCamelCase` (§5.2.3 & §5.2.5), sedangkan konstanta `static final` memakai `CONSTANT_CASE` (§5.2.4).
- **Alasan pemilihan acuan:** Konvensi Oracle sebelumnya tidak secara khusus melarang pemisahan *overloaded methods* dan aturan penamaannya tidak serinci Google. Panduan ini dipilih untuk melengkapi bagian pengelompokan *overload* serta pola penamaan yang lebih jelas untuk dicek otomatis.

### 3.3 Oracle Java Language Specification (JLS Chapter 8: Classes)
- **Nama standar/praktik:** The Java Language Specification (Java SE 21 Edition), Chapter 8: *Classes* (§8.1, §8.3, §8.4, §8.8).
- **Sumber referensi:** https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html
- **Ruang lingkup & prinsip:** Spesifikasi resmi bahasa Java yang menetapkan aturan sintaks dan semantik statis agar deklarasi sebuah *class* sah secara bahasa.
- **Ketentuan yang digunakan:**
  - Aturan *modifier* (§8.1.1, §8.3.1, §8.4.3, §8.8.3): tidak boleh ada *modifier* yang ditulis dua kali, tidak boleh ada lebih dari satu *access modifier*, urutan *modifier* mengikuti anjuran JLS (`access` → `abstract`/`static` → `final`), dan `abstract` tidak boleh digabung dengan `final`.
  - Aturan *constructor* (§8.8 & §8.8.2): nama *constructor* harus sama dengan nama *class*, dan tidak boleh ada dua *constructor* dengan susunan parameter yang sama.
  - Keunikan field dan *method* (§8.3 & §8.4.2): tidak boleh ada dua field bernama sama, dan tidak boleh ada dua *method* dengan nama serta urutan tipe parameter yang sama dalam satu *class*.
  - Aturan *method* `abstract` (§8.1.1.1, §8.4.3.1, §8.4.7): *method* `abstract` hanya boleh ada di dalam `abstract class` dan ditulis tanpa *body* (diakhiri `;`), sedangkan *method* non-`abstract` wajib punya *body* `{ ... }`.
- **Alasan pemilihan acuan:** Karena validator ini berjalan sendiri menggunakan Python dan Lark tanpa `javac`, aturan formal struktur *class* dari JLS perlu ikut dicek supaya input yang secara bahasa salah bisa langsung terdeteksi.

### 3.4 Checkstyle Standard Checks
- **Nama standar/praktik:** Checkstyle Static Code Analysis (`DeclarationOrder`, `ModifierOrder`, `VisibilityModifier`, `OverloadMethodsDeclarationOrder`).
- **Sumber referensi:**
  - `DeclarationOrder`: https://checkstyle.sourceforge.io/checks/coding/declarationorder.html
  - `ModifierOrder`: https://checkstyle.sourceforge.io/checks/modifier/modifierorder.html
  - `VisibilityModifier`: https://checkstyle.sourceforge.io/checks/design/visibilitymodifier.html
  - `OverloadMethodsDeclarationOrder`: https://checkstyle.sourceforge.io/checks/coding/overloadmethodsdeclarationorder.html
- **Ruang lingkup & prinsip:** *Tool* analisis statis (*static analysis*) untuk Java yang mengecek aturan gaya dan struktur kode secara otomatis lewat AST (*Abstract Syntax Tree*).
- **Ketentuan yang digunakan:**
  - `DeclarationOrder`: pengecekan urutan `static` field → *instance* field → *constructor* → *method*, serta urutan visibilitas field.
  - `ModifierOrder`: pengecekan urutan penulisan *modifier* sesuai anjuran JLS.
  - `VisibilityModifier`: pengecekan larangan field non-konstanta bersifat `public`.
  - `OverloadMethodsDeclarationOrder`: pengecekan agar *overloaded methods* tidak terpisah oleh *method* lain.
- **Alasan pemilihan acuan:** Tiga acuan pertama berupa dokumen panduan tertulis. Checkstyle dijadikan contoh praktik di industri untuk memastikan aturan-aturan tersebut memang bisa diterjemahkan langsung ke pengecekan AST dan pelaporan nomor baris.

---

### 3.5 Keterkaitan Standar Acuan dengan Grammar dan Rules

Pemilihan empat acuan di atas dibagi sesuai fungsinya: **JLS Chapter 8** menangani aturan sah/tidaknya struktur *class*, **Oracle Code Conventions** mengatur urutan deklarasi dan enkapsulasi, **Google Java Style Guide** melengkapi aturan pengelompokan *overload* serta penamaan, dan **Checkstyle** menjadi acuan penerapan pengecekannya di *semantic analysis*.

| Kode Rule | Aturan Validasi | Standar Acuan | Bagian Grammar Terkait (`grammar.lark`) |
| :---: | :--- | :--- | :--- |
| **RULE-01** | Konvensi penamaan: `UpperCamelCase` (*class*), `lowerCamelCase` (field & *method*), `CONSTANT_CASE` (konstanta `static final`) | Google Java Style Guide §5.2 | `class_decl` (`IDENT`), `field_decl` (`modifiers`, `IDENT`), `method_decl` (`IDENT`) |
| **RULE-02** | Tidak ada *modifier* duplikat, tidak ada *access modifier* ganda, dan urutan *modifier* sesuai (`access` → `abstract`/`static` → `final`) | Oracle JLS §8.1.1, §8.3.1, §8.4.3, §8.8.3; Checkstyle `ModifierOrder` | `modifiers: modifier*` pada `class_decl`, `field_decl`, `constructor_decl`, `method_decl` |
| **RULE-03** | *Modifier* `abstract` dan `final` tidak boleh dipakai bersamaan | Oracle JLS §8.1.1.2, §8.4.3.1, §8.4.3.3 | `modifiers` (`mod_abstract`, `mod_final`) pada `class_decl` & `method_decl` |
| **RULE-04** | Urutan anggota *class*: `static` field → *instance* field → *constructor* → *method* | Oracle Code Conventions §3.1.3; Checkstyle `DeclarationOrder` | `class_body` (urutan `field_decl`, `constructor_decl`, `method_decl`) |
| **RULE-05** | Urutan visibilitas field: `public` → `protected` → *package-private* → `private` | Oracle Code Conventions §3.1.3; Checkstyle `DeclarationOrder` | `field_decl` (`modifiers`: `mod_public`, `mod_protected`, `mod_private`, atau kosong) |
| **RULE-06** | Field non-konstanta (bukan `static final`) tidak boleh `public` | Oracle Code Conventions §10.1; Checkstyle `VisibilityModifier` | `field_decl` (`modifiers`: `mod_public`, `mod_static`, `mod_final`) |
| **RULE-07** | Nama *constructor* harus sama dengan nama *class* dan tidak boleh ada duplikasi *signature* *constructor* | Oracle JLS §8.8, §8.8.2 | `class_decl` (`IDENT`) dan `constructor_decl` (`IDENT`, `param_list?`) |
| **RULE-08** | Tidak boleh ada duplikasi nama field atau duplikasi *signature* *method* dalam satu *class* | Oracle JLS §8.3, §8.4.2 | `field_decl` (`IDENT`), `method_decl` (`IDENT`, `param_list?`, `type_spec`) |
| **RULE-09** | *Method* `abstract` hanya boleh di `abstract class` tanpa *body* (`;`); *method* non-`abstract` wajib punya *body* `{ ... }` | Oracle JLS §8.1.1.1, §8.4.3.1, §8.4.7 | `class_decl` (`modifiers`), `method_decl` (`modifiers`, `(block \| ";")`) |
| **RULE-10** | *Overloaded methods* harus ditulis berurutan tanpa diselingi anggota lain | Google Java Style Guide §3.4.2.1; Checkstyle `OverloadMethodsDeclarationOrder` | `class_body` (urutan `method_decl` berdasarkan `IDENT`) |

## 4. Rancangan DSL
*(Akan dilengkapi pada tahap dokumentasi & implementasi)*

## 5. Grammar DSL
*(Akan dilengkapi pada tahap dokumentasi & implementasi)*

## 6. Rules dan Semantic Analysis
*(Akan dilengkapi pada tahap dokumentasi & implementasi)*

## 7. Implementasi
*(Akan dilengkapi pada tahap dokumentasi & implementasi)*

## 8. Pengujian
*(Akan dilengkapi pada tahap pengujian)*

## 9. Kesimpulan
*(Akan dilengkapi setelah pengujian selesai)*

## 10. Referensi
*(Akan dilengkapi setelah seluruh acuan didokumentasikan)*

# Class Structure Validator DSL

## 1. Identitas Proyek
- **Nama DSL:** Class Structure Validator DSL (`class-structure-validator`)
- **Anggota Kelompok:**
  - `Ismail Basyir Muthahhar  (251524072)`
  - `Rafy Ahmad Mustawan      (251524084)`
- **Kelas:** 2C
- **Topik DSL:** Validasi struktur, urutan deklarasi, modifier, enkapsulasi, dan aturan semantik pada definisi *class* berorientasi objek (bergaya Java).

---

## 2. Latar Belakang dan Tujuan

### Latar Belakang
Dalam pengembangan perangkat lunak berorientasi objek (*Object-Oriented Programming*), khususnya pada bahasa bergaya Java, kualitas dan keterbacaan kode sangat dipengaruhi oleh keteraturan struktur *class*. Dalam praktik pengembangan perangkat lunak, permasalahan struktur *class* umumnya terbagi ke dalam dua lapisan utama:

1. **Kepatuhan terhadap konvensi organisasi dan gaya struktur *class*:**
   - Urutan deklarasi anggota *class* yang tidak konsisten (pencampuran antara `static` field, *instance* field, *constructor*, dan *method*).
   - Ketidakteraturan urutan visibilitas field (`public`, `protected`, *package-private*, `private`) serta pelanggaran enkapsulasi berupa field non-konstanta yang dideklarasikan `public`.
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

Penyusunan *grammar* dan aturan validasi pada DSL ini mengacu pada tiga sumber resmi di ekosistem Java. Masing-masing dipakai untuk bagian aturan yang berbeda, mulai dari susunan anggota *class*, aturan formal bahasa, sampai cara pengecekannya pada *static analysis*.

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

### 3.2 Oracle Java Language Specification (JLS Chapter 8: Classes)
- **Nama standar/praktik:** The Java Language Specification (Java SE 21 Edition), Chapter 8: *Classes* (§8.1, §8.3, §8.4, §8.8).
- **Sumber referensi:** https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html
- **Ruang lingkup & prinsip:** Spesifikasi resmi bahasa Java yang menetapkan aturan sintaks dan semantik statis agar deklarasi sebuah *class* sah secara bahasa.
- **Ketentuan yang digunakan:**
  - Aturan *modifier* (§8.1.1, §8.3.1, §8.4.3, §8.8.3): tidak boleh ada *modifier* yang ditulis dua kali, tidak boleh ada lebih dari satu *access modifier*, urutan *modifier* mengikuti anjuran JLS (`access` → `abstract`/`static` → `final`), dan `abstract` tidak boleh digabung dengan `final`.
  - Aturan *constructor* (§8.8 & §8.8.2): nama *constructor* harus sama dengan nama *class*, dan tidak boleh ada dua *constructor* dengan susunan parameter yang sama.
  - Keunikan field dan *method* (§8.3 & §8.4.2): tidak boleh ada dua field bernama sama, dan tidak boleh ada dua *method* dengan nama serta urutan tipe parameter yang sama dalam satu *class*.
  - Aturan *method* `abstract` (§8.1.1.1, §8.4.3.1, §8.4.7): *method* `abstract` hanya boleh ada di dalam `abstract class` dan ditulis tanpa *body* (diakhiri `;`), sedangkan *method* non-`abstract` wajib punya *body* `{ ... }`.
- **Alasan pemilihan acuan:** Karena validator ini berjalan sendiri menggunakan Python dan Lark tanpa `javac`, aturan formal struktur *class* dari JLS perlu ikut dicek supaya input yang secara bahasa salah bisa langsung terdeteksi.

### 3.3 Checkstyle Standard Checks
- **Nama standar/praktik:** Checkstyle Static Code Analysis (`DeclarationOrder`, `ModifierOrder`, `VisibilityModifier`).
- **Sumber referensi:**
  - `DeclarationOrder`: https://checkstyle.sourceforge.io/checks/coding/declarationorder.html
  - `ModifierOrder`: https://checkstyle.sourceforge.io/checks/modifier/modifierorder.html
  - `VisibilityModifier`: https://checkstyle.sourceforge.io/checks/design/visibilitymodifier.html
- **Ruang lingkup & prinsip:** *Tool* analisis statis (*static analysis*) untuk Java yang mengecek aturan gaya dan struktur kode secara otomatis lewat AST (*Abstract Syntax Tree*).
- **Ketentuan yang digunakan:**
  - `DeclarationOrder`: pengecekan urutan `static` field → *instance* field → *constructor* → *method*, serta urutan visibilitas field.
  - `ModifierOrder`: pengecekan urutan penulisan *modifier* sesuai anjuran JLS.
  - `VisibilityModifier`: pengecekan larangan field non-konstanta bersifat `public`.
- **Alasan pemilihan acuan:** Dua acuan pertama berupa dokumen panduan tertulis. Checkstyle dijadikan contoh praktik di industri untuk memastikan aturan-aturan tersebut memang bisa diterjemahkan langsung ke pengecekan AST dan pelaporan nomor baris.

---

### 3.4 Keterkaitan Standar Acuan dengan Grammar dan Rules

Pemilihan tiga acuan di atas dibagi sesuai fungsinya: **JLS Chapter 8** menangani aturan sah/tidaknya struktur *class*, **Oracle Code Conventions** mengatur urutan deklarasi dan enkapsulasi, dan **Checkstyle** menjadi acuan penerapan pengecekannya di *semantic analysis*.

| Kode Rule | Aturan Validasi | Standar Acuan | Bagian Grammar Terkait (`grammar.lark`) |
| :---: | :--- | :--- | :--- |
| **RULE-01** | Tidak ada *modifier* duplikat, tidak ada *access modifier* ganda, dan urutan *modifier* sesuai (`access` → `abstract`/`static` → `final`) | Oracle JLS §8.1.1, §8.3.1, §8.4.3, §8.8.3; Checkstyle `ModifierOrder` | `modifiers: modifier*` pada `class_decl`, `field_decl`, `constructor_decl`, `method_decl` |
| **RULE-02** | *Modifier* `abstract` dan `final` tidak boleh dipakai bersamaan | Oracle JLS §8.1.1.2, §8.4.3.1, §8.4.3.3 | `modifiers` (`mod_abstract`, `mod_final`) pada `class_decl` & `method_decl` |
| **RULE-03** | Urutan anggota *class*: `static` field → *instance* field → *constructor* → *method* | Oracle Code Conventions §3.1.3; Checkstyle `DeclarationOrder` | `class_body` (urutan `field_decl`, `constructor_decl`, `method_decl`) |
| **RULE-04** | Urutan visibilitas field: `public` → `protected` → *package-private* → `private` | Oracle Code Conventions §3.1.3; Checkstyle `DeclarationOrder` | `field_decl` (`modifiers`: `mod_public`, `mod_protected`, `mod_private`, atau kosong) |
| **RULE-05** | Field non-konstanta (bukan `static final`) tidak boleh `public` | Oracle Code Conventions §10.1; Checkstyle `VisibilityModifier` | `field_decl` (`modifiers`: `mod_public`, `mod_static`, `mod_final`) |
| **RULE-06** | Nama *constructor* harus sama dengan nama *class* dan tidak boleh ada duplikasi *signature* *constructor* | Oracle JLS §8.8, §8.8.2 | `class_decl` (`IDENT`) dan `constructor_decl` (`IDENT`, `param_list?`) |
| **RULE-07** | Tidak boleh ada duplikasi nama field atau duplikasi *signature* *method* dalam satu *class* | Oracle JLS §8.3, §8.4.2 | `field_decl` (`IDENT`), `method_decl` (`IDENT`, `param_list?`, `type_spec`) |
| **RULE-08** | *Method* `abstract` hanya boleh di `abstract class` tanpa *body* (`;`); *method* non-`abstract` wajib punya *body* `{ ... }` | Oracle JLS §8.1.1.1, §8.4.3.1, §8.4.7 | `class_decl` (`modifiers`), `method_decl` (`modifiers`, `(block \| ";")`) |

## 4. Rancangan DSL

### 4.1 Gambaran Umum
Class Structure Validator DSL adalah bahasa deklaratif untuk menuliskan **kerangka (*skeleton*) sebuah *class* bergaya Java**, yaitu nama *class*, field, *constructor*, dan *method* beserta *modifier*-nya. Program DSL tidak dieksekusi. Ia diperiksa oleh validator yang melaporkan apakah struktur *class* sesuai dengan 8 rule (RULE-01 s.d. RULE-08) yang bersumber dari Oracle Code Conventions, JLS Chapter 8, dan Checkstyle.

### 4.2 Ruang Lingkup
| Termasuk (*in scope*) | Tidak termasuk (*out of scope*) |
| :--- | :--- |
| Satu atau lebih deklarasi `class` per berkas | `interface`, `enum`, `record`, *nested/inner class* |
| Field (dengan *modifier*, tipe, dan *initializer* opsional) | *Generics*, *annotation*, `extends`/`implements`, `package`/`import` |
| *Constructor* dan *method* beserta parameter | Analisis isi *body* *method* (logika, ekspresi, alur kontrol) |
| *Modifier*: `public`, `protected`, `private`, `static`, `final`, `abstract` | *Modifier* lain (`synchronized`, `volatile`, `native`, dst.) |
| Tipe: primitif dan nama *class* | Pengecekan keberadaan tipe |

**Alasan:** seluruh rule hanya bergantung pada *struktur deklarasi*, bukan perilaku program. *Body* *method* diperlakukan sebagai blok buram (*opaque block*) berisi kurung kurawal seimbang. Ini menjaga *grammar* tetap ringkas dan fokus pada domain.

### 4.3 Paradigma dan Pendekatan
DSL ini adalah **DSL eksternal** (memiliki sintaks sendiri dan diurai oleh parser sendiri), dengan sintaks yang sengaja dibuat mirip Java agar mudah dibaca dan ditulis. Pemrosesannya terdiri atas dua lapis:

- **Lapisan sintaks (CFG):** memastikan teks mengikuti bentuk deklarasi yang sah. Dikerjakan oleh *grammar* Lark.
- **Lapisan semantik statis:** memeriksa hal yang tidak dapat diungkapkan CFG, seperti duplikasi nama, kecocokan nama *constructor* dengan *class*, urutan anggota, dan konsistensi *modifier*. Dikerjakan oleh *Semantic Analyzer* terhadap AST.

### 4.4 Elemen Bahasa

| Elemen | Bentuk umum | Contoh |
| :--- | :--- | :--- |
| Class | `modifiers class IDENT { member* }` | `public abstract class Shape { ... }` |
| Field | `modifiers type IDENT (= literal)? ;` | `private static int count;` |
| Constructor | `modifiers IDENT ( params? ) block` | `public Shape(String name) { }` |
| Method | `modifiers type IDENT ( params? ) (block \| ;)` | `public abstract double area();` |
| Parameter | `type IDENT`, dipisah koma | `int width, int height` |
| Komentar | `// ...` dan `/* ... */` (diabaikan) | `// field utama` |

Satu `class_body` berisi anggota (`field_decl`, `constructor_decl`, `method_decl`) dalam **urutan bebas**. *Grammar* sengaja tidak memaksakan urutan, karena urutan yang salah harus dilaporkan sebagai *pelanggaran rule* (RULE-03, RULE-04), bukan sebagai *syntax error*.

### 4.5 Contoh Program DSL

**Input valid:**
```java
public abstract class Shape {
    public static final int MAX_SIDES = 10;

    protected String name;
    private int id;

    public Shape(String name) { }
    public Shape(String name, int id) { }

    public abstract double area();
    public void describe() { }
    public void describe(String prefix) { }
}
```

**Input dengan pelanggaran:**
```java
public class Shape {
    public int total;                // RULE-05: field non-konstanta bersifat public
    private public int code;         // RULE-01: access modifier ganda
    public void run() { }
    private int id;                  // RULE-03: field setelah method

    public Shpe() { }                // RULE-06: nama constructor != nama class
    public void run() { }            // RULE-07: signature method duplikat
    public abstract void draw();     // RULE-08: abstract di class non-abstract
}
```

### 4.6 Keluaran Validator
Validator berjalan lewat CLI dan menampilkan satu baris per temuan dengan format:

```
<berkas>:<baris>: [<KODE-RULE>] <pesan>
```

Contoh keluaran untuk input pelanggaran di atas:
```
sample.cls:2: [RULE-05] Field non-konstanta 'total' tidak boleh public
sample.cls:3: [RULE-01] Access modifier ganda pada field 'code'
sample.cls:5: [RULE-03] Field 'id' dideklarasikan setelah method
sample.cls:7: [RULE-03] Constructor 'Shpe' dideklarasikan setelah method
sample.cls:7: [RULE-06] Nama constructor 'Shpe' harus sama dengan nama class 'Shape'
sample.cls:8: [RULE-07] Method 'run()' sudah dideklarasikan sebelumnya
sample.cls:9: [RULE-08] Method abstract 'draw' hanya boleh berada di abstract class
```

Di akhir ditampilkan ringkasan jumlah pelanggaran. *Exit code* bernilai `0` bila valid dan `1` bila ada pelanggaran atau *syntax error*, sehingga mudah dipakai dalam skrip atau CI.

Dua kategori kesalahan dibedakan:

| Kategori | Tahap | Contoh |
| :--- | :--- | :--- |
| ***Syntax error*** | Parsing (Lark) | Kurung kurawal tidak tertutup, `;` hilang |
| **Pelanggaran rule** | *Semantic Analysis* | RULE-01 s.d. RULE-08 |

Jika terjadi *syntax error*, analisis semantik tidak dijalankan. Jika parsing berhasil, **semua** pelanggaran dikumpulkan dan dilaporkan sekaligus (tidak berhenti pada temuan pertama).

### 4.7 Arsitektur dan Alur Pemrosesan

```
  berkas .cls
      │
      ▼
 [1] Parsing (Lark + grammar.lark)  ──► syntax error → laporkan, selesai
      │ parse tree
      ▼
 [2] Transformasi ke AST (Transformer)
      │ ClassNode, FieldNode, ConstructorNode, MethodNode (+ nomor baris)
      ▼
 [3] Semantic Analysis (RULE-01 … RULE-08)
      │ daftar Violation(rule, baris, pesan)
      ▼
 [4] Reporter CLI  ──► cetak laporan + exit code
```

| Modul | Tanggung jawab |
| :--- | :--- |
| `grammar.lark` | Definisi sintaks DSL |
| `parser` | Memuat *grammar*, menghasilkan *parse tree*, menangkap *syntax error* |
| `ast` / *transformer* | Mengubah *parse tree* menjadi node AST yang menyimpan nomor baris |
| `rules` | Satu fungsi/kelas per rule, masing-masing menghasilkan `Violation` |
| `analyzer` | Menjalankan semua rule atas AST dan mengumpulkan hasil |
| `cli` | Membaca argumen, memanggil *pipeline*, mencetak laporan |

### 4.8 Keputusan Desain Utama
1. **Sintaks mirip Java.** Mengurangi kurva belajar dan memudahkan menyalin kerangka *class* nyata.
2. **Grammar permisif, rule ketat.** Urutan anggota dan urutan *modifier* diterima oleh *grammar* (`modifier*`, `member*`), lalu diperiksa pada *semantic analysis*. Dengan begitu pelanggaran urutan menghasilkan pesan yang jelas, bukan sekadar *syntax error*.
3. ***Body* *method* opaque.** Hanya kurung kurawal seimbang yang dicek, sehingga validator tidak berubah menjadi parser Java penuh.
4. **Satu rule, satu modul.** Setiap rule independen dan mudah diuji, sehingga pemetaan ke tabel RULE-01 s.d. RULE-08 dan ke *test case* menjadi langsung.
5. **Lapor semua pelanggaran sekaligus.** Lebih berguna daripada berhenti pada kesalahan pertama.
6. **Nomor baris dari parser.** Lark menyimpan `meta.line`, dipakai untuk melaporkan lokasi pelanggaran.

### 4.9 Asumsi dan Batasan
- Input berupa berkas teks berisi satu atau lebih *class* tingkat atas, tanpa *nesting*. Rule RULE-06 dan RULE-07 berlaku per *class*.
- Keunikan *method* (RULE-07) ditentukan oleh **nama + urutan tipe parameter** (sesuai JLS §8.4.2), sehingga *return type* tidak ikut dihitung.
- Tipe tidak diverifikasi keberadaannya (tidak ada *symbol table* lintas *class*).
- Isi *body* *method* tidak dianalisis.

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

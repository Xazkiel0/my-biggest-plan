# Prinsip Penting Dulu (jangan dilewati)

> **File pendukung bukan untuk mempercantik dokumen, tapi untuk mengurangi asumsi.**

Kalau asumsi terlalu banyak:

- ERD salah
    
- logic bocor
    
- UX meleset
    
- scope melebar diam-diam
    

Maka setiap file ini punya **fungsi spesifik**.

---

# 1. SOP / FLOW KERJA

### Tujuan file ini

👉 Memahami **proses nyata di lapangan**, bukan proses ideal versi klien.

### Ekspektasi isi (REALISTIS, bukan rapi)

Minimal harus menjawab:

1. Siapa melakukan apa?
    
2. Urutannya bagaimana?
    
3. Ada keputusan di mana?
    
4. Output akhirnya apa?
    

### Contoh isi yang VALID (meski jelek formatnya)

Bisa berupa:

- Text WhatsApp
    
- Voice note → kamu rangkum
    
- Dokumen Word berantakan
    
- Coretan flow
    

**Contoh sederhana:**

`1. Customer pesan via WA 2. Admin catat di Excel 3. Jika stok habis, admin konfirmasi ulang 4. Setelah bayar, status diubah manual`

### Cara kamu pakai secara teknis

- Jadi **User Flow**
    
- Jadi **Business Rule**
    
- Jadi **State / Status Logic**
    

### Jika klien tidak punya SOP

➡️ **WAJIB kamu buat versi kasar**, contoh:

`Asumsi Alur: Customer → Order → Pending → Confirmed → Completed`

Lalu minta approval:

> “Mas, sebelum lanjut, alurnya saya asumsikan seperti ini, betul?”

📌 **Tanpa ini, coding kamu pasti refactor.**

---

# 2. Excel / Google Sheet (DATA NYATA)

### Tujuan file ini

👉 Melihat **bentuk data sesungguhnya**, bukan data ideal versi developer.

### Ekspektasi isi

Minimal:

- Kolom
    
- Tipe data
    
- Pola isi (kosong, duplikat, dll)
    

### Contoh sheet valid

|Nama|No HP|Produk|Qty|Status|
|---|---|---|---|---|
|Andi|08xxx|A|2|selesai|
|Budi|-|B|1|pending|

### Kenapa ini KRUSIAL

Dari sini kamu tahu:

- Data wajib / opsional
    
- Validasi apa yang perlu
    
- Relasi antar entitas
    
- Edge case (data kotor)
    

### Cara kamu pakai secara teknis

- Dasar **ERD**
    
- Dasar **Form UI**
    
- Dasar **Validation rule**
    
- Dasar **Migration strategy** (jika ada)
    

### Jika klien tidak punya

➡️ Minta **dummy data 10–20 baris**, atau  
➡️ Kamu buat contoh lalu minta konfirmasi

📌 **ERD tanpa sheet nyata = spekulasi.**

---

# 3. Contoh Sistem Lama (jika ada)

### Tujuan

👉 Menangkap **behavior**, bukan teknologinya.

### Bentuk yang diterima

- Screenshot
    
- Video screen record
    
- URL demo
    
- Akses read-only
    

### Yang kamu cari (bukan UI bagus)

- Button apa saja
    
- Alur klik
    
- Error handling
    
- Limitasi sistem lama
    

### Contoh insight nyata

> “Oh ternyata status ‘selesai’ bisa diubah ulang.”

Ini **langsung jadi rule backend**.

### Cara kamu pakai

- Menentukan **parity fitur**
    
- Menentukan **apa yang dipertahankan**
    
- Menentukan **apa yang boleh diperbaiki**
    

📌 Jangan sok “improve” tanpa izin → **itu scope creep tersembunyi**.

---

# 4. Brand Guideline

### Tujuan

👉 Konsistensi visual & ekspektasi klien

### Ekspektasi isi (minimal)

- Logo
    
- Warna utama
    
- Font (kalau ada)
    
- Tone (formal / santai)
    

### Contoh minimal sudah cukup

- Logo PNG
    
- Hex color
    
- 1 contoh poster / IG
    

### Cara kamu pakai

- Dasar UI
    
- Hindari revisi “kok warnanya beda?”
    

### Jika tidak ada

➡️ Kamu buat default:

- Warna netral
    
- Font sistem
    
- UI clean
    

Lalu tulis eksplisit:

> “Desain menggunakan guideline default karena brand guideline belum tersedia.”

📌 Ini **pelindung dari revisi emosional klien.**

---

# 5. Legal / Regulasi (SERING DIREMEHKAN)

### Tujuan

👉 Menghindari kesalahan fatal, bukan bikin kamu jadi lawyer.

### Ekspektasi isi

- Apakah data sensitif?
    
- Ada regulasi khusus?
    
- Ada kebutuhan audit/log?
    

### Contoh

- Data KTP
    
- Data siswa
    
- Data transaksi
    

### Cara kamu pakai

- Tentukan perlu auth ketat atau tidak
    
- Tentukan logging
    
- Tentukan penyimpanan
    

### Jika klien tidak tahu

➡️ Kamu flag:

> “Jika data X disimpan, ada potensi implikasi legal.”

📌 **Flag ≠ solve**.  
Tugas kamu **menandai risiko**, bukan menyelesaikan hukum.

---

# RANGKUMAN SINGKAT (MENTAL CHECKLIST)

|File|Fungsi Nyata|
|---|---|
|SOP|Menentukan flow & logic|
|Sheet|Menentukan struktur data|
|Sistem lama|Menentukan behaviour|
|Brand|Mengunci ekspektasi visual|
|Legal|Menghindari blunder fatal|
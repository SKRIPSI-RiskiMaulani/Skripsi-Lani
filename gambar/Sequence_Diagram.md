# Sequence Diagram - Alur Proses Klasifikasi Penyakit Daun Paprika

Dokumen ini memuat penjelasan alur interaksi (Sequence Diagram) antar aktor dan komponen sistem saat proses pemindaian dan klasifikasi daun paprika berlangsung.

---

## 1. Alur Proses Klasifikasi (Mermaid.js)

Berikut adalah diagram urutan aktivitas (Sequence Diagram) yang dimodelkan menggunakan Mermaid:

```mermaid
sequenceDiagram
    autonumber
    actor User as Pengguna (User)
    participant Client as Web Frontend (Next.js)
    participant Storage as Supabase Storage
    participant API as Model API (Flask)
    participant DB as Supabase Database

    User->>Client: Unggah gambar / klik Analisis
    Client->>Storage: Unggah file gambar (.jpg / .png)
    Storage-->>Client: Kembalikan URL publik berkas
    Client->>API: POST /predict (file gambar)
    note over API: Preprocessing & Inferensi CNN<br/>(menggunakan model_paprika_final.h5)
    API-->>Client: Kembalikan hasil prediksi & saran penanganan
    Client->>DB: Simpan riwayat klasifikasi (image_url, result, confidence)
    DB-->>Client: Konfirmasi simpan data
    Client-->>User: Tampilkan hasil analisis & saran di layar
```

---

## 2. Penjelasan Detail Setiap Langkah

1. **Unggah Gambar / Klik Analisis:** Pengguna mengambil foto daun paprika atau mengunggah berkas foto dari perangkat ke halaman Web Frontend.
2. **Unggah File Gambar:** Frontend mengirimkan file gambar tersebut ke bucket penyimpanan khusus (`scans` bucket) di Supabase Storage untuk disimpan secara permanen.
3. **Kembalikan URL Publik:** Supabase Storage mengembalikan alamat URL publik dari file yang baru saja diunggah. URL ini nantinya disimpan di database sebagai riwayat penjelajahan.
4. **POST `/predict`:** Web Frontend melakukan HTTP POST request ke server backend Python Flask (`localhost:5000/predict`) dengan melampirkan berkas gambar.
5. **Preprocessing & Inferensi CNN:** 
   - Flask API menerima file gambar tersebut dan menyimpannya sementara.
   - Gambar di-preprocess (resize menjadi 224x224 piksel dan dinormalisasi skalanya ke `[0, 1]`).
   - Model `model_paprika_final.h5` dijalankan untuk memprediksi jenis penyakit daun (`Bacterial_spot`, `Cercospora Leaf Spot`, atau `Healthy`) beserta nilai tingkat keyakinan (confidence).
   - Flask API mencocokkan hasil kelas penyakit dengan metadata penanganan (treatments).
6. **Kembalikan Hasil Prediksi:** Flask API mengembalikan response berformat JSON yang berisi kelas penyakit, tingkat keyakinan, dan metadata saran pengobatan ke Next.js Frontend.
7. **Simpan Riwayat Klasifikasi:** Next.js Frontend menyisipkan record riwayat klasifikasi baru ke dalam tabel `classifications` di Supabase Database (menyimpan `user_id`, `image_url`, `result` penyakit, dan `confidence`).
8. **Konfirmasi Simpan Data:** Supabase Database mengembalikan sinyal konfirmasi bahwa penyimpanan data riwayat pemindaian berhasil dilakukan.
9. **Tampilkan Hasil:** Web Frontend merender hasil prediksi, tingkat akurasi (confidence), dan daftar langkah penanganan penyakit di layar secara visual untuk pengguna.

---

## 3. Model Diagram Draw.io (`mxGraphModel`)

Kami juga menyediakan diagram ini dalam berkas Draw.io interaktif:
* **Lokasi Berkas:** [Sequence_Diagram.drawio](file:///e:/SKRIPSI/Kerin/klasifikasi_paprika/Dokumen/Sequence_Diagram.drawio)

Anda dapat membukanya langsung di VS Code menggunakan ekstensi **Draw.io Integration** atau mengunggahnya ke [diagrams.net](https://diagrams.net) untuk diedit atau diekspor ke format PDF/PNG.

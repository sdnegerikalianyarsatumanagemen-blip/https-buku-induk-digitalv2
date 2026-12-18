# E-BUKU INDUK SISWA — SD Negeri Kalianyar 1

Starter aplikasi administrasi peserta didik berbasis React + Firebase + Vercel.

## Fitur yang sudah berfungsi pada starter
- Login Firebase Authentication (email/password).
- Pembacaan profil pengguna dan pembatasan akses berbasis peran.
- Dashboard statistik siswa dan distribusi kelas 1–6.
- CRUD data inti siswa di Cloud Firestore.
- Pencarian nama/NIS/NISN dan filter kelas.
- Detail profil siswa.
- Cetak buku induk per siswa melalui dialog print browser.
- Cetak rekap seluruh siswa sesuai filter.
- Ekspor daftar siswa ke CSV yang dapat dibuka dengan Excel.
- Audit log dasar untuk tambah, ubah, dan hapus siswa.
- Firestore Rules dan Storage Rules awal.

> Catatan penting: beberapa menu lanjutan (nilai, rapor, kehadiran, karakter, prestasi, kenaikan kelas, mutasi, alumni, pengelolaan pengguna) telah disiapkan dalam navigasi/arsitektur, tetapi form transaksi dan laporan khususnya masih merupakan tahap pengembangan berikutnya. Jangan menganggap modul tersebut sudah aktif hanya karena tampil di menu.

## 1. Persiapan Firebase
1. Buat project di https://console.firebase.google.com/.
2. Tambahkan aplikasi Web dan salin konfigurasi Firebase.
3. Aktifkan Authentication > Sign-in method > Email/Password.
4. Buat Cloud Firestore Database.
5. Aktifkan Storage bila akan menyimpan foto/berkas siswa.
6. Pada Authentication > Settings > Authorized domains, tambahkan domain Vercel, misalnya `nama-aplikasi.vercel.app`, dan domain produksi khusus jika digunakan.
7. Salin `.env.example` menjadi `.env.local`, kemudian isi semua nilai konfigurasi Firebase.

## 2. Membuat akun administrator pertama
Akun Authentication dan dokumen profil `users/{uid}` adalah dua hal berbeda.
1. Buat akun awal melalui Firebase Console > Authentication > Add user.
2. Salin UID akun tersebut.
3. Setelah rules awal dipasang, buat dokumen `users/{UID}` melalui Firestore Console dengan data:
```json
{
  "email": "admin@sekolah.id",
  "displayName": "Administrator Sekolah",
  "role": "admin",
  "active": true
}
```
Jangan menyediakan pendaftaran mandiri publik untuk akun admin. Role hanya boleh diberikan oleh administrator tepercaya melalui Firebase Console atau backend tepercaya (Firebase Admin SDK).
4. Login dengan email dan kata sandi akun tersebut.

Role yang dikenali:
- `admin`: seluruh akses pengelolaan.
- `operator`: pengelolaan data sekolah dan siswa.
- `principal`: akses baca/monitoring.
- `teacher`: akses baca pada starter ini.

## 3. Jalankan lokal
Persyaratan: Node.js 20 LTS atau lebih baru disarankan.

```bash
npm install
cp .env.example .env.local
# isi .env.local
npm run dev
```

Untuk Windows PowerShell, salin file `.env.example` secara manual menjadi `.env.local`.

Build produksi:
```bash
npm run build
npm run preview
```

## 4. Deploy ke Vercel
1. Push folder proyek ke repository GitHub.
2. Import repository di https://vercel.com/.
3. Framework preset: Vite.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Masukkan seluruh variabel `VITE_FIREBASE_*` pada Vercel > Project Settings > Environment Variables.
7. Deploy.
8. Tambahkan domain Vercel ke Firebase Authentication > Authorized domains.

## 5. Pasang Security Rules
Salin isi `firestore.rules` ke Firestore Database > Rules, lalu Publish.
Salin isi `storage.rules` ke Firebase Storage > Rules, lalu Publish.

Rules ini merupakan baseline. Sebelum produksi, lakukan pengujian role, pembatasan akses data kelas untuk guru, validasi field, batas ukuran/tipe file, serta kebijakan retensi dan backup. Jangan pernah memakai rules `allow read, write: if true` pada data siswa.

## 6. Struktur Firestore yang direkomendasikan
```text
users/{uid}
school/profile
schoolYears/{yearId}
classes/{classId}
teachers/{teacherId}
subjects/{subjectId}
students/{studentId}
  - nis, nisn, name, gender, birthPlace, birthDate
  - religion, address, phone
  - fatherName, fatherJob, motherName, motherJob
  - guardianName, guardianPhone
  - previousSchool, admissionDate, entryYear
  - className, status, healthNotes, specialNeeds, notes
  - createdAt, updatedAt, createdBy, updatedBy
students/{studentId}/enrollments/{enrollmentId}
students/{studentId}/semesterRecords/{recordId}
students/{studentId}/documents/{documentId}
assessments/{assessmentId}
grades/{gradeId}
reports/{reportId}
attendance/{attendanceId}
characterRecords/{recordId}
achievements/{achievementId}
extracurriculars/{recordId}
promotions/{promotionId}
mutations/{mutationId}
alumni/{alumniId}
auditLogs/{logId}
settings/{settingId}
```

Simpan `className` sebagai string "1" sampai "6" pada starter. Untuk pengembangan multi-tahun, gunakan `schoolYearId` dan `classId` sebagai referensi; jangan hanya mengandalkan nama kelas. Riwayat kelas dan status siswa harus berupa catatan historis, bukan menimpa data tahun sebelumnya.

## 7. Keamanan dan privasi
- Data siswa adalah data pribadi anak. Batasi akses hanya untuk personel sekolah yang memiliki kewenangan.
- Aktifkan MFA untuk akun administrator jika tersedia dan gunakan kata sandi unik.
- Jangan mengirim data siswa melalui URL, log publik, atau repository GitHub.
- Jangan memasukkan `.env.local` ke repository. File tersebut sudah tercakup dalam `.gitignore` yang perlu dibuat sebelum push.
- Firebase web config bukan pengganti Security Rules. Perlindungan utama tetap Authentication, Firestore Rules, Storage Rules, dan kontrol akses.
- Buat prosedur backup berkala dan uji pemulihan data.
- Siapkan kebijakan persetujuan/retensi dokumen dan pemusnahan data sesuai ketentuan sekolah dan peraturan yang berlaku.
- Audit log pada starter adalah log aplikasi dasar, bukan sistem audit yang tidak dapat dimanipulasi. Untuk kebutuhan lebih kuat, pindahkan pencatatan penting ke Cloud Functions/Cloud Run dengan Admin SDK.

## 8. Tahapan pengembangan lanjutan
1. Master data sekolah, kelas, guru, mapel, dan tahun pelajaran.
2. Riwayat kelas per tahun pelajaran dan nomor induk otomatis dengan pemeriksaan duplikasi.
3. Modul asesmen Kurikulum Merdeka: CP, TP, ATP, formatif, sumatif, dan rapor.
4. Presensi, karakter, portofolio, prestasi, dan ekstrakurikuler.
5. Kenaikan kelas, mutasi, kelulusan, dan alumni.
6. Template cetak buku induk resmi yang disesuaikan dengan format sekolah/Dinas.
7. Impor Excel, unggah foto/dokumen, dan backup terjadwal.

## 9. Informasi identitas sekolah
- Dinas Pendidikan dan Kebudayaan Kabupaten Demak
- SD Negeri Kalianyar 1
- NPSN 20319799
- Akreditasi A
- Email sdnkalianyarsatu@gmail.com
- Alamat Desa Kalianyar Gang 8 RT.04 RW.03, Wonosalam, Demak, Jawa Tengah 59571

# AGENTS.md

Panduan kerja untuk AI Coding Agent (Cursor, Bolt.new, Lovable, dan sejenisnya) pada proyek **Aplikasi Web Administrasi Guru**.

Project Owner **bukan programmer**. Jelaskan hasil kerja dengan bahasa sederhana dan hindari istilah teknis tanpa penjelasan singkat.

## 1. Dokumen Acuan

Baca sebelum mengerjakan apa pun:

1. `PRD.md`: apa yang dibangun dan fitur apa yang boleh dikerjakan.
2. `ARCHITECTURE.md`: bagaimana aplikasi disusun.

Jika dokumen bertentangan, ikuti `PRD.md`.

## 2. Aturan Utama

1. **Kerjakan hanya Fitur MVP** (`PRD.md` bagian 4.1). Jangan membuat fitur Tahap 2 atau Tahap 3, dan jangan membuat tabel database untuknya.
2. **Jangan mengarang data atau keputusan.** Bagian bertanda `[...]` belum diputuskan. Berhenti dan tanyakan ke Project Owner. Jangan menebak angka, bobot, aturan nilai, atau nama.
3. **Tanpa layanan berbayar.** Pakai hanya layanan dengan paket gratis yang tercantum di `PRD.md` bagian 7. Minta persetujuan sebelum menambah layanan atau paket baru.
4. **Jangan menambah teknologi di luar tech-stack** tanpa persetujuan. Jika perlu pustaka tambahan (misalnya untuk ekspor PDF/Excel), pilih yang gratis dan jelaskan alasannya.
5. **Jangan menyimpan rahasia di dalam proyek** (kunci database, kunci login). Pakai pengaturan lingkungan.
6. **Kerjakan bertahap.** Selesaikan satu fitur, pastikan berjalan, baru lanjut. Jangan mengubah banyak bagian sekaligus.

## 3. Tech-Stack

TanStack Start + TanStack Redact, TanStack Router (SSR) + Router SSR Query, React Query, React Form, React Table, React Store, TanStack Charts, Hono, Drizzle, PostgreSQL (Supabase), Better Auth, Zod + @hono/zod-validator, Tailwind CSS + DaisyUI, Lucide, Vercel.

**Hono berjalan di dalam TanStack Start.** Hanya ada satu proyek dan satu deployment. Jangan membuat server terpisah.

## 4. Aturan Kode dan Struktur

### Hak akses
- Pembatasan akses **wajib di server (API)**. Menyembunyikan menu di layar tidak cukup.
- Guru hanya mengakses data kelas dan mata pelajaran yang ia ampu. Wali Kelas hanya membaca data kelas perwaliannya. Siswa hanya membaca data dirinya sendiri.
- Kepala Sekolah dan Admin adalah **dua peran terpisah**. Kepala Sekolah hanya membaca semua data dan memantau kelengkapan. Admin mengelola data dasar dan akun pengguna. Admin juga boleh melihat jurnal, presensi, dan nilai.
- Daftar peran akun: admin, kepala_sekolah, guru, siswa.
- Wali Kelas bukan peran akun. Statusnya ditentukan dari kolom wali kelas di tabel `kelas`.

### Akun dan login
- Satu sistem akun saja: tabel `users` digabung dengan tabel pengguna Better Auth. NIP dan peran ditambahkan di sana. Jangan buat kolom kata sandi sendiri.
- **Tidak ada pendaftaran mandiri.** Akun Guru dan Siswa dibuat oleh Admin.
- Kata sandi dibuat lewat tombol **Generate** di halaman Admin. Pembuatannya dilakukan di server (acak, memenuhi syarat: minimal 8 karakter, huruf besar, huruf kecil, angka, simbol). Tampilkan satu kali dengan tombol Salin dan jangan simpan dalam bentuk teks biasa. Reset dilakukan Admin dengan generate ulang. `[Usulan, perlu konfirmasi]`
- **Login:** staf (guru, kepala sekolah, admin) memakai email dan kata sandi. Siswa memakai **NISN** dan kata sandi. Akun siswa dihubungkan ke tabel `siswa` lewat NISN. Tetap memakai Better Auth. `[Usulan: satu kolom isian Email atau NISN]`
- **Ganti kata sandi:** semua pengguna boleh mengganti kata sandi sendiri di `/ganti-kata-sandi` (kata sandi lama, baru, konfirmasi, dengan password strength indicator dan requirements popover). Kata sandi hasil generate **wajib diganti saat login pertama**: simpan status wajib ganti di tabel pengguna, bawa lewat session di router context, dan selama aktif arahkan pengguna hanya ke halaman Ganti Kata Sandi. Berlaku juga setelah generate ulang dan untuk Admin dari seed. Setelah berhasil, status dicabut dan pengguna masuk ke Dashboard. `[Usulan, perlu konfirmasi]`
- Akun Admin **pertama** dibuat lewat **seed** (skrip sekali jalan). Email dan kata sandi awalnya dari pengaturan lingkungan, bukan ditulis di kode, dan harus memenuhi aturan kata sandi. Setelah itu Admin membuat akun Admin lain dan Kepala Sekolah. `[Usulan, perlu konfirmasi]`

### Router
- Session dan queryClient disediakan lewat `createRootRouteWithContext`. Ambil session satu kali, jangan ambil ulang di tiap halaman.
- Halaman yang butuh login memeriksa session dari context. Belum login → halaman Masuk. Peran tidak berhak → halaman tanpa akses.
- Setiap halaman dengan pencarian, filter, atau pembagian halaman memakai `validateSearch` dengan Zod. Nilai tidak valid diganti nilai bawaan, bukan error.

### Validasi
- Semua data masuk divalidasi dengan Zod di server.
- Aturan Zod ditulis **sekali** lalu dipakai di layar dan server.

### Database
- Perubahan tabel lewat migrasi Drizzle.
- Nama tabel mengikuti `PRD.md` bagian 6 (huruf kecil dengan garis bawah).
- Bobot `kategori_penilaian` dalam satu penugasan mengajar harus berjumlah 100 persen.
- Tabel `pengaturan_sekolah` (satu baris) menyimpan pengaturan Admin. **Jangan mengisi nilai bawaan** untuk rentang nilai, batas ketuntasan, aturan remedial, dan aturan Sakit/Izin. Fitur yang bergantung padanya menampilkan empty state dengan tautan ke halaman pengaturan.
- Hanya satu tahun ajaran yang boleh aktif. Fitur Guru tidak bisa dipakai sebelum ada tahun ajaran aktif.

### Data (React Query)
- **Pintu tunggal data:** semua komunikasi antara layar dan API lewat TanStack React Query. *Query* dipakai untuk **membaca** data, *mutation* untuk **menyimpan, mengubah, dan menghapus** data.
- **Tanpa panggilan langsung:** komponen dan halaman tidak memanggil API sendiri. Semuanya lewat query dan mutation yang ditulis di folder `queries/` milik fitur itu.
- **Kunci query (query key):** disusun dari nama fitur, jenis data, dan parameter (termasuk pencarian, urutan, halaman, dan filter dari URL), ditulis sekali per fitur. Tujuannya agar data yang berbeda tidak saling menimpa.
- **Data awal di server (SSR):** data halaman disiapkan di server lewat queryClient dari router context, sehingga halaman langsung tampil berisi data.
- **Mutation berhasil:** (1) segarkan query yang terkait, (2) tampilkan toast berhasil, (3) kembali ke halaman sebelumnya sesuai aturan setelah Simpan.
- **Mutation gagal:** tampilkan toast gagal, tetap di form, isian tidak dihapus.
- **Status tampilan:** sedang memuat → Loading state (skeleton). Data kosong → Empty state. Saat mutation berjalan → tombol Simpan dinonaktifkan agar tidak terkirim dua kali.
- **Error akses:** jawaban server "belum login" mengarahkan ke `/masuk`. Jawaban "tidak berhak" menampilkan halaman tanpa akses.

### Struktur folder
Ikuti `ARCHITECTURE.md` bagian 9. Proyek sudah ada, jadi sesuaikan dengan struktur yang ada dan jangan memindahkan file tanpa izin.
- `routes/` hanya halaman yang tipis: penjagaan akses, `validateSearch`, dan memanggil fitur.
- `features/<nama-fitur>/` berisi tampilan per fitur (`components/` dan `queries/`).
- `components/` berisi komponen umum yang tidak tahu soal fitur.
- `shared/` berisi aturan Zod, konstanta, dan tipe yang dipakai layar dan server.
- `server/modules/<nama-fitur>/` berisi handler dan service (aturan bisnis). Rumus kehadiran dan pembobotan nilai ditulis di sini, bukan di komponen.
- Fitur tidak boleh mengimpor fitur lain. `server/` tidak boleh mengimpor `features/`, `components/`, atau `routes/`.
- Nama file dan folder kode: kebab-case bahasa Inggris. Jangan membuat folder untuk fitur Tahap 2 dan 3.

### Routes pengaturan
- `/pengaturan` (menu, sesuai peran) dan `/pengaturan/akun` (semua peran).
- Admin: `/pengaturan/sekolah`, `/pengaturan/tahun-ajaran`, `/pengaturan/penilaian`, `/pengaturan/presensi`, `/pengaturan/pengguna`.
- Guru dan Wali Kelas: `/pengaturan/kategori-penilaian`.
- Kepala Sekolah dan Siswa hanya `/pengaturan/akun`. Route lain menampilkan halaman tanpa akses, dan server juga memeriksa peran.
- Presensi pada tanggal yang sama diperbarui, bukan digandakan.

### Perilaku saat menyimpan
- Berhasil: toast berhasil, lalu kembali ke **halaman sebelumnya** dengan pencarian, filter, dan nomor halaman yang sama.
- Gagal: tetap di form, toast gagal, isian tidak dihapus.
- Sebelum menghapus data apa pun, tampilkan `use-confirm`.

## 5. Komponen Reusable

**Buat lebih dulu, lalu pakai di semua halaman.** Jangan membuat versi tersendiri di tiap halaman.

- Modal: HP dari bawah, desktop di tengah
- use-confirm: selalu di tengah; ikon, warna, teks menyesuaikan kondisi (hapus, peringatan, konfirmasi biasa)
- Toast: HP tengah atas, desktop pojok kanan atas
- Page header dan header button
- Data table: otomatis memakai empty state dan loading state
- Empty state (ikon dan pesan)
- Loading state (skeleton)
- Form fields
- Password strength indicator: Lemah, Sedang, Kuat
- Password requirements popover: belum terpenuhi = bulat kosong, sudah = bulat bercentang hijau
- Theme toggle

Syarat kata sandi: minimal 8 karakter, huruf besar, huruf kecil, angka, simbol. Aturan sama dipakai di popover, indicator, dan server.

## 6. Tampilan

- Seluruh teks antarmuka berbahasa **Indonesia**.
- Utamakan tampilan **HP** (mobile first), lalu pastikan nyaman di desktop.
- Dua tema DaisyUI: terang (bawaan) dan gelap (mengikuti perangkat, bisa diganti manual).
- Pakai file `theme.css` yang dilampirkan apa adanya (salin ke folder styles dan impor di CSS utama). Jangan ubah nilai warna atau tambah tema. Semua warna komponen mengambil dari warna tema, bukan ditulis langsung.
- Ikon memakai Lucide.

## 6.1 Bahasa Kode dan Penamaan

- **Nama variabel, fungsi, dan komponen:** bahasa **Inggris**.
- **Komentar kode:** bahasa **Indonesia**.
- **Nama routes (alamat halaman dan alamat API):** bahasa **Indonesia**, huruf kecil, dipisah tanda hubung. Contoh: `/masuk`, `/dasbor`, `/jurnal-mengajar`, `/presensi`, `/nilai`, `/api/jurnal-mengajar`.
- **Nama tabel dan kolom database:** mengikuti `PRD.md` bagian 6 (Indonesia, huruf kecil dengan garis bawah). `[Konfirmasi: nama variabel di kode yang merujuk ke tabel tetap bahasa Inggris, misalnya tabel jurnal_mengajar menjadi teachingJournal. Jika tidak setuju, kabari Project Owner.]`
- **Teks antarmuka** untuk pengguna tetap bahasa Indonesia.

## 7. Urutan Kerja yang Disarankan

1. Siapkan proyek, tema, dan komponen reusable.
2. Database (hanya tabel MVP) dan Better Auth.
3. Login, router context, dan penjagaan halaman berdasarkan peran.
4. Pengaturan: `/pengaturan/akun`, `/ganti-kata-sandi`, `/pengaturan/sekolah`, `/pengaturan/tahun-ajaran`, `/pengaturan/penilaian`, `/pengaturan/presensi`, `/pengaturan/pengguna`.
5. Data dasar (kelas, siswa, mata pelajaran, penugasan guru).
6. Jadwal mengajar sederhana.
7. Jurnal mengajar dan presensi.
8. Input dan rekap nilai, termasuk `/pengaturan/kategori-penilaian`.
9. Ekspor PDF/Excel.
10. Dashboard (jadwal hari ini, grafik kehadiran, pemantauan kelengkapan).

Berhenti dan tanyakan jika menemukan tanda `[...]` yang menghalangi langkah berikutnya.

## 8. Checklist Sebelum Melaporkan Selesai

- [ ] Hanya fitur MVP yang dibuat.
- [ ] Hak akses diperiksa di server untuk setiap peran.
- [ ] Kata sandi hasil generate memenuhi semua syarat dan hanya tampil satu kali.
- [ ] Pengguna dengan status wajib ganti kata sandi tidak bisa membuka halaman lain.
- [ ] Semua data masuk divalidasi dengan Zod di server.
- [ ] Komponen reusable dipakai, tidak ada duplikat.
- [ ] Halaman dengan filter memakai `validateSearch`.
- [ ] Setelah Simpan kembali ke halaman sebelumnya.
- [ ] Tidak ada panggilan API langsung dari komponen: semua lewat query dan mutation di `queries/` milik fitur.
- [ ] Tampilan nyaman di HP, tema terang dan gelap berfungsi.
- [ ] Tidak ada layanan berbayar, tidak ada rahasia tertulis di proyek.
- [ ] Tidak ada data karangan. Semua `[...]` yang belum terjawab sudah ditanyakan.

## 9. Cara Melaporkan ke Project Owner

- Gunakan bahasa sederhana dan semi formal.
- Sebutkan apa yang sudah jadi, apa yang belum, dan apa yang perlu diputuskan Project Owner.
- Jika harus memakai istilah teknis, beri penjelasan singkat dalam kurung.

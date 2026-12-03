# AT-TAUFIQ AL-ISLAMY — Mutabaah Guru

Paket starter untuk website mutabaah online dengan Supabase. Fitur yang disiapkan:
- Login username/password melalui Supabase Auth + Edge Function (akun dibuat admin).
- Peran admin dan guru; pembatasan data memakai PostgreSQL Row Level Security (RLS).
- Presensi masuk/pulang, waktu server, koordinat GPS dengan izin pengguna.
- Mutabaah harian, target lembaga dan pribadi, riwayat.
- Layout responsif untuk ponsel dan desktop.

## Penting sebelum digunakan
Ini adalah **starter project**, bukan website yang sudah terpasang online. Belum ada URL hosting, project Supabase, domain, ataupun akun admin milik lembaga. Jangan gunakan untuk data nyata sebelum langkah konfigurasi, pengujian keamanan, dan deployment selesai.

## 1. Buat database
1. Buat project di https://supabase.com/.
2. Buka SQL Editor.
3. Jalankan seluruh isi `supabase/schema.sql`.
4. Di Authentication settings, gunakan kebijakan password yang kuat. Nonaktifkan pendaftaran publik jika tidak diperlukan.
5. Simpan Project URL dan anon/public key dari Project Settings → API.

## 2. Buat admin pertama
1. Dari Supabase Dashboard → Authentication → Users, buat user admin dengan email internal, misalnya `admin@login.at-taufiq-al-islamy.org`, dan password sementara yang kuat.
2. Salin UUID user tersebut.
3. Jalankan SQL berikut di SQL Editor (ganti nilai contoh):
   ```sql
   insert into public.profiles(id,full_name,username,role,active)
   values('UUID-DARI-AUTH','Administrator AT-TAUFIQ','admin','admin',true);
   ```
4. Jangan pernah membuat admin lewat form guru. Hak admin hanya ditetapkan secara manual oleh pemilik project.

## 3. Deploy Edge Functions
Pasang Supabase CLI, login, lalu tautkan project:
```bash
supabase login
supabase link --project-ref PROJECT_REF
supabase secrets set SUPABASE_URL=https://PROJECT_REF.supabase.co
supabase secrets set SUPABASE_ANON_KEY=ANON_PUBLIC_KEY
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=SERVICE_ROLE_KEY
supabase functions deploy username-login
supabase functions deploy admin-create-user
```
Service role key hanya boleh disimpan sebagai secret di server/Edge Functions. Jangan pernah menaruhnya di `index.html`, GitHub publik, atau membagikannya ke guru.

## 4. Konfigurasi frontend
Edit `index.html`, ganti:
- `ISI_SUPABASE_PROJECT_URL` dengan Project URL.
- `ISI_SUPABASE_ANON_KEY` dengan anon/public key.

Untuk uji lokal, jalankan server statis dari folder project, misalnya:
```bash
python -m http.server 8000
```
Buka `http://localhost:8000`. Untuk uji GPS di perangkat, browser umumnya mensyaratkan HTTPS atau localhost.

## 5. Hosting
Deploy folder project ke hosting HTTPS (mis. Vercel, Netlify, atau hosting institusi). Tambahkan domain produksi pada Supabase Authentication → URL Configuration jika diperlukan.

## Catatan desain dan keamanan yang perlu dituntaskan
- Ganti domain email internal pada `admin-create-user/index.ts` ke domain yang dikendalikan lembaga bila diperlukan; email internal tidak dipakai guru untuk login di antarmuka ini.
- Buat alur reset password admin, nonaktifkan akun, dan penggantian password.
- Tambahkan aturan jam kerja resmi, zona waktu lembaga, toleransi keterlambatan, serta alur izin/sakit yang disetujui admin.
- GPS hanya merekam koordinat setelah guru memberi izin. GPS bukan bukti anti-kecurangan; pertimbangkan geofence dan verifikasi admin bila dibutuhkan.
- Atur kebijakan target lembaga per guru/kelompok secara eksplisit sebelum produksi. RLS saat ini membuat target lembaga terlihat oleh semua akun yang login.
- Tambahkan audit log untuk perubahan admin, backup terjadwal, dan uji RLS dengan akun guru berbeda.
- Lakukan review keamanan sebelum menyimpan data personal guru.

## Struktur
- `index.html` — antarmuka web.
- `supabase/schema.sql` — tabel, kebijakan RLS, dan fungsi presensi.
- `supabase/functions/username-login/index.ts` — login username.
- `supabase/functions/admin-create-user/index.ts` — admin membuat akun guru.

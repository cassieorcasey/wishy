# AGENTS.md: wishy

## Proyek

Daftar keinginan belanja pribadi berbentuk papan kartu. Satu file `index.html` tanpa build step; supabase-js dimuat dari CDN saat Supabase dipakai. Fitur dan perilaku dijelaskan di `README.md`.

- `index.html`: seluruh aplikasi
- `schema.sql`: tabel `nodes` dan `relations` beserta RLS
- `tools/logo-preview.html`: pratinjau dan ekspor ikon

## Menjalankan

```bash
python3 -m http.server 8000     # lalu buka http://localhost:8000
```

`CONFIG` di `index.html` sudah terisi project Supabase asli, jadi aplikasi akan meminta login. Untuk uji coba tanpa menyentuh data, kosongkan `CONFIG.SUPABASE_URL` pada **salinan sementara** (mode contoh, `localStorage`). Jangan commit perubahan itu.

## Aturan mengubah

- Tidak ada tes otomatis. Periksa manual di lebar iPhone dan laptop, sentuh dan keyboard.
- `schema.sql` harus tetap aman dijalankan ulang tanpa menghapus data. Aplikasi harus tetap berjalan pada database yang belum diperbarui (lihat deteksi `batasCol` dan `kurasiCol`).
- Jangan mengganti kunci `localStorage` `wishmap:v1` atau nama tabel dan kolom (nama lama sengaja dipertahankan).
- Desain: tema terang saja, target sentuh 44 px, hormati reduced motion dan reduced transparency.
- Teks antarmuka berbahasa Indonesia; README berbahasa Inggris.
- Perubahan perilaku diperbarui di `README.md`.

## Keamanan

Publishable key Supabase boleh ada di kode selama RLS aktif. Jangan pernah memasukkan `service_role`/secret key, kata sandi, atau token. Agent tidak menjalankan SQL di database asli; minta pengguna melakukannya.

## Git: commit & push (wajib)

Berlaku untuk semua agent dan semua perubahan, sekecil apa pun.

1. **Sebelum commit & push, tanya dulu** ke pengguna: mau commit & push sendiri, atau agent yang melakukannya? Tunggu jawabannya.
2. Bila pengguna memilih sendiri: jangan jalankan `git commit` atau `git push`. Cukup sebutkan file yang berubah.
3. Bila agent yang melakukannya: **tanya lagi mau diisi apa pesan commit-nya**, lalu pakai pesan itu persis. Jangan mengarang pesan, dan jangan commit sebelum dijawab.
4. Persetujuan hanya berlaku untuk commit & push saat itu. Untuk perubahan berikutnya, tanya lagi.

### Identitas (bila agent yang commit & push)

Author **dan** committer harus `cassieorcasey <sheishirorakki@gmail.com>`. Atur di repo ini (tanpa `--global`):

```bash
git config user.name "cassieorcasey"
git config user.email "sheishirorakki@gmail.com"
git commit -m "<pesan dari pengguna>"
git log -1 --format='%an <%ae> | %cn <%ce>'
```

Variabel lingkungan `GIT_AUTHOR_*` dan `GIT_COMMITTER_*` mengalahkan `git config`. Bila `git log` menampilkan identitas lain, hapus variabel itu, jalankan `git commit --amend --reset-author --no-edit` pada commit yang belum di-push, lalu periksa lagi sebelum push.

### Verifikasi lewat API GitHub (wajib, setelah push)

Jalankan untuk setiap commit yang baru di-push (ganti `HEAD` dengan SHA lain bila lebih dari satu):

```bash
gh api "repos/cassieorcasey/wishy/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/wishy/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.

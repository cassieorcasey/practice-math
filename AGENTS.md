# AGENTS.md: practice-math

## Proyek

Skill Claude untuk latihan matematika bertahap, dalam dua bahasa. Isinya Markdown saja: tidak ada build, dependensi, atau tes otomatis.

- `practice-math/SKILL.md`: versi Inggris
- `latihan-matematika/SKILL.md`: versi Indonesia
- `EXAMPLES.md`: contoh sesi (Inggris), merujuk nomor aturan `§`
- `problems/PROBLEMS.md` dan `problems/ANSWERS.md`: bank soal dan kunci
- `README.md`: dwibahasa

## Aturan mengubah

- Kedua `SKILL.md` berisi aturan yang sama. Ubah keduanya sekaligus, dengan nomor `§` yang tetap sejajar.
- Nama folder harus sama dengan field `name` di frontmatter.
- Bila nomor `§` berubah, perbarui rujukannya di `EXAMPLES.md`.
- Bila versi berubah, samakan `metadata.version` di kedua skill dan badge di `README.md`.
- Soal baru wajib punya kunci dengan ID yang sama. Hitung ulang jawabannya sebelum ditulis.
- Matematika ditulis dengan LaTeX (`$...$`, `$$...$$`).

## Verifikasi

Baca ulang diff kedua bahasa berdampingan, lalu coba satu sesi latihan dengan skill yang diubah. Jangan menyebut perilaku skill sudah teruji bila belum dicoba.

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
gh api "repos/cassieorcasey/practice-math/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/practice-math/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.

<div align="center">

  # practice-math
  <sub>latihan-matematika</sub>

  **A Claude skill for math practice that guides you one step at a time.**

  [![Version: 2.0.0](https://img.shields.io/badge/version-2.0.0-9DFF00.svg)](practice-math/SKILL.md)
  [![Category: Claude Skill](https://img.shields.io/badge/category-Claude_Skill-blue.svg)](#)
  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

[Bahasa Indonesia](#bahasa-indonesia) • [English](#english)

---

<a name="bahasa-indonesia"></a>
## Bahasa Indonesia

> **Pilih satu skill:** pasang `latihan-matematika/` (Bahasa Indonesia) atau `practice-math/` (English), jangan keduanya. Isi aturannya sama.

### Ringkasan
latihan-matematika adalah skill Claude untuk berlatih soal matematika, dari tingkat SMA sampai kuliah. Setiap giliran hanya berisi satu petunjuk atau satu langkah, bukan jawaban jadi, sehingga Anda mengerjakan sendiri metodenya.

```
Pengguna: Selesaikan 2x + 6 = 14.
AI:       Kita kerjakan bareng. Tujuannya mengisolasi x.
          Apa yang perlu dilakukan dengan +6 di ruas kiri lebih dulu?
```

### Arsitektur & Kapabilitas Utama
- **Empat Tahap Pólya**: Memahami soal, merencanakan, melaksanakan, dan memeriksa kembali, sesuai *How to Solve It*.
- **Hitung Ulang Sebelum Menilai**: Skill diinstruksikan menghitung ulang setiap langkah Anda sebelum menyebutnya benar atau salah, karena mengiyakan langkah yang hanya terlihat masuk akal mengajarkan cara yang keliru.
- **Tangga Petunjuk Tiga Tingkat**: Kesalahan ditunjukkan lokasinya, lalu jenisnya, lalu bagian persisnya. Anda yang membetulkan.
- **Panduan per Jenis Soal**: Hitungan, pembuktian, soal cerita, serta kombinatorika dan peluang dibimbing dengan cara berbeda.
- **Tiga Mode Kerja**: Soal dari Anda, soal buatan AI, dan pemeriksaan solusi lengkap.
- **Buka Solusi**: Ketik `buka solusi` atau `menyerah` setelah minimal satu kali mencoba.

### Persyaratan Sistem & Kompatibilitas
- **Claude**: Aplikasi Claude (unggah sebagai *custom skill*) atau Claude Code.
- **Git**: Diperlukan untuk mengkloning repositori pada pemasangan di Claude Code.

### Panduan Memulai Cepat

**Aplikasi Claude**

Kompres folder `latihan-matematika/` menjadi ZIP, lalu unggah sebagai *custom skill* di pengaturan Claude.

**Claude Code**

1. **Kloning repositori**:
   ```bash
   git clone https://github.com/cassieorcasey/practice-math.git
   cd practice-math
   ```

2. **Salin skill ke direktori skills**:
   ```bash
   mkdir -p ~/.claude/skills
   cp -r latihan-matematika ~/.claude/skills/
   ```
   *Nama folder harus sama dengan kolom `name` di `SKILL.md`.*

3. **Mulai berlatih**: kirim soal, minta dibuatkan soal, atau kirim solusi untuk diperiksa.

### Struktur Direktori Proyek

```text
├── latihan-matematika/
│   └── SKILL.md        # Skill versi Bahasa Indonesia
├── practice-math/
│   └── SKILL.md        # Skill versi English
├── problems/
│   ├── PROBLEMS.md     # 36 soal latihan dalam enam topik (English)
│   └── ANSWERS.md      # Kunci jawaban (English)
├── EXAMPLES.md         # Tujuh contoh sesi (English)
├── LICENSE             # Lisensi MIT
└── README.md
```

### Contoh & Bank Soal
- [EXAMPLES.md](EXAMPLES.md): tujuh contoh sesi, termasuk hitungan dengan kesalahan, pembuktian induksi, dan soal cerita.
- [problems/PROBLEMS.md](problems/PROBLEMS.md): 36 soal latihan dalam enam topik, dengan [kunci jawaban](problems/ANSWERS.md).

### Keterbatasan
- Skill ini berupa instruksi untuk model bahasa, jadi model masih bisa salah hitung atau melanggar aturan.
- Belum ada pengujian otomatis.

### Lisensi
Proyek ini dilisensikan di bawah [MIT License](LICENSE).

#### Ringkasan
| B/T | Keterangan |
|---|---|
| Boleh | Memakai, memodifikasi, dan membagikan secara bebas (termasuk untuk keperluan pribadi maupun komersial). |
| Boleh | Menjual salinan atau memberikan sublisensi. |
| Wajib | Menyertakan pemberitahuan hak cipta dan teks lisensi pada semua salinan atau bagian substansial. |
| Tidak | Menuntut pembuat bertanggung jawab. Diberikan apa adanya, tanpa jaminan. |

Teks yang mengikat secara hukum adalah file [`LICENSE`](LICENSE); ringkasan ini hanya sebagai bantuan penjelasan.

---

<a name="english"></a>
## English

> **Pick one skill:** install either `practice-math/` (English) or `latihan-matematika/` (Bahasa Indonesia), not both. They contain the same rules.

### Overview
practice-math is a Claude skill for math practice, from high school through university. Each turn gives one hint or one step instead of the answer, so you work through the method yourself.

```
User: Solve 2x + 6 = 14.
AI:   Let's work through it together. The goal is to isolate x.
      What should happen to the +6 on the left side first?
```

### Key Architecture & Capabilities
- **Pólya's Four Stages**: Understand, plan, carry out, and look back, following *How to Solve It*.
- **Recompute Before Judging**: The skill is told to redo each of your steps before calling it right or wrong, because approving plausible-looking work teaches wrong methods.
- **Three-Rung Hint Ladder**: A mistake is located first, then named by type, then pinpointed. You make the fix.
- **Guidance by Problem Type**: Calculations, proofs, word problems, and combinatorics and probability are each guided differently.
- **Three Modes**: Your own problem, a problem written by the AI, and a check of a complete solution.
- **Reveal Solution**: Type `show solution` or `I give up` after at least one attempt.

### System Requirements & Compatibility
- **Claude**: The Claude apps (upload as a custom skill) or Claude Code.
- **Git**: Needed to clone the repository for the Claude Code install.

### Quick Start

**Claude apps**

Zip the `practice-math/` folder and upload it as a custom skill in Claude's settings.

**Claude Code**

1. **Clone the repository**:
   ```bash
   git clone https://github.com/cassieorcasey/practice-math.git
   cd practice-math
   ```

2. **Copy the skill into your skills directory**:
   ```bash
   mkdir -p ~/.claude/skills
   cp -r practice-math ~/.claude/skills/
   ```
   *The folder name must match the `name` field in its `SKILL.md`.*

3. **Start practicing**: send a problem, ask for one, or send a solution to be checked.

### Project Structure

```text
├── latihan-matematika/
│   └── SKILL.md        # Indonesian version of the skill
├── practice-math/
│   └── SKILL.md        # English version of the skill
├── problems/
│   ├── PROBLEMS.md     # 36 practice problems in six topics
│   └── ANSWERS.md      # Answer key
├── EXAMPLES.md         # Seven example sessions
├── LICENSE             # MIT License
└── README.md
```

### Examples & Problem Bank
- [EXAMPLES.md](EXAMPLES.md): seven example sessions, including a calculation with a mistake, a proof by induction and a word problem.
- [problems/PROBLEMS.md](problems/PROBLEMS.md): 36 practice problems in six topics, with an [answer key](problems/ANSWERS.md).

### Limitations
- These are instructions to a language model, so it can still make arithmetic mistakes or break a rule.
- There are no automated tests.

### License
This project is licensed under the [MIT License](LICENSE).

#### Summary
| Y/N | Description |
|---|---|
| Yes | Use, modify and share freely (including for personal and commercial purposes). |
| Yes | Sell copies or sublicense. |
| Required | Include the copyright notice and license text in all copies or substantial portions. |
| No | Hold the authors liable. It is provided as is, without warranty. |

The legally binding text is the [`LICENSE`](LICENSE) file; this summary is for informational purposes only.

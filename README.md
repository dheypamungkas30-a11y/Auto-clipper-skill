# Auto Clipper — Potong Video YouTube Jadi Klip Viral

Skill untuk Muse AI: pengguna cukup mengirim tautan YouTube, skill ini
mengunduh video, membuat transkrip dengan penanda waktu per kata, memilih
momen yang berpotensi viral lengkap dengan skor potensi viral (%), lalu memotongnya menjadi klip vertikal 9:16
dengan teks transkrip terbakar di video (gaya caption klip viral) dan
menyiapkan caption posting.

Skill ini dibuat bersama oleh **tuan murad** dan Muse, dan dibagikan gratis
untuk membantu para clipper dan kreator.

## Cara kerja

1. Pengguna mengirim tautan YouTube ke Muse.
2. `scripts/transcribe.py` mengunduh video (maks 720p), mengekstrak audio,
   dan mentranskripnya dengan faster-whisper (timestamp per kata).
3. Muse membaca transkrip, mengumpulkan 6–10 kandidat momen, dan menilai
   tiap kandidat dengan rubrik skor viral 7 komponen (hook 25, emosi 20,
   mandiri 15, cerita 15, shareable 10, durasi 10, kejelasan 5) lewat
   `scripts/viral_score.py`. Tiga sampai lima skor tertinggi yang dipotong.
4. `scripts/make_clip.py` memotong tiap momen menjadi klip vertikal
   1080x1920 (latar blur), membakar caption 3 kata per tampil plus judul
   hook 3 detik pertama.
5. Klip dikirim ke pengguna terurut dari skor viral tertinggi, dengan judul,
   skor %, alasan skor, dan caption posting siap salin. Skor adalah estimasi
   untuk urutan posting, bukan jaminan viral, dan tidak dibakar ke video.

## Instalasi

Butuh: Python 3.10+, ffmpeg.

```bash
python3 -m venv ~/workspace/tools/clipper-venv
~/workspace/tools/clipper-venv/bin/pip install -r requirements.txt
```

Lalu simpan folder skill ini sebagai custom skill Muse Anda
(`~/workspace/custom-skills/auto-clipper/`) dan kirim tautan YouTube ke Muse.

## Catatan penting

- Klip dari video orang lain adalah konten repost. Untuk monetisasi,
  tambahkan nilai tambah (narasi/komentar sendiri) agar tidak dianggap
  konten tidak orisinal. Klip dari video milik sendiri aman.
- Transkrip otomatis bisa meleset pada kata slang/nama; periksa teks klip
  sebelum posting.
- Hormati hak cipta dan ketentuan platform sumber video.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan.

Setiap klip hasil skill ini otomatis memuat teks kredit kecil di bagian bawah video: "skill github by: dhey pamungkas".

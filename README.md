# Civic Integrity Movement

Website program edukasi antikorupsi (Pendidikan Kewarganegaraan TB4703, Universitas Telkom).
Situs statis: `index.html`, `video.mp4`, `poster.jpg`, folder `fonts/`. Deploy di Vercel tanpa build step.

Link survei (Google Form) dan link kode etik per fakultas ada langsung di `index.html`.
Huruf Geist, Geist Mono, dan Geist Pixel (Vercel, SIL Open Font License, lihat `fonts/OFL.txt`).

## Angka survei langsung

Semua angka survei di web (hero, kalimat temuan utama, bagian 03 Survei, dan daftar hambatan) dibaca dari tab **Ringkasan** di spreadsheet respons survei kami. Tab itu hanya berisi angka hitungan (rumus COUNTIF/SUM, tanpa jawaban per orang) dan dipublikasikan ke web sebagai CSV. Link CSV-nya ada di `SURVEY_CSV` dalam `index.html`. Kalau link kosong atau gagal dibaca, web memakai angka cadangan dari data survei kami terakhir yang tertulis di HTML. Data survei Oktober (36 mahasiswa) tidak dipakai lagi.

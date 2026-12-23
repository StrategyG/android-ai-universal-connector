# Keamanan — android-ai-universal-connector

Repositori referensi/dorman di bawah payung
[StrategyG](https://github.com/StrategyG) — bukan layanan production
dan belum production-ready. Jangan deploy dari repositori ini tanpa
keputusan eksplisit pemilik. Tidak ada file lisensi; dokumen ini tidak
memberikan hak penggunaan apa pun.

## Melaporkan kerentanan

- Laporkan secara privat ke pemilik repositori (StrategyG), misalnya
  lewat GitHub private vulnerability reporting bila fitur itu aktif di
  repositori ini, atau kanal privat lain yang disepakati pemilik.
  Jangan membuka issue publik berisi detail eksploitasi, kredensial,
  token, atau data pribadi.
- Sertakan komponen/versi terdampak, langkah reproduksi tanpa data
  nyata, dan dampak yang diamati.
- Jangan menguji terhadap sistem/data pihak lain dan jangan melakukan
  pengujian yang mengganggu layanan tanpa izin tertulis sebelumnya.

## Praktik dasar

- Jangan commit rahasia: `.env`, API key, token, password, kunci
  privat (`*.pem`/`*.key`), atau file kredensial. Gunakan
  `.env.example` (placeholder saja) sebagai acuan nama variabel; nilai
  asli hanya di environment/secret store lokal operator.
- Dugaan kebocoran kredensial = rotasi segera dan laporkan privat.

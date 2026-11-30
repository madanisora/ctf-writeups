# CTF Write-ups

Kumpulan write-up teknis untuk challenge latihan dan kompetisi yang memang boleh dipublikasikan.

## Struktur

```text
practice/
├── README.md
├── PLATFORM-INDEX.md
└── <platform>/<challenge>.md

competitions/
└── YYYY/
    └── <event-slug>/
        ├── PUBLICATION-CHECK.md
        └── <category>/<challenge>.md
```

## Write-up yang tersedia

- [XorGate](practice/Crackmes.one/XorGate.md) — latihan mandiri Crackmes.one.
- [muhemed crackme](practice/Crackmes.one/muhemed-crackme.md) — latihan mandiri Crackmes.one.

Keduanya merupakan catatan latihan, bukan bukti partisipasi kompetisi atau klaim penemuan vulnerability dunia nyata. Periksa kembali aturan platform sebelum memublikasikan solusi lengkap.

## Standar write-up

- Cantumkan sumber challenge, target/version atau hash bila relevan, environment, versi tools, dan perintah penting.
- Jelaskan observasi, langkah analisis, solusi, validasi, dan cara reproduksi.
- Pisahkan fakta, hipotesis, interpretasi, dan kesimpulan.
- Nyatakan limitasi dan bagian yang belum diverifikasi.
- Jangan menyebut challenge selesai atau crash sebagai vulnerability, exploitability, CVE, atau penemuan baru tanpa bukti yang sesuai.

## Pemeriksaan publikasi

Sebelum push publik:

1. Periksa aturan resmi challenge atau event.
2. Pastikan solusi lengkap boleh dipublikasikan dan embargo telah berakhir.
3. Periksa izin untuk source, binary, flag, input, screenshot, logo, dan materi penyelenggara.
4. Dapatkan approval bila diwajibkan.
5. Jika izin tidak jelas atau publikasi dilarang, jangan unggah solusi lengkap.

Menyensor flag atau menemukan file di internet tidak otomatis memberi izin untuk memublikasikan solusi maupun mendistribusikan ulang materi pihak ketiga.

## Lisensi

`LICENSE` menggunakan CC BY 4.0 untuk tulisan dan dokumentasi orisinal yang memang dimiliki serta boleh dilisensikan. Lisensi ini tidak otomatis mencakup challenge binary/source, flag, screenshot, logo, dataset, atau materi pihak ketiga. Ikuti lisensi dan ketentuan masing-masing pemilik.

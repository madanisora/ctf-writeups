# Post-event Competition Write-ups

Direktori ini khusus untuk **full write-up challenge dari kompetisi resmi** yang telah selesai dan memang diizinkan untuk dipublikasikan.

## Publication gate

Sebelum membuat atau membuka file write-up ke publik:

1. Event telah berakhir.
2. Embargo atau publication window telah lewat.
3. Aturan resmi mengizinkan publikasi solusi lengkap.
4. Ketentuan tentang flag, source code, binary, screenshot, write-up, dan aset penyelenggara telah diperiksa.
5. Approval penyelenggara telah diperoleh bila diwajibkan.
6. Hanya materi yang boleh dibagikan yang dimasukkan ke Git.

Gunakan checklist publikasi yang disediakan terpisah. Setelah diisi, simpan salinannya sebagai `PUBLICATION-CHECK.md` dalam folder event. Template/checklist kosong tidak disimpan di repository.

## Struktur

```text
competitions/
├── README.md
└── YYYY/
    └── <event-slug>/
        ├── PUBLICATION-CHECK.md
        └── <category>/
            └── <challenge-name>.md
```

Buat folder event setelah status publikasi jelas. Gunakan satu write-up kanonis per challenge. Jangan menyalin scoreboard, sertifikat, atau full event record dari `ctf-track-record`.

## Hubungan dengan `ctf-track-record`

`ctf-track-record` mencatat bahwa event benar-benar diikuti dan fakta hasilnya. Folder ini hanya menyimpan pembahasan challenge yang publikasinya diizinkan. Jika event tidak diikuti oleh pemilik repository atau tidak relevan sebagai rekam partisipasi pribadi, jangan membuat klaim partisipasi; ikuti aturan sumber untuk setiap pembahasan.

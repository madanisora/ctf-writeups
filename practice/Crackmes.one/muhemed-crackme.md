# muhemed crackme — Static Password Reconstruction

| Field | Value |
|---|---|
| **Source** | [Crackmes.one — muhemed crackme](https://crackmes.one/crackme/6a7b401905a9e80a90724367) |
| **Activity** | Latihan reverse engineering mandiri; bukan kompetisi resmi |
| **Format recorded** | Linux ELF |
| **Difficulty recorded in original note** | 1.0 / 6.0; platform value may change |
| **Tools recorded** | `file`, `rabin2`, `radare2` |
| **Publication status** | Periksa ulang aturan Crackmes.one sebelum memublikasikan solusi lengkap |

## Objective

Menentukan bagaimana program memvalidasi password tanpa mengasumsikan bahwa password yang dapat dibaca pasti muncul sebagai string biasa di string table ELF.

## Initial inspection

```bash
file crackme
rabin2 -z crackme
r2 -q -e scr.color=0 crackme
```

Pada run yang dicatat, `rabin2 -z` tidak menampilkan password sebagai string biasa. Itu adalah observasi awal, bukan bukti bahwa password dienkripsi.

## Static-analysis path

```text
aaa
afl
pdf @ dbg.main
```

Catatan analisis yang diwariskan ke snapshot ini menyebut bahwa program membangun kandidat password dari tiga nilai 64-bit yang ditulis ke stack, lalu membandingkannya dengan input menggunakan `strcmp`.

Kandidat password yang tercatat dalam catatan asli:

```text
wvohXN8X7C14jrq1F*!j
```

Rekonstruksi ini lebih tepat disebut pembentukan string dari konstanta stack/data hiding daripada bukti adanya enkripsi kriptografis.

## Verification status and limitations

Snapshot sumber tidak menyertakan transcript instruksi lengkap, offset yang cukup untuk mengulang analisis secara mandiri, SHA-256 binary, versi tool, atau transcript input/output yang lengkap. Karena itu, catatan ini **belum** memenuhi standar reproduksi penuh.

Untuk memperkuatnya pada sesi analisis berikutnya:

1. Ambil binary dari sumber resmi dan catat SHA-256-nya.
2. Catat OS, arsitektur, versi `radare2`/`rabin2`, dan command yang tepat.
3. Simpan hanya potongan disassembly relevan beserta alamat/offset.
4. Tunjukkan urutan byte dari immediate value ke string yang direkonstruksi.
5. Uji hasil pada disposable VM dan catat input/output yang relevan.
6. Periksa aturan publikasi platform sebelum mempertahankan solusi di repository publik.

Jangan menyimpulkan adanya vulnerability atau kelemahan umum dari crackme ini saja.

## Lessons

- Gunakan `file` dan pemeriksaan section/string untuk membangun hipotesis awal, bukan kesimpulan final.
- Ikuti data flow dari input sampai perbandingan.
- Konstanta stack dapat merepresentasikan string karena urutan byte/little-endian; rekonstruksi byte secara eksplisit.
- Catat tool versions, offsets, exact commands, hash, dan hasil verifikasi agar orang lain dapat mengulang analisis.

## Canonical location

File ini adalah write-up kanonis untuk challenge ini. `reverse-engineering-lab` hanya menyimpan pointer dan artefak reproduksi tambahan yang orisinal; bukan salinan full write-up.

## Publication reminder

Aturan publikasi terbaru tidak disertakan dalam snapshot ZIP. Jika izin publikasi solusi lengkap tidak jelas atau tidak diberikan, simpan pembahasan ini secara privat/lokal dan jangan push ke repository publik.

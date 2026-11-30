# XorGate Crackme — Username-Dependent Password Derivation

| Field | Value |
|---|---|
| **Source** | [Crackmes.one — XorGate](https://crackmes.one/crackme/6a768ab608712c1a17cbacdd) |
| **Difficulty recorded in source notes** | 1.4 / 6.0 |
| **Platform / format** | Linux ELF |
| **Activity type** | Latihan mandiri; bukan kompetisi resmi |
| **Primary tools recorded** | `file`, `rabin2`, `radare2` |
| **Publication status** | Periksa ulang aturan Crackmes.one sebelum memublikasikan solusi lengkap atau flag |

## Objective

Memahami bagaimana program membentuk password yang diharapkan dari username yang dimasukkan. Password bukan satu konstanta tetap; nilainya dihitung dari input pengguna.

## Recorded initial inspection

```bash
file XorGate
rabin2 -z XorGate
r2 -A XorGate
afl
pdf @ main
```

Catatan analisis awal menyebut bahwa string flag terlihat di binary tetapi baru dicetak setelah validasi berhasil. Karena itu, menemukan string tersebut saja bukan penyelesaian proses validasi.

## Analysis

Program meminta dua input, `Username` dan `Password`, lalu membentuk password yang diharapkan melalui tiga tahap.

1. Setiap byte username di-XOR dengan kunci satu byte `0x23`.
2. Hasil XOR setiap byte dikonversi menjadi dua digit hexadecimal lowercase menggunakan format seperti `%02x`.
3. String konstan `@password` ditambahkan pada hasil hex tersebut.

Representasi ringkas dari formula yang tercatat:

```text
expected_password = hex_lowercase(byte(c) XOR 0x23 for each c in username) + "@password"
```

Potongan disassembly yang dicatat dalam analisis:

```asm
mov byte [var_456h], 0x23   ; key = 0x23
...
movzx eax, byte [rax]       ; username[i]
xor al, byte [var_456h]     ; username[i] XOR 0x23
```

String suffix dicatat dibangun dari immediate value little-endian:

```asm
movabs rax, 0x726f777373617040   ; little-endian bytes -> "@passwor"
mov word [var_412h], 0x64        ; final "d" plus terminator/storage context
```

Password hasil perhitungan dibandingkan dengan input pengguna, dimulai dengan pemeriksaan panjang dan dilanjutkan perbandingan byte.

## Stack-buffer observation

Catatan sebelumnya menunjukkan program menggunakan satu buffer stack berukuran besar untuk dua rentang data: bagian awal menyimpan password yang dimasukkan, sementara bagian setelah offset tertentu dipakai untuk expected password. Nama variabel yang ditampilkan decompiler/disassembler tidak selalu mewakili objek logis terpisah. Periksa alamat dan offset aktual sebelum menyimpulkan bahwa dua nama variabel menunjuk ke dua buffer yang berbeda.

## Worked example from the recorded run

Untuk username `Hi`:

| Character | Input byte | XOR `0x23` | Two-digit hex |
|---|---:|---:|---|
| `H` | `0x48` | `0x6b` | `6b` |
| `i` | `0x69` | `0x4a` | `4a` |

Expected password dari formula tersebut adalah:

```text
6b4a@password
```

Catatan run sebelumnya melaporkan input ini menghasilkan `Access granted!` pada binary native dan pada C reconstruction yang digunakan untuk cross-check. Hash binary, versi tool, exact build command reconstruction, dan transcript lengkap tidak tersedia dalam ZIP sumber; karena itu detail tersebut tidak diklaim di sini.

## Verification notes and limitations

Dua jalur verifikasi yang dicatat dalam sumber:

1. **Native binary pada WSL2/Linux ELF:** menjalankan program dengan username `Hi` dan password hasil formula; output tercatat `Access granted!`.
2. **Reconstructed C source:** hasil formula dibandingkan dengan rekonstruksi komunitas oleh `#rvze` yang digunakan sebagai cross-check, bukan sebagai sumber analisis disassembly utama.

Untuk membuat eksperimen sepenuhnya reproducible, lengkapi pada pengujian berikutnya: SHA-256 binary, distro/kernel, versi `radare2`/`rabin2`, exact command, input/output tersanitasi, dan versi/source reconstruction yang digunakan.

## Methodology note

Catatan awal menggunakan pencarian terarah pada output disassembly. Perintah berikut dapat membantu inspeksi, tetapi hasilnya tetap harus dibaca dalam konteks control flow dan data flow:

```bash
r2 -q -e scr.color=0 -c 'aaa; pdf @ main' XorGate | grep -n 'xor'
r2 -q -e scr.color=0 -c 'aaa; pdf @ main' XorGate | grep -n 'movabs'
r2 -q -e scr.color=0 -c 'aaa; pdf @ main' XorGate | grep -n 'cmp'
```

Menonaktifkan ANSI color output membantu menghindari karakter escape yang dapat mengganggu pencarian teks pada pipe. Perhatikan pula idiom `xor reg, reg` yang sering dipakai untuk mengosongkan register dan bukan operasi XOR terhadap data input.

## Credits

Catatan sumber menyebut rekonstruksi C oleh `#rvze` (Telegram: [@internetrvze](https://t.me/internetrvze)) digunakan untuk cross-verification. Atribusi ini dipertahankan sebagai konteks; pastikan izin dan kebutuhan atribusi sesuai sebelum menyertakan ulang materi pihak ketiga.

## Classification

Latihan reverse engineering tentang transformasi password berbasis XOR satu byte (`0x23`) dan hex encoding. Hasil ini menjelaskan logika challenge tersebut; tidak dengan sendirinya membuktikan adanya kelemahan keamanan pada produk atau sistem dunia nyata.

## Publication reminder

Aturan publikasi terbaru tidak disertakan dalam snapshot ZIP. Pertahankan file ini di repository publik hanya setelah memastikan Crackmes.one mengizinkan publikasi solusi yang ditampilkan. Menghilangkan flag tidak otomatis berarti full solution boleh dipublikasikan.

# Git Exposure Scanner

Script Bash untuk mencari subdomain target lalu mendeteksi potensi `.git` exposure pada subdomain tersebut.

Credit: **Ghanott**

## Fitur

- Enumerasi subdomain dari `crt.sh`
- Fallback ke `assetfinder` jika `crt.sh` tidak mengembalikan hasil
- Pengecekan endpoint `/.git/HEAD` menggunakan `httpx_projectdiscovery`
- Output hasil ke file `.txt`

## Requirements

Pastikan tools berikut sudah tersedia:

- `bash`
- `curl`
- `jq`
- `assetfinder`
- `httpx_projectdiscovery`
- `anew`

## Cara Pakai

1. Beri izin eksekusi:

```bash
chmod +x gitExposure.sh
```

2. Jalankan script dengan domain target:

```bash
./gitExposure.sh tesla.com
```

## Output

Setelah selesai, script akan membuat 2 file:

- `tesla.com-subdomains_list.txt`  
  Berisi daftar subdomain yang ditemukan.
- `tesla.com-git_exposure_results.txt`  
  Berisi hasil endpoint yang terindikasi exposure `.git`.

## Contoh

```bash
./gitExposure.sh example.com
```

Output:

- `example.com-subdomains_list.txt`
- `example.com-git_exposure_results.txt`

## Catatan

- Gunakan hanya pada domain/aset yang Anda miliki izin untuk diuji.
- Script ini melakukan pengecekan awal (surface-level), bukan validasi full compromise.

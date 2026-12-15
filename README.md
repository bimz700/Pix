# Pix

Tool untuk pengujian keamanan Wi-Fi yang rentan terhadap serangan **WPS Pixie Dust**, dijalankan melalui Termux di Android.

> [!WARNING]
> Tool ini hanya untuk tujuan edukasi dan pengujian pada jaringan milik sendiri atau jaringan yang kamu punya izin tertulis untuk mengujinya. Penulis tidak bertanggung jawab atas kerugian atau kerusakan apa pun yang disebabkan oleh penggunaan tool ini. **DWYOR** (*Do With Your Own Risk*).

## Persyaratan

- Android dengan akses *root*
- [Termux](https://termux.dev/) dari **F-Droid** atau **GitHub** (jangan dari Play Store)
- Antarmuka Wi-Fi yang mendukung mode yang dibutuhkan, misalnya `wlan0`

## Instalasi

### 1. Update Termux

```bash
pkg update
pkg upgrade
```

### 2. Install paket yang dibutuhkan

```bash
pkg install git
pkg install root-repo
pkg install tsu
pkg install wget
pkg install python-pip
pkg install openssl-tool
pkg install wpa-supplicant pixiewps iw 
```

### 3. Install dependensi Python

```bash
pip install --upgrade pip
pip install wcwidth
```

### 4. Clone repository

```bash
git clone --depth 1 https://github.com/bimz700/Pix.git
cd ~/Pix
```

## Penggunaan

Jalankan serangan Pixie Dust:

```bash
sudo python3 oneshot.py -i wlan0 --iface-down -K
```

Contoh lain:

```bash
# Brute-force online
sudo python3 oneshot.py -i wlan0 --iface-down -B

# WPS Push Button
sudo python3 oneshot.py -i wlan0 --iface-down --push-button-connect

# Target AP tertentu berdasarkan BSSID
sudo python3 oneshot.py -i wlan0 -b AA:BB:CC:DD:EE:FF --iface-down -K
```

## Opsi

### Wajib

| Opsi | Keterangan |
| --- | --- |
| `-i, --interface=<wlan0>` | Nama antarmuka Wi-Fi yang akan digunakan |

### Opsional

| Opsi | Keterangan |
| --- | --- |
| `-b, --bssid=<mac>` | BSSID dari AP target |
| `-p, --pin=<wps pin>` | Gunakan PIN yang ditentukan (string apa saja, atau PIN 4/8 digit) |
| `-K, --pixie-dust` | Jalankan serangan Pixie Dust |
| `-B, --bruteforce` | Jalankan serangan *brute-force online* |
| `--push-button-connect` | Jalankan koneksi tombol tekan (WPS Push Button) |

### Lanjutan

| Opsi | Keterangan |
| --- | --- |
| `-d, --delay=<n>` | Jeda antar percobaan PIN (default: `0`) |
| `-w, --write` | Tulis kredensial AP ke berkas jika berhasil |
| `-F, --pixie-force` | Jalankan Pixiewps dengan opsi `--force` (*brute-force* seluruh rentang) |
| `-X, --show-pixie-cmd` | Selalu tampilkan perintah Pixiewps |
| `--vuln-list=<filename>` | Gunakan berkas kustom berisi daftar perangkat rentan (default: `vulnwsc.txt`) |
| `--iface-down` | Matikan antarmuka jaringan saat pekerjaan selesai |
| `-l, --loop` | Jalankan berulang (*loop*) |
| `-r, --reverse-scan` | Balikkan urutan jaringan dalam daftar, berguna untuk layar kecil |
| `--mtk-wifi` | Aktifkan driver Wi-Fi MediaTek saat startup dan nonaktifkan saat keluar. Untuk adapter Wi-Fi internal di SoC MediaTek. Matikan Wi-Fi di pengaturan sistem sebelum digunakan |
| `-v, --verbose` | Tampilkan output rinci |

## Catatan

- Gunakan Termux dari **F-Droid** atau **GitHub**.
- Untuk `--mtk-wifi`, matikan Wi-Fi di pengaturan sistem sebelum menjalankan tool.
- Hasil pengujian sangat bergantung pada perangkat, driver Wi-Fi, dan apakah AP target memang rentan terhadap WPS Pixie Dust.

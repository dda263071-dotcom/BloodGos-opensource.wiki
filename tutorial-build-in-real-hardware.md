# Install & Run BloodG OS on Real Hardware

⚠️⚠️⚠️ **PERINGATAN KERAS — BACA SEBELUM LANJUT** ⚠️⚠️⚠️

**BloodG OS adalah HOBBY / EDUCATIONAL OPERATING SYSTEM.**

* ❌ **BELUM STABIL**
* ❌ **TIDAK ADA DATA PROTECTION**
* ❌ **TIDAK ADA FILE RECOVERY**
* ❌ **DAPAT MENGHAPUS SELURUH DATA DISK**

> 🔥 **SALAH LANGKAH = DATA HILANG PERMANEN** 🔥

👉 **JANGAN INSTALL di PC utama / laptop pribadi / PC kerja.**
👉 **GUNAKAN PC UJI COBA / LAPTOP BEKAS / VM USB BOOT ONLY.**

Jika kamu **tidak paham risiko ini**, **HENTIKAN SEKARANG**.

---

## 1. Status Real Hardware Support

BloodG OS saat ini:

* ✅ Boot via BIOS (Legacy)
* ❌ **BELUM mendukung UEFI**
* ❌ **BELUM mendukung GPT**
* ❌ **BELUM multitasking penuh**

Media yang didukung:

* 💾 **USB Flashdisk**
* 💿 **CD/DVD (ISO)**

---

## 2. Apa yang Akan Kamu Lakukan?

Proses ini akan:

1. Membuat image BloodG OS
2. Menulis image ke USB (RAW WRITE)
3. Boot langsung ke kernel BloodG OS

⚠️ **SEMUA DATA DI USB AKAN TERHAPUS**

---

## 3. Persiapan (WAJIB)

### Hardware

* 1 PC uji coba (x86 / x86_64)
* 1 USB Flashdisk **kosong** (min 1 GB)

### Software (PC Linux disarankan)

* `dd`
* `lsblk`
* `make`

---

## 4. Download BloodG OS (Prebuilt Image)

> 🔔 **Gunakan hanya image resmi dari GitHub Release.**

1. Buka halaman **Releases** BloodG OS
2. Download:

   * `bloodg-os.img`

❌ Jangan gunakan image random dari internet.

---

## 5. Verifikasi USB Target (SANGAT PENTING)

Colokkan USB, lalu:

```bash
lsblk
```

Contoh output:

```
sda   512G  disk  <-- HDD UTAMA (JANGAN SENTUH)
sdb     8G  disk  <-- USB TARGET
```

⚠️ **SALAH PILIH DEVICE = HARD DISK TERHAPUS**

---

## 6. Tulis Image ke USB (RAW MODE)

```bash
sudo dd if=bloodg-os.img of=/dev/sdX bs=4M status=progress conv=fsync
```

Ganti `sdX` dengan USB kamu (contoh: `sdb`).

Setelah selesai:

```bash
sync
```

---

## 7. Boot BloodG OS

1. Cabut USB dengan aman
2. Masuk BIOS (DEL / F2 / F12)
3. **DISABLE UEFI**
4. **ENABLE Legacy / CSM**
5. Pilih boot dari USB

Jika berhasil:

* Bootloader BloodG OS muncul
* Kernel berjalan langsung

---

## 8. HAL YANG TIDAK BOLEH DILAKUKAN ❌

* ❌ Install ke HDD / SSD utama
* ❌ Dual boot dengan OS lain
* ❌ Gunakan PC penting
* ❌ Eksperimen tanpa backup

---

## 9. Troubleshooting Real Hardware

### ❌ Blank Screen

* GPU tidak kompatibel
* Gunakan VGA lama / QEMU dulu

### ❌ Freeze Saat Boot

* BIOS tidak kompatibel
* Coba PC lain

---

## 10. Rekomendasi AMAN

Jika tujuan kamu:

* Belajar OSDev → **QEMU**
* Testing ringan → **USB di PC bekas**
* Development → **Emulator + Serial Debug**

---

## 11. Legal & Responsibility Notice

> ⚠️ Dengan melanjutkan, kamu **bertanggung jawab penuh** atas:
>
> * Kerusakan data
> * Kerusakan perangkat
> * Kehilangan informasi

Developer BloodG OS **TIDAK BERTANGGUNG JAWAB** atas kerusakan apapun.

---

🛑 **INI ADALAH SOFTWARE EKSPERIMENTAL.**
🧠 Gunakan dengan **kesadaran penuh**.
🔥 **JANGAN SEMBARANG COBA.**

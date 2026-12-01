# Job Sheet Praktikum — Instalasi dan Konfigurasi MikroTik CHR pada GNS3 dengan VirtualBox

![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![GNS3](https://img.shields.io/badge/GNS3-v2.2.61-green)
![MikroTik](https://img.shields.io/badge/MikroTik-CHR%207.25.1-red)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.22-orange)

> **Mata Pelajaran / Topik:** Instalasi dan Konfigurasi MikroTik Cloud Hosted Router (CHR) pada GNS3 dengan VirtualBox  
> **Sistem Operasi:** Windows 11  
> **Alokasi Waktu:** 4 × 45 menit  
> **Nomor Jobsheet:** `01/GNS3-MT/2024`

---

## Daftar Isi

- [Perubahan Khusus Windows 11](#perubahan-khusus-windows-11)
- [Tujuan Pembelajaran](#tujuan-pembelajaran)
- [Alat dan Bahan](#alat-dan-bahan)
- [Keselamatan Kerja](#keselamatan-kerja)
- [Dasar Teori Ringkas](#dasar-teori-ringkas)
- [Langkah Kerja](#langkah-kerja)
  - [A. Instalasi Prasyarat](#a-instalasi-prasyarat)
  - [B. Instalasi GNS3 VM pada VirtualBox](#b-instalasi-gns3-vm-pada-virtualbox)
  - [C. Deploy MikroTik CHR pada VirtualBox](#c-deploy-mikrotik-chr-pada-virtualbox)
  - [D. Import MikroTik CHR ke GNS3](#d-import-mikrotik-chr-ke-gns3)
  - [E. Menjalankan MikroTik CHR di GNS3](#e-menjalankan-mikrotik-chr-di-gns3)
  - [F. Integrasi GNS3 dengan Microsoft Windows Terminal](#f-integrasi-gns3-dengan-microsoft-windows-terminal)
- [Tugas Praktikum](#tugas-praktikum)
- [Pertanyaan Diskusi](#pertanyaan-diskusi)
- [Kesimpulan](#kesimpulan)

---

<a id="perubahan-khusus-windows-11"></a>
## Perubahan Khusus Windows 11

| Komponen | Versi Lama (Windows 10) | Versi Diperbarui (Windows 11, Des 2026) |
|----------|--------------------------|------------------------------------------|
| Windows Terminal | Instal manual dari Store/GitHub | Sudah tersedia default; versi stabil **1.25.3131.0** |
| Telnet Client | Control Panel → Turn Windows features on/off | **Settings → System → Optional features → Telnet Client** |
| VirtualBox | VirtualBox versi lama | **VirtualBox 7.2.22** (mendukung Windows 11 dan Windows on ARM)[reference:0] |
| Hyper-V / VBS | Umumnya tidak aktif | Perlu diperiksa jika VirtualBox gagal menjalankan VM |
| Console command | `wt -w 1 new-tab ...` | Tetap sama; gunakan `wt.exe` jika `wt` tidak dikenali |

> **Catatan kompatibilitas:** Jika VirtualBox gagal menjalankan VM di Windows 11, pastikan fitur **Virtualization (VT-x/AMD-V)** aktif di BIOS/UEFI. Jika masih gagal, nonaktifkan sementara **Hyper-V**, **Windows Hypervisor Platform**, dan **Memory Integrity/Core Isolation** melalui Windows Features atau Windows Security.

---

<a id="tujuan-pembelajaran"></a>
## Tujuan Pembelajaran

Setelah mengikuti praktikum ini, peserta didik diharapkan mampu:

- [ ] Menginstal GNS3 All-in-One beserta komponen pendukungnya (Wireshark dan Npcap).
- [ ] Menginstal dan mengimpor GNS3 VM ke dalam VirtualBox pada Windows 11.
- [ ] Men-deploy image MikroTik Cloud Hosted Router (CHR) pada VirtualBox.
- [ ] Mengimpor MikroTik CHR ke dalam GNS3 sebagai perangkat router.
- [ ] Menjalankan dan mengonfigurasi dasar MikroTik CHR di GNS3.
- [ ] Mengintegrasikan GNS3 dengan Microsoft Windows Terminal sebagai console aplikasi.

---

<a id="alat-dan-bahan"></a>
## Alat dan Bahan

| No | Nama Alat/Bahan | Spesifikasi / Keterangan |
|:--:|-----------------|--------------------------|
| 1 | PC / Laptop | Windows 11, RAM minimal 8 GB, ruang disk ≥ 20 GB |
| 2 | GNS3 All-in-One Installer | Versi stabil **`v2.2.61`** dari GitHub `GNS3/gns3-gui`[reference:1] |
| 3 | Wireshark | Versi stabil **`4.6.10`** atau lebih baru[reference:2] |
| 4 | Npcap | Versi stabil **`1.90`**[reference:3] |
| 5 | GNS3 VM (VirtualBox Image) | File `GNS3.VM.VirtualBox.2.2.61.zip` (sesuaikan dengan versi GNS3) |
| 6 | Oracle VirtualBox | Versi **`7.2.22`** yang mendukung Windows 11[reference:4] |
| 7 | Image MikroTik CHR | **`chr-7.25.1.vdi`** — RouterOS 7.25.1 stable[reference:5] |
| 8 | Microsoft Windows Terminal | Sudah tersedia di Windows 11; versi stabil **`1.25.3131.0`**[reference:6] |
| 9 | Koneksi Internet | Untuk mengunduh komponen |

---

<a id="keselamatan-kerja"></a>
## Keselamatan Kerja

1. Pastikan komputer dalam kondisi baik dan tidak terpasang perangkat yang tidak diperlukan.
2. Simpan seluruh file installer dalam satu folder khusus, misalnya `C:\Homelab\Installer`.
3. Jangan mengubah pengaturan BIOS/UEFI tanpa izin instruktur.
4. Matikan Virtual Machine dengan prosedur yang benar (`shutdown`), bukan dengan menutup jendela secara paksa.
5. Backup konfigurasi router sebelum melakukan perubahan besar.
6. Pada Windows 11, periksa fitur virtualisasi dan Hyper-V sebelum menjalankan VirtualBox.

---

<a id="dasar-teori-ringkas"></a>
## Dasar Teori Ringkas

- **GNS3** adalah simulator jaringan grafis yang memungkinkan pengguna membangun topologi jaringan menggunakan perangkat virtual (VirtualBox, VMware, QEMU, dan perangkat asli).
- **GNS3 VM** adalah virtual machine khusus yang menjalankan GNS3 server, sehingga perangkat virtual dapat dijalankan secara terpusat.
- **MikroTik Cloud Hosted Router (CHR)** adalah versi RouterOS yang dirancang untuk berjalan sebagai virtual machine (VDI, VMDK, QCOW2, dll.).
- **Linked Base VM** adalah fitur GNS3 untuk membuat banyak instance router dari satu image dasar tanpa menduplikasi file secara penuh.
- **Windows Terminal** adalah aplikasi terminal modern bawaan Windows 11 yang mendukung tab, sehingga cocok digunakan sebagai console aplikasi GNS3.

---

<a id="langkah-kerja"></a>
## Langkah Kerja

<a id="a-instalasi-prasyarat"></a>
### A. Instalasi Prasyarat

- [ ] Unduh **GNS3 All-in-One Installer versi 2.2.61** dari GitHub:

  ```text
  https://github.com/GNS3/gns3-gui/releases/tag/v2.2.61
  ```

- [ ] Jalankan installer dan pilih **pengaturan default**.
- [ ] Installer GNS3 AIO mungkin masih memasang **Wireshark** dan **Npcap** versi lama. Unduh dan pasang versi terbaru secara terpisah:

  ```text
  Wireshark 4.6.10 : https://www.wireshark.org/download.html
  Npcap 1.90       : https://npcap.com/#download
  ```

- [ ] Pada saat pertama kali GNS3 dijalankan, akan muncul saran untuk mengunduh **GNS3 VM**. Karena tidak menggunakan VMware, unduh image VirtualBox yang sesuai dengan versi GNS3 (2.2.61):

  ```text
  https://github.com/GNS3/gns3-gui/releases/download/v2.2.61/GNS3.VM.VirtualBox.2.2.61.zip
  ```

- [ ] Ekstrak file zip tersebut hingga diperoleh file **`GNS3 VM.ova`**.
- [ ] Pastikan **VirtualBox 7.2.22** sudah terpasang dan dapat dijalankan di Windows 11.

---

<a id="b-instalasi-gns3-vm-pada-virtualbox"></a>
### B. Instalasi GNS3 VM pada VirtualBox

- [ ] Buka **VirtualBox** → menu **File → Import Appliance**.
- [ ] Pilih file `GNS3 VM.ova`, klik **Next**.
- [ ] Pada pengaturan appliance, pilih lokasi penyimpanan VM, misalnya `C:\Homelab`. Klik **Import**.
- [ ] Buka **GNS3 → Help → Setup Wizard**.
- [ ] Pastikan opsi **“Run appliances in a virtual machine”** terpilih. Klik **Next**.
- [ ] Pada layar **Local server configuration**, biarkan nilai default. Klik **Next**.
- [ ] Pada layar **Local server status**, pastikan koneksi ke server GNS3 lokal **berhasil** (status hijau). Klik **Next**.
- [ ] GNS3 akan kembali memperingatkan bahwa VMware tidak ditemukan — abaikan.
- [ ] Pada layar **GNS3 VM**, pilih **VirtualBox**. GNS3 akan mendeteksi VM `GNS3 VM` dan mengisi kolom **VM name**. Klik **Next**.
- [ ] Tunggu hingga GNS3 VM berjalan di VirtualBox dan status **GNS3 VM** berwarna **hijau** pada jendela **Servers Summary**. Klik **Finish**.

> Jika VM gagal berjalan di Windows 11, periksa kembali pengaturan virtualisasi, Hyper-V, dan Memory Integrity pada bagian [Perubahan Khusus Windows 11](#perubahan-khusus-windows-11).

---

<a id="c-deploy-mikrotik-chr-pada-virtualbox"></a>
### C. Deploy MikroTik CHR pada VirtualBox

- [ ] Unduh image MikroTik CHR dari:

  ```text
  https://mikrotik.com/download
  ```

  Pilih bagian **Cloud Hosted Router** → **VDI image 7.25.1 stable**.

  URL langsung (contoh, sesuaikan dengan versi yang tersedia di halaman unduhan):

  ```text
  https://download.mikrotik.com/routeros/7.25.1/chr-7.25.1.vdi
  ```

- [ ] Buka **VirtualBox** → klik **New**.
- [ ] Isi konfigurasi berikut:

  | Field | Nilai |
  |-------|-------|
  | Name | `MikroTikv7251` |
  | Folder | `C:\Homelab` |
  | Type | Linux |
  | Version | Other Linux (64-bit) |

- [ ] Klik **Next**. VirtualBox akan membuat folder VM baru, misalnya `C:\Homelab\MikroTikv7251`.
- [ ] Biarkan memori default **512 MB**. Klik **Next**.
- [ ] Pilih **“Use an existing virtual hard disk file”**, lalu arahkan ke file `chr-7.25.1.vdi` yang telah disalin ke folder VM. Klik **Create**.
- [ ] Secara default hanya ada **1 Network Adapter** dalam mode **NAT** sebagai WAN untuk akses Internet.

  > Jika **tidak** memerlukan akses Internet, ubah **Adapter 1** menjadi **Not attached**.

- [ ] Klik tab **Adapter 2** → centang **Enable Network Adapter** → pilih **Not attached** → klik **OK**.

  > Langkah ini opsional dan dapat disesuaikan dengan kebutuhan topologi.

- [ ] **Start** VM MikroTik CHR, lalu login:

  ```text
  Username : admin
  Password : (kosong, langsung Enter)
  ```

- [ ] Uji konektivitas Internet dengan perintah:

  ```routeros
  ping 8.8.8.8
  ```

- [ ] Setelah dipastikan berfungsi, **shutdown** VM MikroTik CHR.

---

<a id="d-import-mikrotik-chr-ke-gns3"></a>
### D. Import MikroTik CHR ke GNS3

- [ ] Buka **GNS3 → Edit → Preferences → VirtualBox → VirtualBox VMs** → klik **New**.
- [ ] Pada layar **Server**, pilih **“Run this VirtualBox VM on my local computer”** → **Next**.
- [ ] Pilih VM **`MikroTikv7251`** dari dropdown.
- [ ] Centang **“Use as a linked base VM”** agar dapat membuat beberapa instance router. Klik **Finish**.
- [ ] Klik tombol **Edit** pada VM tersebut:
  - [ ] Pada **General settings**, ubah **Category** dari *End devices* menjadi **Routers**.
  - [ ] Ubah **Symbol** sesuai kebutuhan, misalnya simbol router.
  - [ ] Ubah **Console type** dari `none` menjadi **`telnet`**.
- [ ] Pada tab **Network**, klik **Edit**:
  - [ ] Set **Adapters** = **2** atau sesuai kebutuhan.
  - [ ] Centang **“Allow GNS3 to use any configured VirtualBox adapter”**.
  - [ ] Klik **OK**.
- [ ] Klik **OK** untuk menutup jendela Preferences.

MikroTik CHR kini muncul di panel **Routers** pada GNS3.

---

<a id="e-menjalankan-mikrotik-chr-di-gns3"></a>
### E. Menjalankan MikroTik CHR di GNS3

- [ ] Buat **project baru** di GNS3, lalu tambahkan **MikroTik CHR** ke workspace.
- [ ] **Start** router, lalu buka **console**-nya.
- [ ] Tampilkan daftar interface:

  ```routeros
  /interface/print
  ```

  > Catatan: nama interface mungkin **bukan** `ether1` / `ether2`.

- [ ] Tambahkan IP address dengan sintaks:

  ```routeros
  ip address add address=10.10.10.1/24 interface=ether3
  ```

- [ ] Tambahkan **MikroTik CHR kedua** ke topologi, start, dan beri IP address pada subnet yang sama, misalnya `10.10.10.2/24`.
- [ ] Uji konektivitas antar router:

  ```routeros
  ping 10.10.10.2
  ```

- [ ] Simpan konfigurasi router dengan perintah:

  ```routeros
  system/backup/save
  ```

---

<a id="f-integrasi-gns3-dengan-microsoft-windows-terminal"></a>
### F. Integrasi GNS3 dengan Microsoft Windows Terminal

- [ ] Di Windows 11, **Microsoft Windows Terminal sudah terpasang secara default** (versi stabil 1.25.3131.0). Jika belum ada, pasang dari Microsoft Store atau GitHub:

  ```text
  https://github.com/microsoft/terminal
  ```

- [ ] Buka Windows Terminal → klik kanan **title bar** → **Settings**.
- [ ] Pilih **Profiles → Defaults** → **Additional settings → Advanced**.
- [ ] Aktifkan opsi **“Suppress title changes”** → klik **Save**.

  > Agar judul tab dapat diubah sesuai nama perangkat di GNS3.

- [ ] Aktifkan fitur **Telnet Client** pada Windows 11:
  - [ ] Buka **Settings → System → Optional features**.
  - [ ] Klik **View features** / **Add an optional feature**.
  - [ ] Cari **Telnet Client** → klik **Next** → **Install**.
  - [ ] Alternatif: buka **Control Panel → Programs → Turn Windows features on or off** → centang **Telnet Client** → **OK**.

- [ ] Di GNS3: **Edit → Preferences → General preferences → Console applications**.
- [ ] **Backup** pengaturan default:

  ```text
  putty_standalone.exe -telnet %h %p -loghost "%d"
  ```

- [ ] Klik **Edit**, lalu ganti dengan:

  ```text
  wt -w 1 new-tab --title %d PowerShell telnet %h %p
  ```

  > Jika perintah `wt` tidak dikenali, gunakan `wt.exe`:

  ```text
  wt.exe -w 1 new-tab --title %d PowerShell telnet %h %p
  ```

- [ ] Klik **OK**.
- [ ] Uji dengan membuka console router. Console akan terbuka sebagai **tab** di Windows Terminal.

  > Jika prompt login belum muncul, tekan **Enter**.

---

<a id="tugas-praktikum"></a>
## Tugas Praktikum

1. Buat topologi sederhana berisi **2 unit MikroTik CHR** yang saling terhubung.
2. Konfigurasikan IP address pada kedua router sehingga dapat saling **ping**.
3. Simpan konfigurasi masing-masing router menggunakan perintah `system/backup/save`.
4. Dokumentasikan hasil praktikum dalam bentuk **laporan** yang berisi:
   - Screenshot setiap langkah penting: instalasi, import VM, konfigurasi IP, dan hasil ping.
   - Tabel pengalamatan IP yang digunakan.
   - Kendala yang dialami beserta solusinya.

---

<a id="pertanyaan-diskusi"></a>
## Pertanyaan Diskusi

1. Mengapa pada langkah C memori VM MikroTik CHR dibiarkan pada nilai default 512 MB? Apa pengaruhnya terhadap performa?
2. Jelaskan fungsi opsi **“Use as a linked base VM”** pada GNS3 dan apa keuntungannya.
3. Mengapa console type pada MikroTik CHR di GNS3 harus diubah dari `none` menjadi `telnet`?
4. Apa perbedaan antara perintah `system/backup/save` dengan menyimpan konfigurasi menggunakan `/export`?
5. Jelaskan mengapa perlu mengaktifkan **“Suppress title changes”** pada Windows Terminal saat integrasi dengan GNS3.
6. Sebutkan perbedaan langkah integrasi Windows Terminal dan Telnet Client antara Windows 10 dan Windows 11.

---

<a id="kesimpulan"></a>
## Kesimpulan

> *Diisi oleh peserta didik setelah menyelesaikan praktikum.*

```text
Tuliskan kesimpulan praktikum di sini.
```

---

## Lembar Pengesahan

| Komponen | Keterangan |
|----------|------------|
| Paraf Instruktur | ____________________ |
| Tanggal | ____________________ |
| Nilai | ____________________ |

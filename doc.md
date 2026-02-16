# PX4

---

## 1. Pengenalan PX4
PX4 adalah autopilot open-source yang digunakan untuk mengendalikan drone dan kendaraan otonom lainnya. PX4 mendukung berbagai jenis hardware dan dapat dikembangkan sesuai kebutuhan.

### Pengertian Dasar
- **Autopilot**: Sistem otomatis yang mengendalikan drone tanpa intervensi manual secara terus-menerus.
- **Firmware**: Perangkat lunak yang berjalan di hardware autopilot untuk mengatur sensor, aktuator, dan logika penerbangan.
- **Ground Control Station (GCS)**: Aplikasi di komputer/ponsel untuk memantau dan mengendalikan drone (contoh: QGroundControl).
- **Sensor**: Perangkat seperti GPS, IMU, barometer, dan magnetometer yang memberikan data ke autopilot.
- **Actuator**: Komponen yang digerakkan oleh autopilot, seperti motor dan servo.

---

### Apa yang akan dipelajari?
- Konsep dasar PX4
- Instalasi dan setup
- Simulasi dan uji coba
- Pengembangan dan modifikasi

---

## 2. Persiapan Lingkungan
### a. Sistem Operasi
Disarankan menggunakan Linux (Ubuntu) untuk kemudahan instalasi.

### b. Instalasi Dependensi
- Pastikan sudah menginstall `git`, `python3`, dan `pip`.
- Ikuti petunjuk instalasi di [PX4 Docs](https://docs.px4.io/).

---

## 3. Instalasi PX4
1. Clone repository PX4:
	```bash
	git clone https://github.com/PX4/PX4-Autopilot.git --recursive
	cd PX4-Autopilot
	```
2. Install dependensi:
	```bash
	bash ./Tools/setup/ubuntu.sh
	```

---

## 4. Simulasi Dasar
PX4 menyediakan simulasi menggunakan Gazebo atau JMAVSim.

### Menjalankan Simulasi:
```bash
make px4_sitl gazebo
```

---

## 5. Struktur Proyek PX4
- `src/` : Kode sumber utama
- `ROMFS/` : File konfigurasi dan misi
- `Tools/` : Alat bantu pengembangan

---

## 5a. Parameter Dasar PX4
Parameter adalah variabel konfigurasi yang mengatur perilaku autopilot. Berikut beberapa parameter simpel yang sering digunakan:

- **MPC_THR_MAX**: Batas maksimum throttle (daya motor) yang diizinkan.
- **MPC_THR_MIN**: Batas minimum throttle.
- **MPC_XY_VEL_MAX**: Kecepatan horizontal maksimum.
- **MPC_Z_VEL_MAX_DN**: Kecepatan turun maksimum.
- **MPC_Z_VEL_MAX_UP**: Kecepatan naik maksimum.
- **COM_ARM_MAG**: Mengatur apakah drone boleh arming jika ada error pada sensor magnetometer.

Parameter dapat diubah melalui QGroundControl pada menu Parameters.

---

## 6. Pengembangan Dasar
### a. Membuat Modul Baru
1. Buat folder modul di `src/modules/`
2. Tambahkan kode C++ sesuai template modul
3. Daftarkan modul di CMakeLists.txt

### b. Build Firmware
```bash
make px4_fmu-v5_default
```

---

## 7. Uji Coba dan Debugging
- Gunakan QGroundControl untuk monitoring dan konfigurasi
- Cek log di folder `build/` atau gunakan `dmesg`

---

## 8. Sumber Belajar Lain
- [PX4 Official Docs](https://docs.px4.io/)
- [PX4 YouTube Channel](https://www.youtube.com/c/PX4Autopilot)
- Forum PX4: https://discuss.px4.io/



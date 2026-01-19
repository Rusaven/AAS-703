# AAS-703

## Penjelasan Proyek dan Cara Kerja Sistem

Proyek ini mengimplementasikan **Reactive Finite State Machine (FSM)** pada robot simulasi berbasis **ROS 2 Jazzy**. Sistem dirancang untuk mengendalikan perilaku robot secara otomatis berdasarkan data sensor **LiDAR** dan sinyal **emergency stop**, tanpa menggunakan peta atau perencanaan jalur. Seluruh keputusan diambil secara real-time berdasarkan kondisi lingkungan di depan robot.

FSM dijalankan sebagai sebuah node ROS 2 bernama `fsm_controller` yang berfungsi sebagai pengendali utama pergerakan robot. Node ini membaca data sensor, menentukan state aktif robot, dan mengirimkan perintah kecepatan ke aktuator melalui topik `/cmd_vel`.

### Perilaku Robot yang Diimplementasikan

Sistem FSM terdiri dari tiga state utama:

1. **WANDER**  
   Robot bergerak maju lurus dengan kecepatan konstan selama tidak terdeteksi rintangan di depan robot. State ini merupakan kondisi normal ketika jalur aman.

2. **AVOID_OBSTACLE**  
   Ketika sensor LiDAR mendeteksi rintangan pada sektor depan robot (±30°) dengan jarak lebih kecil dari nilai ambang (`obstacle_threshold`), robot akan menghentikan gerakan maju dan berputar di tempat. Robot akan terus berputar selama rintangan masih terdeteksi dan hanya kembali ke state WANDER ketika jalur depan benar-benar bebas.

3. **EMERGENCY_STOP**  
   State ini aktif ketika node menerima sinyal darurat dari topik `/emergency_stop`. Pada kondisi ini, seluruh pergerakan robot dihentikan dan seluruh logika FSM lainnya diabaikan. State ini memiliki prioritas tertinggi dan hanya dinonaktifkan ketika sinyal darurat dilepas.

### Cara Kerja FSM

Pada saat node dijalankan, sistem membaca parameter seperti kecepatan gerak, kecepatan rotasi, jarak aman rintangan, dan frekuensi kontrol. Node kemudian berjalan dalam loop kontrol dengan frekuensi tertentu untuk memproses data sensor dan memperbarui state FSM.

Data LiDAR diproses dengan hanya mempertimbangkan sektor depan robot (±30°) untuk memastikan robot bereaksi hanya terhadap rintangan yang benar-benar menghalangi jalur. Nilai sensor yang tidak valid seperti `NaN`, `inf`, dan noise jarak sangat dekat diabaikan. Jarak terdekat dari rintangan di sektor ini digunakan sebagai dasar pengambilan keputusan.

Pada setiap siklus kontrol, FSM mengevaluasi kondisi sebagai berikut:
- Jika emergency stop aktif, robot langsung masuk ke state EMERGENCY_STOP.
- Jika tidak ada emergency stop dan jarak rintangan lebih kecil dari ambang batas, robot masuk ke state AVOID_OBSTACLE.
- Jika tidak ada rintangan, robot berada pada state WANDER.

Setiap state memiliki aksi yang berbeda dan menghasilkan perintah kecepatan (`Twist`) yang dikirim ke topik `/cmd_vel`. Transisi antar state terjadi secara otomatis dan deterministik berdasarkan kondisi sensor, tanpa intervensi manual.

### Karakteristik Sistem

Sistem FSM yang dibangun bersifat reaktif, deterministik, dan berjalan secara real-time. Pendekatan ini sederhana namun efektif untuk simulasi robot otonom dasar, pembelajaran konsep FSM, serta sebagai fondasi untuk pengembangan sistem navigasi robot yang lebih kompleks di masa depan.

---

Keterangan mengenai struktur proyek:
- `fsm_node.py` : Node utama yang berisi logika FSM
- `package.xml` : Metadata dan dependency ROS 2
- `setup.py`    : Konfigurasi paket Python ROS 2
- `build/`, `install/`, `log/` : Hasil build lokal (tidak wajib di-push ke GitHub)

---

## Build Workspace

Pastikan ROS 2 Jazzy sudah terpasang dan environment aktif.

```bash
cd ~/fsm_ws

colcon build

source install/setup.bash

ros2 launch jazzy_bot_sim fsm_node

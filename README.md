# AAS-703

# FSM Robot Simulation – ROS 2 Jazzy

Repository ini berisi **ROS 2 workspace** yang mengimplementasikan **Finite State Machine (FSM)** untuk mengendalikan perilaku robot simulasi. FSM digunakan untuk memodelkan perilaku robot secara deterministik melalui state dan transisi yang jelas, sehingga logika robot mudah dikembangkan, diuji, dan dipelihara.

Workspace ini dikembangkan dan diuji menggunakan **ROS 2 Jazzy Jalisco** dengan node berbasis Python (`rclpy`).

---

## Isi Proyek

Proyek ini berfokus pada:
- Implementasi **Finite State Machine (FSM)** untuk robot
- Node ROS 2 sebagai pengendali utama state
- Simulasi perilaku robot berbasis logika diskrit
- Struktur workspace standar ROS 2

FSM cocok digunakan untuk skenario seperti:
- Robot patroli
- Robot reaktif berbasis kondisi
- Simulasi perilaku robot sederhana hingga menengah

---

## Struktur Direktori

fsm_ws/
├── src/
│ └── jazzy_bot_sim/
│ ├── jazzy_bot_sim/
│ │ └── fsm_node/
│ │ ├── init.py
│ │ └── fsm_node.py
│ ├── package.xml
│ ├── setup.py
│ └── resource/
│ └── jazzy_bot_sim
├── build/
├── install/
└── log/


Keterangan:
- `fsm_node.py` : Node utama yang berisi logika FSM
- `package.xml` : Metadata dan dependency ROS 2
- `setup.py`    : Konfigurasi paket Python ROS 2
- `build/`, `install/`, `log/` : Hasil build lokal (tidak wajib di-push ke GitHub)

---

## Cara Kerja Sistem (FSM)

Sistem menggunakan pendekatan **Finite State Machine**, yang terdiri dari:
- **State**: kondisi aktif robot (misalnya idle, bergerak, berputar)
- **Transition**: perpindahan antar state
- **Condition/Event**: pemicu terjadinya transisi

Alur kerja umum:
1. Node FSM dijalankan
2. State awal diinisialisasi
3. Node mengevaluasi kondisi secara periodik
4. Jika kondisi terpenuhi, FSM berpindah ke state lain
5. Proses berulang hingga node dihentikan

Pendekatan ini membuat logika robot:
- Terstruktur
- Mudah dikembangkan
- Mudah dianalisis

---

## Build Workspace

Pastikan ROS 2 Jazzy sudah terpasang dan environment aktif.

```bash
cd ~/fsm_ws
colcon build

source install/setup.bash

ros2 launch jazzy_bot_sim fsm_node

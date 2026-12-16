# **3D Visualization of Creative Co-Working Space Science Techno Park ITS**
---

## **Anggota Kelompok**
---

| No. | Nama | NRP |
| --- | --- | --- |
| 1 | Erica Triana Widyastuti | 5025241069 |
| 2 | Nasyita Larasati Ertyananda | 5025241201 |
| 3 | Rahma Sakinah | 5025241222 |

Project ini merupakan visualisasi 3D interaktif gedung Creative Co-Working Space (CCWS) Science Techno Park ITS yang dikembangkan menggunakan **Three.js** dan **Blender**. Visualisasi mencakup eksterior, interior, serta lingkungan sekitar gedung berdasarkan dokumentasi foto lokasi.

Pengguna dapat mengeksplorasi bangunan melalui berbagai sudut kamera, berjalan di dalam dan di sekitar gedung, serta mengatur waktu untuk melihat perubahan pencahayaan secara real-time.

## **Fitur Utama**
---

### **1. Visualisasi Eksterior**
---

- Pemodelan fasad, atap, pintu masuk, jendela, dan kanopi menggunakan Blender.
- Area parkir mobil dan motor, paving, pagar, taman, dan lampu jalan.
- Vegetasi procedural berupa pohon, palem, tanaman pot, dan rumput.
- Model mobil 3D dari library eksternal yang disimpan secara lokal.

### **2. Visualisasi Interior**
---

Interior dibangun secara modular menggunakan Three.js, meliputi:

- Lobi dan area OPOP Training Center.
- Ruang kerja dan ruang diskusi.
- Area kafe, meja kasir, kulkas, dan gerobak.
- Sofa, meja, kursi, lemari, dan furnitur lainnya.
- Maket kereta api, pajangan domba, serta mural dan dekorasi ruangan.

### **3. Navigasi Interaktif**
---

- **Orbit Mode:** melihat bangunan dari berbagai arah dengan kontrol kamera menggunakan mouse.
- **Walk Mode:** menjelajahi lingkungan dan interior dari perspektif orang pertama.
- **Camera Presets:** delapan sudut pandang eksterior dan lima sudut pandang interior.
- **Collision Detection:** mendeteksi penghalang dan permukaan pijakan pada mode jalan.
- **Auto Rotate:** memutar kamera secara otomatis.
- **Fullscreen:** menampilkan visualisasi dalam mode layar penuh.

### **4. Simulasi Waktu dan Pencahayaan**
---

- Pengaturan waktu melalui slider 00.00–24.00.
- Perubahan posisi matahari, intensitas cahaya, dan warna langit berdasarkan waktu.
- Siklus siang dan malam otomatis.
- Pencahayaan interior dan lampu jalan yang menyesuaikan kondisi lingkungan.
- Bayangan yang dapat diaktifkan atau dinonaktifkan.

### **5. Animasi Lingkungan**
---

- Pergerakan daun dan rumput mengikuti simulasi angin.
- Pergerakan awan pada langit.
- Transisi kamera yang halus saat berpindah sudut pandang.

## **Implementasi Konsep Grafika Komputer**
---

| Konsep | Implementasi |
| --- | --- |
| 3D Modeling | Pemodelan eksterior menggunakan Blender serta pemodelan interior dan vegetasi menggunakan Three.js. |
| Geometric Transformation | Translasi, rotasi, dan scaling untuk penempatan objek. |
| Scene Graph | Pengelompokan objek menggunakan `THREE.Group` dan hubungan parent-child. |
| Camera & Projection | Perspective Camera, OrbitControls, dan PointerLockControls. |
| Lighting & Material | DirectionalLight, HemisphereLight, PointLight, dan material berbasis pencahayaan. |
| Texture Mapping | Tekstur paving, lantai kayu, kulit pohon, mural, serta detail permukaan objek. |
| Animation | Render loop, interpolasi kamera, perubahan waktu, dan animasi lingkungan. |
| Shader | Vertex shader untuk deformasi vegetasi akibat angin. |
| Raycasting | Deteksi tabrakan dan permukaan pijakan pada mode jalan. |
| Rendering Optimization | GPU instancing pada dedaunan dan rumput, penggunaan ulang geometri dan material, serta pengaturan bayangan. |

## **Teknologi yang Digunakan**
---

| Teknologi | Kegunaan |
| --- | --- |
| Three.js r170 | Library utama visualisasi 3D interaktif. |
| WebGL | Rendering grafika 3D pada browser. |
| Blender | Pemodelan dan ekspor model eksterior. |
| JavaScript (ES Modules) | Logika aplikasi, interaksi, pemodelan objek, dan animasi. |
| HTML5 & CSS3 | Struktur halaman dan antarmuka pengguna. |
| glTF / GLB | Format aset model 3D. |

## **Struktur Project**
---

```text
3D-Visualization-of-CCWS-STP-ITS/
├── blender/
│   ├── CCWS_eksterior_perbaikan.blend
│   └── perbaiki_ccws.py
├── public/
│   └── models/
│       └── ccws_eksterior.glb
├── src/
│   ├── assets/
│   │   ├── vehicles/           # aset mobil dan atribusi
│   │   └── ...                 # tekstur dan gambar interior
│   ├── exterior/
│   │   ├── architecture.js     # penyesuaian eksterior
│   │   ├── clouds.js           # animasi awan
│   │   ├── grass.js            # rumput procedural
│   │   ├── parking.js          # garis petak parkir
│   │   ├── sign.js             # tulisan fasad
│   │   ├── streetlights.js     # lampu jalan
│   │   ├── vegetation.js       # pohon dan tanaman procedural
│   │   ├── vehicles.js         # kendaraan
│   │   └── wind.js             # animasi angin
│   ├── interior/
│   │   ├── objects/            # modul furnitur dan objek interior
│   │   ├── index.js            # tata letak interior
│   │   ├── shell.js            # struktur ruangan
│   │   ├── util.js             # fungsi bantu pemodelan
│   │   └── ...                 # pengujian objek interior
│   ├── config.js               # konfigurasi model dan kamera
│   ├── lighting.js             # simulasi pencahayaan
│   ├── main.js                 # scene, interaksi, dan render loop
│   └── walk.js                 # navigasi orang pertama
├── index.html
├── package.json
└── README.md
```

## **Cara Menjalankan Project**
---

**1. Clone repository**

```bash
git clone https://github.com/rahmaasakinahh/3D-Visualization-of-CCWS-STP-ITS.git
```

**2. Masuk ke folder project**

```bash
cd 3D-Visualization-of-CCWS-STP-ITS
```

**3. Jalankan local server**

```bash
python -m http.server 5173
```

**4. Buka melalui browser**

```text
http://localhost:5173
```

Project tidak memerlukan proses build maupun instalasi Blender untuk menjalankan visualisasi. Koneksi internet diperlukan untuk memuat Three.js melalui CDN. Gunakan local server karena JavaScript ES Modules tidak dapat diandalkan jika halaman dibuka langsung melalui `file://`.

## **Panduan Kontrol**
---

| Kontrol | Fungsi |
| --- | --- |
| Drag mouse (Orbit) | Memutar sudut pandang kamera. |
| Scroll mouse | Memperbesar atau memperkecil tampilan. |
| WASD / Arrow Keys | Bergerak pada mode jalan. |
| Mouse (Walk) | Mengatur arah pandang. |
| Shift kiri | Mempercepat pergerakan. |
| Esc | Keluar dari mode jalan. |
| Slider waktu | Mengatur waktu dan pencahayaan. |
| Sudut kamera | Berpindah ke sudut pandang yang tersedia. |
| Siklus hari | Menjalankan perubahan waktu otomatis. |
| Bayangan | Mengaktifkan atau menonaktifkan bayangan. |
| Putar otomatis | Mengaktifkan rotasi kamera otomatis. |
| Layar penuh | Menampilkan visualisasi secara fullscreen. |

## **Sumber Aset dan Referensi**
---

- Dokumentasi foto CCWS Science Techno Park ITS sebagai referensi pemodelan bangunan, interior, dan lingkungan. Ukuran serta posisi objek merupakan estimasi berdasarkan foto, bukan hasil pengukuran langsung.
- Model eksterior dibuat menggunakan Blender, sedangkan interior, vegetasi, dan sebagian objek lingkungan dibangun menggunakan Three.js.
- Aset mobil **Hot Hatchback**, **Sport Sedan**, **Luxury SUV**, dan **Executive Sedan** berasal dari [Vinish.dev – Realistic Cars](https://vinish.dev/free-3d-models/realistic-cars), dengan lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Model disesuaikan ukuran, rotasi, dan posisinya untuk kebutuhan visualisasi. Detail atribusi tersedia di [`src/assets/vehicles/README.md`](src/assets/vehicles/README.md).

## **Hasil Implementasi**
---

Project menghasilkan visualisasi interaktif CCWS Science Techno Park ITS berbasis web yang mengintegrasikan pemodelan 3D, transformasi geometri, pencahayaan, tekstur, animasi, serta navigasi kamera dalam satu lingkungan virtual. Pengguna dapat melihat bangunan secara menyeluruh dan mengeksplorasi interior melalui mode jalan dengan simulasi kondisi pencahayaan yang dapat diatur secara langsung.
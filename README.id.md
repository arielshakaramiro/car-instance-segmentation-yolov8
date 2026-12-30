<div align="center">

<img src="docs/header.svg" width="100%" alt="Car Instance Segmentation: segmentasi mobil hingga ke piksel">

<p>
  <a href="https://cdn.jsdelivr.net/gh/arielshakaramiro/car-instance-segmentation-yolov8@824b74946dcff8cdb240ad6c246e181e68dea57a/docs/demo.mp4"><img src="docs/button-demo.id.svg" height="48" alt="Tonton demo (0:56)"></a>&nbsp;&nbsp;
  <a href="https://colab.research.google.com/github/arielshakaramiro/car-instance-segmentation-yolov8/blob/main/car_instance_segmentation.ipynb"><img src="docs/button-colab.id.svg" height="48" alt="Buka notebook di Colab"></a>
</p>

[![YOLOv8s-seg](https://img.shields.io/badge/YOLOv8s--seg-000000)](https://docs.ultralytics.com/models/yolov8/)
[![PyTorch](https://img.shields.io/badge/PyTorch-000000?logo=pytorch&logoColor=white)](https://pytorch.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-000000?logo=opencv&logoColor=white)](https://opencv.org)
[![Roboflow](https://img.shields.io/badge/Roboflow-000000?logo=roboflow&logoColor=white)](https://universe.roboflow.com/kitaro/car-detection-hguc8)
[![Lisensi: MIT](https://img.shields.io/badge/Lisensi-MIT-000000)](LICENSE)

[English](README.md) · Bahasa Indonesia

</div>

<br>

https://github.com/user-attachments/assets/2ea27ca1-8ee1-4784-93ae-6940402efbda

<p align="center"><sub>Tekan putar, lalu nyalakan suara. Mask, kotak, dan skor adalah keluaran asli model pada rekaman kamera lalu lintas publik.</sub></p>

## Yang bisa dilakukan

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/card-masks.jpg" alt="Empat mobil dengan mask dan skor confidence">
<h3>Menandai bentuk tiap mobil</h3>
Mask, kotak, dan skor confidence terpisah untuk setiap mobil yang terdeteksi.
</td>
<td width="50%" valign="top">
<img src="docs/card-count.jpg" alt="Frame kamera jalan dengan empat mobil terdeteksi">
<h3>Menghitung mobil dari siaran langsung</h3>
Membaca kamera HLS publik, menghitung per frame, lalu menyimpan <code>.mp4</code> dan statistik <code>.json</code>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/card-filter.jpg" alt="Satu mobil dipotong mengikuti mask">
<h3>Menyaring yang mirip mobil</h3>
Membuang kotak yang terlalu kecil dan kotak yang sedikit terisi mask, misalnya banyak motor beserta pengendaranya.
</td>
<td width="50%" valign="top">
<img src="docs/card-test.jpg" alt="Deteksi pada gambar uji dari jalan lain">
<h3>Berjalan pada gambar baru</h3>
Gambar uji dari kamera lain di Yogyakarta. Mobil kecil dengan skor 0,53 adalah deteksi yang lemah.
</td>
</tr>
</table>

## Cara kerja

```mermaid
flowchart LR
    D["Dataset Roboflow<br/>201 latih, 19 validasi"] --> T["Fine-tuning<br/>YOLOv8s-seg, 30 epoch"]
    T --> M["best.pt"]
    C["CCTV publik<br/>stream HLS"] --> P["Prediksi per frame<br/>conf 0.62"]
    M --> P
    P --> F["Saring dengan luas kotak<br/>dan rasio isi mask"]
    F --> O["Hitungan, .mp4, dan .json"]
```

Model hanya punya satu kelas, `car`, jadi tidak pernah belajar mengenali motor. Dua pemeriksaan dijalankan pada keluarannya:

| Filter | Ambang | Alasan |
|---|---|---|
| Luas kotak | minimal 6.000 px | mobil pada jarak kamera ini lebih besar |
| Rasio isi mask | minimal 35% dari kotak | mobil mengisi kotaknya; motor dan pengendara menyisakan celah |

Keduanya mengurangi salah deteksi, tetapi tidak menghilangkannya.

## Seberapa akurat

Diukur pada 19 gambar validasi (158 mobil), 640 px, batch size 32:

| Metrik | Box | Mask |
|---|---|---|
| Precision | 0.860 | 0.895 |
| Recall | 0.867 | 0.797 |
| mAP50 | 0.885 | 0.878 |
| mAP50-95 | 0.668 | 0.604 |

Uji siaran langsung yang tersimpan di notebook mencakup 600 frame: rata-rata 0,7 mobil per frame, maksimal 3, dengan kecepatan keseluruhan 23 FPS di Colab A100. Hitungan ini belum dibandingkan dengan hitungan manual.

## Keterbatasan

- **Sebagian motor masih terbaca sebagai mobil.** Menaikkan ambang membuang lebih banyak salah deteksi, tetapi mobil asli juga ikut hilang. `conf=0.62` adalah komprominya.
- **Mobil gelap dengan silau kuat bisa terlewat**, dan sebagian mask berhenti sebelum bumper.
- **Dataset kecil.** 201 gambar latih hanya mencakup sedikit jenis bodi, sudut, dan pencahayaan, dan 19 gambar validasi membuat skor di atas berupa perkiraan kasar.
- **Kecepatan putar bukan waktu nyata.** Rekaman memakai frame rate tetap, berapa pun kecepatan siarannya.

<details>
<summary><b>Dua percobaan menambah kelas motor, dan mengapa gagal</b></summary>

| Data latih | Hasil |
|---|---|
| Vehicle Classification V2, sekitar 3.700 gambar beragam | Skor validasi bagus (mAP50 mobil 0.90, motor 0.85), tetapi tidak ada deteksi sama sekali di kamera asli: domain shift |
| Dataset ini digabung dengan dataset CCTV kecil | Hanya ada 22 motor, terlalu sedikit untuk dipelajari |

Versi akhir tetap memakai satu kelas dan kedua filter di atas.

</details>

## Untuk pengembang

<details>
<summary><b>Menjalankan</b></summary>

1. Buka [notebook di Colab](https://colab.research.google.com/github/arielshakaramiro/car-instance-segmentation-yolov8/blob/main/car_instance_segmentation.ipynb) dan pilih runtime GPU.
2. Tambahkan `ROBOFLOW_API_KEY` ke Colab Secrets, atau masukkan saat diminta.
3. Jalankan sel secara berurutan. Jika `car_instance_segmentation/best.pt` sudah ada di Google Drive Anda, sel training boleh dilewati dan notebook memuat file itu.

Bobot model (`*.pt`) tidak disertakan di repo ini.

</details>

<details>
<summary><b>Memakai kamera lain</b></summary>

Ganti `m3u8_url` di sel kode terakhir dengan stream HLS (`.m3u8`) mana pun. `MIN_BOX_AREA_PX` disetel untuk jarak kamera ini, jadi sesuaikan juga.

</details>

<details>
<summary><b>Struktur proyek</b></summary>

| Path | Isi |
|---|---|
| `car_instance_segmentation.ipynb` | dataset, training, inference, dan hitungan langsung |
| `docs/` | video demo dan gambar README |
| `images/` | contoh hasil ukuran penuh |

</details>

## Lisensi

[MIT](LICENSE) untuk kode. [Dataset](https://universe.roboflow.com/kitaro/car-detection-hguc8) tercantum berlisensi CC BY 4.0 di Roboflow. Rekaman: kamera lalu lintas publik Sugeng Jeroni, Yogyakarta.

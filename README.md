<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D2E,50:1A7F37,100:D42426&height=200&section=header&text=Tirta&fontSize=70&fontColor=FFFFFF&animation=fadeIn&fontAlignY=34&desc=%F0%9F%8E%84%20Selamat%20Natal%20%E2%80%94%20Electrical%20Engineering%20Student&descAlignY=54&descSize=18" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=F5C518&center=true&vCenter=true&width=650&lines=%F0%9F%8E%84+Selamat+Natal+%26+Tahun+Baru!;Mahasiswa+Teknik+Elektro;STM32+%E2%80%A2+ESP32+%E2%80%A2+Jetson+Nano;Dari+skematik+ke+firmware+ke+Edge+AI;Lampu+Natal+%3D+LED+%2B+resistor+yang+benar+%E2%9A%A1" alt="Typing SVG" />

<br/>

<img src="https://komarev.com/ghpvc/?username=carollustirtaagni-collab&label=Profile%20views&color=D42426&style=for-the-badge" alt="Profile views" />
<img src="https://img.shields.io/github/followers/carollustirtaagni-collab?style=for-the-badge&logo=github&color=1A7F37&labelColor=0D1117" alt="Followers" />
<img src="https://img.shields.io/github/stars/carollustirtaagni-collab?style=for-the-badge&logo=github&color=F5C518&labelColor=0D1117" alt="Stars" />

</div>

```
                 *
                /o\            *  Merry Christmas  *
               /o.o\
              /.o.o.\          LED  : ON
             /o.o.o.o\         PID  : stabil
            /.o.o.o.o.\        Kopi : terisi
                 ||
```

---

## 🎅 Tentang Saya

```c
struct Mahasiswa {
    char  nama[]     = "Tirta";
    char  jurusan[]  = "Teknik Elektro";
    char  fokus[]    = "Embedded Systems, Sistem Kendali & Edge AI";
    char  hardware[] = "STM32, ESP32/ESP32-S3, Jetson Nano, Arduino";
    char  belajar[]  = "Tuning PID, TinyML, Desain PCB";
    bool  ngopi      = true;
    bool  natal      = true;   // 🎄 Desember mode: ON
};
```

- 🎓 Sedang menempuh studi **Teknik Elektro**
- 🤖 Membangun robot: **self-balancing (PID)**, **robot penyambut omni-drive**, dan mobil RC
- 🧠 Menjalankan model **jaringan saraf int8** langsung di mikrokontroler untuk deteksi kerusakan
- 🌐 Membuat sistem **IoT peringatan dini** untuk desa
- 💡 Percaya teori di kelas baru benar-benar masuk setelah dicoba di breadboard

---

## 🎁 Proyek

### 🤖 Robotika & Kendali

| Proyek | Deskripsi | Teknologi |
|---|---|---|
| [**Robot-Balancing**](https://github.com/carollustirtaagni-collab/Robot-Balancing) | Robot beroda dua *self-balancing* dengan PID, encoder, potensiometer untuk tuning, dan OLED | STM32 BlackPill · C++ |
| [**robot-penyambut**](https://github.com/carollustirtaagni-collab/robot-penyambut) | Robot penyambut: media player video di Jetson Nano, remote PS4 lewat ESP32 (ESP-NOW), omni drive STM32F4 | Jetson Nano · ESP32 · STM32F4 |
| [**mobil-rc-esp32**](https://github.com/carollustirtaagni-collab/mobil-rc-esp32) | Mobil RC yang dikendalikan lewat web dari HP (ESP32 sebagai Access Point) | ESP32 · C++ |
| [**TR-SK1**](https://github.com/carollustirtaagni-collab/TR-SK1) | *Control Engineering Lab*: aplikasi GUI untuk tugas rancang sistem kendali | MATLAB App Designer |

### 🧠 Edge AI & Instrumentasi

| Proyek | Deskripsi | Teknologi |
|---|---|---|
| [**proyek-kipas-edge-ai**](https://github.com/carollustirtaagni-collab/proyek-kipas-edge-ai) | Deteksi dini degradasi kipas DC 12 V (bilah tak seimbang, aliran udara terhambat) hanya dari riak arus catu, diklasifikasikan *real-time* oleh model int8 di mikrokontroler | ESP32-S3 · INA226 · Python |
| [**RECELL-AI**](https://github.com/nothinx/RECELL-AI) 👥 | Proyek tim KIWIE 2026: mesin grading baterai bekas (*second-life*) multimodal, gabungan computer vision, pengukuran elektrokimia, dan estimasi SoH, lengkap dengan *battery passport* ber-QR. Bagian saya: modul computer vision (`carollus/`) | YOLOv8n-cls · XGBoost · STM32F411 · Jetson · PyQt5 |
| [**refracto**](https://github.com/carollustirtaagni-collab/refracto) | Refraktometer digital untuk mengukur kadar gula (°Brix): diagram blok & flowchart | Sensor brix · LCD · Baterai 3.7 V |

### 🌐 IoT & Otomasi

| Proyek | Deskripsi | Teknologi |
|---|---|---|
| [**sigap-kalirejo**](https://github.com/carollustirtaagni-collab/sigap-kalirejo) | Website publik SIGAP Kampung Kalirejo: peringatan dini longsor & kekeringan dari data sensor | HTML · JavaScript · ThingSpeak |
| [**sigap-kalirejo-dokumen**](https://github.com/carollustirtaagni-collab/sigap-kalirejo-dokumen) | Kerangka berpikir, panduan pembangunan, dan slide presentasi SIGAP Kalirejo | Dokumen · Presentasi |
| [**kipas-suhu-esp32**](https://github.com/carollustirtaagni-collab/kipas-suhu-esp32) | Kipas otomatis berbasis suhu dengan dashboard web (tugas Mekatronika) | ESP32 · C++ |
| [**penyiram-tanaman**](https://github.com/carollustirtaagni-collab/penyiram-tanaman) | Penyiram tanaman otomatis per pot, dikontrol lewat WiFi | ESP32 · C++ |
| [**arduino-carol-blynk**](https://github.com/carollustirtaagni-collab/arduino-carol-blynk) | Eksperimen IoT dengan Blynk | ESP8266 · Blynk |

---

## 🧰 Tools & Teknologi

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,python,matlab,html,js,arduino,raspberrypi,linux,git,github,vscode,latex&theme=dark&perline=13" alt="Skill icons" />

</div>

### ⚙️ Elektronika & Embedded
<p>
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" />
  <img src="https://img.shields.io/badge/Jetson%20Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/PlatformIO-FF7F00?style=for-the-badge&logo=platformio&logoColor=white" />
</p>

### 📐 Simulasi & Desain
<p>
  <img src="https://img.shields.io/badge/MATLAB%20%2F%20Simulink-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" />
  <img src="https://img.shields.io/badge/Proteus-1C7CC3?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/LTspice-990000?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" />
  <img src="https://img.shields.io/badge/AutoCAD-E51050?style=for-the-badge&logo=autodesk&logoColor=white" />
</p>

---

## 📊 Statistik

<div align="center">

<img src="https://streak-stats.demolab.com/?user=carollustirtaagni-collab&hide_border=true&background=0D1117&stroke=1A7F37&ring=D42426&fire=F5C518&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=F5C518&sideLabels=3FB950&dates=8B949E" alt="GitHub streak" />

</div>

<!--
  KARTU STATISTIK TAMBAHAN (github-readme-stats)
  --------------------------------------------------
  Instance publik github-readme-stats.vercel.app sedang mati (HTTP 503),
  begitu juga github-profile-trophy dan activity-graph (HTTP 402, kuota Vercel habis).
  Sengaja tidak dipasang supaya profil tidak menampilkan gambar rusak.

  Kalau nanti mau kartu statistik, cara paling andal adalah deploy sendiri (gratis):
    1. Fork https://github.com/anuraghazra/github-readme-stats
    2. Hubungkan ke Vercel, deploy
    3. Ganti <URL-MU> di bawah dengan domain hasil deploy, lalu pindahkan
       blok ini keluar dari komentar.

  <img height="165" src="https://<URL-MU>/api?username=carollustirtaagni-collab&show_icons=true&hide_border=true&bg_color=0D1117&title_color=D42426&icon_color=F5C518&text_color=C9D1D9&include_all_commits=true&count_private=true" />
  <img height="165" src="https://<URL-MU>/api/top-langs/?username=carollustirtaagni-collab&layout=compact&hide_border=true&bg_color=0D1117&title_color=D42426&text_color=C9D1D9&langs_count=8" />
-->

---

## 🐍 Grafik Kontribusi

<div align="center">
<img src="https://raw.githubusercontent.com/carollustirtaagni-collab/carollustirtaagni-collab/output/snake.svg" alt="Snake animation" />
</div>

---

<div align="center">

### 🎄 "Semoga harimu seperti lampu Natal yang dirangkai dengan benar: terang, berwarna, dan tidak korsleting."

**Selamat Natal 2026 & Tahun Baru 2027!** ❄️

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D42426,50:1A7F37,100:0B3D2E&height=120&section=footer" width="100%" />

</div>

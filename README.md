# Oooo gaca, gaca, gaca, ooo gaca, gaca, gaca (ROS 2 Humble)

Bu proje, **Teknofest Robotaksi** ve otonom araç yarışmaları için geliştirilmiş; 3D Lidar verisini işleyerek haritalama, lokalizasyon (konum bulma) ve navigasyon işlemlerini gerçekleştiren bir ROS 2 paketidir.

## 🛠️ Kullanılan Teknolojiler ve Donanım
* **İşletim Sistemi:** Ubuntu 22.04 (Jammy Jellyfish)
* **Middleware:** ROS 2 Humble Hawksbill
* **Sensör:** RoboSense RS-Lidar-16 (veya benzeri 3D Lidarlar)
* **Navigasyon Stack:** Nav2 (Navigation 2)
* **Araçlar:** CloudCompare (Harita Düzenleme), RViz2 (Görselleştirme)

---

## 🚀 Kurulum ve Hazırlık

### 1. Harita İşleme (CloudCompare)
3D Lidar ile alınan `.pcap` veya `.pcd` verisi, Navigasyon için fazla gürültülüdür. Bu veriyi temizlemek için:
1.  Nokta bulutunu **CloudCompare** ile açın.
2.  **Segment (Makas ✂️)** aracı ile tavan, zemin dışındaki parazitleri ve gereksiz alanları kesin.
3.  **ÇOK ÖNEMLİ:** Temizlenen haritayı kaydederken formatı **`ASCII cloud (*.xyz)`** olarak seçin. Binary formatı script tarafından okunamayabilir.
   
### 2. 3D Haritayı 2D'ye Çevirme
Nav2, kuş bakışı (2D) ızgara haritaları (`.pgm`) kullanır. Hazırladığımız Python scripti ile 3D `.xyz` dosyasını 2D `.pgm` formatına çeviriyoruz.

```bash
# Harita klasörüne gidin
cd ~/harita_cikti

# Çeviriciyi çalıştırın (temiz_harita.xyz dosyasını arar)
python3 harita_cevirici.py

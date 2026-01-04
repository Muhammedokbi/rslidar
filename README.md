Harika bir fikir! GitHub reposunun düzenli görünmesi, hem jürinin projeyi incelemesi hem de takım arkadaşlarının takibi için çok önemlidir.

Paylaştığın klasör yapısına (`goruntuler` klasörüne) göre, resimlerin **GitHub'da otomatik olarak görünmesi için** dosya yollarını (path) ayarladım.

**Yapman gereken tek şey:**

1. Aşağıdaki kod bloğunu kopyala.
2. `README.md` dosyanın içine yapıştır.
3. Metin içinde bahsettiğin tüm resimleri (örn: `rivz.png`, `kiss_icp.png` vb.) projenin içindeki **`goruntuler`** klasörüne attığından emin ol.

İşte hazır Markdown (`.md`) kodun:

```markdown
# 🚗 Teknofest Robotaksi - Lidar Odometrisi ve Haritalama Rehberi

Bu proje, **RoboSense Lidar** ve **ROS 2** kullanılarak otonom araçlar için 3D haritalama (SLAM), harita temizleme ve 2D navigasyon haritasına dönüştürme süreçlerini kapsar. 

## 📂 Proje Yapısı

* **catkin_ws**: Lidar sürücü paketleri (ROS1/Bridge veya ROS2 SDK).
* **ros2_ws**: SLAM (KISS-ICP) ve Navigasyon çalışma alanı.
* **kodlar**: Harita kaydetme ve dönüştürme Python scriptleri.
* **goruntuler**: Dokümantasyon görselleri.

---

## 🛠️ Kurulum ve Çalıştırma Adımları

### Adım 1: Lidar Donanımını Başlatma

Lidar donanımı ile ROS 2 ağı arasındaki veri akışını başlatır. Ethernet üzerinden gelen UDP paketleri `sensor_msgs/PointCloud2` formatına dönüştürülür.

**Terminal Komutu:**
```bash
cd ~/catkin_ws
source install/setup.bash
ros2 launch rslidar_sdk start.py

```

**Beklenen Çıktı:** Terminalde veri akışının başladığına dair loglar görülmeli ve Lidar dönmeye başlamalıdır.

> **⚠️ Olası Hatalar ve Çözümleri:**
> * **Hata:** `Message Filter dropping message... discarding message because the queue is full`
> * **Çözüm:** RViz Global Options kısmında **Fixed Frame** ayarını `rslidar` yerine `lidar_link` olarak değiştirin. Alternatif olarak `rslidar_sdk/config/config.yaml` dosyasından frame ID ayarlarını kontrol edin.
> 
> 

---

### Adım 2: Lidar Odometrisi ve Haritalama (SLAM Backend)

Aracın anlık konumunu (X, Y, Z, Roll, Pitch, Yaw) hesaplamak için **KISS-ICP** algoritması kullanılır. Bu algoritma, ardışık lazer taramalarını eşleştirerek aracın hareketini (Ego-Motion) kestirir.

**Terminal Komutu:**

```bash
source /opt/ros/humble/setup.bash
cd ~/ros2_ws
source install/setup.bash
# visualize:=true parametresi ile anlık harita ekrana basılır
ros2 launch kiss_icp odometry.launch.py topic:=/rslidar_points visualize:=true

```

**Teknik Detay:** Bu aşamada `/odometry` konusu üzerinden aracın konumu yayınlanır.

**Görselleştirme:**
İkinci terminalde komutu çalıştırdığınızda haritalandırma başlar.

* **Mavi Çizgiler:** Yörüngeyi gösterir (Kapatılabilir).
* **Local Map:** Anlık kaydedilen harita görüntüsü.
* **Kiss Keypoints:** Haritadaki köşe noktaları.

En iyi görüntüyü yakalamak için `Local Map` ve `Kiss Keypoints` açık olması yeterlidir.

> **⚠️ Not:** RViz Global Options içindeki **Fixed Frame** ayarı `odom_lidar` olmalıdır.

---

### Adım 3: Canlı Haritanın Kaydedilmesi

Araç hareket halindeyken oluşan harita RAM üzerindedir (uçucudur). Veriyi `.pcd` formatında kaydetmek için kaydedici düğüm kullanılır.

**Çalıştırma:** KISS-ICP çalışırken yeni bir terminal açın:

```bash
cd ~/harita_cikti  # Scriptin bulunduğu klasör
python3 harita_alici.py

```

**Nasıl Çalışır?**

1. Script `/kiss/local_map` konusunu dinler.
2. Yeterli veri toplandığında terminale **"Veri yakalandı!"** yazar.
3. Haritayı `benim_haritam_***.pcd` olarak **ASCII** formatında kaydeder.

---

### Adım 4: CloudCompare ile Harita Temizliği 🧹

Ham haritadaki tavan, yerdeki kablo yansımaları ve dinamik engelleri temizlemek için CloudCompare kullanılır.

1. **CloudCompare** programını açın.
2. `.pcd` dosyasını sürükleyip içeri atın.
3. Üstteki **Makas (Segment)** ikonuna tıklayın.
4. **Temizleme:**
* Tavanı kesin.
* Yerdeki hatalı noktaları temizleyin.
* Sadece duvarlar ve sabit engeller kalsın.
* Seçilen alanı silmek için **Segment Out** butonuna, ardından onay tikine basın.



**💾 Kaydetme Ayarı (Çok Önemli):**

* Temizlenen parçayı seçin ve `File > Save` deyin.
* İsim: `temiz_harita.xyz`
* **Kayıt Türü:** `ASCII cloud (*.txt *.xyz ...)` seçin. (Binary veya PCD seçmeyin!)

---

### Adım 5: 2D Haritaya Dönüştürme (.pgm) 🔄

3D nokta bulutunu navigasyonun kullanabileceği 2D resme çeviriyoruz.

**Terminal Komutu:**

```bash
cd ~/harita_cikti
python3 harita_cevirici.py

```

**Sonuç:** Ekranda "ISLEM BASARILI!" yazarsa, klasörde `yarisma_haritasi.pgm` dosyası oluşmuş demektir.

---

### Adım 6: Navigasyon ve Görselleştirme Testi

Oluşturulan haritayı RViz üzerinde test etme aşamasıdır. Tüm terminalleri kapatıp sırasıyla açın:

**1. Terminal (Lidar):**

```bash
ros2 launch rslidar_sdk start.py

```

**2. Terminal (Navigasyon):**

```bash
cd ~/harita_cikti # Launch dosyasının olduğu yer
ros2 launch robotaksi_navigasyon.launch.py

```

**3. Terminal (RViz):**

```bash
rviz2

```

**RViz Ayarları:**

* **Add** butonuna basın -> **By Topic** sekmesinden `/map`, `/scan` ve `/PointCloud2` ekleyin.
* **2D Pose Estimate** ile robotun haritadaki yerini işaretleyin.

**Harita Görünmezse (QoS Ayarı):**
Eğer harita gelmezse ve aşağıdaki gibi bir hata alırsanız:

**Çözüm:**

1. Sol menüden `/map` konusunu genişletin.
2. `Topic` -> `Durability Policy` ayarını **Volatile** yerine **Transient Local** yapın.
3. Bu ayar haritanın ekrana gelmesini sağlayacaktır.

```

```

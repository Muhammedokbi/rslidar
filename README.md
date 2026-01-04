adim 1.İlk aşamada, Lidar donanımı ile ROS 2 ağı arasındaki veri akışı başlatılır. Bu işlem, Ethernet üzerinden gelen UDP paketlerini sensor_msgs/PointCloud2 formatına dönüştürür.

Terminal Komutu:
Bash

cd ~/catkin_ws
source install/setup.bash
ros2 launch rslidar_sdk start.py

Beklenen Çıktı: Terminalde veri akışının başladığına dair loglar ve Lidar'ın dönmeye başlaması.
goruntu:rivz.png
beklenen hattalar: [rviz2-2] [INFO] [1767525908.496360374] [rviz2.rviz]: Message Filter dropping message: frame 'lidar_link' at time 1767525907.367 for reason 'discarding message because the queue is full'
benzeri bir hatta da Global Options dan fixed frame yazan yerde rslidar yaziyo oraya lidar_link yazilmasi lazim yada kendi lidar dosyanin ayarina gore catkin_ws/src/rslidar_sdk/config$ kismindan config.yaml dosyasindan ayarlanmali 

Adım 2. Lidar Odometrisi ve Haritalama (SLAM Backend)

Aracın anlık konumunu (X, Y, Z, Roll, Pitch, Yaw) hesaplamak için KISS-ICP algoritması kullanılır. Bu algoritma, ardışık lazer taramalarını eşleştirerek aracın hareketini (Ego-Motion) kestirir.

Terminal Komutu:
Bash

source /opt/ros/humble/setup.bash
cd ~/ros2_ws
source install/setup.bash
# visualize:=true parametresi ile anlık harita ekrana basılır
ros2 launch kiss_icp odometry.launch.py topic:=/rslidar_points visualize:=true

Teknik Detay: Bu aşamada /odometry konusu üzerinden aracın konumu yayınlanır.
gorsel hattasi: baslattigin gibi haritalandirma baslicak fakat bu ikinci bir terminal olarak açilcak ilk derminal adim birde verilmiştir ikinci terminal adim 2 ekranda mavi çizgileri kapat ve haritayi izle point_deskew solundaki kucuk oka bas onunda gorselt verilenler gibi goruntu çikacak 
gorsel:kiss_icp(1).png
local_map şuan kaydettigin harita goruntusu 
kiss_keypoints haritada olan koşeler 
frame_deskew anlik lidar verisi 
en iyi goruntuyu yakalamak için local_map ve kiss_keypoints açik olmasi yeterli 
goruntu:kiss_icp.png 
beklenen hattalar: global options daki fixed frame odom_lidar olmali 

 Adım 3. Canlı Haritanın Kaydedilmesi (Map Recording)

KISS-ICP algoritması çalışırken ve araç hareket halindeyken oluşan harita sadece RAM üzerindedir (Uçucudur). Bu veriyi kalıcı .pcd dosyası olarak kaydetmek için özel bir kaydedici düğüm kullanılır.

    Ön Hazırlık: Aşağıdaki Python scripti harita_alici.py adıyla oluşturulur.

    Çalıştırma: KISS-ICP çalışırken (Adım 2. devam ederken) yeni bir terminalde şu komut girilir:

Terminal Komutu:
cd ~/harita_cikti
python3 harita_alici.py

Nasıl Çalışır?

    Bu script /kiss/local_map konusunu dinler.

    Siz aracı hareket ettirip harita güzelleştiğinde terminal ekranına "Veri yakalandı!" yazar.

    Haritayı otomatik olarak benim_haritam_***.pcd adıyla kaydeder.

    Önemli: Bu script haritayı doğrudan ASCII formatında kaydeder, böylece bir sonraki aşamada CloudCompare'de "Binary hatası" alma riskini en aza indirir.
    

 Adım 4: CloudCompare ile Temizlik 🧹

    CloudCompare programını aç.
    
    gorsel:CloudCompreArayuz.png

    O kaydettiğin benim_haritam_***.pcd dosyasını sürükleyip içine at.

    Üstteki Makas (Segment) ikonuna tıkla.
    gorsel:Makas(Segment).png

    Gereksiz yerleri kes:

        Tavanı kes (Navigasyon sadece yerdeki engelleri bilmeli).

        Yerdeki kablo yansımalarını veya boşluktaki hatalı noktaları temizle.

        Sadece Duvarlar ve sabit engeller kalsın.
        
        silmek istedigin yerleri yeşil kenerlerin içine kareye aldiktan sonra sag ustten segment out bas sonra tike 
gorsel: onay.png

 Adım 5: Doğru Formatta Kaydet
 Temizlediğin parçayı seç ve File > Save de.
 İsim: temiz_harita.xyz yap. (Kodumuz bu ismi arıyor).

 Kayıt Türü: Listeden ASCII cloud (*.txt *.xyz ...) seç.
(Sakın Binary veya PCD seçme, Python kodun okuyamaz!)
Adım 5: 2D Haritaya Çevir 🔄

Şimdi terminale git ve o meşhur çevirici kodumuzu çalıştır:
cd ~/harita_cikti
python3 harita_cevirici.py
Sonuç: Ekranda "ISLEM BASARILI!" yazarsa, klasöründe yarisma_haritasi.pgm (Resim) oluşmuş demektir.
ornek gorsel: ornek.png 
çikti dosyalar: ciktiDosyalar.png

adim 6: gorselleştirme 
yapmiş oldgun haritayi rivz ekrainda açma zamani geldi sirasi ile şu komutlari yazmani istiyoeum oncesinde açtigin butun terminalleri kapat ve sifirdan başla 
1. Terminal: Gözleri Aç (Lidar)
cd ~/catkin_ws
source install/setup.bash
ros2 launch rslidar_sdk start.py 
2. Terminal: Beyni ve Haritayı Aç (Navigasyon)

(Bu komut haritanı yükler, konum bulucuyu açar)
cd ~/harita_cikti #robotaksi_navigasyon.launch.py nereye koyduysan oraya git
ros2 launch robotaksi_navigasyon.launch.py
3. Terminal: Ekranı Aç (RViz) 
rviz2
açilacak ekran: rivzharita.png
haritayi ekrana yansitmak için Yapacağın Tek Şey
Sol alttan Add butonuna bas -> By Topic sekmesinden /map ve /scan ve /PointCloud2 ekle.
Ekranın en tepesindeki "2D Pose Estimate" (Yeşil Ok) butonuna bas ve robot nerdeyse oraya tikla.
harita yine gelmesse ve buyle bir ekran gelirse.
goruntu: haritasizrivz.png 
eklemiş oldugun /Map solunda olan oka tikla açilan yerdeki /Topic degişkenin solundaki oka tikla Reliability p. ve Durability p. onemli degişkenler biz Durability p. degiştircez şuan Volatile durumundan biz onu Transient Local cevircez boylce aşada verilmiş olan goruntuyu elde edicez 
goruntu: haritalirivz.png

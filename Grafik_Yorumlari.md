# NASA ötegezegenleri · Grafik yorumları

**Hazırlayan** Fatmanur Güven

Kaynak [NASA ötegezegen veri seti](NASA_Otegezegen_Veri_Seti.csv). Ham veri 6.473 kayıt içeriyor. Eksik değer içeren 691 kayıt çıkarıldıktan sonra dört grafik de kalan 5.782 kayıtla hazırlandı.

## 1. Keşif yöntemlerine göre kayıt sayısı

![Keşif yöntemlerine göre kayıt sayısı](grafikler/01_kesif_yontemleri.png)

Geçiş yöntemi (Transit) **4.594 kayıtla** temiz veri setinin **%79,5’ini** oluşturuyor ve en yüksek sayıya sahip. Dikine hız yöntemi (Radial Velocity) **1.124 kayıtla (%19,4)** ikinci sırada. İki yöntem birlikte kayıtların **%98,9’unu** oluşturuyor. Bu yoğunluk, incelenen katalogdaki keşif yöntemlerinin dağılımını gösteriyor.

## 2. Yıllara göre keşifler

![Yıllara göre keşifler](grafikler/02_yillik_kesifler.png)

Temiz veri setinde zirve **1.470 kayıtla 2016’da**, ikinci en yüksek değer ise **854 kayıtla 2014’te** görülüyor. 2016, tek başına temiz kayıtların yaklaşık **%25,4’ünü** oluşturuyor. 2026’daki **302 kayıt**, eldeki CSV’nin kapsadığı kayıt sayısını gösteriyor.

## 3. Gezegen yarıçaplarının dağılımı

![Gezegen yarıçaplarının dağılımı](grafikler/03_yaricap_dagilimi.png)

En yoğun aralık olan **1–2 Dünya yarıçapında 1.475**, hemen sonraki **2–3** aralığında ise **1.468** gezegen bulunuyor. Bu iki aralık birlikte kayıtların yaklaşık **%50,9’unu** kapsıyor. Ortalama yarıçap **5,55**, medyan ise **2,76 Dünya yarıçapı**. Ortalamanın medyandan yüksek oluşu, dağılımın büyük yarıçaplara doğru uzayan kuyruğuyla uyumlu.

## 4. Sayısal ölçümlerin korelasyonu

![Sayısal ölçümlerin korelasyonu](grafikler/04_korelasyon.png)

Yarıçap ile kütle arasında **r = 0,43** düzeyinde pozitif doğrusal ilişki var. Bu örneklemde yarıçapı daha büyük gezegenler genel olarak daha yüksek kütleye sahip. Yarıçap ile uzaklık arasındaki ilişki **r = −0,24** ile daha zayıf ve ters yönlü. Korelasyon katsayıları, ölçümlerin birlikte nasıl değiştiğini özetliyor.

## Sonuç

Temiz veri setinde keşif kayıtları geçiş ve dikine hız yöntemlerinde yoğunlaşıyor. Keşif sayısının en yüksek olduğu yıl 2016. Gezegen yarıçaplarının yaklaşık yarısı 1 ile 3 Dünya yarıçapı arasında ve incelenen ölçüm çiftleri içinde en güçlü doğrusal ilişki yarıçap ile kütle arasında. Bulgular, ölçümleri eksiksiz olan 5.782 katalog kaydını betimliyor.

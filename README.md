# Otonom-ve-Teleoperasyon-Destekli-Robotik-Makinesi
Çok yönlü hareket edebilen, kablosuz haberleşme ve çevresel sensör verileriyle desteklenmiş çok eksenli (Multi-DOF) mobil robotik sistem tasarımı ve entegrasyonu.
Kinematik ve Hareket Kontrolü: 4 adet bağımsız tahrikli mekanum tekerlek kullanılarak aracın holonomik hareket algoritmaları geliştirildi ve dar alanlarda yüksek manevra kabiliyeti sağlandı.

Robotik Manipülasyon: Özel tasarımlı 3D baskı parçalardan oluşan çok eksenli (Multi-DOF) robotik kol ve tutucu mekanizmasının servo motorlar ile açısal kontrolü gerçekleştirildi.

Sensör Entegrasyonu ve Veri İşleme: Şasi etrafına konumlandırılan ultrasonik sensör dizilimleri ile çevresel algılama altyapısı kuruldu. Analog sensör okumalarındaki çözünürlüğü artırmak için sisteme 16-bit ADS1115 (I2C ADC) modülü entegre edildi.

Kablosuz Haberleşme (Teleoperasyon): Sistem kontrolü ve telemetri veri akışı için NRF24L01 modülü üzerinden düşük gecikmeli (low-latency) SPI tabanlı kablosuz haberleşme ağı kuruldu.

Donanım ve Güç Dağıtımı: Hareketli mekanizmaların çektiği yüksek anlık akımları (peak current) ve sensör/işlemci lojik voltajlarını stabil tutmak için özel güç dağıtım altyapısı kurgulandı.

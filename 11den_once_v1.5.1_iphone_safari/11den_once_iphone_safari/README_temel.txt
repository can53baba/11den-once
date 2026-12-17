11'DEN ÖNCE — FUTBOL AÇIK ARTIRMA OYUNU
Sürüm: 1.5

OYUNU AÇMA
- ZIP dosyasını bilgisayarında bir klasöre çıkar.
- index.html dosyasına çift tıkla. Chrome, Edge, Firefox veya Safari ile aç.
- Oyun internet bağlantısı olmadan çalışır. Harici kütüphane, font, görsel veya sunucu çağrısı kullanmaz.
- Telefonunda ZIP'i indirip çıkar ve index.html dosyasını tarayıcıda açmayı dene. Bazı telefon tarayıcıları yerel HTML dosyalarının JavaScript çalıştırmasını kısıtlayabilir; bu durumda cihazın çevrimdışı HTML görüntüleyicisini kullan.

KAYIT
- Oyun ilerlemesi aynı tarayıcıdaki yerel depolamaya (localStorage) otomatik kaydedilir.
- Kayıt biçimi sürümlüdür; v1.2'nin eski kayıt biçimi otomatik olarak yeni biçime dönüştürülür.
- Her yeni kayıt yazılmadan önce son sağlam kayıt yedeklenir. Ana kayıt bozulursa son sağlam yedek otomatik geri yüklenir.
- Üst çubuktaki kayıt göstergesi kaydın durumunu belirtir. Kayıt veya yedek yazılamazsa uyarı gösterilir.
- Tarayıcı verilerini temizlemek hem ana kaydı hem yedeği silebilir.
- Bilgisayardaki kayıt telefonuna otomatik aktarılmaz; her cihaz kendi yerel kaydını tutar.
- Devam eden bir oyunun üzerine yeni karşılaşma başlatılırken onay istenir. Vazgeçilirse mevcut ilerleme korunur.
- Oyuncu/teknik direktör havuzuna girip sayfa yenilense bile önceki oyun aşamasına geri dönülür.

OYUN KURALLARI
- İki takımın başlangıç bütçesi 20 TL'dir.
- Her takım en fazla 5 saha oyuncusu alabilir.
- Her karşılaşmanın başında ortak havuzdan rastgele 2 gerçek teknik direktör ve 2 kurgusal kaleci sunulur. Bir takımın seçtiği teknik direktör/kaleci diğer takıma kalır.
- Teknik direktör ve kaleci bütçeye ve 5 futbolcu slotuna dahil değildir.
- 10 kurgusal saha oyuncusu sırayla açık artırmaya çıkar. İlk teklif 1 TL, artışlar 1 TL'dir. İlk teklif verme hakkı her yeni futbolcuda diğer takıma geçer.
- Bir taraf pas geçerse son teklifi veren oyuncuyu alır.
- Bir tarafın beş slotu dolarsa veya bütçesi 1 TL'nin altına düşerse açık artırmaya katılamaz. Diğer tarafın bütçesi ve boş slotu varsa kalan futbolcu(lar)ı 1 TL'den otomatik alır.
- Her iki takım da oyuncu alamaz durumdaysa kalan futbolcular satılmadan geçilir.
- Maç simülasyonunda 5 saha oyuncusu + 1 kaleci kullanılır. Maç eşitlikle 90 dakika biterse 30 dakika uzatma, eşitlik sürerse penaltılar oynanır.

v1.1 DÜZELTMELERİ
1. Kadro yerleşiminde futbolcunun doğal pozisyonuna göre rol uyumu ve pozisyon dışı ceza uygulanır.
2. Teknik direktörün savunma çizgisi ve disiplin değerleri maç hesaplarına dahil edilir.
3. Penaltı eşitliği yapay takım puanıyla değil eşit sayıda atışlı ani ölüm serileriyle çözülür.
4. Gol anlatımı güncel skora göre doğru ifadeyi kullanır.
5. Açık artırma geçmişi oyuncuyu alan takımı doğru gösterir.
6. Devam eden oyunun üzerine yazmadan önce onay istenir.
7. Service Worker yalnızca bu oyuna ait eski önbellekleri temizler.

v1.2 MAÇ OLAYLARI DÜZELTMELERİ
1. Uzatma dakikaları olay listesinde 90+N biçiminde gösterilir; 120. dakikadaki normal gol PEN etiketi almaz.
2. Penaltı atışları ayrı olay türü ve PEN 1/5 veya PEN AD N etiketiyle kaydedilir.
3. Penaltı sırasına kaleci de dahil edilir; kadro sayıları farklıysa uygun penaltıcı sayısı eşitlenir.
4. İlk beş penaltıda matematiksel olarak sonuç kesinleşirse seri durur; eşitlikte ani ölüm eşit sayıda atışla sürer.
5. Gol olayları maç öncesi ve sonrası skoru saklar; anlatım ve skor kaydı birbiriyle doğrulanır.
6. Şut olayı pas istatistiklerini yapay olarak artırmaz; tamamlanan pas sayısı denenen pas sayısını aşmaz.
7. Önceki sürümden kalan maç kayıtları görüntülenirken eski penaltı olayları ve sonuç açıklamaları da tanınır.

v1.3 AÇIK ARTIRMA VE KAYIT SİSTEMİ DÜZELTMELERİ
1. Her satın alma kaydı oyuncu kimliğini, kazanan takımı, ödeme tutarını ve işlem türünü ayrı alanlarda saklar.
2. Teklifin 1 TL'den başlaması, 1 TL artması, sıranın rakibe geçmesi ve pas sonrası son teklif sahibinin kazanması doğrulanır.
3. Aynı takımın kendi teklifine karşı tekrar teklif vermesi ve tamamlanmış açık artırmanın yeniden sonuçlandırılması engellenir.
4. Tek uygun takım kaldığında futbolcu 1 TL'ye otomatik verilir; iki takım da uygun değilse futbolcu satılmadan geçilir.
5. Bütçe 0 TL'nin altına inemez, takım beş saha oyuncusunu aşamaz ve aynı futbolcu iki kadroya birden yazılamaz.
6. Kayıtlar sürümlü bir zarf içinde saklanır; eski v1.2 kayıtları otomatik dönüştürülür.
7. Son sağlam kayıt yedeklenir. Ana kayıt bozulursa yedek geri yüklenir.
8. Kayıt yazma hataları artık sessizce yutulmaz; üst çubukta durum uyarısı gösterilir.
9. Veri havuzuna bakarken sayfa yenilenirse kayıtlı oyun aşaması korunur.

VERİ HAVUZU
- 240 kurgusal futbolcu
- 48 kurgusal kaleci
- Gerçek teknik direktör isimleri; taktik puanları kişilerin resmî istatistikleri değil, oyun içi temsili değerleridir.


v1.3.1 CİHAZ UYUMLULUK DÜZELTMELERİ
- Dokunmatik cihazlarda küçük butonların ve giriş alanlarının hedef boyutu en az 44 CSS piksele çıkarıldı.
- Küçük telefon, tablet, yatay telefon ve masaüstü ekran profilleri tarayıcı emülasyonunda test edildi. Fiziksel Android/iOS testi değildir.

v1.4 SON KALİBRASYON
- Nötr maçta şut üretim taban olasılığı 0.098'den 0.120'ye ayarlandı.
- Oyuncu niteliği, kaleci niteliği, teknik direktör taktik profili ve bütçeli açık artırma davranışları geniş Monte Carlo testleriyle karşılaştırıldı.
- Test sonuçları CALIBRATION_REPORT_v1.4.txt dosyasındadır.
- Bu değişiklik oyuncu/kaleci/teknik direktör havuzuna, açık artırma kurallarına, kayıt biçimine veya maç olaylarının sıralanmasına yeni özellik eklemez.


v1.5 ARAYÜZ YENİLEMESİ
- Daha sade, açık renkli ve tutarlı bir görsel dil uygulandı.
- Ana menüde oyun kuralları daha kısa ve daha kolay taranabilir biçimde sunulur.
- Takım kartları, oyuncu profili, teklif alanı, sonuç ekranı ve veri havuzu aynı kart/buton tasarım sistemine geçirildi.
- Metin kontrastı, başlık hiyerarşisi, boşluklar ve dokunmatik hedefler iyileştirildi.
- Küçük telefon, tablet, yatay telefon ve masaüstü genişliklerinde yatay taşma kontrol edildi.
- Oyun kuralları, oyuncu havuzu, açık artırma akışı, maç motoru ve kayıt şeması değiştirilmedi.
- Service Worker önbelleği v1.5 olarak güncellendi; yeni arayüzün eski önbellekten açılmasının önüne geçilir.

v1.5 ARAYÜZ TESTİ
- Ana menü, teknik direktör seçimi, kaleci seçimi, açık artırma, kadro özeti ve maç sonucu ekranları tarayıcıda açılıp etkileşimli akıştan geçirildi.
- 320, 360, 393, 768, 844, 932 ve 1365 CSS piksel genişlikleri kontrol edildi.
- 42 ekran/akış görünümü kontrolünde yatay taşma görülmedi; test sırasında JavaScript çalışma hatası oluşmadı.
- Tarayıcı kısıtlamaları nedeniyle testte yerel depolama taklit edildi. Gerçek cihaz ve gerçek tarayıcı localStorage testi sayılmaz.
- Detaylar UI_REPORT_v1.5.txt dosyasındadır.

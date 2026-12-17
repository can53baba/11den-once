11'DEN ÖNCE — iPhone Safari uyumlu paket (v1.5.1)

BU SÜRÜMDE KOD DÜZEYİNDE YAPILANLAR
- iPhone/iPad ana ekrana ekleme için Apple web-app meta etiketleri.
- iOS durum çubuğu ve güvenli ekran boşlukları (notch / home indicator).
- Mobil form alanlarında 16px yazı boyutu; Safari'nin otomatik yakınlaştırmasını önler.
- Dokunmatik butonların en az 46–48px yüksekliği.
- Dinamik ekran yüksekliği ve iOS kaydırma davranışı iyileştirmeleri.
- Safari sayfayı arka plana alırken son oyunun yeniden kaydedilmesi.
- Ana ekrana ekleme simgeleri ve v1.5.1 service worker önbelleği.
- Oyun kuralları, oyuncu havuzu, açık artırma ve maç motoru değiştirilmedi.

ÖNEMLİ iOS SINIRI
Bu paket HTML dosyası olarak iPhone Dosyalar uygulamasına kopyalandığında, dosyaya dokunmak Safari'de JavaScript çalıştıran normal bir web sayfası açmaz; çoğunlukla Quick Look önizlemesi açılır. Bu davranış HTML/CSS/JavaScript koduyla aşılamaz.

Bu nedenle oyunun iPhone'da Safari ile gerçekten çalışması ve ilk yüklemeden sonra çevrimdışı açılması için dosyaların HTTPS üzerinden bir web adresinden bir kez açılması gerekir. Ardından Safari > Paylaş > Ana Ekrana Ekle (varsa “Web Uygulaması Olarak Aç”) kullanılabilir. Service Worker yalnızca HTTPS veya localhost gibi güvenli bağlamlarda etkinleşir.

Bu ZIP tek başına iPhone'da çift tıklanarak çalışan bir iOS uygulaması değildir. Fiziksel iPhone 12 cihazında test edildiği iddia edilmemektedir.

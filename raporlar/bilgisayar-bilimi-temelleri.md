# Bilgisayar Bilimleri Temelleri: CPU, RAM ve Depolama

## Amaç

Bu rapor, bir bilgisayar programının işlemci, ana bellek ve kalıcı depolama ile ilişkisini tanıtır. Bu bileşenler birlikte çalışır; tek bir teknik özellik bilgisayarın genel performansını tek başına açıklamaz.

## CPU (Merkezi İşlem Birimi)

CPU, makine komutlarını yürütür ve aritmetik/mantıksal işlemleri gerçekleştirir. Program çalışırken komutlar ve veriler bellek hiyerarşisinin farklı katmanlarından işlemciye ulaştırılır; sonuçlar yazmaçlara, belleğe veya giriş/çıkış aygıtlarına aktarılabilir.

- **Saat hızı** GHz ile ölçülen saat çevrimi sıklığıdır; doğrudan saniyedeki tamamlanmış program veya komut sayısı değildir.
- Aynı çevrimde tamamlanan iş miktarı, komut kümesi ve işlemci mimarisi, çekirdek sayısı, önbellek, bellek davranışı ve iş yükü de performansı etkiler.
- Birden fazla çekirdek farklı iş parçacıklarını eşzamanlı çalıştırabilir; ancak programın paralelleştirilebilir olması ve görev zamanlaması sonucu belirler. Çekirdek sayısı tek başına her programı hızlandırmaz.

**Örnek:** Video kodlama, görüntü blokları üzerinde tekrar eden hesaplamalar yürütür. İşin ne kadarının paralel yapılabildiği ve kullanılan algoritma, donanım özellikleri kadar önemlidir.

## RAM (Ana bellek)

RAM, işlemcinin etkin biçimde kullandığı komut ve verileri tutmak için kullanılan ana bellek türüdür. Günlük bilgisayarlardaki DRAM çoğunlukla uçucudur: güç kesilince içeriğini korumaz.

- Daha fazla RAM, bellekte aynı anda tutulabilen çalışma kümesini artırabilir; bu, tek başına işlemciyi hızlandırmaz.
- Kullanılabilir fiziksel bellek yetersiz kaldığında işletim sistemi sayfalama veya başka bellek yönetimi mekanizmalarına başvurabilir. Depolama aygıtına taşınan sayfalar RAM kadar düşük gecikmeli değildir.
- Uygulamaların ve işletim sisteminin bellek kullanımı, bilgisayarın ne kadar duyarlı hissedildiğini etkiler.

**Örnek:** Büyük bir dosyayı düzenlerken uygulama, dosyanın kullanılan bölümlerini ve düzenleme durumunu bellekte tutabilir.

## Kalıcı depolama: HDD ve SSD

Kalıcı depolama; işletim sistemi, uygulama ve dosyaları bilgisayar kapalıyken de saklar. Depolama ile RAM farklı amaçlara ve performans özelliklerine sahiptir.

- **HDD:** Veriyi dönen manyetik diskler ve hareketli okuma/yazma kafalarıyla saklar.
- **SSD:** Veriyi yarı iletken bellekte, hareketli parça olmadan saklar. Rastgele erişim gecikmesi çoğu HDD'den düşüktür; gerçek hız aygıt ve bağlantıya göre değişir.
- Kapasite genellikle GB veya TB ile ifade edilir. Kapasite, okuma/yazma hızıyla aynı özellik değildir.

**Örnek:** Kaynak kod dosyası depolamada kalır; derleyici dosyayı okur ve program çalışırken kodun ve verinin gerekli bölümleri belleğe yüklenir.

## Birlikte çalışma

| Bileşen | Temel rol | Güç kesildiğinde veri |
|---|---|---|
| CPU | Komutları yürütme | Kalıcı program verisi tutmaz |
| RAM | Çalışma verisini ve komutları hızlı erişim için tutma | DRAM'de genellikle korunmaz |
| HDD/SSD | Dosyaları ve programları uzun süre saklama | Normal kullanımda korunur |

Basitleştirilmiş akış: program depolamada bulunur, işletim sistemi onu çalıştırmak için gerekli kısımları belleğe getirir ve CPU komutları yürütür. Önbellekler ve sanal bellek gibi katmanlar bu basit görünümün ayrıntılarını değiştirir.

## Sonuç

CPU hesaplamayı, RAM etkin çalışma alanını, kalıcı depolama ise uzun süreli veri saklamayı sağlar. Performansı değerlendirirken saat hızı veya RAM miktarı gibi tek bir değere bakmak yerine iş yükünü, mimariyi, bellek ihtiyacını ve depolama davranışını birlikte değerlendirmek gerekir.

## Kaynaklar

- Intel, [CPU saat hızı nedir?](https://www.intel.com/content/www/us/en/gaming/resources/cpu-clock-speed.html) — saat hızının anlamı ve performans karşılaştırmasının sınırları.
- Linux Kernel Documentation, [Memory Management Concepts](https://www.kernel.org/doc/html/latest/admin-guide/mm/concepts.html) — sanal bellek, fiziksel bellek ve sayfalar.

# İşletim Sistemi Temelleri

## 1. Çekirdek (kernel)

Çekirdek, işletim sisteminin ayrıcalıklı çalışan temel bölümüdür. Süreç ve iş parçacığı zamanlama, bellek yönetimi, aygıtlara erişim ve sistem çağrıları gibi işlevleri işletim sistemi tasarımına göre yürütür. Uygulamalar donanıma yalnızca çekirdek üzerinden ve her zaman aynı yolla erişmez; sürücüler, sistem çağrıları ve kullanıcı alanı servisleri bu etkileşimin parçası olabilir.

- **Monolitik çekirdek:** Birçok işletim sistemi hizmeti çekirdek adres alanında çalışır.
- **Mikroçekirdek yaklaşımı:** Çekirdekteki sorumlulukları küçük tutup bazı hizmetleri kullanıcı alanına taşımayı hedefler.
- Gerçek işletim sistemleri bu kavramların farklı bileşimlerini kullanabilir; sınıflandırma uygulama ayrıntılarını tek başına açıklamaz.

## 2. Süreç ve iş parçacığı

- **Süreç (process):** Çalışan bir program örneği ve ona ait kaynaklar/adres alanı için işletim sistemi tarafından yönetilen bağlamdır.
- **İş parçacığı (thread):** Bir süreç içindeki yürütme akışıdır. Aynı süreçteki iş parçacıkları genellikle süreç belleğini ve bazı kaynakları paylaşır; her birinin kendi yürütme durumu ve yığını bulunur.
- Ayrı süreçler çoğunlukla birbirinden yalıtılmış adres alanlarına sahiptir; bu yalıtım mutlak değildir ve işletim sistemi kontrollü paylaşım mekanizmaları sunabilir.
- İş parçacıkları eşzamanlılık ve uygun donanım/iş yükünde paralellik sağlayabilir. Paylaşılan veriler senkronizasyon gerektirir; iş parçacığı eklemek her programı otomatik olarak hızlandırmaz.

| Özellik | Süreç | İş parçacığı |
|---|---|---|
| Adres alanı | Genellikle süreçler arasında yalıtılır | Aynı süreçteki iş parçacıkları paylaşır |
| Yönetim birimi | Program örneği ve kaynaklar | Yürütme akışı |
| Paylaşım | Açık IPC/paylaşım mekanizması gerekir | Süreç içi belleğe ortak erişim mümkündür |

## 3. Bellek yönetimi ve sanal bellek

İşletim sistemi, süreçlerin sanal adreslerini fiziksel belleğe eşlemeye yardımcı olur. Sanal bellek; uygulamalara tutarlı adres alanları sağlama, sayfalama ve süreçler arasında korumalı paylaşım gibi işlevleri destekler.

- **Sayfalama:** Sanal adres alanı sayfalara; fiziksel bellek ise sayfa çerçevelerine ayrılır. Eşleme tabloları sanal adreslerin fiziksel bellekteki yerini gösterir.
- Bellek kullanımı ve işletim sisteminin politikalarına göre bazı sayfalar RAM'de olmayabilir. Sayfalama dosyası/swap mekanizmasını “RAM ile aynı hızda disk” diye düşünmek doğru değildir.
- **Bellek koruması:** Erişim izinleri ve adres eşlemeleri süreçlerin belleğe erişimini sınırlar; kontrollü paylaşılan bellek bunun bir istisna değil, açıkça yönetilen bir mekanizmadır.
- Segmentasyon bazı mimari ve işletim sistemi tasarımlarında kullanılan bir bellek düzenleme yaklaşımıdır; sayfalama ile aynı mekanizma değildir.

## 4. CPU zamanlama

Zamanlayıcı, çalışmaya hazır iş parçacıklarından hangisinin işlemci zamanı alacağını belirler. Öncelikler ve politika, etkileşimlilik, adalet, gecikme ve verim gibi hedefler arasında denge kurar.

Eğitim kitaplarında anlatılan algoritmalara örnekler:

- **Round Robin:** Hazır işler sırayla, sınırlı zaman dilimleriyle çalıştırılır.
- **Öncelik tabanlı zamanlama:** Önceliğe göre seçim yapılır; aç kalmayı önlemek için ek teknikler gerekebilir.
- **Shortest Job First:** İş süresi biliniyorsa kısa işleri önce seçen kuramsal politika.
- **Çok seviyeli kuyruk:** İş türlerine göre farklı kuyruk ve politikalar kullanabilir.

Bu adlar genel algoritma ailelerini anlatır. Gerçek Windows ve Linux zamanlayıcılarının davranışı, bu ders kitabı örneklerinden daha karmaşıktır.

## 5. Sonuç

Çekirdek kaynakları yönetir; süreç ve iş parçacıkları programların yürütülmesini düzenler; sanal bellek erişim ve koruma soyutlamaları sağlar; zamanlayıcılar işlemci zamanını dağıtır. Bu bileşenleri birlikte anlamak, programların performansını ve hata davranışını değerlendirmeye yardımcı olur.

## Kaynaklar

- Microsoft Learn, [Processes and Threads](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) — süreç, iş parçacığı ve CPU zamanlaması.
- Linux Kernel Documentation, [Memory Management Concepts](https://www.kernel.org/doc/html/latest/admin-guide/mm/concepts.html) — sanal bellek, adres çevirisi, sayfalar ve koruma.
- Silberschatz, Galvin ve Gagne, [Operating System Concepts](https://www.os-book.com/) — işletim sistemi ve zamanlama konuları için ders kitabı başvurusu.

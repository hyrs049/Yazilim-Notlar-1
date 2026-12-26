# B-Ağaçları ve B+ Ağaçları

## 1. Temel fikir

B-ağacı, anahtarları sıralı tutan ve dengeli kalan çok yollu bir arama ağacıdır. İkili arama ağacından farklı olarak bir düğüm birden fazla anahtar ve çocuk işaretçisi barındırabilir. Düğüm kapasitesi ve dengeleme kuralları ağacın yüksekliğini sınırlamaya yardımcı olur.

B+ ağacı, B-ağacı ailesindeki yaygın bir düzenlemedir. İç düğümler aramayı doğru alt ağaca yönlendiren ayraç anahtarlar taşır; kayıtlar veya kayıt işaretçileri yapraklarda tutulur. Yapraklar çoğu uygulamada ardışık taramayı kolaylaştıracak biçimde bağlanabilir; bu ayrıntı her sistemin uygulama sözleşmesi olarak varsayılmamalıdır.

## 2. Arama ve aralık sorguları

Bir anahtar araması, kökten başlanıp anahtar aralıklarına göre çocuk düğüm seçilerek ilerler. Her düğümde birden çok anahtar bulunması, düğüm başına erişilebilen anahtar sayısını artırır. Veritabanı indeksleri diskte sayfa tabanlı düzen kullanabildiğinden, yüksek dallanma faktörü ağaç yüksekliğini ve gerekli sayfa ziyaretlerini azaltmaya yardımcı olabilir.

B-tree indeksleri yalnızca tek bir eşitlik araması için değil, sıralama ve aralık karşılaştırmaları için de kullanılabilir. Örneğin PostgreSQL dokümantasyonu B-tree indekslerinin `<`, `<=`, `=`, `>=`, `>` ve bunların `BETWEEN` gibi birleşimleri için kullanılabileceğini belirtir. Gerçek sorguda indeksin seçilmesi veri dağılımına, maliyete ve sorgu planlayıcısına bağlıdır; indeks var diye her sorgu otomatik hızlanmaz.

## 3. Ürünlerdeki uygulamalar

- **PostgreSQL:** Varsayılan `CREATE INDEX` türü B-tree'dir. Dokümantasyon, sıralanabilen veriler üzerinde eşitlik ve aralık sorgularının yanı sıra sıralı sonuç almayı da açıklar.
- **MySQL/InnoDB:** InnoDB indekslerinin yapısını açıklarken MySQL'in kendi sürüm dokümantasyonuna başvurmak gerekir. Bu rapor, motorun ayrıntılarını başka bir sistemden genellemez.
- **Dosya sistemleri ve diğer depolama motorları:** Ağaç benzeri indeksler veya farklı türevler kullanılabilir; yapı ve garanti ürünün uygulama ayrıntısına bağlıdır.

## 4. B-ağacı ile B+ ağacı

| Özellik | B-ağacı ailesindeki genel düzen | B+ ağacı düzenindeki yaygın özellik |
|---|---|---|
| İç düğümler | Anahtarlar ve çocuk işaretçileri | Genellikle yönlendirici ayraç anahtarlar |
| Kayıtlar | Tanıma göre iç veya yaprak düğümlerde bulunabilir | Kayıtlar/kayıt işaretçileri yapraklarda tutulur |
| Sıralı gezinme | Uygulamaya bağlıdır | Yaprak bağlantıları varsa ardışık tarama kolaylaşır |

“B-ağacı” ve “B+ ağacı” adları farklı ders kitaplarında ve sistem dokümantasyonunda ayrıntı bakımından değişebilir. Bu yüzden bir veritabanının indeks davranışını yalnızca ağaç adından çıkarmak yerine ürün dokümantasyonunu incelemek gerekir.

## 5. Benzetme ve sınırlamalar

Telefon rehberinin alfabetik dizini, aranan soyadın bulunduğu aralığı daraltmaya yarayan çok seviyeli dizin fikrini anlatmak için kullanılabilir. Ancak gerçek veritabanı indeksi; anahtar karşılaştırma, sayfa yerleşimi, eşzamanlı güncelleme, önbellek ve sorgu maliyeti gibi ek konular içerir.

İndeks oluşturmanın da maliyeti vardır: depolama kullanır ve veri değiştikçe güncellenmesi gerekir. Bu nedenle indeksler, erişim örüntüsü ve ölçülen sorgu performansına göre seçilip değerlendirilmelidir.

## Sonuç

B/B+ ağaçları veriyi sıralı ve dengeli biçimde düzenleyerek arama ile aralık taramalarını destekler. Dallanma faktörü ve sayfa düzeni, disk tabanlı indekslerde yararlı olabilir; fakat her uygulama için aynı performans sonucu garanti edilmez.

## Kaynaklar

- PostgreSQL Documentation, [Index Types — B-Tree](https://www.postgresql.org/docs/current/indexes-types.html) — B-tree arama, aralık koşulları ve sıralama.
- NIST Dictionary of Algorithms and Data Structures, [B-tree](https://xlinux.nist.gov/dads/HTML/btree.html) — dengeli çok yollu ağaç ve disk erişimiyle ilişkisi.
- MySQL Documentation, [InnoDB Index Types](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) — InnoDB'ye özgü indeks ayrıntıları.

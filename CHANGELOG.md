# Değişiklik Günlüğü

Bu dosya, kitabın sürümler arasındaki önemli değişikliklerini takip eder.

---

## [0.5.0] - 2026-12-08

### Yeni bölüm
- **Bölüm 7, Boru Hattı** eklendi
  - Beş aşamalı boru hattı (Getir, Çöz, Yürüt, Bellek, Sonucu Yaz) ve boru hatlı veri yolu
  - Boru hattının başarımı, hızlanma ve çevrim zamanı hesapları
  - Veri ve denetim sorunları, yönlendirme, durma, boşaltma ve yükle-kullan sorunu
  - Dallanma ve atlama buyruklarının boru hattında işlenmesi
  - Durağan ve devingen dallanma öngörüsü (doyan sayaç, iki düzeyli öngörücüler, gshare, birleşik öngörücü, dallanma hedef ara belleği, dönüş adresi yığıtı)
  - Boru hattında kural dışı durumlar
  - Gerçek dünya uygulamaları, yanılgılar ve tuzaklar
  - 69 şekil, 19 tablo, 11 çözümlü örnek, 9 bilgi notu ve 34 alıştırma

### Yeni içerik
- Bölüm 1'e **Huang Yasası ve GPU Başarımı** alt başlığı eklendi. Jensen Huang'ın 2018'deki gözlemi, Moore Yasası'ndan farkı, bin katlık artışın kaynaklarını veren tablo ve bağımsız ölçümlerin gösterdiği çekince anlatılıyor.
- Bölüm 3'e **Sıfırdan Buyruk Kümesi Tasarlamak** kesimi eklendi. Poyraz-16 adlı 16 bitlik küçük bir işlemcinin buyruk kümesi, gereksinimden buyruk biçimlerine dek adım adım kuruluyor.
- Bölüm 3'e iki bilgi notu eklendi (Anlık Değerin Bitleri Neden Dağınık?, Tasarım Kararları Neden Geri Alınamaz?).
- Üç yeni şekil eklendi. Bölüm 1'de transistör yapısının üç kuşağı, Bölüm 2'de buyruk başına çevrim ile çevrim başına buyruk, Bölüm 6'da tüm denetimlerin birleştiği durum makinesi.

### İyileştirmeler
- İlk altı bölüm baştan sona yeniden okundu. Olgu, sayı, çapraz başvuru ve dil düzeltmeleri 400'den çok yerde uygulandı.
- Terim birliği sağlandı. Zaman birimi olarak çevrim, rd için sonuç yazmacı, PC yerine PS, boru hattı aşama adlarında Getir, Çöz, Yürüt, Bellek, Sonucu Yaz kullanılıyor.
- Programlama terimleri tek karşılığa bağlandı. *Calling convention* için çağrı sözleşmesi, *function* için işlev, *subroutine* için altyordam, *leaf function* için çağrı yapmayan işlev, *pointer* için işaretçi (yığıt işaretçisi, çerçeve işaretçisi) kullanılıyor.
- Yığıt işlemleri *push* ve *pop* için "itme" ve "çekme" yerine tepeye koyma ve tepeden alma kullanılıyor. Bölüm 3'e adların kökenini anlatan bir terim notu eklendi.
- Adrese ya da program sayacına eklenen sabit (*offset*) için kitap genelinde eklenti kullanılıyor (taban-eklenti adresleme, dallanma eklentisi). *Block diagram* karşılığı blok şeması, *state diagram* karşılığı durum çizgesi, *data type* karşılığı veri türü oldu. Yazım kalıplarında rd için "hedef" yerine sonuç kullanılıyor, hedef yalnız dallanma ve atlama hedefi anlamında kaldı. Terimler sözlüğüne eklenti, blok şeması ve durum çizgesi eklendi.
- Eklerdeki eski kullanımlar bölümlerdeki karşılıklara çekildi (AMB, sonuç yazmacı, buyruk türü, öteki, koşut, birleşik mantık). Ek B'deki denetim sinyali adları Bölüm 6'dakilerle aynı oldu.
- Çözümlü örnekler artık kendiliğinden numaralanıyor, elle yazılan numaralar kaldırıldı.
- Çözümlü örneklerde soru ile çözüm ince bir çizgiyle ayrıldı, çözüm renkli "Çözüm" etiketiyle başlıyor. Bölüm 5'teki örneklerin başındaki "Soru:" etiketi kaldırıldı. Bir iki satırlık soru çözümünden ayrı sayfada kalmıyor.
- Kutuların görünümü yenilendi. Örnek, bilgi notu, tanım, terim notu, karşılaştırma ve öğrenme hedefleri kutuları artık çerçevesiz, sol kenarı renkli şeritli ve açık zeminli. Başlık dolu bir şerit yerine kutunun ilk satırında renkli yazıyla duruyor.
- Yanılgılar ve Tuzaklar kesimlerinde her madde aynı görünümde ayrı bir kutu oldu ve bölüm içinde numaralandı (Yanılgı 4.1, Tuzak 4.2 gibi).
- Sayfa düzeni elden geçirildi. Kısa bilgi notu, terim notu ve karşılaştırma kutuları artık iki sayfaya bölünmüyor, bölünen uzun örneklerin iki yanında en az üç dört satır kalıyor. Sağ kenardan taşan tablo ve şekiller daraltıldı, sayfa dibinde tek kalan başlık giderildi.
- Bölüm 4 ve 5'teki akış şemalarında bloklar arasındaki okların boyu eşitlendi, yana açılan oklar kısaltıldı. Çarpma ve bölme şemaları hem kısaldı hem daraldı.
- Devre şekilleri tek biçeme çekildi. Flip-flop simgelerinde giriş ve çıkışlara yön oku kondu. Giriş ve çıkış okları kısaltıldı, şekiller daraldı. Mantık devrelerinde blokların süs amaçlı mavi dolgusu kaldırıldı, renk yalnız vurgulanan öğede bırakıldı.
- Durum çizgeleri tek biçeme çekildi. Durumların içi boş bırakıldı, yazı boyları ve ok uçları eşitlendi. Çift doruklu öngörücü çizgesinde durum renkleri ok renkleriyle aynı anlamı taşıyor (atlar yeşil, atlamaz kırmızı). Ek B'deki yarışma çizgesinde üst üste binen geçiş etiketleri ayrıldı.
- Dar şekiller yazının yanına alındı (Şekil 3.1, 3.4, B.3). Ek B'de altı örnekte şekil çözüm yazısının yanında duruyor.
- Şekil 5.28'in göstergesinde her girdinin yanındaki çift çubuk tek renkli kutu oldu.
- Kaydır-topla çarpmanın ve geri yüklemeli bölmenin üçer yolunda donanım şekli ile akış şeması tek şekilde yan yana duruyor (Şekil 5.14, 5.15, 5.16, 5.20, 5.21, 5.22, a ve b parçaları). Donanım çizimlerinde bloklar yaklaştırıldı, denetim okları kısaldı. Bölüm 5'te sonraki şekil numaraları değişti.
- Flip-flopların, 4×2 kodlayıcının ve yarım toplayıcının doğruluk tabloları şeklin içine, çizimin yanına alındı (Şekil 5.1, B.12, B.16, B.17, B.19, B.20). Bu tabloların ayrı numarası kalktı, Bölüm 5 ve Ek B'de sonraki tablo numaraları değişti.
- Şekil, tablo ve listeleme başlıkları gövde yazısından bir kademe küçük diziliyor.
- Şekil 3.23 (bellek yerleşimi) bellek bölümlerini anlatan maddelerin yanına, ilk maddeyle aynı hizaya alındı. Son madde şeklin altında tam genişlikte duruyor.
- Ek C'deki altı buyruk biçimi şekli tek şekilde alt alta toplandı (Şekil C.2). Şeritler inceltildi, şekil biçimleri anlatan paragrafların önüne alındı.
- *Sequential circuit* karşılığı kitap genelinde ardışık devre oldu (önceden ardışıl). Ek B'deki terim notu buna göre yenilendi. Terimler sözlüğüne ardışık devre ve sıralı mantık eklendi.
- Bölüm 5'teki elle çarpma (7 × 5) ve elle bölme (35 ÷ 5) örnekleri çerçeveyle yazının yanına alındı.
- Ek D'de üç listeleme göndermesinin eki düzeltildi.
- Bölüm 1'de üst düzey programın çevrim aşamaları ve buyruk yürütüm döngüsü şekilleri daha az yer kaplayacak biçimde yeniden çizildi. Transistör sayısı grafiği alçaltıldı, Tablo 1.1 ile aynı sayfada duruyor. Paradigma değişimi şekli de alçaltıldı.
- İlk yedi bölümün ve eklerin bütün şekilleri tek tek gözden geçirildi. Yazıları ya da telleri üst üste binen 38 şekil düzeltildi. Şekil 2.4 (gecikme ve işlem hacmi), 3.6 (yazmaç türleri) ve 6.17 (lw buyruğunun kritik yolu) yeniden çizildi. Şekil 3.5'te saat hattı kutuların altına alındı, üst süslü parantezin yönü düzeltildi. Şekil 5.28 ve 5.29'daki soluk renkler koyulaştırıldı. Öteki şekillerde etiket ve ok konumları düzeltildi.
- Bölüm 7'deki denetim örneğinin adım şekilleri (Şekil 7.46 ile 7.52 arası) gösterdikleri buyruğun adıyla başlıklandırıldı. Şekiller ve tablolar listesinde iki satıra taşan başlıklar kısaltıldı.
- Şekillerde görsel bütünlük sağlandı. Buyruk biçimi şekilleri (Bölüm 3 ve Ek C) artık aynı beş rengi kullanıyor. İşlev kodu mavi, kaynak yazmaçları yeşil, sonuç yazmacı sarı, işlem kodu gri, anlık değer kırmızı. Bölüm 5'teki akış şemalarında geri dönüş oku kırmızı, döngüden çıkış oku yeşil çizildi, Bölüm 4'teki şemalarla aynı kural. Ek D'deki derleme akışı ve modül hiyerarşisi şekilleri kitabın öteki blok şekilleriyle aynı biçime çekildi.
- Üç dikey şekil yataya çevrildi (Şekil 3.13, 5.24, 5.25), önlerindeki sayfa altı boşlukları kapandı.
- Ek B'deki yarışma sistemi örneğinde (Örnek B.17) sonraki durum sütunundaki dört satır düzeltildi. Durum bir önceki sorunun sonucunu tutuyor, sonraki durum yalnız o anki yanıtlara bağlı. Durum çizgesi, iki tablo, flip-flop giriş haritaları ve denklemleri buna göre yenilendi. Örneğin soru metni baştan yazıldı, girişlerin ve çıkışın ne anlama geldiği açıkça veriliyor.
- Giriş ve çıkışlarıyla tek kutu olarak çizilen blok şemaları aynı biçime çekildi (Şekil 5.3, 6.11, 6.12, 7.39, 7.41, B.10, B.12, B.13, B.15, D.3). Kutular küçüldü, oklar eşit boyda ve düz çizildi, bit genişlikleri sinyal adlarının yanında yazıyor. Şekil 7.43'teki yazılar büyütüldü.
- Bölüm 6'daki Bilgi Notu 6.1'in şekli ve veri yolu şekillerindeki buyruk şeritleri Bölüm 3'teki alan renklerine çekildi.
- Örnek B.17'deki yedi Karno haritası alt alta ve yan yana aynı hizaya getirildi.
- Denetim sinyali adları (AMBİşlem, GeriYazmaKaynağı, YazmacaYaz vb.) artık satır sonunda bölünmüyor.
- Bölüm 1'de FIT ölçütü Türkçe adıyla (Milyar Saatteki Arıza Sayısı) veriliyor.
- Kod listelerinde Türkçe harflerin sözcükten kopması giderildi.
- Ek A'da "Artık N" başlığı "Eklentili Gösterim" oldu.
- Ek C'de ayrıcalık düzeyleri kip adlarıyla (Kullanıcı kipi, İşletim sistemi kipi, Makine kipi) veriliyor, buyruk açıklamaları yeniden adlandırıldı.
- Kaynakçaya 21 yeni kaynak eklendi.
- Künye sayfasına kalıcı bağlantı (DOI) ve CC BY-NC-ND 4.0 lisans metni eklendi.

### Düzeltmeler
- Bölüm 4'te *heap* karşılığı yanlışlıkla "öbek" olarak verilmişti, kitabın geri kalanıyla uyumlu biçimde "yığın" olarak düzeltildi (bilgi notu ve bellek düzeni şekli).
- Ek D'de Verilog atamaları için "bloklu" ve "bloksuz" yerine engelleyen atama (*blocking assignment*) ve engellemeyen atama (*non-blocking assignment*) kullanılıyor.
- Bölüm 5'te taşma algılama bilgi notundaki iki durumun elde değerleri düzeltildi.
- Bölüm 5'te sıfıra bölmede kural dışı durum üreten mimari örneği x86 olarak düzeltildi.
- Ek B'deki Quine-McCluskey örneğinde eksik kalan iki asal kapsayan tabloya eklendi, temel asal kapsayan seçimi yeniden yazıldı. Sonuç ifadesi değişmedi.
- Ek B'de Maurice Karnaugh'nun yaşam yılları düzeltildi.
- Şekil, tablo ve bölüm başvurularından sonra gelen eklerin ünlü ve ünsüz uyumu düzeltildi.

---

## [0.4.8] - 2026-08-19

### İyileştirmeler
- **Kitap genelinde dil temizliği:** İngilizceden gelen "sav: açıklama" biçimindeki iki nokta kalıbı doğal Türkçeye çevrildi (yaklaşık 510 yerde). Cümleler bölündü ya da neden-sonuç bağlacıyla kuruldu.
- **Ek A, ikiye tümleyen anlatımı yeniden kuruldu:** artık tarifin önünde amaç (çıkarmayı toplamaya çevirmek), eksi sayının tanımı, basamak ağırlığı okuması ve yeni sayaç çemberi şekli (Şekil A.1) yer alıyor.
- Ek A'da taban çevriminde gruplamanın virgülden başladığı, tam ve kesir kısmında hangi yöne ilerlendiği açıkça belirtildi.
- Arka sayfalara **Aynı Yazardan: Bilge ve Yonga** tanıtım sayfası eklendi (çocuklar için ücretsiz bilgisayar mimarisi kitapları serisi).

### Düzeltmeler
- Yazar tanıtımında "akademisyen" yerine "öğretim üyesi".
- Bölüm 2'de bir özne-yüklem uyumsuzluğu giderildi.

---

## [0.4.7] - 2026-07-12

### İyileştirmeler
- **Bölüm 4 (RISC-V ile Programlama) görsellerle zenginleştirildi:** taban-uzaklık adresleme, döngü denetim akışı, çağrı sözleşmesinde yazmaç koruma, çok fonksiyonlu çağrı zinciri, karakter dizisi ve yapı bellek yerleşimi, kabarcık sıralama geçişi, derleme araç zinciri, MMIO adres haritası, UART yoklama akışı, matris bellek düzeni ve döngü açma için 12 yeni şekil (bölümdeki şekil sayısı 6'dan 18'e çıktı)
- Bölüm 4 dizin girdileri genişletildi; "çağrı sözleşmesi" ve "yoklama" terim kutuları eklendi

### Düzeltmeler
- Siteye Google Scholar atıf meta etiketleri eklendi (indekslenmeyi kolaylaştırmak için)
- LaTeX 2025-11-01 çekirdeğiyle derleme uyumu sağlandı (yayınlanmayan bölümlerin saplama mekanizması)

---

## [0.4.6] - 2026-07-11

### Yeni bölüm
- **Bölüm 6, İşlemci Tasarımı** eklendi
  - Tek vuruşluk veri yolu: add, sub, ori, lw, sw, beq ve jal buyruklarıyla adım adım kuruluş
  - Denetim biriminin doğruluk tablosu ve Karno haritalarıyla gerçekleştirilmesi
  - Çok vuruşluk tasarım: ara yazmaçlar, EskiPS yazmacı ve sonlu durum makinesi (SDM)
  - Mikroprogramlama: yatay ve dikey mikrokod, donanım tabanlı denetimle karşılaştırma
  - 10 çözümlü örnek (gecikme, çevrim, BBÇ ve hızlanma hesapları) ve 26 alıştırma
  - Gerçek dünya notları (Intel 4004'ten 486'ya), yanılgılar ve tuzaklar

### Kitap geneli iyileştirmeler
- İlk 6 bölüm çok modelli değerlendirmeden geçirildi, çıkan düzeltmeler uygulandı
- Düz metinde noktalı virgül yoğunluğu azaltıldı, daha doğal Türkçe akış sağlandı
- Şekil listesine kısa başlıklar eklendi (ikinci satıra taşan başlıklar giderildi)
- Terminoloji birleştirme (elde, geçirme, üretme; argüman) ve tablo em-dash temizliği
- Bölüm 6 kaynak dosyası düz UTF-8 Türkçe karakterlere dönüştürüldü

### Düzeltmeler
- Bölüm 1: "silikon" yerine tutarlı biçimde "silisyum"
- Bölüm 4: Örnek 4.8 gerçek bir yaprak fonksiyona çevrildi, Örnek 4.6 çapraz başvurusu düzeltildi
- Bölüm 5: mükerrer sözcük düzeltildi
- Ek B: gizli karakter ve şekil/tablo başvuru uyumsuzlukları giderildi

---

## [0.4.5] - 2026-05-10

### Yeni bölüm
- **Ek B, Sayısal Tasarım Temelleri** eklendi
  - Mantık kapıları (VE, VEYA, DEĞİL, NAND, NOR, XOR, XNOR) ve evrensel kapılar
  - Boole cebri, De Morgan kuramları, mini/maksi terim gösterimleri
  - Karno haritasıyla sadeleştirme (2/3/4 değişken, önemsenmeyen durumlar)
  - Birleşik yapı taşları: kod çözücü/kodlayıcı, çoklayıcı/tekleyici, toplayıcılar
    (yarım, tam, dalgalı elde, önceden elde üreten)
  - Flip-flop türleri: RS, D, T, JK; saat tetiklemesi
  - Yazmaçlar (koşut yüklemeli, kaydırmalı) ve sayaçlar (eşzamanlı/eşzamansız)
  - Mealy ve Moore durum makineleri
  - 17 çözümlü örnek (içecek otomatı, yarışma sistemi vb.)
  - Yanılgılar ve Tuzaklar bölümü (4 yanılgı + 4 tuzak)

### Ek A iyileştirmeleri
- Yanılgılar ve Tuzaklar bölümü eklendi (4 yanılgı + 4 tuzak)

### Kitap geneli iyileştirmeler
- Bölüm 2 Özet'i paragraf stiline çevrildi (B1/B3/B4/B5 ile uyumlu)
- Tüm bölümlerde em-dash (`---`) düzyazıdan temizlendi
- Terminoloji: yasak ifadeler temizlendi
  ("yani", "yazmaç dosyası", "don't care", "timing report/slack/glitch")
- İngilizce terimler için tutarlı yaklaşım: Türkçe öne, İngilizce parantezde

---

## [0.4.0] - 2026-04-04

### Yeni bölüm
- **Bölüm 5, Aritmetik İşlemler** eklendi
  - Toplama, çıkarma ve taşma denetimi
  - Dalga eldeli ve önceden elde üreten toplayıcılar
  - Mantık işlemleri ve 32 bitlik AMB tasarımı
  - Kaydır-topla çarpma (3 yol), Booth algoritması, Wallace ağacı
  - Geri yüklemeli, geri yüklemesiz ve SRT bölme
  - IEEE 754 kayan nokta gösterimi, özel değerler (sıfır, sonsuz, NaN)
  - Koruma, yuvarlama ve yapışkan bitleri
  - Kayan nokta toplama, çarpma ve bölme (adım adım, örneklerle)
  - RISC-V kayan nokta buyrukları (F/D uzantıları, x86/ARM karşılaştırması)
  - Yapay zeka kayan nokta biçimleri: BF16, TF32, FP8 (bit düzeni şekilleri)
  - Karma duyarlık eğitimi (motivasyon, akış şeması)
  - Model bellek gereksinimleri çubuk grafiği (LLaMA, GPT-3)
  - Ağırlık dağılımı grafiği (ResNet-50, BERT, GPT-2)
  - Intel FDIV hatası ve Patriot füzesi kazası bilgi notları
  - Newton-Raphson/Goldschmidt karşılaştırma tablosu
  - 20 çözümlü örnek, 15+ alıştırma

### Kitap geneli iyileştirmeler
- Yanılgı (koyu kırmızı) ve Tuzak (koyu turuncu) başlıkları renklendirildi (tüm bölümler)
- "ÖZEL VEYA" → "Dışlayan VEYA" tutarlılığı (tüm dosyalar)
- "pozitif/negatif" → "artı/eksi" (Bölüm 5)
- lstlisting Türkçe karakter desteği (texcl=true global)
- Bölüm 4 öğrenme hedefleri biçim düzeltmesi (Bölüm 1-3 ile tutarlı)
- Bölüm 5 öğrenme hedefleri kutusu eklendi
- "Tensor Core" → "Tensör Çekirdeği"
- "denormalize" → "olağanlaştırılmamış"

---

## [0.3.5] - 2026-03-27

### Yeni bölüm
- **Bölüm 4, RISC-V ile Programlama** eklendi
  - Çevirici dil programlama, veri yapıları, derleme çıktısı okuma
  - Gömülü sistem programlama, başarım ve eniyileme
  - 24 çözümlü örnek, 30 alıştırma

### Bölüm 1-3 güncellemeleri
- Kapsamlı terminoloji düzeltmeleri

---

## [0.2.0] - Yayınlanmadı

### Yeni bölüm
- **Bölüm 2, Bilgisayar Başarımı** eklendi
  - Başarım tanımı ve gereksinim belirleme
  - Saat sıklığı, çevrim zamanı ve çevrim sayısı
  - Buyruk Başına Çevrim (BBÇ) ve yürütme zamanı formülü
  - İşlem hacmi ve gecikme kavramları
  - FLOPS, SPEC ve sınama programları
  - Amdahl Yasası ve başarım iyileştirme stratejileri
  - Güç-başarım dengesi ve yapay zeka iş yüklerinde enerji maliyeti
  - Tarihsel başarım eğilimleri (altın çağ, güç duvarı, çok çekirdekli dönem)
  - 34 alıştırma

### Bölüm 1 güncellemeleri
- 8 yeni sayısal alıştırma eklendi (1.21–1.28): yonga üretimi, güç tüketimi, Moore Yasası
- Şekil 1.4 görselleri yeniden oluşturuldu (masaüstü, dizüstü, akıllı telefon, sunucu, gömülü sistem)

### Terminoloji
Kitap genelinde Türkçe terim kullanımı güçlendirildi:

| İngilizce | Eski kullanım | Yeni kullanım |
|---|---|---|
| analysis | analiz | çözümleme |
| CPU | CPU | MİB (merkezi işlem birimi) |
| critical | kritik | can alıcı |
| factor | faktör | etken |
| index | indeks | dizin |
| message | mesaj | ileti |
| parallel | paralel | koşut |
| throughput | verim | işlem hacmi |
| web | web | örün |

Her terim ilk geçtiği yerde bir **terim notu** kutusuyla açıklanmıştır.

### Kapak
- Kapak görseli yeniden tasarlandı
- "1. Baskı" → "Sürüm 0.2.0"

---

## [0.1.0] - 2026-03-07

### İlk sürüm
- Bölüm 1 (Giriş) yayınlandı
- Kapak sayfası tasarımı (TikZ, PCB arka plan)
- Lisans: CC BY-NC-ND 4.0
- GitHub public repo oluşturuldu
- Release PDF yayınlandı

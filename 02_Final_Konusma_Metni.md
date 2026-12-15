# Doğal Konuşma Rehberi — SPASM (13 Slayt)

> **Kullanım Notu:** Bu metinleri kelime kelime ezberlemek için değil, akışı hissetmek için kullan. Sahnede slayta baktığında her başlığın altındaki **İpuçları** sana ne söyleyeceğini hatırlatır; cümleleri kendi doğal dilinle kurman hocanın gözünde çok daha etkileyici olur.
> **Paylaşım:** 1. Konuşmacı: Slayt 1 – 5 *(~4 dk)* · 2. Konuşmacı: Slayt 6 – 13 *(~4 dk 30 sn)* · **Toplam:** ~8 dk 30 sn

---

## Slayt 1 — Kapak & Doğal Giriş *(~25 sn · 1. Konuşmacı)*
- **İpuçları:** `ACL 2026 Findings · SPASM` · `İki LLM karşılıklı konuşunca karakterini koruyabiliyor mu?` · `Akış: Sorun → Çözüm → Sonuç → Türkçe & Öneriler`
- **Doğal Anlatım:**
  > “Herkese merhaba. Bugün arkadaşım ile birlikte ACL 2026 Findings'te yayımlanan SPASM makalesini anlatacağız. Bu çalışma, iki büyük dil modeli karşılıklı konuştuğunda kendilerine verilen karakterleri ve rolleri ne kadar koruyabildikleri üzerine. Öncelikle uzun sohbetlerde neyin ters gittiğinden ve yazarların önerdiği çözümden bahsedeceğim. Ardından arkadaşım deney sonuçlarını, makalenin Türkçedeki olası durumunu ve kendi değerlendirmelerimizi paylaşacak.”

---

## Slayt 2 — İki Yapay Zekâyı Neden Konuşturuyoruz — ve Ne Ters Gidiyor? *(~55 sn · 1. Konuşmacı)*
- **İpuçları:** `Client (kaygılı öğrenci) ↔ Responder (danışman)` · `Ajan · Persona · Çok Turlu` · `Gerçek veri pahalı & gizlilik kısıtlı → Sentetik diyalog` · `Sorun: Uzun sohbette rol çöker` · `Geçiş: Üç temel bozulma`
- **Doğal Anlatım:**
  > “Öncelikle çalışmanın temel mantığından ve iki yapay zekâyı neden konuşturduğumuzdan bahsedelim. Özel ders, müşteri desteği veya psikolojik danışmanlık gibi sistemleri geliştirmek için çok sayıda uzun sohbet verisine ihtiyaç var. Ancak gerçek insan sohbetlerini büyük ölçekte toplamak hem pahalı hem de gizlilik açısından oldukça zor. Bu yüzden araştırmacılar iki büyük dil modelini karşılıklı konuşturarak sentetik veri üretiyor. Üstteki örneğe baktığımızda soldaki modele sınav stresi yaşayan bir öğrenci karakteri veriyoruz; makale buna Client diyor. Sağdaki modele ise destekleyici danışman rolü veriyoruz; buna da Responder deniyor. Burada konuşan modellere ajan, baştan verilen karakter kartına persona, onlarca tur süren bu sohbete de çok turlu diyalog diyoruz. Fakat asıl problem sağ altta başlıyor: sohbet uzadıkça cümleler yüzeysel olarak akıcı görünse bile ajanlar baştaki rollerinden sapıyor ve üretilen sentetik veri kirleniyor. Peki sohbet uzadığında tam olarak ne bozuluyor? Şimdi buna bakalım.”

---

## Slayt 3 — Sohbet Uzadığında Ne Bozuluyor? *(~45 sn · 1. Konuşmacı)*
- **İpuçları:** `Persona Drift → 20 yaş öğrenci → 10 yıllık yönetici` · `Role Confusion → Danışan, danışman gibi destek veriyor` · `Echoing → Dil, üslup ve amaç taklidi` · `Geçiş: SPASM çözümü`
- **Doğal Anlatım:**
  > “Uzun sohbetlerde karşımıza üç temel bozulma çıkıyor. Soldaki birinci sorun Persona Drift, yani karakter kayması. İlk turda üniversite sınavlarına hazırlanan 20 yaşındaki öğrenci, 15. turda ‘10 yıllık yöneticilik deneyimim’ diyerek başta verilen kimlik ve geçmişinden tamamen sapıyor. Ortada Role Confusion, yani rol karışıklığı var. Burada danışan kendi rolünü bırakıp danışman gibi davranmaya ve karşı tarafa destek vermeye başlıyor. Sağdaki üçüncü sorun ise Echoing, yani yankılama. Burada ajan kendi amacını bırakıp karşı tarafın dilini, cümle kalıplarını ve üslubunu aynen taklit ediyor. Araştırmacılar bu üç problemi çözmek için SPASM adını verdikleri sistemi geliştirmiş. Şimdi bu sistemin nasıl çalıştığına bakalım.”

---

## Slayt 4 — SPASM Mevcut Modelleri Yeniden Eğitmeden Üç Aşamada Yönetir *(~50 sn · 1. Konuşmacı)*
- **İpuçları:** `Yeni model değil, 3 aşamalı çerçeve` · `1. Schema → Validator (18 yaş + emeklilik ✕) → Crafter` · `2. Client ↔ Responder + ECP (fine-tuning yok)` · `3. Termination Detector (maks. 50 mesaj)` · `Geçiş: ECP detayı`
- **Doğal Anlatım:**
  > “Burada önemli olan nokta şu: SPASM yeni bir yapay zekâ modeli değil; mevcut dil modellerini ağırlıklarına hiç dokunmadan, yani yeniden eğitmeden üç aşamada yöneten modüler bir simülasyon çerçevesi. Soldaki birinci aşama persona üretimi. Persona Schema yaş, meslek, duygu ve davranış tarzı gibi özellikleri seçiyor. Ardından Persona Validator devreye giriyor ve ‘18 yaşında öğrenci ama emeklilik planı yapıyor’ gibi mantıksız kombinasyonları eliyor. Doğrulanan profili de Persona Crafter doğal dilde tutarlı bir karakter kartına çeviriyor. Ortadaki ikinci aşamada Client ve Responder karşılıklı konuşurken makalenin asıl teknik katkısı olan ECP devreye giriyor. Sağdaki üçüncü aşamada ise Termination Detector son turlara bakarak teşekkür veya vedalaşma gibi doğal kapanış sinyallerinde sohbeti bitiriyor; üst sınır olarak da ajan başına 25 tur, yani 50 mesaj belirlenmiş. Şimdi bu sistemin en kritik parçası olan ECP'nin arka planda nasıl çalıştığına bakalım.”

---

## Slayt 5 — Aynı Geçmiş, İki Farklı Bakış Açısı *(~55 sn · 1. Konuşmacı)*
- **İpuçları:** `Sol: CONCAT (aynı ham metin → rol karışır)` · `Sağ: Ortak hafıza Ht → ΨC / ΨR` · `Client: SELF/PARTNER · Responder: tersi` · `Model aynı, mesajlar aynı, bakış açısı farklı` · `Devir: 2. Konuşmacı`
- **Doğal Anlatım:**
  > “Bir önceki sayfada bahsettiğimiz ECP'yi, klasik CONCAT yöntemiyle karşılaştırarak daha net görebiliriz. Sol taraftaki klasik CONCAT yönteminde öğrencinin ve danışmanın mesajları ham bir metin gibi üst üste eklenip iki ajana da aynı şekilde veriliyor. Sohbet uzadıkça kimin ne söylediği belirsizleşiyor ve rol taklidi artıyor. Sağ taraftaki ECP, yani Egocentric Context Projection yönteminde ise tüm mesajlar önce tarafsız bir ortak hafızada tutuluyor. Sıra Client'a geldiğinde kendi mesajı SELF, danışmanın mesajı PARTNER olarak etiketleniyor. Sıra Responder'a geçtiğinde ise etiketler tam tersine dönüyor; bu kez danışmanın kendi sözü SELF, öğrencinin sözü PARTNER oluyor. Yani model aynı, mesajların içeriği aynı, değişen tek şey her ajanın geçmişe kendi bakış açısından bakması. Buradan sonra veri setini, deney sonuçlarını ve kendi değerlendirmelerimizi arkadaşım anlatacak.”

---

## Slayt 6 — 3×3 Model Eşleşmesiyle 45.000 Çok Turlu Diyalog Üretildi *(~40 sn · 2. Konuşmacı)*
- **İpuçları:** `GPT-4o-mini · DeepSeek-V3.2 · Qwen-Plus → 9 eşleşme` · `4.500 persona · 45.000 diyalog` · `Ayrım: 45.000 otomatik · Drift 50 persona otomatik (insan yok) · Echoing 2 insan (200 çift etiket)` · `Geçiş: Ölçütler`
- **Doğal Anlatım:**
  > “Teşekkürler. Şimdi bu yöntemin nasıl test edildiğine bakalım. Yazarlar GPT-4o-mini, DeepSeek-V3.2 ve Qwen-Plus modellerini birbiriyle eşleştirerek 3'e 3'ten 9 farklı model ikilisi kurmuş. Her ikili için 500 persona ve her persona için 10 sohbetle toplam 4.500 bağımsız karakter ve 45.000 çok turlu diyalog üretilmiş. Sağ tarafta dikkat etmemiz gereken önemli bir ayrım var: 45.000 sohbetin tamamı insanlar tarafından okunmamış. Kümeleme ve persona geri getirme analizleri tüm veri setinde otomatik yapılmış. Kontrollü drift testi 50 persona üzerinde yine tamamen otomatik yürütülmüş, yani orada insan değerlendirici yok. Echoing içinse iki eğitimli insan değerlendirici çalışmış ve aralarındaki uyumu ölçmek için 200 sohbeti çift etiketlemişler. Peki bu deneylerde başarıyı hangi ölçütlerle değerlendirmişler? Şimdi ona bakalım.”

---

## Slayt 7 — Başarı Üç Eksende Ölçüldü: Ayrışma, Kayma ve Rol Taklidi *(~35 sn · 2. Konuşmacı)*
- **İpuçları:** `1. Persona Yapısı: Silhouette ↑ · DBI ↓ · Acc@K ↑` · `2. Persona Drift: Tur 0 vs t otomatik probe` · `3. Echoing: Sohbet bazında % (Qwen-max + 2 insan)` · `Geçiş: Echoing sonuçları`
- **Doğal Anlatım:**
  > “Sistem üç farklı eksende ölçülmüş. Soldaki birinci eksen Persona Yapısı: burada Silhouette, DBI ve Accuracy@K metrikleriyle aynı karaktere ait sohbetlerin birbirine yakın toplanıp diğer karakterlerden ne kadar temiz ayrıldığına bakılıyor. Ortadaki ikinci eksen Persona Drift: sohbetin başında ve ilerleyen turlarda sorulan kontrol sorularına verilen cevapların ne kadar saptığı otomatik olarak ölçülüyor. Sağdaki üçüncü eksen ise Echoing Oranı, yani en az bir rol taklidi içeren sohbetlerin yüzdesi. Burada önce Qwen-max otomatik bir tarama yapıyor, ardından iki insan hakemin çıktısını görmeden sonucu doğruluyor. Şimdi en çarpıcı sonuç olan echoing bulgularına bakalım.”

---

## Slayt 8 — ECP, 9 Eşleşmenin Tamamında Echoing’i Sıfırladı *(~35 sn · 2. Konuşmacı)*
- **İpuçları:** `GPT/GPT: %82 → %0` · `CONCAT: %9–%82 · ECP: 9/9 eşleşmede %0` · `Qwen-max %3–%24 yanlış alarm` · `Geçiş: Drift sonuçları`
- **Doğal Anlatım:**
  > “Echoing tarafında sonuç oldukça net. Sol tarafta gördüğünüz gibi GPT-4o-mini ikilisinde yüzde 82'ye kadar çıkan rol taklidi, ECP kullanıldığında yüzde 0'a inmiş. Sağdaki grafikte ise 9 farklı Client–Responder model eşleşmesini görüyoruz; örneğin en üstteki GPT/GPT satırı iki tarafın da GPT-4o-mini olduğu sohbetler, altındaki GPT/DS ise Client'ın GPT, Responder'ın DeepSeek olduğu sohbetler. Kırmızı çubuklar eski CONCAT yönteminde rol taklidi yaşanan sohbetlerin yüzdesini gösteriyor ve yüzde 9'dan yüzde 82'ye kadar çıkıyor. Sıfır çizgisindeki yeşil noktalar ise ECP: incelenen dokuz eşleşmenin tamamında insan doğrulamalı rol taklidi yüzde 0'a düşmüş. Burada ilginç bir detay da şu: otomatik hakem olan Qwen-max, ECP altında yüzde 3 ile yüzde 24 arasında alarm vermiş ama insan değerlendiriciler bunların yanlış alarm olduğunu göstermiş. Peki karakter kayması, yani Persona Drift tarafında sonuçlar nasıl? Şimdi ona bakalım.”

---

## Slayt 9 — ECP Karakter Kaymasını Azaltıyor; Ancak Etki Modele Göre Değişiyor *(~40 sn · 2. Konuşmacı)*
- **İpuçları:** `Cohen's d = standart etki büyüklüğü (% değil!)` · `En güçlü: GPT Duygu −0.75` · `Sınır: DeepSeek Motivasyon p = 0.460 (anlamlı fark yok)` · `Responder baskınlığı` · `Geçiş: Türkçe hipotezimiz`
- **Doğal Anlatım:**
  > “Karakter kaymasında ise sonuç her modelde aynı derecede güçlü değil. Grafikte gördüğümüz Cohen's d standartlaştırılmış bir etki büyüklüğü; yani eksi 0.75 ‘yüzde 75 iyileşme’ demek değil, GPT-4o-mini'nin duygu boyutunda güçlü bir kayma azalması olduğunu gösteriyor. Tüm değerler negatif, yani genel olarak kayma azalmış. Ancak sol ortada önemli bir sınır var: DeepSeek'in motivasyon boyutunda p değeri 0.460 çıkmış, yani burada istatistiksel olarak anlamlı bir fark bulunmamış. Sol alttaki ek bulguya göre de sohbetin yapısını asıl belirleyen taraf Responder modeli; örneğin GPT Responder iken küme ayrışması çok yüksekken, DeepSeek Responder olduğunda belirgin şekilde düşüyor. Bu İngilizce sonuçlardan sonra aklımıza şu soru geldi: Peki bu yöntem Türkçede aynı şekilde işe yarar mı?”

---

## Slayt 10 — Türkçede İşe Yarar mı? Özne Düşürme ve Ekler Yeni Hipotezler Doğuruyor *(~40 sn · 2. Konuşmacı)*
- **İpuçları:** `Türkçede doğrudan SPASM/ECP testi yok (Syn-TurnTurk, TurkBench farklı)` · `İngilizce: I/you (özne), me (nesne)` · `Türkçe: -um/-sin (fiil ekleri), Bana (dolaylı tümleç)` · `3 hipotez: eklemeli yapı · pro-drop · sen/siz` · `Geçiş: Güçlü yönler & sınırlılıklar`
- **Doğal Anlatım:**
  > “Literatür taramamızda Türkçe üzerinde doğrudan bir SPASM veya ECP uygulamasına rastlamadık; Syn-TurnTurk ve TurkBench gibi Türkçe çalışmalar farklı görevlere odaklanıyor. Ortadaki renkli örneğe baktığımızda İngilizce ile Türkçe arasındaki yapısal farkı net görebiliyoruz. İngilizcede kırmızı ‘I’ ve yeşil ‘you’ açık özne zamiri, ‘me’ ise nesne zamiri olarak cümlede açıkça duruyor. Türkçede ise ‘Ben’ ve ‘Sen’ özneleri düşüyor; kişi bilgisi kırmızı ‘-um’ ve yeşil ‘-sin’ fiil eklerine taşınıyor, ‘Bana’ ise dolaylı tümleç olarak yer alıyor. İşte bu sondan eklemeli yapı, özne düşürme özelliği ve sen-siz nezaket ayrımı nedeniyle yalnızca SELF/PARTNER etiketlemesinin Türkçede aynı etkiyi verip vermeyeceği deneysel olarak test edilmesi gereken bir hipotez. Şimdi makalenin genel güçlü yönlerine ve kendi eleştirilerimize bakalım.”

---

## Slayt 11 — Güçlü Yönler ve Sınırlılıklar *(~35 sn · 2. Konuşmacı)*
- **İpuçları:** `Güçlü: fine-tuning yok · 45K veri & kod açık · insan doğrulaması` · `Sınır (Makale): 3 İngilizce API model, sabit 2 ajan` · `Eleştirimiz: doğal duygu değişimi ≠ drift · eğitim katkısı yok · hakem hatası` · `Geçiş: Geliştirme önerilerimiz`
- **Doğal Anlatım:**
  > “Sol tarafta makalenin öne çıkan güçlü yönlerini görüyoruz: modeli yeniden eğitmeden yalnızca bakış açısını düzenleyerek bu sonucu alması, 45.000 sohbetle birlikte kodu açık paylaşması ve echoing'de insan doğrulaması yapması oldukça değerli. Sağ tarafta ise sınırlılıklar var. Yazarların da belirttiği gibi deneyler sadece İngilizce ağırlıklı üç büyük API modeli ve sabit iki ajanla sınırlı. Buna ek olarak bizim üç mühendislik eleştirimiz var: birincisi, danışmanlık sohbetinde karakterin doğal olarak rahatlaması her zaman olumsuz bir persona drift sayılmayabilir. İkincisi, üretilen sentetik verinin başka bir modelin eğitim başarısına katkısı ölçülmemiş. Üçüncüsü de otomatik hakem yüzde 24'e varan yanlış alarm veriyor. Peki bu noktadan sonra biz olsaydık sistemi nasıl geliştirirdik?”

---

## Slayt 12 — Biz Olsaydık Nasıl Geliştirirdik? *(~35 sn · 2. Konuşmacı)*
- **İpuçları:** `Makalede yok, bizim önerilerimiz` · `01 TR-SPASM: Türkçe şema → 7B–8B açık modeller → CONCAT vs ECP` · `02 3+ ajan (teorik → deneysel)` · `03 Eğitim katkısı testi` · `Geçiş: Kapanış`
- **Doğal Anlatım:**
  > “Bu slayttakiler makalenin yaptığı deneyler değil, bizim önerdiğimiz üç yeni çalışma. Üstteki TR-SPASM akışında Türkçe persona şeması ve 7B–8B gibi küçük açık kaynak modellerle CONCAT ve ECP'yi karşılaştırır; başarıyı Türkçe otomatik drift, insan doğrulamalı echoing ve sen-siz tutarlılığı üzerinden ölçerdik. Altta solda, makalede yalnızca teorik olarak önerilen üç veya daha fazla ajan yapısını grup sohbeti senaryosunda deneysel olarak test etmeyi öneriyoruz. Sağda ise ECP ile üretilen sentetik verinin başka bir modeli ince ayar yaparken gerçekten performans artışı sağlayıp sağlamadığını CONCAT verisiyle kıyaslardık. Son olarak üç ana çıkarımla özetleyip bitirelim.”

---

## Slayt 13 — Sonuç, 3 Ana Çıkarım ve Kaynakça *(~20 sn · 2. Konuşmacı)*
- **İpuçları:** `1. Model aynı, bakış açısı farklı` · `2. 9 eşleşmede %0 echoing` · `3. Türkçe ve açık modeller açık araştırma alanı` · `Teşekkür & sorular`
- **Doğal Anlatım:**
  > “Özetle üç ana çıkarımla kapatabiliriz: Birincisi, SPASM modeli yeniden eğitmeden yalnızca konuşma geçmişinin bakış açısını düzenleyerek çalışıyor. İkincisi, incelenen dokuz eşleşmenin tamamında echoing'i sıfırlayıp karakter kaymasını çoğu boyutta azaltıyor. Üçüncüsü ise Türkçenin eklemeli ve özne düşüren yapısıyla küçük açık modellerde ECP'nin etkisi hâlâ test edilmeyi bekleyen verimli bir araştırma alanı. Dinlediğiniz için teşekkür ederiz, sorularınız varsa memnuniyetle cevaplarız.”

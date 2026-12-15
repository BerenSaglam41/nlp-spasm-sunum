# Doğal Konuşma Rehberi — SPASM (13 Slayt)

> **Kullanım Notu:** Kelime kelime ezberleme; cümleler kısa ve birbirinden bağımsız tutuldu. Bir cümleyi unutsan bile akış bozulmaz. Ekrandaki görsellere bakarak kendi doğal dilinle anlat.
> **Paylaşım:** 1. Konuşmacı: Slayt 1 – 5 · 2. Konuşmacı: Slayt 6 – 13

---

## Slayt 1 — Kapak *(1. Konuşmacı)*
- **İpuçları:** `SPASM makalesi` · `İki yapay zekâ karakterini koruyabiliyor mu?` · `1. Konuşmacı: Problem & Yöntem · 2. Konuşmacı: Sonuçlar & Değerlendirme`
- **Doğal Anlatım:**
  > “Merhaba hocam, merhaba arkadaşlar. Bugün arkadaşım ile birlikte SPASM isimli makaleyi anlatacağız. Bu çalışma, iki yapay zekânın karşılıklı konuşması ve bu konuşma sırasında kendilerine verilen karakterleri ne kadar koruyabildikleri üzerine. Ben öncelikle makalenin ele aldığı problemden ve önerilen yöntemin nasıl çalıştığından bahsedeceğim. Ardından arkadaşım deney sonuçlarını ve bizim bu çalışma hakkındaki değerlendirmelerimizi anlatacak.”

---

## Slayt 2 — İki Yapay Zekâyı Neden Konuşturuyoruz — ve Ne Ters Gidiyor? *(1. Konuşmacı)*
- **İpuçları:** `Müşteri desteği / eğitim / danışmanlık` · `Gerçek veri pahalı & gizlilik zor → Sentetik veri` · `Client (öğrenci) · Responder (danışman) · Persona · Çok turlu` · `Sohbet uzayınca rollerden sapma`
- **Doğal Anlatım:**
  > “Öncelikle bu çalışmada neden iki yapay zekânın karşılıklı konuşturulduğunu anlayalım. Müşteri desteği, eğitim veya danışmanlık gibi alanlarda yapay zekâ modellerini geliştirmek için çok sayıda konuşma verisine ihtiyaç duyuluyor. Ancak bu verileri gerçek insanlardan toplamak hem maliyetli hem de gizlilik açısından zor. Bu yüzden araştırmacılar yapay zekâları karşılıklı konuşturarak sentetik, yani yapay konuşma verisi üretiyorlar. Ekrandaki örneğe bakalım. Soldaki yapay zekâya sınav stresi yaşayan bir öğrenci karakteri, sağdakine ise bir danışman rolü verilmiş. Makale öğrenci tarafını Client, yanıt veren tarafı ise Responder olarak adlandırıyor. Yapay zekâya verdiğimiz karakter özelliklerine de persona diyoruz. Bu iki ajan karşılıklı olarak konuşmaya devam ettiğinde çok turlu bir diyalog oluşuyor. Ancak burada bir problem var. Konuşma uzadıkça sohbet düzgün ilerliyor gibi görünse bile ajanlar kendilerine verilen karakterlerden ve rollerden sapabiliyorlar. Bu da ürettiğimiz verinin güvenilirliğini azaltıyor.”

---

## Slayt 3 — Sohbet Uzadığında Ne Bozuluyor? *(1. Konuşmacı)*
- **İpuçları:** `Persona Drift (20 yaş öğrenci → 10 yıllık yönetici)` · `Role Confusion (öğrenci danışman gibi davranır)` · `Echoing (üslup ve tavır taklidi)` · `SPASM sistemi`
- **Doğal Anlatım:**
  > “Sohbet uzadığında üç temel problem ortaya çıkıyor. Soldaki ilk problem Persona Drift, yani karakter kayması. Örnekte başlangıçta 20 yaşında bir öğrenci olarak tanımlanan ajan, konuşmanın ilerleyen kısmında 10 yıllık yöneticilik deneyiminden bahsediyor. Yani kendisine verilen karakterden uzaklaşıyor. Ortadaki problem Role Confusion, yani rol karışıklığı. Burada öğrenci kendi rolünü bırakıp danışman gibi davranmaya başlıyor. Son olarak sağda Echoing var. Burada ise ajan, karşı tarafın konuşma biçimini ve tavrını taklit etmeye başlıyor. Araştırmacılar bu problemleri azaltmak için SPASM adını verdikleri sistemi geliştirmişler.”

---

## Slayt 4 — SPASM Mevcut Modelleri Yeniden Eğitmeden Üç Aşamada Yönetir *(1. Konuşmacı)*
- **İpuçları:** `Yeni model değil · Yeniden eğitim yok · 3 aşama` · `Schema → Validator (18 yaş + emeklilik ✕) → Crafter` · `Diyalog + ECP` · `Termination Detector (maks. 50 mesaj)`
- **Doğal Anlatım:**
  > “Öncelikle SPASM'in yeni bir yapay zekâ modeli olmadığını belirtelim. Bu sistem mevcut modelleri yeniden eğitmeden üç aşamada yöneten bir yapı. İlk aşama karakter üretimi. Schema kısmında yaş, meslek ve duygu durumu gibi karakter özellikleri belirleniyor. Validator, bu özelliklerin birbiriyle uyumlu olup olmadığını kontrol ediyor; örneğin 18 yaşında bir öğrenci için emeklilik planı gibi mantıksız profilleri eliyor. Crafter ise bunları modelin kullanabileceği bir karakter tanımına dönüştürüyor. İkinci aşamada oluşturulan karakter üzerinden iki yapay zekâ karşılıklı konuşturuluyor ve burada ECP dediğimiz yöntem kullanılıyor. Son aşamada ise Termination Detector bulunuyor. Bunun görevi konuşmanın teşekkür veya vedalaşmayla ne zaman doğal olarak sona erdiğini tespit etmek; üst sınır olarak da 50 mesaj belirlenmiş.”

---

## Slayt 5 — Aynı Geçmiş, İki Farklı Bakış Açısı *(1. Konuşmacı)*
- **İpuçları:** `Sol: CONCAT (ajandan bağımsız aynı geçmiş)` · `Sağ: Ortak hafıza Ht → SELF / PARTNER` · `Model aynı, mesajlar aynı, bakış açısı farklı` · `Devir: 2. Konuşmacı`
- **Doğal Anlatım:**
  > “ECP, makalenin önerdiği temel bağlam yöntemi. Nasıl çalıştığını anlamak için önce soldaki klasik yönteme bakalım. Burada öğrenci sınavlar yüzünden bunaldığını söylüyor, danışman da ona seni en çok ne zorluyor diye soruyor. CONCAT yönteminde bu konuşma geçmişi iki ajana da aynı biçimde, yani aktif ajana özel bir bakış açısı olmadan veriliyor. Konuşma uzadıkça modeller kendi rolleriyle karşı tarafın rolünü karıştırabiliyor. ECP'de ise sistem bütün mesajları ortak bir hafızada tutuyor. Sıra öğrenciye geldiğinde kendi mesajı SELF, yani kendi sözü; danışmanın mesajı ise PARTNER, yani karşı tarafın sözü olarak etiketleniyor. Sıra danışmana geçtiğinde bu etiketler yer değiştiriyor. Yani yapay zekâ modelini değiştirmiyoruz. Mesajların içeriğini de değiştirmiyoruz. Sadece konuşma geçmişini her ajana kendi bakış açısından gösteriyoruz. Bu yöntemin nasıl test edildiğini ve sonuçlarını arkadaşım anlatacak.”

---

## Slayt 6 — 3×3 Model Eşleşmesiyle 45.000 Çok Turlu Diyalog Üretildi *(2. Konuşmacı)*
- **İpuçları:** `GPT-4o-mini · DeepSeek-V3.2 · Qwen-Plus → 9 eşleşme` · `4.500 persona · 45.000 diyalog` · `45.000 otomatik · Drift 50 persona otomatik · Echoing 2 insan (200 çift etiket)`
- **Doğal Anlatım:**
  > “Teşekkürler. Yazarlar sistemi test etmek için GPT-4o-mini, DeepSeek-V3.2 ve Qwen-Plus modellerini karşılıklı eşleştirerek 9 farklı ikili oluşturmuşlar. Her eşleşme için 500 karakter ve karakter başına 10 sohbetle toplam 4.500 persona ve 45.000 diyalog üretilmiş. Sağ tarafta değerlendirme kapsamı üçe ayrılıyor. Kümeleme analizleri 45.000 sohbetin tamamında otomatik yapılmış. Karakter kayması testi 50 karakter üzerinde yine tamamen otomatik yürütülmüş, yani orada insan değerlendirici yok. Rol taklidi içinse iki eğitimli insan çalışmış ve aralarındaki uyumu ölçmek için 200 sohbeti çift etiketlemişler.”

---

## Slayt 7 — Başarı Üç Eksende Ölçüldü: Ayrışma, Kayma ve Rol Taklidi *(2. Konuşmacı)*
- **İpuçları:** `1. Persona Yapısı (aynı karakter yakın, farklılar ayrı mı?)` · `2. Persona Drift (Tur 0 vs t kontrol soruları)` · `3. Echoing (rol taklidi içeren sohbet %, Qwen-max + 2 insan)`
- **Doğal Anlatım:**
  > “Yazarlar yöntemin başarısını üç farklı açıdan incelemişler. İlk olarak Persona Yapısı ölçülüyor. Burada aynı karaktere ait sohbetlerin birbirine yakın toplanıp farklı karakterlerden ne kadar net ayrıldığına bakılıyor; ekrandaki Silhouette, DBI ve Accuracy@K metrikleri bunu sayısallaştırıyor. İkinci olarak Persona Drift, yani zamanla kayma ölçülüyor. Sohbetin başında ve ilerleyen turlarda sorulan kontrol sorularındaki sapma otomatik olarak hesaplanıyor. Üçüncü olarak da Echoing oranı var. Bu oran, en az bir rol taklidi içeren sohbetlerin yüzdesini gösteriyor. Önce Qwen-max otomatik tarama yapıyor, ardından iki insan sonucu doğruluyor.”

---

## Slayt 8 — ECP, 9 Eşleşmenin Tamamında Echoing’i Sıfırladı *(2. Konuşmacı)*
- **İpuçları:** `GPT/GPT: %82 → %0` · `Sağ grafik: Client / Responder eşleşmeleri` · `CONCAT %9–%82 · ECP bu 9 eşleşmede %0` · `Qwen-max %3–%24 yanlış alarm`
- **Doğal Anlatım:**
  > “İlk olarak rol taklidi sonuçlarına bakalım. Sol tarafta GPT-4o-mini ikilisinde yüzde 82'ye çıkan rol taklidinin ECP ile yüzde 0'a düştüğünü görüyoruz. Sağdaki grafikte ise 9 farklı Client–Responder eşleşmesi yer alıyor. Örneğin en üstteki GPT/GPT satırı iki tarafın da GPT-4o-mini olduğu sohbetler; altındaki GPT/DS ise Client'ın GPT, Responder'ın DeepSeek olduğu sohbetler. Kırmızı çubuklar eski CONCAT yöntemindeki rol taklidi oranını gösteriyor ve yüzde 9 ile yüzde 82 arasında değişiyor. Sıfır çizgisindeki yeşil noktalar ise ECP sonuçları. İncelenen bu 9 eşleşmenin tamamında insan doğrulamalı rol taklidi yüzde 0 olarak ölçülmüş. Otomatik hakem olan Qwen-max yüzde 24'e kadar alarm vermiş ancak insanlar bunların yanlış alarm olduğunu doğrulamış.”

---

## Slayt 9 — ECP Karakter Kaymasını Azaltıyor; Ancak Etki Modele Göre Değişiyor *(2. Konuşmacı)*
- **İpuçları:** `Cohen's d = standart etki büyüklüğü (% değil)` · `Negatif = azalma yönü, hepsi anlamlı değil` · `GPT Duygu −0.75 · DeepSeek Motivasyon p = 0.460` · `Responder baskınlığı`
- **Doğal Anlatım:**
  > “Karakter kaymasında ise sonuç her modelde aynı değil. Grafikteki Cohen's d bir yüzde değil, standartlaştırılmış etki büyüklüğü. Değerlerin negatif olması gözlenen kaymanın azaldığı yönü gösteriyor; ancak bu her azalmanın istatistiksel olarak anlamlı olduğu anlamına gelmiyor. En güçlü iyileşme GPT-4o-mini'nin duygu boyutunda, eksi 0.75 ile elde edilmiş. Buna karşılık DeepSeek'in motivasyon boyutunda p değeri 0.460; yani burada istatistiksel olarak anlamlı bir fark bulunmamış. Sol alttaki ek bulguya göre de sohbetin yapısını asıl belirleyen taraf Responder modeli.”

---

## Slayt 10 — Türkçede İşe Yarar mı? Özne Düşürme ve Ekler Yeni Hipotezler Doğuruyor *(2. Konuşmacı)*
- **İpuçları:** `Türkçede doğrudan SPASM/ECP testi yok` · `İngilizce: I/you (özne), me (nesne)` · `Türkçe: -um/-sin (fiil ekleri), Bana (dolaylı tümleç)` · `Henüz test edilmemiş hipotez`
- **Doğal Anlatım:**
  > “Bu yöntemin Türkçede de işe yarayıp yaramayacağını değerlendirdik. Literatür taramamızda Türkçe üzerinde doğrudan bir SPASM veya ECP testine rastlamadık; Syn-TurnTurk ve TurkBench farklı görevlere odaklanıyor. Ortadaki örneğe baktığımızda İngilizcede I ve you açık özne zamiri, me ise nesne zamiri olarak cümlede yer alıyor. Türkçede ise özneler düşüyor ve kişi bilgisi kırmızı -um ile yeşil -sin fiil eklerine taşınıyor; Bana ise dolaylı tümleç oluyor. Türkçenin bu eklemeli yapısının, özne düşürme özelliğinin ve sen-siz ayrımının ECP'yi nasıl etkileyeceği henüz deneysel olarak test edilmemiş bir hipotez.”

---

## Slayt 11 — Güçlü Yönler ve Sınırlılıklar *(2. Konuşmacı)*
- **İpuçları:** `Güçlü: yeniden eğitim yok · açık veri/kod · insan doğrulaması` · `Sınır: 3 İngilizce model, 2 ajan` · `Dikkat ettiğimiz 3 nokta: doğal rahatlama ≠ drift · eğitim katkısı yok · hakem hatası`
- **Doğal Anlatım:**
  > “Makalenin güçlü yönleri sol tarafta özetleniyor. Modelleri yeniden eğitmeden iyi sonuç alması, 45.000 sohbetlik veriyi ve kodu açık paylaşması ve rol taklidinde insan doğrulaması yapması önemli artılar. Sağ tarafta ise sınırlılıklar var. Deneyler yalnızca İngilizce ağırlıklı üç büyük model ve sabit iki ajanla sınırlı kalmış. Bizim de burada dikkat ettiğimiz üç nokta var. Birincisi, danışmanlık sohbetinde karakterin doğal olarak rahatlaması her zaman olumsuz bir karakter kayması sayılmayabilir. İkincisi, üretilen verinin başka bir modeli eğitirken ne kadar katkı sağladığı test edilmemiş. Üçüncüsü de otomatik hakemin yüksek yanlış alarm oranı.”

---

## Slayt 12 — Biz Olsaydık Nasıl Geliştirirdik? *(2. Konuşmacı)*
- **İpuçları:** `Makalede yok, bizim önerilerimiz` · `01 TR-SPASM (Türkçe şema → 7B–8B → CONCAT vs ECP)` · `02 3+ ajan (teorik → deneysel)` · `03 Eğitim katkısı testi`
- **Doğal Anlatım:**
  > “Bu slayttakiler makalenin yaptığı deneyler değil, bizim önerdiğimiz üç yeni çalışma. İlk önerimiz TR-SPASM: Türkçe persona şeması ve 7B–8B gibi küçük açık kaynak modellerle CONCAT ve ECP'yi karşılaştırıp Türkçe drift, insan doğrulamalı echoing ve sen-siz tutarlılığını ölçmek. İkinci önerimiz, makalede yalnızca teorik olarak geçen üç veya daha fazla ajan yapısını grup sohbetlerinde deneysel olarak test etmek. Üçüncü olarak da ECP verisinin başka bir modelin eğitim başarısına gerçek katkısını CONCAT verisiyle kıyaslamak.”

---

## Slayt 13 — Sonuç, 3 Ana Çıkarım ve Kaynakça *(2. Konuşmacı)*
- **İpuçları:** `SPASM = 3 aşamalı mimari (persona doğrulama + ECP + sonlandırma)` · `1. Yeniden eğitim yok · 2. İncelenen 9 eşleşmede %0 echoing · 3. Türkçe ve açık modeller` · `Teşekkür`
- **Doğal Anlatım:**
  > “Özetle SPASM; persona doğrulama, ECP bakış açısı düzenlemesi ve sonlandırma tespitiyle oluşan üç aşamalı bir sistem. Modelleri yeniden eğitmeden çalışıyor ve incelenen dokuz eşleşmede rol taklidini sıfırlayıp karakter kaymasını çoğu boyutta azaltıyor. Türkçenin dil yapısı ve küçük açık kaynak modellerde nasıl sonuç vereceği ise henüz araştırılması gereken bir konu. Dinlediğiniz için teşekkür ederiz, sorularınız varsa alabiliriz.”

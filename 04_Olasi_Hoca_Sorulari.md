# SPASM — Olası Hoca Soruları ve Net Cevaplar

Bu dosya, sunum sonunda hocanın sorabileceği teknik ve akademik sorulara kısa, doğru ve savunulabilir cevaplar vermen için hazırlandı.

---

## 1. Mimari ve ECP
1. **SPASM yeni bir yapay zekâ modeli mi, yoksa bir framework mü?**
   - Yeni bir model değildir; mevcut büyük dil modellerini ağırlıklarına dokunmadan (yeniden eğitmeden) yöneten üç aşamalı, modüler bir simülasyon çerçevesidir.
2. **Neden fine-tuning (ince ayar) yapılmamış?**
   - Her yeni model veya rol için yeniden eğitim hem maliyetlidir hem de `GPT-4o-mini` gibi kapalı API modellerde doğrudan yapılamaz. ECP, modelden bağımsız ve hafif bir bağlam yönetimi çözümü sunar.
3. **ECP'nin klasik CONCAT yönteminden teknik farkı nedir?**
   - CONCAT konuşma geçmişini ham metin olarak üst üste ekler ve iki ajana da aynı şekilde verir. ECP ise geçmişi önce tarafsız bir merkezi hafızada (`Ht = {(sk, ck)}`) tutar; üretimden hemen önce `Ψi` ile aktif ajanın kendi mesajlarını `SELF`, karşı tarafı `PARTNER` diye yeniden etiketler. Mesaj içeriği ve zaman sırası değişmez.
4. **Persona Validator olmasaydı ne olurdu?**
   - 4 kategoriden rastgele özellik seçildiği için *"18 yaşında öğrenci + emeklilik maaşı planlaması"* gibi çelişkili profiller üretilir ve sentetik verinin gerçekçiliği bozulurdu.

---

## 2. Veri Seti ve Deney Protokolü
5. **45.000 sohbetin tamamını insanlar mı okudu?**
   - Hayır. 45.000 sohbet üretilen ana veri setidir ve kümeleme/geri getirme analizleri bunun tamamı üzerinde otomatik yapılmıştır. Drift deneyi 50 persona × 3 sohbetle tamamen otomatik yürütülmüştür (insan değerlendirici yoktur). Echoing insan doğrulaması ise 2 eğitimli değerlendiriciyle ECP deney setinin tamamında ve CONCAT'ta her veri setinden rastgele 50'şer sohbette yapılmış; değerlendirici uyumu için 200 sohbet çift etiketlenmiştir.
6. **Temperature ve embedding parametreleri nasıldı?**
   - Diyalog ve persona üretiminde çeşitlilik için `temperature = 0.7`; Validator ve Termination Detector'da tutarlı karar için `0.3`; kontrollü CONCAT–ECP ablation deneyinde şans etkisini kaldırmak için `0` seçilmiştir. Embedding için OpenAI `text-embedding-3-large` kullanılıp PCA ile 50 bileşene indirgenmiştir.

---

## 3. Metrikler ve Sonuçlar
7. **Silhouette, DBI ve Accuracy@K neyi ölçüyor?**
   - Aynı personaya ait sohbetlerin embedding uzayında birbirine ne kadar yakın, farklı personalardan ne kadar ayrı durduğunu ölçerler. Silhouette yüksek (1'e yakın), DBI düşük, Accuracy@K yüksek olduğunda persona yapısı daha iyi korunmuş demektir.
8. **DeepSeek'te Motivation boyutunda $p = 0.460$ çıkması ne anlama geliyor?**
   - Bu boyutta ECP ile CONCAT arasında **istatistiksel olarak anlamlı bir fark bulunamadığını** gösterir. Yani ECP genel olarak etkili olsa da iyileşmenin büyüklüğü modele ve ölçülen boyuta göre değişebiliyor.
9. **Otomatik LLM hakemi (`Qwen-max`) neden ECP'de %24'e kadar pozitif sonuç vermiş?**
   - LLM hakemi bazı normal empatik veya destekleyici cümleleri yanlışlıkla rol taklidi olarak işaretlemiş; insan değerlendiriciler bunların yanlış alarm olduğunu doğrulamıştır. Bu durum, tamamen otomatik değerlendirmenin henüz tam güvenilir olmadığını gösterir.
10. **Responder baskınlığı bulgusu ne demek?**
    - Aynı Client modeli farklı Responder modelleriyle eşleştiğinde kümeleme kalitesi asıl olarak Responder'a göre değişiyor (ör. GPT-4o-mini Responder iken Silhouette 0.60–0.68 iken, DeepSeek Responder olduğunda GPT/DS çiftinde Silhouette 0.10'a ve Top-1 %50'ye düşüyor).

---

## 4. Eleştirilerimiz, Türkçe ve Önerilerimiz
11. **Doğal duygusal değişim ile persona drift neden karışabilir?**
    - Psikolojik danışmanlık gibi bir senaryoda başta kaygılı olan bir karakterin sohbet ilerledikçe rahatlaması sağlıklı bir etkileşim sonucudur; ancak salt embedding mesafesine dayalı drift ölçümü bunu olumsuz bir kimlik kayması gibi değerlendirebilir.
12. **Türkçede sadece `SELF/PARTNER` yerine `BEN/KARŞI TARAF` yazmak yeterli olur mu?**
    - Deney yapmadan kesin söyleyemeyiz. Türkçenin sondan eklemeli yapısı, özne düşürme (*pro-drop*) özelliği ve *sen/siz* nezaket ayrımı nedeniyle bunun Türkçe açık kaynak modellerle deneysel olarak test edilmesi gerekir.
13. **3 veya daha fazla ajan fikri makalede var mıydı?**
    - Evet, makale `SELF / PARTNER(j)` formülasyonunu **teorik olarak** öneriyor ama tüm deneylerini sabit 2 ajanla yapıyor. Bizim önerimiz bu yapıyı grup sohbeti senaryosunda deneysel olarak test etmektir.
14. **Üretilen sentetik verinin gerçekten işe yaradığını nasıl kanıtlardınız?**
    - Aynı başlangıç modelini bir kolda CONCAT verisiyle, diğer kolda ECP verisiyle ince ayar (fine-tuning) yapıp gerçek kullanıcı değerlendirmelerinde hangisinin daha tutarlı yanıt verdiğini kıyaslardık.

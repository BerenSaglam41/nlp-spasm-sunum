# Sunum ve Konuşma Skill Rehberi (Assertion–Evidence + Editorial Visual Explainer)

Bu belge, `scientific-slides`, `scientific-visualization`, `frontend-slides`, `creator-skills` (`plain-script`, `teleprompter-polish`, `arch-diagram`, `cream-deck`) ve **Assertion–Evidence** ilkelerinin Windows üzerindeki mevcut **HTML/CSS/SVG → Chrome Headless PDF + python-pptx** üretim hattımıza uyarlanmış tekrar kullanılabilir kurallarını özetler.

---

## 1. Görsel Tasarım ve Assertion–Evidence Kuralları
- **Assertion–Evidence Yapısı:** Her içerik slaydının başlığı konu etiketi değil, o slaydın ana çıkarımını veren **tam bir yargı cümlesi** olmalıdır (en fazla 2 satır).
- **Görsel Kanıt:** Slaydın gövdesi metin sütunları değil; diyagram, somut diyalog balonu, öğretici mini şema veya doğrulanmış veri grafiği taşımalıdır.
- **Editorial Palet ve Tipografi:** Sıcak krem zemin (`#F6F4EF`), koyu mürekkep kapak/kapanış (`#141413`), en fazla iki anlamlı vurgu rengi (ör. `Terracotta #C84B31` ve `Botanik Teal #1D6F63`), serif başlık (`Georgia`) + okunaklı sans gövde (`Segoe UI`) + teknik ifadelerde monospace (`Consolas`).
- **Tutarlı Görsel Motif:** Aynı kavram veya ajanlar (ör. Client LLM ve Responder LLM) sunum boyunca aynı minimalist SVG ikonlarıyla temsil edilir.
- **Projektör Okunabilirliği:** Küçük fontlardan, ağır kutu/gölge kalabalığından ve kalabalık grid çizgilerinden kaçınılır; her çıktı sayfa sayfa render edilerek görsel kalite kontrolünden geçirilir.

## 2. Akademik Doğruluk Kuralları
- **Örneklem ve Yöntem Ayrımı:** Veri üretim ölçeği, otomatik deneyler ve insan doğrulaması alt örneklemleri asla birbirine karıştırılmaz (ör. çift etiketleme örneklemi açıkça ayrılır).
- **Hipotez ve Kanıt Ayrımı:** Test edilmemiş dil/uyarlama görüşleri kesin hüküm olarak değil, deneysel olarak sınanması gereken **hipotez** olarak sunulur.
- **Makale vs. Kendi Önerimiz:** Makalenin gerçekleştirdiği deneyler ile kendi önerdiğimiz gelecek deneyler görsel ve sözel olarak net biçimde ayrılır; makalede teorik olarak geçen fikirlerin deneysel testi ayrıca belirtilir.
- **Ölçülü Literatür Dili:** *"Yoktur"* gibi kesin yokluk iddiaları yerine *"literatür taramamızda rastlanmamıştır"* gibi doğrulanabilir ifadeler kullanılır.

## 3. Konuşma Metni Kuralları (`plain-script` + `teleprompter-polish`)
- **Önce terim, hemen ardından sade açıklama:** Teknik terimi ilk kullanımda söyleyip günlük dille bir cümlede açıkla; sonraki kullanımlarda doğal biçimde sürdür.
- **Ekrandaki görseli anlat:** Slayttaki yazıyı okumak yerine ekrandaki diyagramı, sohbet balonunu veya grafiği işaret ederek açıkla.
- **Kısa, konuşulabilir cümleler:** Uzun akademik rapor cümlelerini böl; yapay zekâya özgü tekrarlayan geçiş kalıplarından kaçın.
- **Zaman Bütçesi:** Her slayt için ana fikir, 3–4 maddelik hatırlatma kartı, doğal konuşma metni ve saniye bütçesi belirlenir (10 dakikalık sunumda ~850–900 kelime hedefi).

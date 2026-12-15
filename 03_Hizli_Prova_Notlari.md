# SPASM — Hızlı Prova Notları (Tek Sayfalık Özet · 13 Slayt)

**Final PDF:** `SPASM_Sunum_V3_Final.pdf` (13 Slayt) | **Toplam Hedef:** ~8 dk 15 sn (1. Konuşmacı: 1–5 ≈ 4 dk | 2. Konuşmacı: 6–13 ≈ 4 dk 15 sn)

---

### 1. KONUŞMACI (Slayt 01 – 05 | ~4 dk)

- **01 · SPASM (Kapak)** *(~25 sn)*
  `Selamlama` · `ACL 2026 Findings` · `Halil İbrahim Köroğlu & Mustafa Beren Sağlam` · `Akış: Sorun → Çözüm → Sonuç → Türkçe & Öneriler`
- **02 · İki yapay zekâyı neden konuşturuyoruz — ve ne ters gidiyor?** *(~55 sn)*
  `Client (kaygılı öğrenci) ↔ Responder (danışman)` · `Ajan · Persona · Çok Turlu` · `Gerçek veri pahalı/gizlilik → Sentetik diyalog → Uzun sohbette rol çöker`
- **03 · Sohbet uzadığında ne bozuluyor?** *(~45 sn)*
  `1. Persona Drift (20 yaş öğrenci → 10 yıllık yönetici)` · `2. Role Confusion (danışan tavsiye veriyor)` · `3. Echoing (dil/üslup taklidi)`
- **04 · SPASM mevcut modelleri yeniden eğitmeden üç aşamada yönetir.** *(~50 sn)*
  `Yeni model değil, 3 aşama / 5 bileşen` · `1. Schema → Validator (18 yaş+emeklilik) → Crafter` · `2. Client↔Responder + ECP` · `3. Termination Detector (maks. 50 mesaj)`
- **05 · Aynı geçmiş, iki farklı bakış açısı.** *(~55 sn)*
  `Sol: CONCAT (ham metin)` · `Sağ: Ortak hafıza Ht → ΨC/ΨR` · `Client: SELF/PARTNER, Responder: tersi` · **Model aynı. Mesajlar aynı. Bakış açısı farklı.** → *(2. Konuşmacıya devir)*

---

### 2. KONUŞMACI (Slayt 06 – 13 | ~4 dk 15 sn)

- **06 · 3×3 model eşleşmesiyle 45.000 çok turlu diyalog üretildi.** *(~40 sn)*
  `3 model (GPT-4o-mini, DeepSeek-V3.2, Qwen-Plus) → 9 eşleşme · 4.500 persona · 45.000 sohbet` · `45.000 otomatik` · `Drift = 50 persona otomatik (insan yok)` · `Echoing = 2 insan (200 çift etiket)`
- **07 · Başarı üç eksende ölçüldü: ayrışma, kayma ve rol taklidi.** *(~35 sn)*
  `1. Persona Yapısı (Silhouette ↑, DBI ↓, Acc@K ↑)` · `2. Drift (Tur 0 vs t, otomatik)` · `3. Echoing (sohbet bazında %, Qwen-max + 2 insan)`
- **08 · ECP, 9 eşleşmenin tamamında echoing’i sıfırladı.** *(~35 sn)*
  `GPT/GPT: %82 → %0` · `CONCAT: %9–%82` · `ECP: 9 eşleşmede %0` · `Qwen-max %3–%24 yanlış alarm`
- **09 · ECP karakter kaymasını azaltıyor; ancak etki modele göre değişiyor.** *(~40 sn)*
  `Cohen's d = etki büyüklüğü (% değil!)` · `En güçlü: GPT Duygu −0.75` · `DeepSeek Motivasyon p = 0.460 (anlamlı fark yok)` · `Responder baskınlığı`
- **10 · Türkçede işe yarar mı? Özne düşürme ve ekler yeni hipotezler doğuruyor.** *(~40 sn)*
  `Doğrudan Türkçe SPASM/ECP'ye rastlanmadı` · `I/you (özne) + me (nesne) ↔ -um/-sin (fiil ekleri) + Bana (dolaylı tümleç)` · `3 hipotez: eklemeli yapı, pro-drop, sen/siz`
- **11 · Güçlü yönler ve sınırlılıklar** *(~35 sn)*
  `Güçlü: yeniden eğitim yok, açık kod/veri, insan doğrulaması` · `Sınır: 3 İngilizce model, sabit 2 ajan` · `Eleştiri: doğal duygu değişimi ≠ drift, eğitim katkısı testi yok, hakem hatası`
- **12 · Biz olsaydık nasıl geliştirirdik?** *(~35 sn)*
  `Yeni deneyler (makalede yok)` · `01 TR-SPASM (Türkçe şema → 7B–8B → CONCAT vs ECP)` · `02 3+ ajan (teorik → deneysel)` · `03 Eğitim katkısı testi`
- **13 · Sonuç, 3 Ana Çıkarım ve Kaynakça** *(~20 sn)*
  `1. Model aynı, bakış açısı farklı` · `2. 9 eşleşmede %0 echoing` · `3. Türkçe ve açık modeller` · `Teşekkür + soru-cevap`

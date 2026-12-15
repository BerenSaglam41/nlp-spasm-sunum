# SPASM — Makale ve Konu Anlatımı (Çalışma Rehberi)

Bu dosya, sunumda okunmak için değil; **SPASM** makalesini sıfırdan, teknik olarak doğru ve eksiksiz biçimde öğrenmen için hazırlandı.

- **Ana Makale:** Luo, H., & Laban, G. (2026). *SPASM: Stable Persona-driven Agent Simulation for Multi-turn Dialogue Generation.* Findings of ACL 2026 (`arXiv:2604.09212`)
- **Orijinal PDF:** `SPASM_2604.09212.pdf`
- **Açık Kaynak Kod:** `https://github.com/lhannnn/SPASM`
- **Final Sunum PDF'i:** `SPASM_Sunum_V3_Final.pdf` *(13 slayt)*

---

## 1. Temel Kavramlar (Sıfırdan Başlayanlar İçin)
- **Büyük Dil Modeli (LLM):** Metin üreten yapay zekâ modelleri (`GPT-4o-mini`, `DeepSeek-V3.2`, `Qwen-Plus` gibi).
- **Ajan (Agent):** Belirli bir rol ve sistem talimatıyla (*system prompt*) konuşmayı yürüten LLM örneği. SPASM'de iki sabit rol vardır:
  - **Client (Danışan):** Üretilen karakteri (personayı) canlandıran yapay zekâ.
  - **Responder (Yanıtlayıcı):** Client'a belirli bir rol çerçevesinde (dinleyici, danışman, uzman) cevap veren yapay zekâ.
- **Persona:** Ajana sohbet başlamadan önce verilen kimlik kartı (yaş, meslek, şehir, sorun/konu, duygu ve davranış tarzı).
- **Çok Turlu Diyalog (Multi-turn Dialogue):** Tek bir soru-cevap (*single-turn*) yerine, önceki mesajlara bağlı olarak onlarca tur devam eden sohbet (SPASM'de üst sınır ajan başına 25 tur = 50 mesaj).
- **Sentetik Diyalog:** Gerçek insanlar yerine iki LLM'i karşılıklı konuşturarak üretilen yapay sohbet verisi.

---

## 2. Problem Neden Önemli?
LLM'ler özel ders, müşteri desteği, sağlık ve psikolojik danışmanlık gibi uzun sohbetlerde kullanılıyor. Bu sistemleri eğitmek ve güvenlik/tutarlılık açısından test etmek için çok turlu sohbet verisi gerekiyor. Gerçek insan sohbetlerini büyük ölçekte toplamak **pahalı**, **gizlilik açısından kısıtlı** ve ince ayarlı rol kontrolü zor.

Bu yüzden iki LLM karşılıklı konuşturulup sentetik veri üretiliyor; ancak sohbet uzadıkça **3 kimlik sorunu** ortaya çıkıyor:
1. **Persona Drift (Karakter/Kimlik Kayması):** Ajan hâlâ kendi rolünde olabilir ama başta verilen kimlik, geçmiş, duygu veya hedefinden zamanla sapar.
2. **Role Confusion (Rol Karışıklığı):** Danışan ve yanıtlayıcı arasındaki rol sınırı kaybolur (ör. danışan, danışman gibi soru sormaya ve tavsiye vermeye başlar).
3. **Echoing (Yankılama / Taklit Etme):** Ajan kendi rolünü bırakıp karşı tarafın dilini, üslubunu, bakış açısını veya amacını taklit eder.

Sohbet yüzeysel olarak akıcı görünse bile ajan hedef kimlikten çıktığı için üretilen sentetik veri kirlenir.

---

## 3. SPASM Mimarisi (3 Aşama / 5 Bileşen)
**Kritik nokta:** SPASM yeni bir yapay zekâ modeli **değildir**. Mevcut LLM'lerin ağırlıklarını değiştirmeden (yeniden eğitim / *fine-tuning* yok) kararlılık sağlayan modüler bir simülasyon çerçevesidir.

1. **Aşama 1 — Persona Üretimi:**
   - **Persona Schema:** 4 kategoriden rastgele özellik seçer:
     - *Demografi:* Yaş (18–65), 76 meslek, 50 İngilizce konuşulan şehir.
     - *Etkileşim Bağlamı:* 44 senaryo (psikolojik destek, hukuk/finans, ilişkiler vb.).
     - *Duygusal Durum:* 12 duygu × 3 şiddet (*mild, moderate, severe*).
     - *Davranış Kalıbı:* İfade gücü, kendini açma, girişkenlik, nezaket tarzı (*formal, neutral, casual, blunt*).
   - **Persona Validator:** Mantıksız kombinasyonları eler (makaledeki gerçek örnek: *"Yaş: 18, Meslek: Öğrenci, Konu: Emeklilik maaşı planlaması"* → reddedilir, yeniden örneklenir).
   - **Persona Crafter:** Doğrulanan alanları doğal dilde tutarlı bir karakter açıklamasına dönüştürür.
2. **Aşama 2 — Diyalog Simülasyonu (Client–Responder + ECP):**
   - Client personayı oynar, Responder rolüne göre yanıtlar; her turda bağlam **ECP** ile düzenlenir.
3. **Aşama 3 — Termination Detector (Sonlandırma Tespiti):**
   - Belirli turdan sonra son $m$ tura bakarak teşekkür veya vedalaşma gibi doğal kapanış sinyallerinde sohbeti sonlandırır (maks. 25 tur/ajan = 50 mesaj).

---

## 4. Makalenin Ana Teknik Katkısı: ECP (Egocentric Context Projection)
- **Eski Yöntem (CONCAT):** Tüm konuşma geçmişi ham bir metin gibi üst üste eklenip iki ajana da aynı şekilde verilir. Uzun sohbetlerde aynı cümle iki taraf için farklı göreli rol taşıdığından rol belirsizliği büyür.
- **ECP Mekanizması:**
  1. **Tarafsız Merkezi Hafıza ($H_t$):** Mesajlar `user/assistant` yerine mutlak konuşmacı kimliğiyle tutulur: $H_t = \{(s_k, c_k)\}_{k=1}^t$, burada $s_k \in \{C, R\}$.
  2. **Benmerkezci Projeksiyon ($\Psi_i$):** Sıra hangi ajana gelirse geçmiş deterministik olarak o ajanın kendi gözünden etiketlenir:
     - **Client** için: `C → SELF`, `R → PARTNER`
     - **Responder** için: `R → SELF`, `C → PARTNER`
- **Değişmeyenler:** Mesaj içeriği ($c_k$), zaman sırası ve model ağırlıkları **hiç değişmez**. Yalnızca bakış açısı normalize edilir. Makale bunun teorik olarak 3+ ajana (`SELF / PARTNER(j)`) genellenebileceğini belirtir.

---

## 5. Veri Seti, Deney Protokolü ve Örneklem Ayrımı
- **Modeller:** `GPT-4o-mini`, `DeepSeek-V3.2`, `Qwen-Plus` → $3 \times 3 = \mathbf{9}$ eşleşme.
- **Sıcaklık (*temperature*):** Üretimde (Client/Responder/Crafter) `0.7`; karar mekanizmalarında (Validator/Termination) `0.3`; kontrollü ablation deneyinde `0`.
- **3 Ayrı Kapsam (Birbirine Karıştırma!):**
  1. **Ana Veri Seti Analizleri (45.000 sohbetin tamamı — Otomatik):** 500 persona × 10 sohbet × 9 eşleşme = **4.500 persona, 45.000 diyalog**. Client mesajları `text-embedding-3-large` + PCA (50 bileşen) ile vektörleştirilip **Silhouette**, **DBI** ve **Persona Retrieval Acc@K** ölçüldü.
  2. **Kontrollü Drift Deneyi (Otomatik — İnsan Değerlendirici Yok):** 50 persona × 3 sohbet, maks. 20 mesaj, `temp = 0`. Tüm koşullar sabit tutulup sadece CONCAT vs. ECP değiştirildi. *Concerns (Kaygı)*, *Emotion (Duygu)* ve *Motivation (Motivasyon)* sonda soruları (*probe*) ile $\text{Drift}_d^{(t)} = 1 - \cos(E(A_d^{(0)}), E(A_d^{(t)}))$ ölçüldü; **Cohen's $d$** ve **$p$-değeri** raporlandı.
  3. **Echoing İnsan Doğrulaması (2 Eğitimli İnsan Değerlendirici):** Önce `Qwen-max` LLM hakemi tarama yaptı. Ardından 2 insan, hakem çıktısını görmeden sohbet bazında (en az bir rol taklidi içeren sohbetlerin yüzdesi) etiketleme yaptı: ECP deney setinin tamamı; CONCAT'ta her veri setinden rastgele 50'şer sohbet incelendi. Değerlendiriciler arası uyumu ölçmek için **200 sohbet çift etiketlendi**.

---

## 6. Doğrulanmış Ana Sonuçlar (Tablo 1–4)
1. **Echoing (Tablo 4):**
   - **CONCAT (İnsan):** %9 (`Qwen/GPT`) ile **%82** (`GPT/GPT`) arasında! (`DS/DS`: %41, `Qwen/Qwen`: %19).
   - **ECP (İnsan):** İncelenen **9 eşleşmenin tamamında %0**!
   - **Hakem hatası:** `Qwen-max` hakemi ECP altında %3–%24 arası işaretleme yapmış, insan doğrulaması bunların yanlış alarm olduğunu göstermiştir.
2. **Persona Drift (Tablo 3 — Negatif $d$ = Kayma Azaldı):**
   - `GPT-4o-mini`: Kaygı `d = -0.30` ($p=0.014$), Duygu **`d = -0.75`** ($p<0.001$), Motivasyon `d = -0.55` ($p<0.001$).
   - `Qwen-Plus`: Kaygı `d = -0.38`, Duygu `d = -0.41`, Motivasyon `d = -0.11` (tümü $p<0.001$).
   - `DeepSeek-V3.2`: Kaygı `d = -0.41` ($p<0.001$), Duygu `d = -0.27` ($p<0.001$), **Motivasyon `d = -0.05` (`p = 0.460` → istatistiksel olarak anlamlı fark bulunmadı!)**.
3. **Persona Yapısı ve Responder Baskınlığı (Tablo 1 & 2):**
   - Aynı-model çiftlerde Top-1 persona bulma başarısı **%92–%98** (rastgele taban sadece **%2**).
   - Etkileşim geometrisini asıl belirleyen **Responder** modeli: `GPT-4o-mini` Responder iken Silhouette hep **0.60–0.68**; `DeepSeek` Responder iken `GPT/DS` çapraz çiftinde Silhouette **0.10**'a, Top-1 doğruluğu **%50**'ye düşüyor.

---

## 7. Sınırlılıklar, Eleştirilerimiz ve Türkçe Hipotezleri
- **Makalenin Kendi Sınırlılıkları:** Sadece 3 İngilizce ağırlıklı büyük API modeli; sadece sabit 2 ajan (grup sohbeti veya dinamik rol yok); şematik persona gerçek insan karmaşıklığını tam yansıtmayabilir; insan değerlendirmesi büyük ölçeğe zor taşınır.
- **Bizim Ek Eleştirilerimiz:**
  1. *Doğal duygusal değişim ≠ persona drift:* Danışmanlık sonrası kaygısı azalan bir karakterin duygu değişimi her zaman olumsuz bir kimlik kayması sayılmayabilir.
  2. *Eğitim katkısı testi yok:* Üretilen 45.000 sentetik sohbetin başka bir modelin eğitim başarısına katkısı ölçülmemiş.
  3. *Otomatik hakem sorunu:* `Qwen-max` ECP altında %24'e varan yanlış alarm veriyor.
- **Türkçe Durumu ve Hipotezler:**
  - Literatür taramamızda Türkçe üzerinde doğrudan SPASM veya ECP uygulamasına rastlanmamıştır. En yakın dolaylı birincil kaynaklar: **Syn-TurnTurk** (`arXiv:2604.13620`, konuşma sırası tahmini) ve **TurkBench** (`arXiv:2601.07020`, SIGTURK 2026, genel Türkçe LLM değerlendirmesi) — ancak ikisi de ECP veya echoing test etmez.
  - Türkçenin **sondan eklemeli yapısı**, **özne düşürme (*pro-drop*)** özelliği (ör. İngilizce `I / you` açık özne zamiri + `me` nesne zamiri iken Türkçede `"Bunalmış hissediyorum. Bana yardım edebilir misin?"` cümlesinde özne düşüp kişi bilgisinin fiil eklerinde `-um / -sin` belirtilmesi, `Bana` ifadesinin ise dolaylı tümleç / yer tamlayıcısı olması) ve **sen/siz** ayrımı nedeniyle ECP'nin Türkçedeki etkisi **test edilmesi gereken bir hipotezdir**.

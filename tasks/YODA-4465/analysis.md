# PO Analiz Raporu — YODA-4465

**AgentRun:** PO Ajanı | Issue: YODA-4465 | Input: Task açıklaması + Proje dosya ağacı

---

## Task Özeti

Fransız (Fr) stok modülünde "Reset Fişi" işleminin "Veri Al / Gönder" yazma işleminden **önce** çalışması gerekmektedir. Mevcut durumda bu sıralama tersine çalışmakta; "Veri Al/Gönder" işlemi yazma hızının "Reset Fişi" işleminden daha uzun sürmesi nedeniyle kayıtlar arasında sıralama bozukluğu (race condition) yaşanmaktadır. Bu durum bazı günlerin stok verilerinde hatalı kayıtlara yol açmaktadır. Kod içinde işlem sıralaması düzeltilmelidir: **Reset Fişi tamamlanmalı, sonrasında Veri Al/Gönder işlemi başlamalıdır.**

---

## İş İhtiyacı

Stok Kontrol departmanı, Fr stok akışında veri tutarsızlıkları yaşamaktadır. Mevcut işlem sırası hatalıdır; "Reset Fişi" işlemi **önce**, "Veri Al / Gönder" işlemi **sonra** çalışmalıdır. Bu sıralama sağlandığında, temiz bir stok tabanı üzerinde veri yazma işlemi gerçekleşecek; çakışma ve kayıt karışması ortadan kalkacaktır. Sonuç olarak günlük stok bakiyeleri doğru hesaplanacak ve operasyonel güvenilirlik artacaktır.

---

## Kullanıcı Beklentisi

- "Reset Fişi" işlemi **her koşulda** "Veri Al / Gönder" işleminden **önce** tamamlanmalıdır.
- Reset Fişi başarıyla bittikten sonra Veri Al/Gönder işlemi başlatılmalıdır.
- İki işlemin eşzamanlı veya ters sırada çalışması engellenmelidir.
- Mevcut hatalı örnek fişlerde görülen kayıt karışmaları ortadan kalkmalıdır.
- Geliştirme sonrasında stok verilerinde tutarsızlık oluşmamalıdır.

---

## İşlevsel Kapsam

### Kapsam İçi
- Fr stok akışında "Reset Fişi" ve "Veri Al / Gönder" işlemlerinin çalışma sıralamasının düzeltilmesi
- İki işlem arasında senkronizasyon / sıralama mekanizması eklenmesi (Reset Fişi → Veri Al/Gönder)
- `StockBusinessEngine.cs` içindeki ilgili iş mantığının güncellenmesi
- İlgili Job / HangFire tanımlarında (varsa) tetikleme sıralamasının gözden geçirilmesi

### Kapsam Dışı
- Fr stok dışındaki diğer stok akışlarının değiştirilmesi
- Geçmiş hatalı fişlerin retroaktif düzeltilmesi (veri temizleme)
- UI / raporlama katmanı değişiklikleri

---

## Yapıdan Çıkarılan Bilgiler

| Dosya / Klasör | Yorum |
|---|---|
| `StockBusinessEngine.cs` | Fr stok iş mantığının ana yeri; Reset Fişi ve Veri Al/Gönder operasyonlarının sıralaması burada tanımlı |
| `SalesFileTransfer.API/Jobs/` | Stok işlemlerini tetikleyen arka plan job tanımları muhtemelen bu klasörde |
| `SalesFileTransfer.API/HangFire/` | Job zamanlama/kuyruk konfigürasyonu; işlem sıralaması burada da ilgili olabilir |
| `SalesFileTransfer.BusinessEngine/` | Tüm iş motorları bu katmanda; stok dışı motorlar kapsam dışı |

---

## Kabul Kriterleri (Given-When-Then)

**AC-1: Reset Fişi önce çalışmalı**
> **Given** Fr stok akışı başlatıldığında,
> **When** Reset Fişi işlemi tetiklendiğinde,
> **Then** bu işlem **başarıyla tamamlanmalı** ve ardından Veri Al/Gönder işlemi başlamalıdır.

**AC-2: Veri Al/Gönder, Reset Fişi'nden sonra**
> **Given** Reset Fişi işlemi başarıyla tamamlandığında,
> **When** Veri Al/Gönder işlemi başlatıldığında,
> **Then** stok kayıtları birbiriyle çakışmadan, doğru sırayla kaydedilmelidir.

**AC-3: Sıralama garantisi**
> **Given** Reset Fişi henüz tamamlanmamışken,
> **When** Veri Al/Gönder işlemi tetiklenmeye çalışıldığında,
> **Then** Veri Al/Gönder işlemi başlamadan önce Reset Fişi'nin tamamlanması beklenmeli.

**AC-4: Hata senaryosunda güvenli davranış**
> **Given** Reset Fişi işlemi bir hatayla sonuçlandığında,
> **When** sistem bu durumu algıladığında,
> **Then** Veri Al/Gönder işlemi çalıştırılmamalı ve hata loglanmalıdır (stok tutarsızlığı önlenir).

**AC-5: Regresyon — diğer stok akışları etkilenmemeli**
> **Given** Değişiklik uygulandıktan sonra,
> **When** Fr stok dışındaki diğer stok veya satış akışları çalıştırıldığında,
> **Then** mevcut işleyişlerinde herhangi bir bozulma yaşanmamalıdır.

---

## Açık Sorular

Proje yapısı ve task açıklamasından yanıtlanamayan kritik bir bilgi bulunmamaktadır.

> *Not:* Hatalı örnek fişler task açıklamasında referans verilmiş ancak ek/attachment olarak sisteme yüklenmemiştir. Geliştiricinin test senaryoları için bu örnek fişlere erişmesi faydalı olabilir — Developer ajanı gerekirse isteyebilir.

---

## Riskler

| # | Risk | Olasılık | Etki | Açıklama |
|---|---|---|---|---|
| R1 | HangFire job sıralamasında yan etki | Orta | Yüksek | Job'lar bağımsız schedule'da çalışıyorsa salt kod değişikliği yetmez; HangFire konfigürasyonu da güncellenmeli |
| R2 | Bekleme mekanizmasının timeout'u | Düşük | Orta | Reset Fişi sonsuza kadar beklerse sistem kilitlenebilir; uygun timeout + fallback tanımlanmalı |
| R3 | Geçmişe dönük hatalı kayıtlar | Düşük | Orta | Mevcut hatalı fişler düzeltilmez; iş birimi manuel temizlik gerektirebilir (kapsam dışı ancak bilinmeli) |
| R4 | Eşzamanlı job tetiklemesi | Orta | Yüksek | Birden fazla job instance aynı anda çalışabiliyorsa distributed lock mekanizması gerekebilir |

---

## Bağımlılıklar

- **`StockBusinessEngine.cs`** — ana değişiklik noktası (Reset Fişi → Veri Al/Gönder sıralaması)
- **`Jobs/` klasörü** — job tetikleme mantığı; sıralama buradan da yönetiliyor olabilir
- **`HangFire/` konfigürasyonu** — job chain veya bağımlılık tanımı gerekebilir (Reset Fişi tamamlandıktan sonra Veri Al/Gönder tetiklemesi)
- **Fr stok veri kaynağı / harici sistem** — Veri Al/Gönder'in hedef aldığı kaynak; temiz reset durumundan başlatılmalıdır

---

## Geliştirme Önerisi (Üst Düzey)

`StockBusinessEngine.cs` içinde Fr stok akışı incelenmeli; mevcut sıralamanın tersine çekilmesi gerekir:

1. **Reset Fişi operasyonu** başlatılmalı ve **tamamlanması beklenmeli**
2. **Ardından Veri Al/Gönder** operasyonu başlatılmalı
3. **Asenkron / await zinciri**: Reset tamamlanmadan Veri Al/Gönder metoduna geçilmeyecek şekilde düzenlenmesi
4. **HangFire job chain**: Varsa, job'lar zincir halinde (Reset → Veri Al/Gönder) tetiklenmeli

---

## ✅ Özet

**Gerekli Değişiklik:** Reset Fişi → Veri Al/Gönder (mevcut ters sıralama düzeltilmeli)

**Beklenen Sonuç:** Stok kayıtlarında veri tutarlılığı sağlanacak, çakışma ve hatalar ortadan kalkacak.
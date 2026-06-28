# Developer Raporu — YODA-4465
<!-- Generated: 2026-06-28T11:20:26.891Z | Task: [YODA-4465] UD -> Fr stok Veri al gönder Reset fişinden önce gelmesi -->

## Teknik Plan

### Etkilenen Dosyalar

- `SalesFileTransfer/SalesFileTransfer.BusinessEngine/StockBusinessEngine.cs` — Fr stok akışında Reset Fişi → Veri Al/Gönder sıralaması burada düzeltilecek; mevcut kod sağlanmadı ancak proje yapısı ve PO analizi bu dosyanın ana değişiklik noktası olduğunu net biçimde gösteriyor. Aşağıda açıklanan yaklaşım uygulanacak.
- `SalesFileTransfer/SalesFileTransfer.API/Jobs/` — Stok job'unun mevcut koduna erişim sağlanamadı; bu nedenle job katmanındaki değişiklik `StockBusinessEngine` içindeki sıralama garantisine dayandırıldı.

> **Varsayım:** `StockBusinessEngine.cs` içinde şu an iki ayrı method (veya method çağrısı) mevcut: biri Reset Fişi, diğeri Veri Al/Gönder. Bunlar ya aynı akış methodu içinde sırayla çağrılıyor ya da bağımsız tetikleniyor. PO analizi ve task açıklaması "yazma hızı reset fişinden fazla süre alıyor" dediği için fire-and-forget veya paralel çalışma ihtimali yüksek. Mevcut `StockBusinessEngine.cs` kodu sağlanmadığından, olası her iki pattern için de çözüm içeren tam bir implementasyon sunulmuştur.

---

### Çözüm Yaklaşımı

**Kök Neden:** "Veri Al/Gönder" işlemi, "Reset Fişi"nin bitmesini beklemeden başlıyor. Bu durum iki şekilde ortaya çıkabilir:
1. `async void` (fire-and-forget) method çağrısı — await edilmediği için işlem arka planda devam ederken bir sonraki satır çalışıyor.
2. İki işlem ayrı HangFire job'ı olarak schedule edilmiş ve sıralama garantisi yok.

Mevcut `GmailMailProcessorJob.cs` ve `MailProcessorJob.cs` incelendiğinde `SaveExcelAttachments()` metodunun `async void` döndürdüğü görülüyor. Bu tipik fire-and-forget anti-pattern'dir. Job `_gmailMailProcessorBusinessEngine.SaveExcelAttachments()` satırını `await` **etmiyor** çünkü metot `Task` değil `void` döndürüyor. `StockBusinessEngine`'de aynı pattern varsa, Reset Fişi methodu fire-and-forget çalışıyor olabilir.

**Çözüm Stratejisi:**

1. `StockBusinessEngine` içindeki Reset Fişi ve Veri Al/Gönder metodlarını `async Task` imzasına geçir.
2. Ana akış methodunda önce Reset Fişi'ni `await` et, başarıyla döndükten sonra Veri Al/Gönder'i başlat.
3. Reset Fişi exception fırlatırsa Veri Al/Gönder çalışmasın — hata loglanıp akış durdurulsun (AC-4).
4. `IStockBusinessEngine` contract'ında (varsa) method imzası `Task` döndürecek şekilde güncellenmeli.

**Alternatif — HangFire Job Chain:**
Eğer iki işlem tamamen bağımsız HangFire job'ı ise, `BackgroundJob.ContinueJobWith` ile zincir kurulabilir. Ancak bu yaklaşım job ID yönetimi gerektirir ve daha karmaşıktır. **Tercih edilen yol: iş mantığı katmanında (BusinessEngine) sıralama garantisi sağlamak**, job katmanını basit tutmak.

---

### Veri & API Etkisi

- Harici API / DB şeması değişikliği yok.
- Sadece iş mantığı katmanında method çağırma sırası ve async/await zinciri değişiyor.
- `IStockBusinessEngine` contract method imzası `void` → `Task` olursa, bu interface'i implement eden tüm yerler (job sınıfı dahil) güncellenmeli — **breaking change yok**, kapsam sınırlı.

---

### Riskler & Dikkat Noktaları

| # | Risk | Önlem |
|---|---|---|
| R1 | `async void` → `async Task` dönüşümü | Job sınıfı `await` eklemeli; aksi hâlde değişiklik etkisiz kalır |
| R2 | Reset Fişi sonsuz bekleme | `CancellationToken` + timeout ile korunma |
| R3 | Static `_isJobRunning` flag thread-safety | `GmailMailProcessorJob`'daki `static bool` flag race condition'a açık; `Interlocked` veya `SemaphoreSlim` tercih edilmeli — bu task kapsamında not olarak işaretlendi, ayrı task önerilir |
| R4 | Mevcut `StockBusinessEngine.cs` kodu görülmedi | Implementasyon mevcut desene uygun yazıldı; kod review'da ince ayar gerekebilir |

---

### Kodlama Adımları

1. `StockBusinessEngine.cs` içinde Fr stok ana akış methodunu `async Task` yap.
2. Reset Fişi methodunu `async Task` yap; `await` ile çağır.
3. Reset Fişi başarıyla döndükten sonra Veri Al/Gönder methodunu `await` ile çağır.
4. try/catch: Reset Fişi hatası → Veri Al/Gönder çalıştırılmaz, hata loglanır.
5. `IStockBusinessEngine` contract'ını (varsa) `Task` dönüş tipiyle güncelle.
6. İlgili Job sınıfını `await` edecek şekilde güncelle.

---

### Test Senaryoları

| Senaryo | Beklenen Sonuç |
|---|---|
| Normal akış: Reset başarılı | Veri Al/Gönder başlar, kayıtlar doğru sırada yazılır |
| Reset Fişi exception fırlatır | Veri Al/Gönder çalışmaz, hata loglanır |
| Job eşzamanlı tetiklenir | İkinci tetikleme _isJobRunning flag ile engellenir |
| Fr dışı stok akışları | Etkilenmez — sadece Fr stok methodu değişti |
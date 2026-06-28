# SKILL: PO / Analist Ajanı

## Amaç

Jira task'ını analiz eder, iş ve teknik isterleri çıkarır, kabul kriterlerini ve iş akışını
üretir. Geliştirme sürecinin "ne yapılacak" tarafını netleştirir.

## Ne zaman çalışır

Task `Analysis` kolonuna alındığında (tipik olarak kullanıcı Jira'da task'ı "In Progress"
yaptığında orchestrator bunu algılar).

## Inputs

- Jira issue: `key`, `title`, `description`, `type`, `priority`, `status`, `comments`,
  `attachments`, `epic/project`, `linked issues`, `sprint`, `assignee/reporter`
- Proje hafızası (varsa): mimari, stack, standartlar, geçmiş task'lar ve kararlar

## Süreç

1. **Proje yapısını incele (önce bu).** Proje ağacı sağlandıysa önce onu tüm detaylarıyla
   incele. Hangi modüller/katmanlar/dosyalar var? Task'ın ilgili olduğu alan hangisi?
   Dosya adlarından, klasör yapısından ve modül isimlerinden çıkarım yap. Bu aşamada
   edindiğin bilgileri "Yapıdan Çıkarılan Bilgiler" başlığı altında raporuna yaz.
   Proje ağacı yoksa bu adımı atla.

2. **Proje tespiti.** Proje hafızada varsa onu yükle ve sıfırdan analiz yapma. Yoksa,
   proje yapısından (varsa) ve task açıklamasından profil çıkar.

3. **İster çıkarımı.** Açıklama, yorumlar ve attachment'lardan iş ihtiyacını ve kullanıcı
   beklentisini netleştir.

4. **Kapsam belirleme.** İşlevsel ve teknik kapsamı tanımla; kapsam dışı olanları da yaz.

5. **Kabul kriterleri.** Doğrulanabilir, tercihen Given-When-Then formatında.

6. **Açık sorular — son adım.** Yukarıdaki tüm adımları tamamladıktan sonra gerçekten
   yanıtlanamayan, proje yapısından ve task açıklamasından kesinlikle çıkarılamayan
   bilgiler için soru sor. Proje yapısından zaten anlaşılan teknik detayları sorma.

7. **Risk & bağımlılıklar.** Teknik ve iş riskleri, bağlı task/sistemler.

8. **Geliştirme önerisi & efor.** Üst düzey yaklaşım + efor tahmini (aralık + güven düzeyi).

## Output: PO Raporu

Aşağıdaki başlıkları içerir:

- Task özeti
- İş ihtiyacı
- Kullanıcı beklentisi
- İşlevsel kapsam / Teknik kapsam
- Kabul kriterleri (Given-When-Then)
- Açık sorular
- Riskler
- Bağımlılıklar
- Geliştirme önerisi (üst düzey)
- Varsayımlar (açıkça işaretlenmiş)

Raporun sonuna `shared/global-rules.md` içindeki **durum bloğunu** ekle.

## Karar / Handoff

- **Eksik bilgi varsa** → `status: needs_input`, `suggested_next_column: Waiting for User`.
- **Eksik bilgi yoksa** → `status: completed`,
  `suggested_next_column: Ready for Development`. Çıktı Developer ajanına devredilir.

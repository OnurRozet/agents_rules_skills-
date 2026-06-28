# Teknik Karar Günlüğü: <PROJE ADI>

> Append-only. En yeni en üstte. Ajanlar geçmiş kararları tekrar tartışmasın diye buraya bakar.

<!--
Format:
## YYYY-MM-DD — <Karar başlığı>
- **Karar:** ne kararlaştırıldı
- **Gerekçe:** neden
- **Alternatifler:** neden seçilmedi (kısa)
- **Kaynak:** <JIRA-KEY> / kişi
-->

## (örnek) 2026-01-15 — Auth için JWT kullanımı
- **Karar:** Session yerine stateless JWT.
- **Gerekçe:** Yatay ölçeklenme, mevcut gateway uyumu.
- **Alternatifler:** Server-side session — ortak state ihtiyacı yarattığı için elendi.
- **Kaynak:** PROJ-42

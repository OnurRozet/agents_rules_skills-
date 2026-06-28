# Project Memory (Dosya Tabanlı)

Bu sistemde proje hafızası **vektör DB / RAG değil**, düz markdown dosyalarıdır. Ajanlar
ilgili dosyaları doğrudan okuyup context'lerine alır.

## Neden RAG yok?

- **Proje profili** küçük ve yavaş değişir → doğrudan oku, embedding'leme.
- **Kod** için ajan repo'da grep/glob/read kullanır → embedding'den daha isabetli.
- **Geçmiş task araması** RAG'ın tek mantıklı yeri ama bu bir **faz-2** özelliği. O zaman bile
  önce SQLite **FTS5** (full-text search) dene; çoğu durumda yeter. Embedding en son çare.

## Klasör yapısı

```
project-memory/
  _template/              <- yeni proje bunun kopyasıyla başlar
  <proje-adı>/
    profile.md            <- mimari, stack, DB, API, deployment
    standards.md          <- kodlama + review/test standartları
    decisions.md          <- teknik karar günlüğü (append-only)
    pitfalls.md           <- bilinen tuzaklar / sık problemler
    index.md              <- task indeksi (özet tablo)
    tasks/
      JIRA-123.md         <- task başına kısa analiz özeti
```

## Ajan çalışırken hafıza nasıl yüklenir

Her ajan çağrısında **çekirdek** + **ilgili** dosyalar yüklenir (hepsi değil):

```
Çekirdek (her zaman):  profile.md + standards.md + pitfalls.md + decisions.md
İlgili (duruma göre):  index.md'den seçilen 1-3 ilgili task özeti
```

Dosyaları yalın tut ki context şişmesin. Bir dosya büyürse bölmek yerine özetle.

## Hafıza güncelleme

Ajanlar çıktılarında `memory_updates` alanı döner (bkz. `agent-definitions/shared/global-rules.md`).
Bu güncellemeler şuralara işlenir:

- Yeni teknik karar → `decisions.md`'ye **append** (tarih + karar + gerekçe)
- Yeni tuzak / sık problem → `pitfalls.md`
- Yeni task tamamlandı → `tasks/<KEY>.md` + `index.md`'ye satır

> İpucu: Bu klasörü bir **git reposu** yap. Hafıza versiyonlanır, kim/ne zaman neyi değiştirdi
> görünür, ve audit log'un bir kısmı bedavaya gelir.

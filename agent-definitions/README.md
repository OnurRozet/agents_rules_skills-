# Agent Definitions

Bu klasör, AI Destekli Jira Otomasyon sisteminin (ve başka projelerin) sanal ekip rollerini
**projeden bağımsız**, yeniden kullanılabilir şekilde tanımlar.

## Roller

| Rol | Klasör | Görev |
|-----|--------|-------|
| PO / Analist | `po-analyst/` | Task'ı analiz eder, isterleri ve kabul kriterlerini çıkarır |
| Developer | `developer/` | Teknik çözüm ve değişiklik planını hazırlar (MVP: read-only, kod uygulamaz) |
| Code Reviewer | `code-reviewer/` | Önerilen değişikliği inceler, severity'li bulgular üretir, UAT uygunluğuna karar verir |

> Not: Bu sistemde klasik "QA tester" yerine **Code Reviewer** kullanılır. Reviewer test
> senaryosu yazmaz; developer çıktısını gözden geçirir ve bloker varsa task'ı developer'a
> geri döndürür.

## Dosya yapısı

Her rol klasöründe iki dosya vardır:

- **`SKILL.md`** — Ajanın *ne yaptığı*: tetiklenme anı, input/output kontratı, adımlar,
  handoff ve ne zaman durup soru sorması gerektiği.
- **`rules.md`** — *Değişmez kurallar*: must / never, çıktı formatı, onay kapıları, kalite barı.

Ayrıca:

- **`shared/global-rules.md`** — Tüm ajanlar için geçerli ortak guardrail'lar (güvenlik,
  onay mekanizması, çıktı kontratı, proje hafızası kullanımı).

## Çalışma anında system prompt nasıl kurulur

Her ajan çağrısında system prompt şu parçalardan derlenir:

```
[shared/global-rules.md]
+ [<rol>/SKILL.md]
+ [<rol>/rules.md]
+ <enjekte edilen proje hafızası>   (Project Memory Engine'den)
+ <o anki task bağlamı>             (Jira issue + önceki ajan çıktıları)
```

Projeye özel olan tek şey **proje hafızası**. Rol tanımları (SKILL + rules) sabit kalır.
Yeni bir proje eklemek için bu klasöre dokunmana gerek yok; sadece o projenin hafızasını
beslersin.

## Tool-agnostik tasarım

Dosyalar belirli bir araca bağlı değildir. Aynı tanımları şu şekillerde kullanabilirsin:

- Claude Agent SDK subagent'ları (her rol bir subagent),
- Cursor / Claude Code rules,
- Doğrudan Anthropic API + kendi tool tanımların.

## Çıktı kontratı (özet)

Her ajan iki şey üretir:
1. **İnsan-okur rapor** (markdown) — detaylı ama okunabilir.
2. **Makine-okur durum bloğu** — orchestrator'ın bir sonraki kolona geçişi için. Şema
   `shared/global-rules.md` içindedir.

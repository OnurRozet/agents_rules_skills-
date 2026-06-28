# Bilinen Tuzaklar / Sık Problemler: <PROJE ADI>

> Ajanlar aynı hataya tekrar düşmesin diye. Her madde kısa ve eyleme dönük olsun.

<!--
Format:
- **<Konu>:** problem nedir → ne yapılmalı / nelerden kaçınılmalı. (Kaynak: <JIRA-KEY>)
-->

## (örnek)
- **Timezone:** Tarihler DB'ye UTC yazılır, UI'da locale'e çevrilir. Naive datetime kullanma.
  (Kaynak: PROJ-58)
- **N+1 sorgu:** Liste endpoint'lerinde ilişkili kayıtları eager-load et. (Kaynak: PROJ-71)

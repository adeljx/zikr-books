# zikr-books

Public download files for the **Zikr wa Hayah** Android app (`com.adel.azkarapp`).

The app downloads these files at runtime so they are not bundled inside the APK.
Only the app's own optional books live here; nothing here is secret.

## Releases

| File | What it is |
| --- | --- |
| `mukhtasar_sahih_al_bukhari.db` | مختصر صحيح البخاري (4746 صفحة) — SQLite, `pages(id,title,content)` + `bookmarks(id,page_number,title,note,created_at)`, user_version 4. المصدر: المكتبة الشاملة shamela.ws، كتاب 121381. |

Direct links follow the pattern:

```
https://github.com/adeljx/zikr-books/releases/download/<tag>/<file>
```

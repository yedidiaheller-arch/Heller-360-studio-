# הלר 360 · סטודיו סיורים

בניית סיורי 360 ופרסום ל־Google Street View. אפליקציית ווב שאפשר להתקין (PWA), והיא נפתחת גם בלי רשת.

## קבצים
- `index.html` — הסטודיו (קובץ אחד)
- `manifest.webmanifest` — הגדרות ההתקנה כאפליקציה
- `sw.js` — service worker לעבודה בלי רשת
- `icons/` — אייקונים (192, 512, maskable, SVG)

## הרצה מקומית
```bash
python3 -m http.server 8080
```
ואז לפתוח http://localhost:8080. ה־service worker נרשם רק ב־https או ב־localhost.

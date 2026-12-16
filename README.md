# USM Portal — GitHub Pages

صفحة ثابتة عربية (RTL) تعمل كبوابة للمواقع الستة، مع ملفات SEO جاهزة.

## الملفات

| الملف | الوظيفة |
|---|---|
| `index.html` | الصفحة الرئيسية |
| `styles.css` | التنسيق |
| `favicon.svg` | الأيقونة |
| `404.html` | صفحة الخطأ |
| `robots.txt` | السماح بالفهرسة + خريطة الموقع |
| `sitemap.xml` | خريطة الموقع |
| `.nojekyll` | تعطيل Jekyll في GitHub Pages |

## النشر على GitHub Pages

1. أنشئ مستودعًا جديدًا على GitHub:
   - الاسم: `zxcvbnmmnbvcxz77760-sketch.github.io`
   - النوع: **Public**
   - بدون README أو `.gitignore`.
2. من هذا المجلد:

```powershell
cd C:\Users\hfgfg\Desktop\mmmmmm9\web\usm-portal
git init
git add .
git commit -m "Add USM portal landing page"
git branch -M main
git remote add origin https://github.com/zxcvbnmmnbvcxz77760-sketch/zxcvbnmmnbvcxz77760-sketch.github.io.git
git push -u origin main
```

3. في GitHub: **Settings → Pages**
   - Source: `Deploy from a branch`
   - Branch: `main` / `root`
   - Save.
4. انتظر 1–2 دقيقة، ثم افتح:
   `https://zxcvbnmmnbvcxz77760-sketch.github.io/`

## Google Search Console

1. افتح <https://search.google.com/search-console>.
2. **Add property → URL prefix**:
   `https://zxcvbnmmnbvcxz77760-sketch.github.io/`
3. اختر التحقق بـ **HTML tag**، وانسخ الوسم:
   ```html
   <meta name="google-site-verification" content="...">
   ```
4. ضعه في `index.html` مكان التعليق الموجود في `<head>`، ثم:
   ```powershell
   git add index.html
   git commit -m "Add Google Search Console verification"
   git push
   ```
5. ارجع إلى Search Console واضغط **Verify**.
6. **Sitemaps → Add a new sitemap**:
   `https://zxcvbnmmnbvcxz77760-sketch.github.io/sitemap.xml`
7. **URL Inspection** للصفحة الرئيسية → **Request indexing**.

الفهرسة ليست فورية: عادة من عدة أيام إلى أسبوعين. ابحث لاحقًا بـ:
```
site:zxcvbnmmnbvcxz77760-sketch.github.io
```

## نطاق مخصص لاحقًا

عند شراء نطاق (مثل `vvhgccfgnccfh.com`):

1. أنشئ ملف `CNAME` يحتوي سطرًا واحدًا:
   ```
   vvhgccfgnccfh.com
   ```
2. في DNS:
   - `A` للجذر → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` لـ`www` → `zxcvbnmmnbvcxz77760-sketch.github.io`
3. في GitHub: **Settings → Pages → Custom domain**، ثم فعّل **Enforce HTTPS**.
4. أضف النطاق في Search Console وتحقق عبر DNS TXT.

## ملاحظات

- GitHub Pages **عام**: لا تضع أي أسرار أو ملفات إدارة.
- روابط المواقع الستة تعمل عبر Tailscale Funnel وقد تتوقف مؤقتًا إذا توقف النفق.
- لتغيير الاسم أو النصوص: عدّل `index.html` ثم `git push`.

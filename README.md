# USM Portal — GitHub Pages

صفحة ثابتة عربية (RTL) تعمل كبوابة للمواقع الستة، مع ملفات SEO جاهزة.

## الحالة (2026-12-16)

- **منشورة فعلًا:** `https://zxcvbnmmnbvcxz77760-sketch.github.io/`
- المستودع: `zxcvbnmmnbvcxz77760-sketch/zxcvbnmmnbvcxz77760-sketch.github.io` (Public)
- GitHub Pages: المصدر `main` / الجذر، `https_enforced: true`، البناء `built`.
- تحقق خارجي (عبر وسيط): `/` 200 (8473 بايت)، `styles.css` 200، `sitemap.xml` 200، `robots.txt` 200.
- **قيود الشبكة المحلية:** مزوّد الخدمة الحالي يحجب عناوين GitHub Pages
  (`185.199.108–111.153`) — كل من الحاسوب والهاتف ينتهي بالرمز 000 رغم أن
  `github.com` نفسه يعمل (200). الموقع يعمل عالميًا وزواحف Google تستطيع
  الوصول إليه.
- **مرآة عبر Funnel (تعمل من الخط المحلي):**
  `https://usm.tailae6b69.ts.net/s/portal/` — موقع ثابت سابع باسم `portal`
  في المنصة (`~/usm/sites/portal`)، محتواه نسخة من هذا المجلد، والروابط داخله
  تشير إلى مسارات Funnel العامة للمواقع الستة.
- **متبقٍ:** إضافة وسم تحقق Google Search Console (يحتاج حساب Google للمالك)
  ثم إرسال `sitemap.xml` وطلب الفهرسة.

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

## النشر (تم)

المستودع أُنشئ عبر GitHub CLI (`gh auth login` بنمط الجهاز) والدُفع من نسخة عمل
مستقلة؛ هذا المجلد داخل مستودع المنصة ويبقى مصدرًا.

## التحديث لاحقًا

هذا المجلد داخل مستودع المنصة، بينما GitHub Pages يُنشر من مستودع منفصل.
بعد تعديل الملفات هنا:

```powershell
# 1) حدّث المصدر داخل مستودع المنصة
git add web/usm-portal; git commit -m "Update USM portal"; git push   # إن وُجد remote

# 2) انسخ إلى نسخة النشر ثم ادفع
$stage = "$env:LOCALAPPDATA\Temp\opencode\usm-pages"
Copy-Item web\usm-portal\* $stage -Recurse -Force
Copy-Item web\usm-portal\.nojekyll $stage -Force
cd $stage
git add -A; git commit -m "Update USM portal"; git push
```

(أو استخدم `gh api` لرفع الملفات مباشرة.)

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

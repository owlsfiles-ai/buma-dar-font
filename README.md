# بومة دار / صحراء دار — Buma Dar & Sahra Dar

> ⚠️ **تحذير تجريبي — Experimental warning (2026-12-29):** هذه الخطوط تجريبية إجرائية، حكم خبراء متخصصون أنها **غير صالحة الآن لأي استعمال إنتاجي** (لا متن ولا واجهة ولا عنوان ولا نص قرآني)، ودرجات العينات المفحوصة 0.5–3/10. لا تستعملها إلا للتجريب والتطوير حتى تجتاز بوابات قراءة عمياء ≥95% و7.5/10 عند كل متخصص (و8.5/10 قبل أي وصف قرآني). المتن على Noto Naskh والمشكول على Amiri/Scheherazade.
> These are experimental procedural fonts, judged **not fit for production use** yet (not body, UI, headings, or Qur'anic text). Use only for experimentation/development until they pass blind-reading ≥95% and 7.5/10 from every specialist (8.5/10 before any Qur'anic description).


<!-- downloads:start -->
## ⬇️ التحميل | Download

- [⬇️ `buma-dar-font-v1.0.0.zip`](https://github.com/owlsfiles-ai/buma-dar-font/releases/download/v1.0.0/buma-dar-font-v1.0.0.zip)
- [صفحة الإصدارات | Releases](https://github.com/owlsfiles-ai/buma-dar-font/releases)
<!-- downloads:end -->

بديل حر وظيفيًا لخطوط العناوين النسخية الحديثة ذات الأنماط الخمسة (من صنف «المملكة» وظيفةً لا رسمًا ولا اسمًا).

**الأنماط:** Light · Regular · Medium · Bold · ExtraBold — خمسة أنماط لكل إصدار

إصدار «صحراء» أوسع أفقيًا بنسبة 4% وأكثر عرضًا للعناوين الكبيرة؛ «بومة» أنسب للنصوص القصيرة والعناوين معًا.

![عينة](specimen/specimen.png)

عينة تفاعلية: افتح `specimen/index.html` محليًا (تستخدم ملفات woff2 المرفقة).

## الملفات

| العائلة | النمط | القاعدة الحرة (OFL) | رموز عربية U+0600–U+06FF | أشكال | TTF | woff2 |
|---|---|---|---|---|---|---|
| Buma Dar | Light | Cairo | 102 | 1956 | `fonts/ttf/BumaDar-Light.ttf` | `fonts/woff2/BumaDar-Light.woff2` |
| Buma Dar | Regular | Cairo | 102 | 1956 | `fonts/ttf/BumaDar-Regular.ttf` | `fonts/woff2/BumaDar-Regular.woff2` |
| Buma Dar | Medium | Cairo | 102 | 1956 | `fonts/ttf/BumaDar-Medium.ttf` | `fonts/woff2/BumaDar-Medium.woff2` |
| Buma Dar | Bold | Cairo | 102 | 1956 | `fonts/ttf/BumaDar-Bold.ttf` | `fonts/woff2/BumaDar-Bold.woff2` |
| Buma Dar | ExtraBold | Cairo | 102 | 1956 | `fonts/ttf/BumaDar-ExtraBold.ttf` | `fonts/woff2/BumaDar-ExtraBold.woff2` |
| Sahra Dar | Light | Changa | 101 | 797 | `fonts/ttf/SahraDar-Light.ttf` | `fonts/woff2/SahraDar-Light.woff2` |
| Sahra Dar | Regular | Changa | 101 | 797 | `fonts/ttf/SahraDar-Regular.ttf` | `fonts/woff2/SahraDar-Regular.woff2` |
| Sahra Dar | Medium | Changa | 101 | 797 | `fonts/ttf/SahraDar-Medium.ttf` | `fonts/woff2/SahraDar-Medium.woff2` |
| Sahra Dar | Bold | Changa | 101 | 797 | `fonts/ttf/SahraDar-Bold.ttf` | `fonts/woff2/SahraDar-Bold.woff2` |
| Sahra Dar | ExtraBold | Changa | 101 | 797 | `fonts/ttf/SahraDar-ExtraBold.ttf` | `fonts/woff2/SahraDar-ExtraBold.woff2` |

البصمات في `SHA256SUMS`، والبيانات الوصفية في `fonts/manifest.json`.

## الاستخدام في الويب

```css
@font-face {
  font-family: 'Buma Dar';
  src: url('fonts/woff2/BumaDar-Light.woff2') format('woff2');
  font-weight: 300;
}
body { font-family: 'Buma Dar', sans-serif; }
```

## الأصل والترخيص والحدود

- كل إصدار مشتق معاد التسمية من قاعدة مرخّصة بـ **SIL Open Font License 1.1**
  (انظر الجدول و`licenses/` و`FONTLOG.md`)؛ حقوق القواعد لأصحابها ومحفوظة
  في جدول أسماء كل ملف، وأسماء العائلات الجديدة لا تستخدم أي اسم محفوظ (RFN).
- **لم يؤخذ أي رسم أو ملف أو مقاس أو اسم من خطوط مجمع الملك فهد**، ولا صلة
  ولا اعتماد ولا انتحال: هذه بدائل مستقلة تؤدي الوظيفة نفسها تقريبًا،
  بأسماء بديلة مختلفة. التفاصيل والحدود الصريحة في [`LIMITS.md`](LIMITS.md).
- الخطوط نفسها OFL 1.1: استخدام وتضمين وتعديل وإعادة توزيع بحرية وفق الرخصة،
  دون بيع الخط وحده. كود البناء `src/build.py` برخصة MIT.
- إعادة البناء: `python3 src/build.py dar` (يحتاج fonttools وbrotli وshapely
  وpillow مع libraqm؛ ينزّل القواعد الحرة من مستودع google/fonts).

## عائلات شقيقة

[buma-kufi-font](https://github.com/owlsfiles-ai/buma-kufi-font) · [buma-screen-font](https://github.com/owlsfiles-ai/buma-screen-font) · [buma-sindh-font](https://github.com/owlsfiles-ai/buma-sindh-font) · [buma-decor-font](https://github.com/owlsfiles-ai/buma-decor-font)

---

*English: free OFL Arabic typefaces — two visibly different editions, TTF + woff2,
specimen included. Independent functional alternatives; no glyphs, files, metrics
or names taken from King Fahd Complex fonts, and no affiliation. See LIMITS.md.*

## الأرقام واللاتينية / Digits & Latin

- اللاتينية الأساسية (U+0020–U+007E) كاملة في كل خط، فالنص المختلط لا يتأثر.
- الأرقام الغربية 0123456789 والشرقية ٠١٢٣٤٥٦٧٨٩ والفارسية ۰۱۲۳۴۵۶۷۸۹ موجودة كلها.
- التبديل بينها بميزات OpenType: `ss20` شرقي، `ss21` فارسي، `ss22` غربي.
  مثال CSS: `font-feature-settings: "ss20" 1;`

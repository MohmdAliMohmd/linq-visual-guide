# LINQ Visual Guide: Follow the Element Type

[English](#english) | [العربية](#العربية)

---

## English

An interactive, visual guide to one idea that makes EF Core / LINQ to Entities queries easier to write: **every operator changes the type of the element that the next operator sees.**

### Live demo

- Animation (English): https://mohmdalimohmd.github.io/linq-visual-guide/
- Animation (Arabic): https://mohmdalimohmd.github.io/linq-visual-guide/linq-animation-ar.html
- Interactive lesson (Arabic): https://mohmdalimohmd.github.io/linq-visual-guide/linq-operators.html

### The query used in the guide

```csharp
var result = context.Students
    .Where(s => s.Age >= 18)
    .GroupBy(s => s.Status)
    .Where(g => g.Count() > 5)
    .Select(g => new { g.Key, Total = g.Count() })
    .ToList();
```

### What you will learn

- The element type after each step: `Student` → `IGrouping<string, Student>` → anonymous object.
- What `g` is: an `IGrouping<TKey, TElement>` with a `Key` and the members of the group.
- Why `Where(g => g.Count() > 5)` cannot come before `GroupBy`.
- How the operators map to SQL: `Where` → `WHERE`, `GroupBy` → `GROUP BY`, `Where(g)` → `HAVING`, `Select` → `SELECT`.
- Why LINQ follows the logical execution order of SQL (`FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`), not the order in which SQL is written.

### Files

| File | Description |
|---|---|
| `index.html` | Animated explainer in English. Play, pause, step through, or click a line of code. |
| `linq-animation-ar.html` | Arabic version of the animated explainer (right-to-left). |
| `linq-operators.html` | Interactive lesson in Arabic: type stepper, live experiments, SQL mapping, and a short quiz. |

### Run locally

No build step and no dependencies. Download the repository and open `index.html` in any modern browser.

(The Arabic lesson loads one font from Google Fonts; if it is unavailable, the browser falls back to a system font.)

### Publish with GitHub Pages

1. Open **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. After a minute or two, the site is available at `https://mohmdalimohmd.github.io/linq-visual-guide/`.

### Notes

- The sample data in the animation is illustrative and not taken from a real database.
- The guide explains concepts and does not replace the official EF Core documentation. Translation behavior can vary between EF Core versions, so test queries against the version you use.

### Author

[@mohmdalimohmd](https://github.com/mohmdalimohmd)

### License

Add a license of your choice (for example MIT) in a `LICENSE` file.

---

<div dir="rtl">

## العربية

دليل بصري تفاعلي لفكرة واحدة تسهّل كتابة استعلامات EF Core / LINQ to Entities: **كل مشغّل يغيّر نوع العنصر الذي يراه المشغّل الذي بعده.**

### العرض المباشر

- الأنيميشن (بالإنجليزية): https://mohmdalimohmd.github.io/linq-visual-guide/
- الأنيميشن (بالعربية): https://mohmdalimohmd.github.io/linq-visual-guide/linq-animation-ar.html
- الدرس التفاعلي (بالعربية): https://mohmdalimohmd.github.io/linq-visual-guide/linq-operators.html

### الاستعلام المستخدم في الدليل

```csharp
var result = context.Students
    .Where(s => s.Age >= 18)
    .GroupBy(s => s.Status)
    .Where(g => g.Count() > 5)
    .Select(g => new { g.Key, Total = g.Count() })
    .ToList();
```

### ماذا ستتعلم

- نوع العنصر بعد كل خطوة: `Student` ← `IGrouping<string, Student>` ← كائن مجهول (anonymous).
- ما هو `g`: واجهة `IGrouping<TKey, TElement>` تحمل `Key` وأعضاء المجموعة.
- لماذا لا يمكن وضع `Where(g => g.Count() > 5)` قبل `GroupBy`.
- كيف تقابل المشغّلاتُ أوامرَ SQL: `Where` ← `WHERE`، و`GroupBy` ← `GROUP BY`، و`Where(g)` ← `HAVING`، و`Select` ← `SELECT`.
- لماذا يتبع LINQ الترتيب المنطقي لتنفيذ SQL (`FROM` ثم `WHERE` ثم `GROUP BY` ثم `HAVING` ثم `SELECT`) لا ترتيب كتابتها.

### الملفات

| الملف | الوصف |
|---|---|
| `index.html` | شرح متحرك بالإنجليزية. تشغيل وإيقاف وتنقّل بين الخطوات، أو اضغط على أي سطر من الكود. |
| `linq-animation-ar.html` | النسخة العربية من الشرح المتحرك (من اليمين إلى اليسار). |
| `linq-operators.html` | درس تفاعلي بالعربية: مستعرض الأنواع، وتجارب مباشرة، وربط بـ SQL، واختبار قصير. |

### التشغيل محليًا

لا توجد خطوة بناء ولا اعتماديات. نزّل المستودع وافتح `index.html` في أي متصفح حديث.

(يحمّل الدرس العربي خطًا واحدًا من Google Fonts؛ وإن لم يتوفر يستخدم المتصفح خط النظام.)

### النشر عبر GitHub Pages

1. افتح **Settings** ثم **Pages**.
2. تحت **Build and deployment** اختر **Deploy from a branch**.
3. اختر الفرع `main` والمجلد `/ (root)` ثم اضغط **Save**.
4. بعد دقيقة أو دقيقتين يصبح الموقع متاحًا على `https://mohmdalimohmd.github.io/linq-visual-guide/`.

### ملاحظات

- بيانات الأنيميشن توضيحية وليست من قاعدة بيانات حقيقية.
- الدليل يشرح المفاهيم ولا يغني عن توثيق EF Core الرسمي. قد يختلف سلوك الترجمة بين إصدارات EF Core، فجرّب الاستعلامات على الإصدار الذي تستخدمه.

### المؤلف

[@mohmdalimohmd](https://github.com/mohmdalimohmd)

### الترخيص

أضف ترخيصًا من اختيارك (مثل MIT) في ملف `LICENSE`.

</div>

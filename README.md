# 📱 QR Code Generator

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/No%20Dependencies-success?style=flat" />
</p>

<p align="center">
أداة ويب بسيطة وسريعة لتوليد أكواد QR من أي نص أو رابط في ثواني، بواجهة نظيفة وتصميم متجاوب.
</p>

---

## ✨ المميزات

- **توليد فوري لكود QR** من أي نص أو رابط تكتبه.
- **واجهة بسيطة ونظيفة** مبنية بـ Poppins Font مع تصميم Card أنيق.
- **حركة انتقالية سلسة (Smooth Transition)** لظهور الكارت وكود الـ QR بعد التوليد.
- **منع التوليد المكرر** لنفس القيمة المدخلة (لو ضغطت على نفس النص تاني، مش هيولد الكود من جديد).
- **مسح تلقائي للنتيجة** لو مسحت النص من خانة الإدخال.
- تصميم **متجاوب بالكامل (Responsive)** يعمل بسلاسة على الموبايل والديسكتوب.
- لا يحتاج أي تثبيت أو مكتبات JavaScript خارجية — كود بسيط وخفيف.

## 🖥️ طريقة التشغيل

```bash
git clone https://github.com/MRxAlc0h0lic/QR-Code-Generator.git
cd QR-Code-Generator
```

افتح `index.html` مباشرة في أي متصفح (Chrome, Firefox, Edge...) — التطبيق هيشتغل فورًا.

> ⚠️ **ملاحظة:** توليد كود QR بيتم عن طريق خدمة [QR Server API](https://goqr.me/api/) الخارجية، فلازم يكون عندك اتصال بالإنترنت وقت التوليد.

## 🎮 طريقة الاستخدام

1. اكتب أي نص أو رابط في خانة الإدخال.
2. اضغط زر **Generate QR Code**.
3. كود الـ QR هيظهر فورًا تحت الفورم.
4. اضغط بزر الماوس الأيمن على الصورة واختار **Save Image As** لحفظه على جهازك.

## 🛠️ التقنيات المستخدمة

| التقنية | الاستخدام |
|---|---|
| HTML5 | هيكل الصفحة |
| CSS3 | التصميم والحركات الانتقالية |
| JavaScript (Vanilla) | منطق التوليد والتحكم في الواجهة |
| [QR Server API](https://goqr.me/api/) | توليد صورة كود الـ QR فعليًا |

## 📁 هيكل المشروع

```
QR-Code-Generator/
├── index.html   # هيكل الصفحة
├── style.css    # التصميم
└── script.js    # منطق توليد الكود
```

## 🤝 المساهمة

المساهمات مرحّب بها! لو عندك فكرة تحسين (زي إضافة خيار تحميل مباشر للصورة، أو دعم توليد كود QR بدون إنترنت):

1. اعمل Fork للمشروع.
2. أنشئ فرع جديد (`git checkout -b feature/new-feature`).
3. اعمل Commit للتعديلات.
4. افتح Pull Request.

## 📄 الرخصة

هذا المشروع متاح للاستخدام والتعديل بحرية. لو حابب تضيف رخصة رسمية (مثل MIT)، تقدر تضيف ملف `LICENSE` في جذر المشروع.

---

<p align="center">صُنع بـ ❤️ بواسطة <a href="https://github.com/MRxAlc0h0lic">MRxAlc0h0lic</a></p>

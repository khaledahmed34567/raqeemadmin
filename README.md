<p align="center">
  <img src="poster.png" alt="Raqeem Admin: الطلبات والمدفوعات والمخزون والعملاء، وتطبيق أندرويد بتحديث من update.json." width="100%">
</p>

<div dir="rtl">

# Raqeem Admin

**الطلبات والمدفوعات والمخزون والعملاء، وتطبيق أندرويد بتحديث من update.json.**

لوحة إدارة متجر رقيم.

> **ملحوظة:** ماتغيّرش مكان `dl/` أو `update.json` من غير ما تراجع آلية تحديث التطبيق.

## المميزات

- الطلبات والمدفوعات والمخزون
- العملاء وتقارير المبيعات
- تصدير CSV ونسخة احتياطية
- تطبيق أندرويد بتحديثات من `update.json`

## التقنيات

- HTML وCSS وJavaScript
- Firebase (Auth وFirestore)
- Cloudflare Workers

## الملفات

| الملف | الوظيفة |
| --- | --- |
| `index.html` | لوحة الإدارة |
| `dl/` | ملفات APK |
| `update.json` | بيانات آخر تحديث للتطبيق |

## التشغيل

موقع ثابت من غير خطوة build. شغّله من سيرفر محلي:

```bash
npx serve .
```

## مشاريع مرتبطة

- [raqeem](https://github.com/khaledahmed34567/raqeem): المتجر

</div>

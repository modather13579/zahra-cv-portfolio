# موقع السيرة الذاتية لزهرة محمد حقار

موقع سيرة ذاتية احترافي وحديث لزهرة محمد حقار، بائعة متمرسة في مجال الملابس مع مهارات عالية في التعامل مع العملاء والذكاء الاصطناعي.

## 🎯 المميزات

✨ **تصميم احترافي وحديث**
- واجهة مستخدم داكنة أنيقة مع ألوان ذهبية
- تجاوب كامل مع جميع الأجهزة (موبايل، تابلت، ديسكتوب)
- ملاحة سهلة وسلسة
- تأثيرات بصرية جميلة

📱 **أقسام شاملة**
- قسم البطل الرئيسي مع معلومات الاتصال
- الخبرات العملية مع وصف مفصل
- المهارات والكفاءات مع مؤشرات التقدم
- التعليم والدورات التدريبية
- الهوايات والاهتمامات
- معلومات التواصل المباشرة

🤖 **مهارات الذكاء الاصطناعي**
- استخدام أدوات AI لتحسين تجربة العملاء
- تحليل البيانات والتخصيص
- تحسين الكفاءة التشغيلية

## 📁 هيكل المشروع

```
zahra-cv-portfolio/
├── index.html          # الملف الرئيسي (HTML)
├── css/
│   └── style.css       # ملف التصميم (CSS)
├── js/
│   └── script.js       # ملف التفاعلات (JavaScript)
├── images/             # مجلد الصور (اختياري)
└── README.md           # هذا الملف
```

## 🚀 البدء السريع

### الطريقة 1: فتح محلياً
1. انسخ جميع الملفات إلى مجلد على جهازك
2. افتح ملف `index.html` في متصفحك
3. الموقع سيعمل مباشرة!

### الطريقة 2: استخدام خادم محلي (موصى به)

**باستخدام Python:**
```bash
# Python 3
python -m http.server 8000

# أو Python 2
python -m SimpleHTTPServer 8000
```

**باستخدام Node.js:**
```bash
# تثبيت http-server
npm install -g http-server

# تشغيل الخادم
http-server
```

ثم افتح المتصفح على: `http://localhost:8000`

## 📤 نشر على GitHub Pages

### الخطوة 1: إنشاء مستودع جديد

1. اذهب إلى https://github.com/new
2. أدخل اسم المستودع: `zahra-cv-portfolio`
3. اختر **Public** (عام)
4. اضغط **Create repository**

### الخطوة 2: رفع الملفات

**الطريقة الأولى: عبر الويب (الأسهل)**

1. افتح المستودع الجديد
2. اضغط على **Add file** → **Upload files**
3. اسحب وأفلت جميع الملفات:
   - `index.html`
   - مجلد `css` كاملاً
   - مجلد `js` كاملاً
   - مجلد `images` (إن وجد)
4. اضغط **Commit changes**

**الطريقة الثانية: عبر Git (للمتقدمين)**

```bash
# استنساخ المستودع
git clone https://github.com/username/zahra-cv-portfolio.git
cd zahra-cv-portfolio

# نسخ الملفات إلى المجلد
# (انسخ جميع الملفات هنا)

# رفع الملفات
git add .
git commit -m "Initial commit: Professional CV portfolio"
git push -u origin main
```

### الخطوة 3: تفعيل GitHub Pages

1. اذهب إلى **Settings** في المستودع
2. اختر **Pages** من القائمة الجانبية
3. تحت **Build and deployment**:
   - اختر **Branch**: `main`
   - اختر **Folder**: `/ (root)`
4. اضغط **Save**

### الخطوة 4: الوصول للموقع

بعد 2-5 دقائق، سيكون الموقع متاحاً على:

```
https://username.github.io/zahra-cv-portfolio/
```

مثال:
```
https://modather13579.github.io/zahra-cv-portfolio/
```

## ✏️ تخصيص المحتوى

### تعديل المعلومات الشخصية

افتح ملف `index.html` وعدّل:

1. **الاسم والمسمى الوظيفي:**
   ```html
   <h1 class="hero-title">زهرة محمد حقار</h1>
   <p class="hero-subtitle">بائعة متمرسة في مجال الملابس</p>
   ```

2. **معلومات التواصل:**
   ```html
   <a href="tel:+966565830794" class="contact-btn phone">
       <span class="icon">📱</span>
       <span>0565830794</span>
   </a>
   ```

3. **الخبرات والمهارات:**
   ابحث عن الأقسام المناسبة وعدّل المحتوى

### تغيير الألوان

افتح ملف `css/style.css` وعدّل متغيرات CSS:

```css
:root {
    --primary-color: #fbbf24;      /* اللون الأساسي (ذهبي) */
    --dark-bg: #0f0f0f;            /* لون الخلفية الداكنة */
    --text-light: #f5f5f5;         /* لون النص الفاتح */
    --accent-color: #d4af37;       /* لون التأكيد */
}
```

### إضافة صور

1. ضع الصور في مجلد `images`
2. أضفها في `index.html`:
   ```html
   <img src="images/photo.jpg" alt="الوصف">
   ```

## 🔧 تحسينات إضافية

### إضافة أيقونات

استخدم أيقونات Unicode أو Font Awesome:

```html
<!-- Unicode Emoji -->
<span class="icon">📱</span>

<!-- أو Font Awesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
<i class="fas fa-phone"></i>
```

### إضافة نموذج اتصال

يمكنك إضافة نموذج اتصال باستخدام Formspree:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <input type="email" name="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">إرسال</button>
</form>
```

## 📱 التوافق

- ✅ Chrome و Edge (الإصدارات الحديثة)
- ✅ Firefox (الإصدارات الحديثة)
- ✅ Safari (الإصدارات الحديثة)
- ✅ جميع الأجهزة المحمولة

## ⚡ نصائح الأداء

1. **ضغط الصور:** استخدم أدوات مثل TinyPNG
2. **تقليل حجم الملفات:** استخدم أدوات مثل Minify
3. **التخزين المؤقت:** استخدم CDN للموارد الخارجية

## 🐛 استكشاف الأخطاء

### الموقع لا يظهر بشكل صحيح
- تأكد من أن جميع الملفات في المجلد الصحيح
- تحقق من أسماء الملفات (حساسة لحالة الأحرف)
- امسح ذاكرة التخزين المؤقت (Ctrl+Shift+Delete)

### الموقع لا يظهر على GitHub Pages
- تأكد من تفعيل GitHub Pages في الإعدادات
- تحقق من أن الملفات في الفرع `main`
- انتظر 2-5 دقائق للنشر

## 📞 الدعم والمساعدة

للمزيد من المعلومات:
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [HTML/CSS Tutorial](https://www.w3schools.com/)
- [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📄 الترخيص

هذا المشروع مفتوح المصدر ومتاح للاستخدام الحر.

## 🙏 شكر وتقدير

تم بناء هذا الموقع باستخدام أحدث التقنيات والأفضليات في تطوير الويب.

---

**صُنع بإتقان من خلال [منصة UPDO1](https://updo1.nzmly.com/?product=digital) © 2026**

**آخر تحديث:** فبراير 2026

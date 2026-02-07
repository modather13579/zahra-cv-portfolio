# شرح مفصل: نشر الموقع على GitHub Pages 🚀

هذا الملف يشرح خطوة بخطوة كيفية نشر موقع زهرة على GitHub Pages بنفس الطريقة التي شرحها الفيديو.

## ✅ المتطلبات

- حساب GitHub (مجاني)
- متصفح ويب
- الملفات الخاصة بك جاهزة:
  - `index.html`
  - مجلد `css`
  - مجلد `js`
  - مجلد `images` (اختياري)

## 📋 الخطوات

### الخطوة 1️⃣: إنشاء مستودع جديد

1. اذهب إلى https://github.com
2. تأكد من تسجيل الدخول
3. اضغط على **+** في الزاوية العلوية اليمنى
4. اختر **New repository**

![Step 1](https://via.placeholder.com/600x300?text=Step+1)

### الخطوة 2️⃣: ملء بيانات المستودع

في صفحة إنشاء المستودع:

1. **Repository name**: `zahra-cv-portfolio`
   - ⚠️ تأكد من الكتابة الصحيحة

2. **Description** (اختياري):
   - "موقع السيرة الذاتية لزهرة محمد حقار"

3. **Public** ✅
   - اختر Public حتى يكون الموقع متاحاً للجميع

4. **Initialize this repository with:**
   - ❌ لا تختر أي خيار

5. اضغط **Create repository**

### الخطوة 3️⃣: رفع الملفات

#### الطريقة الأولى: السحب والإفلات (الأسهل) ⭐

1. في صفحة المستودع الجديد، ستجد رسالة:
   ```
   "Quick setup — if you've done this kind of thing before"
   ```

2. اضغط على **uploading an existing file**

3. **اسحب وأفلت** جميع الملفات:
   - `index.html`
   - مجلد `css` (كاملاً)
   - مجلد `js` (كاملاً)
   - مجلد `images` (إن وجد)
   - `README.md`

4. في أسفل الصفحة، اضغط **Commit changes**

#### الطريقة الثانية: استخدام Git (للمتقدمين)

```bash
# 1. استنساخ المستودع
git clone https://github.com/username/zahra-cv-portfolio.git
cd zahra-cv-portfolio

# 2. نسخ الملفات إلى المجلد
# (انسخ index.html و css و js و images هنا)

# 3. إضافة الملفات
git add .

# 4. إنشاء commit
git commit -m "Initial commit: Professional CV portfolio for Zahra"

# 5. رفع الملفات
git push -u origin main
```

### الخطوة 4️⃣: تفعيل GitHub Pages

1. اذهب إلى صفحة المستودع
2. اضغط على **Settings** (الإعدادات)

![Settings](https://via.placeholder.com/600x300?text=Settings)

3. من القائمة الجانبية اليسرى، اختر **Pages**

![Pages](https://via.placeholder.com/600x300?text=Pages)

4. تحت **Build and deployment**:
   - **Source**: اختر `Deploy from a branch`
   - **Branch**: اختر `main` من القائمة الأولى
   - **Folder**: اختر `/ (root)` من القائمة الثانية

5. اضغط **Save**

### الخطوة 5️⃣: انتظر النشر ⏳

1. ستظهر رسالة زرقاء تقول:
   ```
   "Your site is live at https://username.github.io/zahra-cv-portfolio/"
   ```

2. قد تستغرق 2-5 دقائق

3. إذا لم تظهر الرسالة، انتظر قليلاً وحدّث الصفحة

### الخطوة 6️⃣: الوصول للموقع ✨

افتح المتصفح واذهب إلى:

```
https://username.github.io/zahra-cv-portfolio/
```

**مثال:**
```
https://modather13579.github.io/zahra-cv-portfolio/
```

## 🔄 تحديث الموقع

إذا أردت تحديث الموقع لاحقاً:

### الطريقة 1: عبر الويب (الأسهل)

1. اذهب إلى المستودع
2. اختر الملف الذي تريد تعديله
3. اضغط على أيقونة التعديل (✏️)
4. عدّل المحتوى
5. اضغط **Commit changes**

### الطريقة 2: استخدام Git

```bash
cd zahra-cv-portfolio

# عدّل الملفات كما تريد

git add .
git commit -m "تحديث: وصف التغييرات"
git push
```

## ⚠️ استكشاف الأخطاء

### المشكلة: الموقع لا يظهر

**الحل:**
1. تأكد من تفعيل GitHub Pages (Settings → Pages)
2. تأكد من أن الملفات في الفرع `main`
3. انتظر 5 دقائق وحدّث الصفحة
4. امسح ذاكرة التخزين المؤقت (Ctrl+Shift+Delete)

### المشكلة: الموقع يظهر لكن بدون تصميم

**الحل:**
1. افتح أدوات المطور (F12)
2. انظر إلى الأخطاء في console
3. تأكد من أن أسماء الملفات صحيحة:
   - `css/style.css` (وليس `CSS/style.css`)
   - `js/script.js` (وليس `JS/script.js`)

### المشكلة: الصور لا تظهر

**الحل:**
1. تأكد من وضع الصور في مجلد `images`
2. استخدم المسار الصحيح:
   ```html
   <img src="images/photo.jpg" alt="الوصف">
   ```
3. تأكد من أن أسماء الصور صحيحة (حساسة لحالة الأحرف)

## 📊 معلومات مفيدة

### رابط الموقع

```
https://[username].github.io/[repository-name]/
```

**مثال:**
- Username: `modather13579`
- Repository: `zahra-cv-portfolio`
- URL: `https://modather13579.github.io/zahra-cv-portfolio/`

### الملفات المطلوبة

| الملف | الموقع | الإلزامي |
|------|--------|---------|
| index.html | الجذر | ✅ نعم |
| style.css | css/ | ✅ نعم |
| script.js | js/ | ✅ نعم |
| images/ | images/ | ❌ لا |

### الفرع الافتراضي

- GitHub Pages يستخدم الفرع `main` افتراضياً
- يمكنك تغييره من Settings → Pages

## 🎯 نصائح مهمة

1. **استخدم أسماء ملفات صغيرة:** `index.html` وليس `Index.html`
2. **لا تضع مسافات في أسماء الملفات:** استخدم `my-file.css` بدلاً من `my file.css`
3. **استخدم الشرطة السفلية أو الواصلة:** `my_file.css` أو `my-file.css`
4. **تأكد من امتداد الملفات:** `.html`, `.css`, `.js`

## 🚀 خطوات سريعة (ملخص)

```
1. إنشاء مستودع جديد على GitHub
2. رفع الملفات (index.html, css/, js/)
3. الذهاب إلى Settings → Pages
4. اختيار Branch: main و Folder: / (root)
5. اضغط Save
6. انتظر 2-5 دقائق
7. افتح الرابط: https://username.github.io/zahra-cv-portfolio/
```

## ✅ قائمة التحقق

- [ ] تم إنشاء حساب GitHub
- [ ] تم إنشاء مستودع جديد (public)
- [ ] تم رفع ملف index.html
- [ ] تم رفع مجلد css
- [ ] تم رفع مجلد js
- [ ] تم تفعيل GitHub Pages
- [ ] تم اختيار Branch: main
- [ ] تم اختيار Folder: / (root)
- [ ] الموقع يعمل بشكل صحيح ✨

---

**هل تحتاج إلى مساعدة؟**
- اقرأ [توثيق GitHub Pages](https://docs.github.com/en/pages)
- اسأل في [GitHub Discussions](https://github.com/discussions)
- ابحث عن الخطأ في [Google](https://google.com)

**صُنع بإتقان من خلال [منصة UPDO1](https://updo1.nzmly.com/?product=digital) © 2026**

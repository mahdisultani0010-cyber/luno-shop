# راه‌اندازی لونو شاپ با بک‌اند واقعی (Firebase)

این نسخه از لونو شاپ به یک دیتابیس واقعی و آنلاین (Firebase Firestore) وصل می‌شود. محصولات و سفارش‌ها واقعاً ذخیره می‌شوند و پنل مدیریت با ایمیل/رمز عبور واقعی محافظت می‌شود. سرویس رایگان Firebase (Spark) برای یک فروشگاه کوچک تا متوسط کافی است و نیازی به کارت اعتباری ندارد.

## مرحله ۱ — ساخت پروژه Firebase
۱. برو به [console.firebase.google.com](https://console.firebase.google.com) و با حساب گوگل وارد شو.
۲. روی «Add project» بزن، یک اسم بده (مثلاً luno-shop) و پروژه رو بساز (Google Analytics اختیاریه، لازم نیست فعالش کنی).

## مرحله ۲ — ساخت اپ وب و گرفتن Config
۱. داخل پروژه، روی آیکون `</>` (Web) بزن تا یک اپ وب اضافه کنی.
۲. یک اسم بده و «Register app» رو بزن.
۳. یک آبجکت `firebaseConfig` نشونت می‌ده که شبیه اینه:
```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "luno-shop-xxxxx.firebaseapp.com",
  projectId: "luno-shop-xxxxx",
  storageBucket: "luno-shop-xxxxx.appspot.com",
  messagingSenderId: "...",
  appId: "..."
};
```
۴. این مقادیر رو کپی کن — الان لازمشون داری.

## مرحله ۳ — جایگذاری Config در فایل index.html
فایل `index.html` رو با یک ادیتور متنی باز کن، دنبال این بخش بگرد (نزدیک ابتدای تگ `<script>` اصلی):
```js
const firebaseConfig = {
  apiKey: "PASTE_YOUR_API_KEY",
  ...
};
```
مقادیرشو با چیزی که از مرحله ۲ کپی کردی جایگزین کن و فایل رو ذخیره کن.

## مرحله ۴ — فعال‌سازی Firestore Database
۱. از منوی سمت راست Firebase Console، برو به **Build → Firestore Database**.
۲. روی «Create database» بزن.
۳. حالت **Production mode** رو انتخاب کن (قوانین امنیتی رو خودمون در مرحله ۶ تنظیم می‌کنیم).
۴. نزدیک‌ترین ریجن رو انتخاب کن (مثلاً `europe-west` یا `asia-south1` — هرکدوم به کاربرات نزدیک‌تره).

## مرحله ۵ — فعال‌سازی Authentication و ساخت کاربر مدیر
۱. برو به **Build → Authentication → Get started**.
۲. تب **Sign-in method** رو باز کن، روی **Email/Password** بزن و فعالش کن.
۳. برو به تب **Users**، روی **Add user** بزن و یک ایمیل و رمز عبور برای خودت (به‌عنوان مدیر فروشگاه) بساز. همین ایمیل/رمز رو برای ورود به پنل مدیریت استفاده می‌کنی.
> می‌تونی همینجا چند مدیر دیگه هم اضافه کنی (مثلاً برای همکارات).

## مرحله ۶ — تنظیم قوانین امنیتی Firestore
برگرد به **Firestore Database → Rules** و کل محتوا رو با این جایگزین کن:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    match /orders/{orderId} {
      allow create: if true;
      allow read, update, delete: if request.auth != null;
    }
  }
}
```
این تنظیمات یعنی:
- همه می‌تونن محصولات رو ببینن (لازم برای صفحه‌ی فروشگاه).
- فقط کاربر لاگین‌شده (مدیر) می‌تونه محصول اضافه/ویرایش/حذف کنه.
- هرکسی می‌تونه سفارش ثبت کنه (بدون نیاز به لاگین، همونطور که باید باشه).
- فقط مدیر می‌تونه سفارش‌ها رو ببینه، وضعیتشون رو تغییر بده یا حذفشون کنه.

روی **Publish** بزن تا اعمال بشه.

## مرحله ۷ — بارگذاری محصولات اولیه
۱. فایل `index.html` رو در مرورگر باز کن (یا بعد از هاست کردن، آدرس سایتت رو باز کن).
۲. از پایین صفحه روی «پنل مدیریت» بزن و با ایمیل/رمزی که در مرحله ۵ ساختی وارد شو.
۳. توی تب «محصولات» دکمه‌ی «بارگذاری ۱۲ محصول نمونه» رو بزن (فقط وقتی دیتابیس خالیه نشون داده می‌شه)، یا مستقیم محصولات خودتو با «+ محصول جدید» اضافه کن.

## مرحله ۸ — هاست کردن سایت
هر کدوم از این گزینه‌ها رو می‌تونی انتخاب کنی:

**گزینه A: Firebase Hosting (رایگان، ساده)**
```
npm install -g firebase-tools
firebase login
firebase init hosting   # پوشه‌ی luno-shop رو به‌عنوان public دایرکتوری انتخاب کن
firebase deploy
```

**گزینه B: هر هاست استاتیک دیگه**
فایل‌های `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png` رو روی هر هاستی (مثلاً Netlify، Vercel، cPanel، یا هر سرور خودت) آپلود کن. نیازی به Node.js یا دیتابیس روی سرور نیست چون همه‌چیز مستقیماً از مرورگر به Firebase وصل می‌شه.

⚠️ فقط دقت کن سایت روی **HTTPS** باشه (اکثر هاست‌ها به‌صورت پیش‌فرض این‌طوریه) — هم برای نصب PWA لازمه، هم Firebase Auth بهش نیاز داره.

## هزینه
پلن رایگان Firebase (Spark) شامل:
- ۵۰ هزار خواندن و ۲۰ هزار نوشتن در روز از Firestore
- نامحدود Authentication

برای یک فروشگاه کوچک تا متوسط این مقدار معمولاً کافیه. اگر ترافیک بالا رفت، Firebase خودش هشدار می‌ده و می‌تونی به پلن Pay-as-you-go (Blaze) ارتقا بدی.

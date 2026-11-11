# سایت شخصی aryankasraee.ir — راهنمای ساده

## این پروژه چیه؟

سایت رزومه/پورتفولیو. با **Astro** ساخته شده، با **Tailwind** استایل خورده، و
هر بار که روی `main` push کنی، **GitHub Actions** خودکار build و روی **GitHub
Pages** منتشرش می‌کنه. دامنه‌ش `aryankasraee.ir`ـه.

## اول چند تا اصطلاح

| اصطلاح | یعنی چی |
|---|---|
| **Astro** | ابزاری که از کامپوننت‌ها یه سایت استاتیک (فقط HTML/CSS) می‌سازه. سریع و بدون سرور |
| **Tailwind CSS** | به‌جای فایل CSS جدا، کلاس‌های آماده مثل `text-lg` رو مستقیم رو HTML می‌ذاری |
| **static site** | سایتی که فقط فایله؛ دیتابیس و backend نداره |
| **GitHub Pages** | هاست رایگان GitHub برای سایت استاتیک |
| **CNAME** | فایلی که به GitHub Pages می‌گه این سایت رو با کدوم دامنه نشون بده |
| **npm ci** | دقیقاً همون نسخه‌های `package-lock.json` رو نصب می‌کنه (برخلاف `npm install` که ممکنه نسخه رو عوض کنه) |

## قدم به قدم اجرا روی مک

### ۱. Node.js نصب کن

```bash
brew install node@22
node -v      # باید v22.x باشه
```

### ۲. repo رو بگیر

```bash
git clone git@github.com:aryankasraee/aryankasraee.github.io.git devportfolio
cd devportfolio
```

### ۳. وابستگی‌ها رو نصب کن

```bash
npm ci
```

### ۴. سایت رو local ببین

```bash
npm run dev
```

مرورگر رو باز کن: <http://localhost:4321>. هر فایلی رو ذخیره کنی، صفحه خودش
refresh می‌شه.

### ۵. محتوا رو عوض کن

تقریباً همه‌ی متن‌های سایت تو **یه فایل**ـه: `src/config.ts`.

- `name`، `title`، `tagline`: بالای صفحه
- `aboutMe`: بخش درباره‌ی من
- `skills`: مهارت‌ها
- `experience`: سوابق کاری
- `projects`: پروژه‌ها (لینک به repoهای GitHub)
- `social`: ایمیل، لینکدین، GitHub

مثلاً برای اضافه کردن پروژه‌ی جدید، یه آیتم به `projects` اضافه کن:

```ts
{
  name: "infra-observability",
  description: "Prometheus, Grafana, Loki and Alertmanager for a real server, deployed with Terraform.",
  link: "https://github.com/aryankasraee/infra-observability",
  skills: ["Terraform", "Prometheus", "Grafana", "Loki"],
},
```

### ۶. قبل از push، build رو تست کن

```bash
npm run build
npm run preview
```

اگه `build` خطا نداد، تو GitHub هم خطا نمی‌ده.

### ۷. منتشر کن

```bash
git checkout -b update-content
git add -A
git commit -m "content: add infra-observability project"
git push -u origin update-content
```

بعد روی GitHub یه Pull Request بساز و merge کن. وقتی رفت روی `main`،
تب **Actions** رو ببین؛ چند دقیقه بعد سایت آپدیت شده.

## اگه خراب شد

| مشکل | راه حل |
|---|---|
| `npm ci` خطا می‌ده | نسخه‌ی Node رو چک کن (`node -v` باید 22 باشه) |
| سایت local درسته ولی روی دامنه آپدیت نشده | تب Actions رو ببین. اگه قرمزه، لاگ مرحله‌ی Build رو بخون |
| دامنه باز نمی‌شه | تو Settings → Pages ببین دامنه همون `aryankasraee.ir`ـه و DNS به GitHub Pages اشاره می‌کنه |

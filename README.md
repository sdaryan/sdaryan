<img src="assets/header.svg" width="100%" alt="Siavash Kordi Darian | Python tools for production data and Persian text">
<div dir="rtl" lang="fa">
<h1>سیاوش کردی داریان</h1>
<p>بخش مهمی از کار من از یک فایل اکسل شروع می‌شود؛ جایی که داده هست، اما جواب سؤال هنوز پیدا نیست. مثلاً می‌خواهیم بدانیم در تولید یک بچ دقیقاً چه موادی مصرف شده، یا تولید یک مرکز کاری نسبت به هفتهٔ قبل چه تغییری کرده است. با پایتون ابزارهایی می‌سازم که این فاصله را کوتاه کنند. بخش دیگری از کارم به متن مربوط است: ویرایش فارسی و بیرون کشیدن محتوای قابل‌استفاده از سندها.</p>
<h2>تولید و ردیابی مواد</h2>
<h3><a href="https://github.com/sdaryan/Trace-Report">ردیابی مصرف مواد | Trace Report</a></h3>
<p>وقتی عدد کل مصرف یک ماده را داریم، سؤال بعدی این است: از کدام بچ و در کدام مرکز کاری مصرف شده؟ این ابزار پاسخ را در یک فایل اکسل جداگانه می‌دهد. می‌شود جزئیات مصرف را دید، جمع هر ماده را بررسی کرد و مصرف اقلام نیمه‌ساخته را به تفکیک بچ خواند؛ فایل خام هم دست‌نخورده می‌ماند.</p>
<p align="center"><a href="https://github.com/sdaryan/Trace-Report"><img src="assets/trace.svg" width="850" alt="ردیابی مصرف مواد | Trace Report — تصویر پروژه"></a></p>
<h3><a href="https://github.com/sdaryan/Rahkaran-Weekly-Matrix">گزارش هفتگی و ماهانهٔ تولید | Weekly Matrix</a></h3>
<p>برای مقایسهٔ تولید دو هفته، لازم نیست هر بار جدول‌های اکسل را از نو بچینیم. این ابزار رکوردهای یک سال شمسی را بر اساس مرکز کاری و کد کالا مرتب می‌کند و جدول‌های تعداد و درصد را کنار هم می‌گذارد. دو جدول محوری مستقل هم برای بررسی جزئیات در همان فایل قرار می‌گیرد.</p>
<p align="center"><a href="https://github.com/sdaryan/Rahkaran-Weekly-Matrix"><img src="assets/weekly.svg" width="850" alt="گزارش هفتگی و ماهانهٔ تولید | Weekly Matrix — تصویر پروژه"></a></p>
<h3><a href="https://github.com/sdaryan/rahkaran-trace-material-features">ردیابی چندسطحی بچ در راهکاران</a></h3>
<p>در Trace Report نقطهٔ شروع یک ماده است؛ اینجا می‌توان از یک بچِ محصول نهایی شروع کرد و به مواد مصرفی آن رسید. ابزار، خروجی اکسلِ گزارش «محاسبات بچ‌های مصرف‌شده (چندسطحی)» را می‌خواند و برای هر محصول و بچ یک درخت جدا می‌سازد. اگر تاریخ انقضا یا شمارهٔ کیفی در فایل آمده باشد، آن را هم کنار اطلاعات بچ نشان می‌دهد. برای این کار اتصال مستقیم به راهکاران لازم نیست.</p>
<p align="center"><a href="https://github.com/sdaryan/rahkaran-trace-material-features"><img src="assets/batch.webp" width="850" alt="ردیابی چندسطحی بچ در راهکاران — تصویر پروژه"></a></p>
<h2>زبان فارسی و ابزارهای اسناد</h2>
<h3><a href="https://github.com/sdaryan/farsi-text">ویرایش متن فارسی | Farsi Text</a></h3>
<p>گاهی یک جمله از نظر دستوری درست است، اما شبیه حرف نویسنده نیست. این مهارت برای همین بخش از ویرایش طراحی شده است: چند بازنویسی با حفظ معنا پیشنهاد می‌دهد و توضیح می‌دهد چرا یک عبارت تغییر کرده است. انتخاب لحن نهایی با نویسنده می‌ماند.</p>
<p align="center"><a href="https://github.com/sdaryan/farsi-text"><img src="assets/editing.webp" width="850" alt="ویرایش متن فارسی | Farsi Text — تصویر پروژه"></a></p>
<h3><a href="https://github.com/sdaryan/offline-docs-to-markdown">تبدیل آفلاین اسناد به Markdown</a></h3>
<p>وقتی متن یک ارائه را لازم داریم، کپی‌کردن تک‌تک اسلایدها راه خوبی نیست. این ابزار در ویندوز فایل را روی همان رایانه تبدیل می‌کند: متن پاورپوینت به ترتیب اسلایدها می‌آید، جدول‌ها حفظ می‌شوند و تصویرها کنار گذاشته می‌شوند. برای استفاده از نسخهٔ آماده، نصب پایتون لازم نیست.</p>
<p align="center"><a href="https://github.com/sdaryan/offline-docs-to-markdown"><img src="assets/offline.png" width="600" alt="تبدیل آفلاین اسناد به Markdown — تصویر پروژه"></a></p>
<h2>تمرین‌ها و یادداشت‌های کدنویسی</h2>
<p>کنار این پروژه‌ها، <a href="https://github.com/sdaryan/Code-Examples-for-Beginners.">مثال‌های پایتون برای شروع برنامه‌نویسی</a> و <a href="https://github.com/sdaryan/golang_maktabkhooneh">تمرین‌های دورهٔ Go</a> را هم در گیت‌هاب نگه می‌دارم.</p>
</div>
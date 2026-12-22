# میرے ڈرامے

## کمپیوٹر پر چلانا
1. nodejs.org سے Node.js (18 یا نیا) انسٹال کریں۔
2. فولڈر میں ٹرمینل کھول کر (Mac/Linux):
   `ADMIN_PASS='اپنا-مضبوط-پاسورڈ' npm start`
   Windows PowerShell:
   `$env:ADMIN_PASS='your-strong-password'; npm start`
3. براؤزر میں http://localhost:3000 کھولیں، یوزر نیم `admin`۔

AI کے لیے `ANTHROPIC_API_KEY` بھی سیٹ کریں (یہ الگ سے پیڈ سروس ہے)۔ کلید کبھی GitHub پر نہ ڈالیں۔

## GitHub
نئی **Private** ریپو بنائیں اور یہ ساری فائلیں اپلوڈ کر دیں۔

## لوگوں کے فون تک پہنچانا
GitHub صرف کوڈ رکھتا ہے، سرور نہیں چلاتا۔ Node ہوسٹنگ لیں جس میں HTTPS اور مستقل ڈسک ہو
(ورنہ اکاؤنٹس مٹ سکتے ہیں)۔ `DATA_FILE` اس ڈسک پر رکھیں۔
- Android: Chrome میں لنک کھولیں، مینو > Add to Home screen
- iPhone: Safari میں Share > Add to Home Screen

## حدود
- ویڈیو لنک لاگ ان یوزر کاپی کر سکتا ہے۔ مکمل حفاظت کے لیے signed links والی ویڈیو ہوسٹنگ لیں۔
- براؤزر کا ڈیٹا مٹانے پر ایڈمن کو "فون بدلیں" دبانا ہوگا۔
- ہزاروں یوزرز کے لیے اصلی ڈیٹابیس لگائیں۔

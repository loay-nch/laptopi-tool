# laptopi-tool
Portable Windows 10/11 deployment &amp; maintenance toolkit (PowerShell 5.1 + WPF) — silent batch installs, SHA-256 verification, Dry-Run preview, Office/SDI media, and rotating logs by Waqd Studio.
# LAPTOPI TOOL

أداة محمولة لإدارة وتثبيت البرامج والتعريفات وصيانة أجهزة Windows 10 / 11 مبنية بـ **PowerShell 5.1 + WPF XAML**، موجهة للفنيين ومراكز الدعم الفني والعمل من فلاشة USB دون تثبيت.

## أبرز المزايا
* **مكتبة برامج وقوائم دفع (Batch Queue):** إضافة ملفات `.exe` و`.msi` (مع دعم السحب والإفلات)، ترتيب التنفيذ، وتفعيل/تعطيل العناصر.
* **مفاتيح تثبيت صامتة ذكية:** مطابقة تلقائية عبر `Data\switches.json` مع دعم التعديل اليدوي ووضع `Manual` / `Silent`.
* **معاينة Dry-Run وإلغاء فوري:** مراجعة الأوامر الفعلية قبل التنفيذ وإيقاف الطابور عند الحاجة.
* **تحقق سلامة الملفات:** حساب وحفظ بصمات `SHA-256` والتحقق منها قبل التثبيت.
* **توافق USB ومسارات نسبية:** تحويل المسارات الداخلية تلقائياً وتدقيق يحدد الملفات الخارجية أو المفقودة.
* **إدارة Office وSDI:** ربط وإقلاع/تركيب وسائط Microsoft Office وSnappy Driver Installer.
* **معلومات النظام والتاريخ والوقت:** تقرير مواصفات سريع مع نسخ/تصدير، مزامنة `w32time`، وضبط التقويم (مع تسجيل ملاحظات توافق `NLS` / Registry).
* **سجلات وتاريخ عمليات:** سجل `Logs\pcdexter.log` بتدوير تلقائي عند تجاوز `2 MB`، وسجل عمليات قابل للبحث والتصدير، ونسخ/استعادة للإعدادات.

## هيكل المجلدات
```text
LAPTOPI TOOL/
├── START.bat
├── PCDEXTER.ps1
├── README.txt
├── Data/
│   ├── pcdexter.json
│   └── switches.json
├── UI/
│   └── MainWindow.xaml
├── Drivers/SDI/
├── Office/
├── History/
├── Backups/
└── Logs/

# إضافة REPENTOGON (الإصدار `1.0.12e` — لنسخة Repentance الأصلية `v1.7.9b`)

> [!IMPORTANT]
> **تحديد النسخة المتوافقة | Version Compatibility:**
> - هذا الأرشيف (`REPENTOGON 1.0.12e`) مخصّص لنسخة **Repentance الأصلية (`v1.7.9b.J835` — بدون إضافة `Repentance+`)**.
> - إذا كنت تلعب بإضافة **`Repentance+`** مفعّلة، حمّل المشغّل الحديث من الموقع الرسمي: https://repentogon.com
> - إذا كنت تستخدم **مود دليل الأقفال والتحديات (`F7`) `v1.1.0`** في وضع التصفح فقط، فلا يُشترط تثبيت `REPENTOGON` — لكنه **اختياري وموصى به** لمن يريد تتبع ملف الحفظ تلقائياً وفتح القائمة من القائمة الرئيسية.

---

## التحميل المباشر | Direct Download
- **الأرشيف النظيف والمفحوص (`REPENTOGON-1.0.12e.zip` — `4,107,746` بايت):**  
  https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON-1.0.12e.zip
- **ملف التحقق (`SHA-256`):**  
  [`REPENTOGON-1.0.12e.sha256.txt`](REPENTOGON-1.0.12e.sha256.txt)

---

## التحقق الأمني وسلامة الملفات | Security & Integrity Audit

هذه النسخة هي الأرشيف الرسمي الأصلي غير المعدّل الصادر من فريق **`TeamREPENTOGON/REPENTOGON`** (الإصدار `1.0.12e` بتاريخ `2024-11-03`، مفتوح المصدر برخصة **`GPL-2.0`**):
- **المصدر الرسمي الأم (Upstream Release):**  
  https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12e
- **البصمة الرسمية للـ ZIP (`SHA-256` — مطابقة `100%` لملف `hash.txt` الرسمي):**  
  ```text
  13cb8cd2ef72a5b11dcc67615215386d270f723f68808567db807d40063f5861
  ```
- **نتيجة الفحص الأمني والتدقيق:**
  - **Windows Defender (`MpCmdRun.exe -ScanType 3`):** **0 تهديدات (`found no threats`)** سواء للملف المضغوط أو لجميع الملفات الـ `37` بعد فك الضغط.
  - **محتوى الأرشيف:** `37` ملفاً نظيفاً فقط (DLLs وملفات Lua/Shaders/UI/Fonts)، مع **0 ملفات تنفيذية أو سكربتات تشغيل تلقائي** (`.exe`, `.bat`, `.cmd`, `.ps1`, `.vbs`, `.scr`, `.msi`).
  - **تنويه تقني:** بعض مضادات الفيروسات قد ترفع أحياناً إنذاراً كاذباً (False Positive) لأن `dsound.dll` يحقن `zhlREPENTOGON.dll` في ذاكرة اللعبة لتوسيع برمجة المودات — مطابقة بصمة `SHA-256` أدناه تثبت أن الملفات تطابق الإصدار الرسمي مفتوح المصدر تماماً دون أي تعديل.

### التحقق من الملف على جهازك (PowerShell):
```powershell
(Get-FileHash -Algorithm SHA256 .\REPENTOGON-1.0.12e.zip).Hash.ToLower()
```
يجب أن يطابق الناتج تماماً:
`13cb8cd2ef72a5b11dcc67615215386d270f723f68808567db807d40063f5861`

### بصمات ملفات الـ DLL الخمسة (PE صالحة ومفحوصة):

| الملف (`File`) | الحجم (`Bytes`) | البصمة (`SHA-256`) |
|---|---:|---|
| `dsound.dll` | 589,512 | `5b793b16bd53d2475c32404060c11cecf8b438794815b7967ab2680bb4517556` |
| `freetype.dll` | 580,296 | `f3f3fba186e58e16c122a624b3a6c72bf42b71c36d99b9fdafd8507f9eaa8f70` |
| `libzhl.dll` | 942,792 | `28d252671ce5928a1a3b60e62996c4a12a20efef85beed425ab234290864247a` |
| `Lua5.4.dll` | 213,696 | `946b29f389fe2da94fd0eae858cf07a5fcf45046332034b195d1e9c773373c76` |
| `zhlREPENTOGON.dll` | 2,800,336 | `9c33e6f637281d87f4ace6d56fcf7878f3a35a5c808357f89495cc36063b7235` |

---

## طريقة التثبيت | Installation (Standard Repentance)
1. تأكد أن اللعبة مغلقة تماماً، وأن إضافة **`Repentance+`** غير مفعّلة في Steam (`Properties -> DLC` ← أزل علامة الصح من `Repentance+`).
2. حمّل ملف **`REPENTOGON-1.0.12e.zip`** من الرابط أعلاه.
3. فك محتويات الملف المضغوط مباشرة داخل مجلد اللعبة الرئيسي (المجلد الذي يحتوي على `isaac-ng.exe`)، مثلاً:  
   `...\SteamLibrary\steamapps\common\The Binding of Isaac Rebirth\`
4. شغّل اللعبة بشكل طبيعي من Steam — ستظهر قائمة `REPENTOGON` في أعلى الشاشة عند القائمة الرئيسية.

## طريقة الإزالة | Clean Uninstall
لإزالة الإضافة والعودة للعبة الأصلية دون المساس بملفات الحفظ، احذف فقط الملفات والمجلدات التالية من مجلد اللعبة:
- الملفات في الجذر: `dsound.dll`, `dsound.ini`, `dsound.log`, `freetype.dll`, `libzhl.dll`, `Lua5.4.dll`, `zhlREPENTOGON.dll`, `rgon_changelog.txt`, `repentogon.log`, `zhl.log`
- المجلدات: `resources-repentogon/`, `resources/scripts/repentogon_extras/`, `resources/scripts/repentogon_tests/`
- وملفات السكربتات المضافة داخل `resources/scripts/`: `enums_ex.lua`, `main_ex.lua`, `pysireffer.py`

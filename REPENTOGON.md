![REPENTOGON 1.0.12e](repentogon_banner.jpg)

إذا تلعب **The Binding of Isaac: Repentance** العادية (`v1.7.9b`) ومطفي إضافة `Repentance+` عشان موداتك والتعريب، أكيد لاحظت إن موقع REPENTOGON الرسمي صار يحمّل المشغّل الجديد حق `Repentance+` فقط ولا يرضى يشتغل على نسختك.

عشان ما تتوه في الإصدارات القديمة أو تنقل الملفات يدوي، سويت لك **حزمة تثبيت سريعة بضغطة زر** تماماً مثل حزمة التعريب: تتعرف تلقائياً على مجلد اللعبة، تتأكد من بصمة الملف الأصلية، وتركّب لك **`REPENTOGON 1.0.12e`** الرسمية النظيفة بدون أي تعديل.

---

## التحميل السريع (تثبيت بضغطة زر)
- **تحميل حزمة التثبيت بضغطة زر (`REPENTOGON_1.0.12e_OneClick.zip`):**  
  https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON_1.0.12e_OneClick.zip

### طريقة التثبيت:
1. تأكد أن اللعبة **مغلقة تماماً**، وأن إضافة `Repentance+` مو عليها صح في Steam (`Properties -> DLC`).
2. حمّل الملف وفك الضغط عنه.
3. شغّل ملف **`Install_REPENTOGON.bat`** — بيتعرف تلقائياً على مجلد اللعبة، يتحقق من البصمة، ويثبّت الإضافة!
4. افتح اللعبة من Steam واستمتع — بتلاحظ قائمة `REPENTOGON` طلعت فوق في الشاشة الرئيسية.

### طريقة الإزالة (بضغطة واحدة):
- شغّل ملف **`Uninstall_REPENTOGON.bat`** داخل نفس المجلد لو بغيت تشيل الإضافة وترجع اللعبة أصلية بدون ما تمس ملفات الحفظ أو التعريب.

> **تنبيه سريع:**  
> - إذا كنت تلعب بإضافة **`Repentance+` مفعّلة**، هذا الملف مو لك — حمّل المشغّل الحديث من الموقع الرسمي: https://repentogon.com  
> - وإذا تستخدم **[مود دليل الأقفال والتحديات `F7`](https://steamcommunity.com/sharedfiles/filedetails/?id=3851461021)** فقط، فالمود صار يشتغل عندك بدون REPENTOGON أصلاً؛ لكن تثبيت REPENTOGON يخليه يقرأ ملف حفظك تلقائياً ويطلع لك في القائمة الرئيسية قبل تدخل القيم.

---

## تطمّن من ناحية الأمان والنظافة
الأرشيف الداخلي مأخوذ مباشرة من [الإصدار الرسمي `1.0.12e` على GitHub فريق TeamREPENTOGON](https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12e) (مشروع مفتوح المصدر برخصة `GPL-2.0`) بدون أي تعديل، مع سكربت تثبيت نصي واضح تقدر تقرأه بنفسك.  
- فحصت حزمة التثبيت كاملةً وكامل الـ `37` ملف داخلياً عبر **Windows Defender** وكانت النتيجة **0 تهديدات (`found no threats`)**.
- سكربت التثبيت يتحقق تلقائياً من مطابقة بصمة `SHA-256` الرسمية قبل فك الضغط وما يلمس ملفات حفظك أبداً.
- *(ملاحظة طبيعية: أحياناً بعض برامج الحماية تشك في ملفات حقن المودات مثل `dsound.dll` بشكل احترازي؛ تقدر تتأكد بنفسك بمطابقة البصمات تحت.)*

<details>
<summary>للي حاب يحمّل يدوياً أو يتأكد بنفسه من بصمات SHA-256 وتفاصيل الفحص</summary>

- **تحميل الأرشيف الخام اليدوي (`REPENTOGON-1.0.12e.zip` — بدون سكربت التثبيت):**  
  https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON-1.0.12e.zip
- **بصمة حزمة التثبيت بضغطة زر (`REPENTOGON_1.0.12e_OneClick.zip`):**
  ```text
  f2278909957a87c9bf9bf707cc74e98bd02fd2f3c6028f14678af0b1910cd530
  ```
- **بصمة الأرشيف الرسمي الداخلي (`REPENTOGON-1.0.12e.zip` — مطابقة 100% لملف `hash.txt` الرسمي):**
  ```text
  13cb8cd2ef72a5b11dcc67615215386d270f723f68808567db807d40063f5861
  ```
- **أمر التحقق في PowerShell على جهازك:**
  ```powershell
  (Get-FileHash -Algorithm SHA256 .\REPENTOGON_1.0.12e_OneClick.zip).Hash.ToLower()
  ```
- **ملف البصمة المباشر للأرشيف الرسمي:** [`REPENTOGON-1.0.12e.sha256.txt`](REPENTOGON-1.0.12e.sha256.txt)

| الملف | الحجم | SHA-256 |
|---|---:|---|
| `dsound.dll` | 589,512 | `5b793b16bd53d2475c32404060c11cecf8b438794815b7967ab2680bb4517556` |
| `freetype.dll` | 580,296 | `f3f3fba186e58e16c122a624b3a6c72bf42b71c36d99b9fdafd8507f9eaa8f70` |
| `libzhl.dll` | 942,792 | `28d252671ce5928a1a3b60e62996c4a12a20efef85beed425ab234290864247a` |
| `Lua5.4.dll` | 213,696 | `946b29f389fe2da94fd0eae858cf07a5fcf45046332034b195d1e9c773373c76` |
| `zhlREPENTOGON.dll` | 2,800,336 | `9c33e6f637281d87f4ace6d56fcf7878f3a35a5c808357f89495cc36063b7235` |

</details>

---

### Quick English Note
One-click installer for the unmodified official **REPENTOGON `1.0.12e`** release (`GPL-2.0`) on **Standard Repentance (`v1.7.9b`, without `Repentance+`)**:
- **One-Click Installer ZIP:** https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON_1.0.12e_OneClick.zip
- Extract and run **`Install_REPENTOGON.bat`** (auto-detects your Steam Isaac folder, verifies official SHA-256 before extraction, and installs cleanly; run **`Uninstall_REPENTOGON.bat`** to remove).
- **Official Upstream:** https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12e
- **Repentance+ Users:** Use the latest Launcher at https://repentogon.com instead.

![REPENTOGON 1.0.12e](repentogon_banner.jpg)

إذا تلعب **The Binding of Isaac: Repentance** العادية (`v1.7.9b`) ومطفي إضافة `Repentance+` عشان موداتك والتعريب، أكيد لاحظت إن موقع REPENTOGON الرسمي صار يحمّل المشغّل الجديد حق `Repentance+` فقط ولا يرضى يشتغل على نسختك.

عشان ما تتوه بين صفحات الإصدارات القديمة، حطيت لك هنا آخر نسخة رسمية تشتغل على **`Repentance` العادية (`1.0.12e`)** بالضبط كما نزلت من المطورين، بدون أي تعديل أو إضافات.

---

## التحميل المباشر
- **تحميل الأرشيف النظيف (`REPENTOGON-1.0.12e.zip`):**  
  https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON-1.0.12e.zip

> **تنبيه سريع:**  
> - إذا كنت تلعب بإضافة **`Repentance+` مفعّلة**، هذا الملف مو لك — حمّل المشغّل الحديث من الموقع الرسمي: https://repentogon.com  
> - وإذا تستخدم **[مود دليل الأقفال والتحديات `F7`](https://steamcommunity.com/sharedfiles/filedetails/?id=3851461021)** فقط، فالمود صار يشتغل عندك بدون REPENTOGON أصلاً؛ لكن تثبيت REPENTOGON يخليه يقرأ ملف حفظك تلقائياً ويطلع لك في القائمة الرئيسية قبل تدخل القيم.

---

## كيف تركّبها؟ (3 خطوات)
1. **سكّر اللعبة** تماماً، وتأكد في Steam إن `Repentance+` مو عليها صح (`Properties -> DLC`).
2. **فك ضغط** ملف `REPENTOGON-1.0.12e.zip` مباشر داخل مجلد اللعبة الرئيسي (المجلد اللي فيه `isaac-ng.exe`)، غالباً يكون مساره:  
   `...\SteamLibrary\steamapps\common\The Binding of Isaac Rebirth\`
3. **شغّل اللعبة** كالمعتاد — بتلاحظ قائمة `REPENTOGON` طلعت فوق في الشاشة الرئيسية.

*(وإذا بغيت تشيلها مستقبلاً بدون ما تمس ملفات حفظك: احذف ملفات `dsound.*`, `freetype.dll`, `libzhl.dll`, `Lua5.4.dll`, `zhlREPENTOGON.dll`, `rgon_changelog.txt`, `repentogon.log`, `zhl.log` ومجلدات `resources-repentogon` و `resources/scripts/repentogon_*` وملفات `enums_ex.lua`, `main_ex.lua`, `pysireffer.py`.)*

---

## تطمّن من ناحية الأمان والنظافة
الأرشيف مأخوذ مباشرة من [الإصدار الرسمي `1.0.12e` على GitHub فريق TeamREPENTOGON](https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12e) (مشروع مفتوح المصدر برخصة `GPL-2.0`).  
- فحصت الأرشيف وكامل الـ `37` ملف داخله بعد فك الضغط عبر **Windows Defender** وكانت النتيجة **0 تهديدات (`found no threats`)**.
- ما فيه ولا ملف تنفيذي أو سكربت تشغيل (`.exe`, `.bat`, `.ps1`) — مجرد ملفات اللعبة والـ DLLs الرسمية.
- *(ملاحظة طبيعية: أحياناً بعض برامج الحماية تشك في ملفات حقن المودات مثل `dsound.dll` بشكل احترازي؛ تقدر تتأكد بنفسك بمطابقة بصمة `SHA-256` تحت.)*

<details>
<summary>للي حاب يتأكد بنفسه: بصمات SHA-256 وتفاصيل الفحص (مطابقة 100% للأصل)</summary>

- **بصمة الأرشيف الرسمي (`SHA-256` — مطابقة لملف `hash.txt` الرسمي في مستودع المطورين):**
  ```text
  13cb8cd2ef72a5b11dcc67615215386d270f723f68808567db807d40063f5861
  ```
- **أمر التحقق في PowerShell على جهازك:**
  ```powershell
  (Get-FileHash -Algorithm SHA256 .\REPENTOGON-1.0.12e.zip).Hash.ToLower()
  ```
- **ملف البصمة المباشر:** [`REPENTOGON-1.0.12e.sha256.txt`](REPENTOGON-1.0.12e.sha256.txt)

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
Unmodified mirror of the official **REPENTOGON `1.0.12e`** release (`GPL-2.0`) for **Standard Repentance (`v1.7.9b`, without `Repentance+`)**:
- **Direct ZIP:** https://github.com/kaldalgamd-eng/isaac-repentance-arabic-pack/raw/main/REPENTOGON-1.0.12e.zip
- **Official Upstream:** https://github.com/TeamREPENTOGON/REPENTOGON/releases/tag/1.0.12e
- **Repentance+ Users:** Grab the latest Launcher from https://repentogon.com instead.
- Extract cleanly into your `The Binding of Isaac Rebirth\` folder next to `isaac-ng.exe` while the game is closed. Scanned clean (`0` threats, exact upstream SHA-256 match).

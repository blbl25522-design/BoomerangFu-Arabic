# Boomerang Fu — التعريب الكامل (Arabic translation)

مود يضيف **اللغة العربية** إلى لعبة **Boomerang Fu** (نسخة ستيم على الكمبيوتر).
Unofficial BepInEx 5 mod that adds Arabic as a full game language.

![الإعدادات بالعربي](docs/options_ar.webp)

| | |
| --- | --- |
| ![طور اللعب](docs/matchsettings_ar.webp) | ![اختيار الشخصيات](docs/lobby_ar.webp) |

## ماذا يعرّب؟

- القائمة الرئيسية والإعدادات كلها (الرسومات، الصوت، التحكم، اللغة).
- أطوار اللعب وقوانين المباراة.
- أسماء الشخصيات والقدرات.
- أثناء اللعب: "استعد"، "انطلق"، رسائل القتل، قائمة الإيقاف المؤقت.
- نهاية المباراة: اسم الفائز والجوائز.
- أسماء فريق العمل (Credits) تبقى بالإنجليزي.

الكتابة من اليمين لليسار بحروف متصلة، والنصوص الطويلة تنقسم على سطرين بالترتيب الصحيح.
الخط هو Segoe UI العريض الموجود في ويندوز، فلا يحتاج تحميل خط.

## التثبيت

1. يجب أن يكون **BepInEx 5** مثبتاً في مجلد اللعبة.
   - إذا كان عندك مود [Players8 / HideSeekPlus](https://github.com/blbl25522-design/BoomerangFu-Mods) فهو موجود معه.
   - أو حمّله من [BepInEx releases](https://github.com/BepInEx/BepInEx/releases) (نسخة 5.4، x64) وفك ضغطه في مجلد اللعبة.
2. حمّل `ArabicBF_v1.0.0.zip` من صفحة **[Releases](../../releases)** وفك ضغطه في مجلد اللعبة.
   للوصول للمجلد: ستيم ← كليك يمين على اللعبة ← Manage ← Browse local files.
3. شغّل اللعبة: **Options ← Language ← العربية**.

للحذف: احذف مجلد `BepInEx\plugins\ArabicBF`.

## تعديل الترجمة

الترجمة كلها في ملف `ar.tsv` (داخل `BepInEx\plugins\ArabicBF`):
كل سطر = اسم النص ثم مسافة Tab ثم الترجمة. `\n` تعني سطراً جديداً.
عدّله بأي محرر نصوص واحفظه بترميز UTF-8، ثم أعد تشغيل اللعبة. التصحيحات مرحّب بها عبر Pull Request.

لتغيير الخط: `BepInEx\config\com.local.boomerangfu.arabic.cfg` ← `FontFiles`.

---

## English

- Adds an **"العربية"** entry to Options > Language and translates all 432 game texts (382 translated; credits names stay in English).
- Right-to-left text with joined letters (I2 Localization's Arabic fixer), multi-line texts keep the correct line order.
- Font: Windows Segoe UI Bold, added at runtime as a TextMeshPro fallback font.
- Install: BepInEx 5 + extract `ArabicBF_v1.0.0.zip` into the game folder.
- Translations: `ar.tsv` (key, TAB, text).

### Build from source

Requires the .NET SDK and the game with BepInEx installed.

```
dotnet build ArabicBF/ArabicBF.csproj -c Release -p:GamePath="C:\path\to\Boomerang Fu"
```

The build copies `ArabicBF.dll` and `ar.tsv` into `BepInEx\plugins\ArabicBF`. No game files are included in this repository.

## Credits

- Made with [BepInEx](https://github.com/BepInEx/BepInEx) and [HarmonyX](https://github.com/BepInEx/HarmonyX).
- Written with help from Claude (AI).
- Boomerang Fu © Cranky Watermelon. This is an unofficial fan translation.

License: MIT

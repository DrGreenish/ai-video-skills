# مكتبة مهارات الفيديو · AI Video Skills Library

مهارات موشن جرافيك وصوت وفحص فيديو، مكتوبة للمساعد الذكي (Claude Code / Codex وأمثاله)، تُنسخ في مجلد المهارات فينفّذها.
A small library of motion-graphics, sound and video-QA skills written for an AI coding assistant.

**الصفحة / The page:** https://drgreenish.github.io/ai-video-skills/

## المهارات المنشورة / Published skills

| المهارة | Skill | القسم | الترخيص | الملف |
|---|---|---|---|---|
| تمرير الصوت | `sound-effects` | صوت | MIT + CC0 sounds | [skill-sound-effects.md](skill-sound-effects.md) |
| برول موشن جرافيك | `motion-broll` | موشن جرافيك | MIT | [skill-motion-broll.md](skill-motion-broll.md) |
| شرح منتج — هادئ | `explainer-default` | شرح منتج | MIT | [skill-explainer-default.md](skill-explainer-default.md) |
| شرح منتج — لقطة واحدة | `explainer-engaging` | شرح منتج | MIT | [skill-explainer-engaging.md](skill-explainer-engaging.md) |
| إعلان سريع | `explainer-high-energy` | إعلان | MIT | [skill-explainer-high-energy.md](skill-explainer-high-energy.md) |

الأرشيفان: [sound-effects-kit.zip](sound-effects-kit.zip) (المهارة كاملة + 109 مؤثر صوتي موثّق + السكربتات)، و[extra-skills-kit.zip](extra-skills-kit.zip) (محرك motion-broll + الأنماط الثلاثة + الخطوط).

## الاستخدام / How to use

1. نزّل الأرشيف أو الملف الذي تريده.
2. ضع مجلد المهارة داخل مجلد المهارات عند مساعدك (مثال: `.claude/skills/`)، أو أرفق ملف `.md` في المحادثة واطلب تنفيذ ما فيه.
3. المهارات تحتاج أدوات على جهازك: `ffmpeg`, `python3`, `node`. كل ملف يذكر ما يحتاجه في أوله.

## الترخيص والنسبة / Licence and attribution

- المهارات الخمس من مستودع **[Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics)** — رخصة MIT، حقوق النشر (c) 2026 Bart. النص الكامل في [LICENSE.txt](LICENSE.txt).
- أصوات المكتبة (109 ملفًا): كل ملف موثّق بمصدره ومؤلفه في `manifest.json` أو `LICENSES.md`. **108 ملفًا بترخيص CC0 1.0** (حِزم Kenney ومساهمون من Freesound)، و**ملف واحد (typing) من Mixkit** بترخيص Mixkit المجاني — وليس CC0.
- الخطوط Geist وGeist Mono: SIL Open Font License 1.1. أيقونات Lucide: ISC.
- فكرة تمرير الصوت من **Vox** (@Voxyz_ai)، والنسبة محفوظة كما طلبها صاحب المهارة.

ملاحظة: صفحة المستودع على GitHub تعرض الترخيص كـ «Other» لأن ملف الرخصة يحمل نص MIT ومعه ملاحظة عن الخطوط والأيقونات؛ النص المنشور هنا هو نص MIT كما ورد في المستودع الأصلي.

> Note: GitHub labels the upstream repo "Other" because its licence file appends a font/icon note to the MIT text. The MIT text itself is reproduced in [LICENSE.txt](LICENSE.txt).

## مهارات لم ننشر ملفاتها / Not redistributed

أحد عشر ملفًا من مكتبة Infology Skills لم ننسخ أيًّا منها، لأن ملفاتها لا تذكر ترخيصًا واضحًا (واثنان منها ينصّان صراحة على منع النشر وإعادة التوزيع). أسماءها ووظائفها وروابط مصدرها على الصفحة فقط:

`ghost-editor` · `explainroo` · `avatar-mix` · `slideshow` · `map-route` · `chart-animation` · `motion-art-direction` · `manimce-best-practices` · `video-qa` · `celebration-burst` · `kinetic-type`

هذا المستودع ليس تابعًا لمكتبة Infology Skills ولا يمثّلها، ولا يحتوي على نصوصها أو تصميمها.

## خصوصية / Privacy

لا يوجد في هذا المستودع أي بيانات شخصية أو بيانات طلبة أو حسابات. الملفات مهارات تقنية فقط.
No personal, student or account data is included.

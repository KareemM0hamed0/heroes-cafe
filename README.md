# 🎮 مقهى الأبطال – Heroes Café

لعبة إدارة مقهى ألعاب (Tycoon) بالعربية، تبدأ بجهاز واحد و**12,000 جنيه** وتبني إمبراطوريتك لحد فرع تاني. كود مستقل يشتغل من ملف واحد في المتصفح، من غير أي مكتبات خارجية.

> ملحوظة بصراحة: دي **إعادة بناء ككود مستقل** من نسخة Muse Space الأصلية بنفس الفكرة والمميزات، لأن كود الـSpaces مش بيتصدّر. الحفظ هنا محلي بـ`localStorage` على جهازك، من غير حسابات أو مزامنة أونلاين، والرسومات Canvas 2D أيزومتريك مرسومة برمجيًا بدل الـ3D الأصلية.

## المميزات

- **ابدأ من الصفر:** جهاز كمبيوتر واحد و12,000 جنيه.
- **متجر وتركيب على شبكة:** كمبيوترات جيمنج، بلايستيشن، أركيد، ديكور وإضاءة، وركن مشروبات — اختار وحط على أي بلاطة فاضية، وبيع أي جهاز بنص تمنه.
- **زباين NPC:** بييجوا ويلعبوا ويدفعوا ويقيّموا المكان، والتقييم بيتأثر بالأسعار والراحة والديكور.
- **إدارة كاملة:** أسعار جلسات قابلة للتعديل، موظفين (كاشير / فني صيانة / باريستا) بمرتبات يومية، وتطويرات (إنترنت، كراسي، تكييف).
- **مصاريف يومية حقيقية:** إيجار وكهربا ومرتبات وصيانة، وتقرير نهاية يوم بالصافي.
- **مراحل توسع:** الدور التاني ← غرفة VIP ← قاعة بطولات (بطولة أسبوعية) ← فرع تاني بدخل يومي.
- **مهام ومكافآت**، دورة يوم من 10 صباحًا لمنتصف الليل، سرعات تشغيل ×1/×2/×4 وإيقاف.
- **حفظ تلقائي** على الجهاز، صوت مولّد بالكود مع زر كتم، واجهة عربية RTL باللهجة المصرية، ومتجاوبة مع الموبايل والكمبيوتر.

## التشغيل

افتح `index.html` في أي متصفح حديث — بس كده. أو انشره على GitHub Pages: من إعدادات الريبو **Settings ← Pages** اختار فرع `main`.

## التحكم

- اختار حاجة من المتجر وبعدين دوس على بلاطة فاضية عشان تحطها.
- وضع البيع: دوس على جهاز لبيعه بنص تمنه.
- الأسعار والموظفين والتطويرات من تبويب **الإدارة**، والتوسع من **التوسع**، والمهام من **المهام**.

## التقنيات

HTML + CSS + JavaScript خام، Canvas 2D (أيزومتريك)، WebAudio للصوت، `localStorage` للحفظ. صفر تبعيات خارجية.

---

# 🎮 Heroes Café

An Arabic gaming-café tycoon game. Start with one device and **12,000 EGP** and grow into a second branch. A single self-contained `index.html` — no external libraries.

> Honest note: this is a **standalone rebuild** of the original Muse Space version with the same idea and features, since Space code can't be exported. Saving is local (`localStorage`), with no accounts or online sync, and graphics are programmatic isometric Canvas 2D instead of the original 3D.

## Features

- Buy and place gaming PCs, PlayStations, arcade cabinets, decor, and a drinks corner on a grid; sell anything back at half price.
- NPC customers arrive, play, pay, and rate your café; ratings react to prices, comfort, and decor.
- Set session prices, hire staff (cashier / technician / barista), and buy upgrades (internet, chairs, AC).
- Daily rent, electricity, salaries, and maintenance with an end-of-day report.
- Progression tiers: second floor → VIP room → tournament hall (weekly tournament income) → second branch (daily income).
- Missions with rewards, a 10:00–24:00 day cycle, ×1/×2/×4 speed and pause.
- Auto-save on device, procedural sound with mute, Arabic RTL Egyptian UI, mobile + desktop.

## Run it

Open `index.html` in any modern browser, or publish via GitHub Pages (**Settings → Pages**, branch `main`).

## Tech

Vanilla HTML/CSS/JS, isometric Canvas 2D, WebAudio, `localStorage`. Zero external dependencies.

## Author

**Kareem Mohamed Fawzy** — MIT License, see [LICENSE](LICENSE).

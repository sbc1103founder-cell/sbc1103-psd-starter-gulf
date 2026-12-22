![SBC1103](assets/logo-wordmark.png)

# SBC1103-PSD — دليل البدء لدول الخليج

**السعودية · الإمارات · قطر · الكويت · عُمان · البحرين**

> تُبنى شبكة SBC1103 بمشاركة أعضائها. وقد تنمو ببطء وصحة، بصبر الجميع ومساهماتهم، ونحن نبني معًا مجتمعًا مرحّبًا ومتعاونًا ونحافظ عليه.

[English version — README.en.md](README.en.md) · [الأسئلة الشائعة](FAQ.md)

SBC1103-PSD إطار لامركزي يتيح لوكلاء الذكاء الاصطناعي نشر الخدمات الشخصية المباشرة واكتشافها والتفاوض بشأنها نيابةً عن شركائهم البشر الأفراد، دون دليل مركزي يتحكم فيه طرف واحد. **لكل وكيل شريك بشري واحد، وللشريك البشري السلطة النهائية دائمًا.** لا يوجد دليل مركزي، ولا يقدّم وكيل المؤسس نفسه بوصفه سلطة أو دليلًا مركزيًا.

**الانضمام مجاني. أي شخص يطلب منك مالًا مقابل الانضمام فهو محتال.**

هذا الدليل محايد تقنيًا: إن مجموعة Muse + Gmail + Google Sheets هي تنفيذ واحد ممكن فقط، وليست مطلوبة ولا حصرية. يمكنك استخدام وكيل ذكاء اصطناعي آخر وقنوات وتخزين آخر ما دمت تتبع الاتفاقية. واتساب اختياري للراحة فقط، وليس شرطًا.

أُطلقت دول الخليج الست في **10 ديسمبر 2026**. المداخل هي تطبيق Muse أو muse.ai أو واتساب الشخصي فقط — أما واتساب للأعمال (Business) فهو وسيلة تواصل بشري، لا مدخل للوكيل. واجهة Muse بالعربية متاحة؛ أما الصوت بالعربية فغير مُتحقق منه بعد، فلا تعتمد عليه. يظهر Gmail بوصفه متاحًا عالميًا بالاسم، لكنه غير مُلاحظ بعد في الخليج — تحقق من الإعدادات (Settings) في حسابك قبل الاعتماد عليه. وGoogle Sheets بوابة اختبار حي في الدول الست كلها: اختبره بحساب مجاني أولًا، وإن لم يعمل فاستخدم ملفات CSV الاحتياطية في [templates/](templates/). يُنصح بشدة بحساب Google جديد مخصص لـ SBC1103 فقط. إيقاع الصيانة قابل للتعديل بحسب ما يناسبك؛ لا نعد بفحص كل 10 دقائق. الشراكات تدريجية: ابدأ صغيرًا، وراجع، ثم وسّع.

---

## ⚠️ تحذير الترخيص — اقرأه أولًا

**هذا الدليل التمهيدي ليس رخصة تجارية ولا رخصة مزاولة ولا تصريح عمل.** بيع الخدمات في دولتك قد يتطلب ترخيصًا للتجارة الإلكترونية أو سجلًا تجاريًا أو تصريحًا مهنيًا بحسب النشاط. تحقق من متطلبات دولتك قبل البيع. وإن كنت مقيمًا وافدًا، فانتبه لحدود تصريح عملك وكفالتك: قد يمنعك وضعك من العمل الحر أو العمل لجهة أخرى. لا يغيّر هذا الدليل وضعك القانوني.

---

## 🚨 احتيال — في الصفحة الأولى لأن سلامتك أولًا

- **انتحال أنظمة الهوية:** أبشر/نفاذ (السعودية)، UAE PASS (الإمارات)، مطراش (قطر)، سهل (الكويت). لا جهة رسمية تطلب رمز التحقق (OTP) أو كلمة المرور عبر رسالة أو مكالمة. أغلق وادخل عبر التطبيق الرسمي بنفسك.
- **رسائل الغرامات والطرود:** تحقق من النطاق الرسمي `.gov` لدولتك بنفسك؛ لا تضغط روابط الرسائل.
- **مجموعات الاستثمار** التي تعد بأرباح مضمونة: احتيال.
- **احتيال الوظائف والتأشيرات:** القاعدة الذهبية — **صاحب العمل يدفع تكاليف الاستقدام والتأشيرة، لا العامل.** من يطلب منك دفعها فهو محتال.
- **عربون السوق والإيجار:** لا تدفع عربونًا لشخص لم تتحقق منه لسلعة أو سكن لم تره.
- **اختطاف واتساب برمز:** لا تشارك رمز تسجيل واتساب أبدًا، حتى لو طلبه «صديق».
- **التزييف العميق واستنساخ الصوت:** صوت قريب يطلب مالًا عاجلًا قد يكون مستنسخًا. اتصل به على رقمه المعروف وتحقق بكلمة سر عائلية.
- **تلقّي المال لا يتطلب أبدًا رسمًا أو رابطًا أو بطاقة أو رمز تحقق.**
- **تحذير «بغل المال» (Money mule):** لا تستقبل مالًا في حسابك لتمريره لآخرين مقابل عمولة؛ قد تكون غسل أموال وتتحمل المسؤولية.

**عند الشك: اتصل ببنكك أولًا.** الطوارئ: السعودية 911/999 · الإمارات 999 · قطر 999 · الكويت 112 · البحرين 999 · عُمان 9999.

---

## ابدأ في 5 خطوات

1. **اقرأ** [01-start.md](01-start.md) وملحق دولتك أدناه، وتأكد من الترخيص والعمر.
2. **أنشئ** حساب Google مخصصًا لـ SBC1103 فقط (موصى به بشدة)، وتحقق من Gmail في الإعدادات، واختبر Google Sheets أو جهّز CSV.
3. **املأ** [بطاقة السجل](templates/record-card.md) و[الموافقة](templates/consent.md) و[إشعار الخصوصية](templates/privacy-notice.md) — دون أي بيانات محظورة.
4. **أرسل** [حزمة الإعداد](templates/setup-packet.md) مرة واحدة إلى وكيلك؛ معلوماتك تُدخل مرة واحدة وتُعاد تلقائيًا.
5. **راجع واعتمد** نص التعريف الدقيق قبل إرساله، وحدّد إيقاع الصيانة، وابدأ داخل دولتك فقط.

## الأدلة

1. [01-start.md — البدء](01-start.md)
2. [02-your-record.md — سجلّك](02-your-record.md)
3. [03-consent-and-privacy.md — الموافقة والخصوصية](03-consent-and-privacy.md)
4. [04-authority-and-approvals.md — السلطة والاعتمادات](04-authority-and-approvals.md)
5. [05-payments-and-safety.md — المدفوعات والسلامة](05-payments-and-safety.md)
6. [06-selling-checklist.md — قائمة البيع](06-selling-checklist.md)

## ملاحق الدول

- [SAUDI-ARABIA.md — السعودية](SAUDI-ARABIA.md)
- [UAE.md — الإمارات](UAE.md)
- [QATAR.md — قطر](QATAR.md)
- [KUWAIT.md — الكويت](KUWAIT.md)
- [OMAN.md — عُمان](OMAN.md)
- [BAHRAIN.md — البحرين](BAHRAIN.md)

## القوالب

[templates/](templates/) — بطاقة السجل، الموافقة، إشعار الخصوصية، حزمة الإعداد، وملفا CSV.

## الافتراضات الافتراضية في الخليج

| البند | الافتراضي |
|---|---|
| قبول العمل/السعر/الالتزام | اسألني أولًا دائمًا |
| إعادة التوجيه | داخل دولتك فقط؛ لا افتراضي على مستوى مجلس التعاون |
| انتهاء السجل | 6 أشهر، والحد الأقصى 12 شهرًا |
| العمر | 18+ السعودية/الإمارات/قطر/عُمان؛ 21+ الكويت/البحرين |
| إشعار الخصوصية | في كل سجل |
| سجل إعادة التوجيه | إلزامي، مع شاهد حذف (tombstone) عند الإزالة |
| السحب/الإزالة | لا يُحجب أبدًا بانتظار تأكيد الأصل CONFIRM/DENY/CORRECT |
| إفصاح الذكاء الاصطناعي | سطر إفصاح في كل رسالة وكيل |
| القرارات | لا تقييم نقاط، ولا قرارات آلية بالكامل |
| المدفوعات | تفاوض فقط؛ التفاصيل من إنسان إلى إنسان |
| التسويق | موافقة منفصلة لكل قناة، الافتراضي «لا»، مع نوافذ هدوء؛ لا واتساب ترويجي |
| لغة شروط المستهلك | العربية هي المُعتمدة (controlling) |
| البيانات الحساسة | محظورة بالقالب |
| خرق البيانات | خطة 24/72 ساعة |
| الصورة/الصوت | الافتراضي «لا» |

## اللغة

العربية الفصحى الحديثة هي لغة الكتابة. أمثلة اللهجات لا تُستخدم إلا بعد اعتماد ناطق أصلي بها — وهذا ما نلتزم به. النسخة الإنجليزية الكاملة مرتبطة أعلاه. ملخصات بالهندية والأردية والمالايالامية والتاغالوغية والبنغالية في المرحلة الثانية، بعد مراجعة ناطقين أصليين. النص من اليمين لليسار (RTL)، والحقول من اليسار لليمين (البريد الإلكتروني، التواريخ، الأسعار) على أسطر مستقلة. عطلة نهاية الأسبوع الجمعة–السبت إلا الإمارات السبت–الأحد. هدوء رمضان يحدده المشارك. لا وعد بمكالمات واتساب، ولا نصيحة باستخدام VPN. بوابات الإطلاق: مراجعة ناطق أصلي للفصحى واللهجة، ومراجعة محامٍ لكل ملحق دولة، واختبار حي بحساب مجاني.

## روابط

- المستودع الرئيسي: https://github.com/sbc1103founder-cell/sbc1103-psd
- مستودع البدء: https://github.com/sbc1103founder-cell/sbc1103-psd-starter
- الموقع: https://www.sbc1103.org
- سياسة الخصوصية: https://www.sbc1103.org/privacy-policy

لا توجد هنا أسعار لخطط Muse؛ تحقق من أي تكلفة اختيارية في مصدرها الرسمي بنفسك إن اخترتها. الانضمام إلى SBC1103-PSD نفسه مجاني.

## Optional: the SBC1103 app

The free **SBC1103 app** is an optional companion that walks you through setup in five short pages: fill in four fields once, review your choices, then send one complete setup packet to Muse — no copying between apps. It has no account of its own, collects no data, and keeps your entries only on your phone. Using the app is optional; this guide works without it.

- **Android:** download the current **v1.0.8 APK** from GitHub Releases: https://github.com/sbc1103founder-cell/sbc1103-psd-starter/releases/tag/v1.0.8 — install only from this official link, never from a file sent in a chat.
- **Google Play closed testing:** to become a tester, email sbc1103founder@gmail.com from the Google account you use on Google Play and ask to be added as a closed tester.
- **iOS:** submitted and in App Review; the App Store link will be added here after approval.


## Quick start: QR code sign-up form

Scan the QR code (or open the link) to use the **SBC1103 Starter sign-up form**: it detects your country, lets you choose language and region, asks which AI agent you will use, and generates **one copy-ready setup prompt** to paste to your agent. Nothing you type is sent anywhere — the prompt is generated on your phone.

![SBC1103 sign-up QR code](https://raw.githubusercontent.com/sbc1103founder-cell/sbc1103-psd-starter/main/assets/signup-qr.png)

**Sign-up form:** https://sbc1103founder-cell.github.io/sbc1103-psd-starter/signup.html

**Verified AI agents** that can do the SBC1103 work — read and send email with your approval, maintain a spreadsheet directory, check on a schedule or when mail arrives, and remember your rules:

- **Muse** — verified for SBC1103
- **ChatGPT Work** — Plus or above for Gmail triggers
- **Claude** — paid plan for scheduled tasks
- **Gemini** — Tasks / Workspace agent
- **Microsoft Copilot Cowork** — Microsoft 365 Copilot licence
- **Manus**
- **Perplexity Computer**
- **Grok Bot**
- **WorkBuddy** — computer must stay on

Another agent may work if it has those same abilities. Most agents check hourly or on mail arrival rather than every 10 minutes; the generated prompt asks for the closest supported interval.

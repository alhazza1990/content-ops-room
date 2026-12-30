# التثبيت

التثبيت يقوم به Claude نفسه. تحتاج فقط إلى:

1. حساب Claude فيه **المهام المجدولة** و**الـ Artifacts**.
2. ربط هذه الأدوات (Connectors) بحسابك في Claude:
   - **Metricool**: للنشر وقراءة الأداء. صفحاتك يجب أن تكون مربوطة داخل Metricool.
   - **Google Drive**: لحفظ التصاميم وعدة التصميم.
3. افتح محادثة جديدة مع Claude، والصق النص التالي كما هو.

بعد أن ينتهي، يعطيك رابط غرفة العمليات. افتحها، ثم أضف صفحتك الأولى من «صفحاتنا» ← «＋ إضافة صفحة جديدة».

---

## النص الذي تلصقه لـ Claude

```text
Install the "Operations Room" (غرفة العمليات) for me from https://github.com/alhazza1990/content-ops-room . Do every step yourself and tell me in Arabic when it is ready.

1. Clone the repository (git clone https://github.com/alhazza1990/content-ops-room.git ops-room).
2. Publish ops-room/index.html as a new artifact titled "غرفة العمليات", private to me, with no capabilities. Then call declare_capabilities on it with this whole declaration:
   - db, with rules: collection "staff" read "view", write "admin"; collection "acts" read "view", write "interact".
   - user with scopes profile and email; dictation; downloads; assets; sample with images and webSearch.
   - mcp servers: "Metricool Social Media Management" tools getBrandSettings, createScheduledPost, getScheduledPosts, getLibraryPost, updateScheduledPost; "Google Drive" tools create_file, share_file, download_file_content; "Claude Code Remote" tools list_triggers, create_trigger, update_trigger, list_environments, fire_trigger, delete_trigger.
   Keep the artifact's slug (UUID): it is SLUG below.
3. Upload ops-room/kit/page-kit.zip to my Google Drive with create_file (title "page-kit.zip", contentMimeType application/zip, disableConversionToGoogleType true). Keep its file id: it is KIT below.
4. Ask me which time zone I am in (an IANA name such as Asia/Baghdad); it is TZ below.
5. Create three scheduled tasks with my Metricool and Google Drive connectors attached. In each prompt file replace {{SLUG}} with SLUG and {{TZ}} with TZ, and use the text exactly otherwise:
   a. "مُعِدّ الفرق" from ops-room/prompts/fixer.md, with no schedule (it runs only when the room starts it). Keep its trigger id: it is FIXER below.
   b. "سيف: مراجعة أداء أسبوعية" from ops-room/prompts/saif.md, weekly on Saturday evening in TZ.
   c. "تقرير الصباح" from ops-room/prompts/brief.md, daily early morning in TZ, with push notifications.
6. In the artifact's database, db_write op "set" on meta/config: {slug: SLUG, kit: KIT, fixer: FIXER, tz: TZ}.
7. Give me the room's link and tell me to add my first page from «صفحاتنا».
```

---

## كيف تعمل الغرفة بعد التثبيت

- كل صفحة تضيفها تحصل على فريق: ليث يرصد، ورهف تكتب، وزيد يصمم، وتبارك تنشر. يعملون حسب ملف الصفحة الذي تكتبه أنت.
- عند حفظ الصفحة تنشئ الغرفة مهمة الفريق، ثم تشغّل «مُعِدّ الفرق» ليعيد إنشاءها مربوطة بأدواتك. هذا لأن الصفحة نفسها لا تستطيع ربط الأدوات بالمهام.
- سيف يراجع الأداء كل أسبوع ويقترح ملاحظات، ولا يصل للفريق إلا ما توافق عليه من «🧭 سيف والدليل».
- تقرير الصباح يلخّص لك كل صباح ما نُشر وما ينتظرك.

## إذا ظهر تنبيه «الغرفة لم يكتمل إعدادها»

معناه أن الخطوة 6 لم تُكتب بعد. اطلب من Claude: «اكتب meta/config في غرفة العمليات» مع رقم الغرفة ورقم ملف العدة ورقم مهمة مُعِدّ الفرق.

## إذا لم يرتبط فريق صفحة جديدة بالأدوات

قد تمنع إعدادات حسابك مُعِدّ الفرق من إنشاء مهام جديدة وهو يعمل وحده بدون حضورك. تعرف ذلك من تنبيه على كرت الصفحة بأن مهمتها بلا أدوات. الحل سريع: افتح محادثة مع Claude واكتب له:

«في غرفة العمليات (رقمها في meta/config)، اقرأ مجموعة taskfix وأنشئ لكل طلب فيها مهمة مجدولة بنفس الاسم والجدول والنص، مربوطة بـ Metricool وGoogle Drive، ثم احذف المهمة القديمة وحدّث trig في pp/<id> واحذف الطلب.»

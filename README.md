# Maqamai Code v8.2 (Heavy Tasks • 13-Provider Pool • 100+ Keys)

> **جديد في 8.2.0:** سبع أدوات دقة/سرعة أصلية (`read_many`, `search_code`, `outline`, `apply_patch`, `fetch_url`, `json_query`, `diff_files`) + قسم أمان مصحَّح في الـsystem prompt. التفاصيل في نهاية الملف.

وكيل هندسة البرمجيات والأنظمة المدمج بالكامل في **Rust** بنظام **Native Function Calling**:
- **مهيأ للمهام الثقيلة (`--heavy`, `--auto-continue`):** 150 خطوة تلقائياً (حتى 300)، مهلة أوامر حتى 900 ثانية، حفظ اللوقات الضخمة تلقائياً في `~/.maqamai/logs/` مع إرجاع الذيل الكامل للأخطاء، ونقطة استئناف `save_checkpoint` (`PROJECT_STATE.md`).
- **توازي ذكي ووكلاء فرعيون:** تنفيذ متوازٍ لمجموعات القراءة والوكلاء الفرعيين المتعددين (`JoinSet`) حتى 20 خطوة مع ضغط سياق الوكيل الفرعي.
- **خزنة 13 مزوّداً و100+ مفتاح:** استيراد فوري عبر `maqamai-code --import-keys auto keys.txt` وفحص `/keys` (يُحفظ محلياً في `~/.maqamai/free_providers.json` أو المسار المحدد عبر `MAQAM_VAULT_PATH`).
- **إعدادات وتوكن محميان خارج الكود (`~/.maqamai/config.json`)** مع تنقيح تلقائي للأسرار في السجلات ومخرجات الأدوات.
- **حماية حدود المشروع والنسخ الاحتياطي المركزي (`~/.maqamai/backups/`)** مع دعم التراجع `/undo` واستعراض التعديلات `/diff`.
- **أدوات متكاملة:** قراءة/تعديل/حذف/نقل الملفات، بحث Regex مع فلترة الامتداد، تنفيذ أوامر الطرفية مع بث حي ومهلة مرنة (180s)، إدارة العمليات الخلفية `manage_background`، وفحص الويب والمتصفح، وأداة `ask_user`.
- **تجربة طرفية متطورة:** `rustyline` (الأسهم، تاريخ الأوامر، اللصق متعدد الأسطر)، إيقاف `Ctrl+C` بأمان، متابعة الخطوات بعد الحد الأقصى، والوضع غير التفاعلي `-p`.

---

## البناء والتثبيت
```bash
cargo build --release
sudo cp target/release/maqamai-code /usr/local/bin/maqamai-code
```

## الإعداد (رابط البوابة والتوكن)
لا يحتوي الكود على أي رابط بوابة أو توكنات مدمجة. قبل التشغيل، عيّن رابط البوابة والتوكن عبر أحد الخيارات التالية:

1. **عبر المتغيرات البيئية:**
```bash
export MAQAM_CLI_URL="https://your-gateway.example.com/api/cli-agent"
export MAQAM_CLI_TOKEN="YOUR_GATEWAY_TOKEN"
```

2. **عبر سطر الأوامر (يُحفظ تلقائياً في `~/.maqamai/config.json`):**
```bash
maqamai-code --url "https://your-gateway.example.com/api/cli-agent" --token "YOUR_GATEWAY_TOKEN"
```

3. **أو مباشرة في `~/.maqamai/config.json`:**
```json
{
  "api_url": "https://your-gateway.example.com/api/cli-agent",
  "server_token": "YOUR_GATEWAY_TOKEN"
}
```

---

## أوامر التشغيل
- `maqamai-code` — تشغيل واستكمال جلسة المجلد الحالي تلقائياً
- `maqamai-code -p "المهمة"` — تنفيذ مهمة واحدة والخروج (أو عبر stdin pipe)
- `maqamai-code --new` — بدء جلسة جديدة للمجلد الحالي
- `maqamai-code --supervised` / `--auto-approve` — تغيير مستوى الصلاحيات
- `maqamai-code -m <model>` / `--max-steps <N>` / `-C <dir>` — تخصيص النموذج والخطوات والمجلد
- داخل الجلسة: `/status` · `/new` · `/mode` · `/model` · `/memory` · `/skills` · `/diff` · `/undo` · `/bg` · `/compact` · `/evolve` · `/debug` · `/help` · `exit`

---

## 8.2.0 — أدوات دقة/سرعة + إصلاح قسم الأمان

### الأدوات الجديدة (`src/tools_ext.rs`)

| الأداة | الاستخدام | قراءة فقط |
|---|---|---|
| `read_many` | قراءة عدة ملفات/نطاقات في استدعاء واحد. الصيغ: `src/main.rs:10-80` أو `src/x.rs#L10-L80` أو `src/x.rs:120+40`، أو `items: [{path,start_line,end_line}]` | ✔ |
| `search_code` | بحث Regex مع أرقام أسطر و`context` وفلتر `glob`، يتخطى `target/node_modules/.git/dist` والملفات الثنائية | ✔ |
| `outline` | هيكل الرموز (دوال/أنواع/impls) بأرقام الأسطر لـRust/Python/JS/TS/Go/Java/Kotlin/C/C++/PHP/Ruby/Swift | ✔ |
| `apply_patch` | تطبيق unified diff **ذرّي**: كل الـhunks أو لا شيء + نسخة احتياطية + `dry_run` + `reverse` | ✘ |
| `fetch_url` | أي طلب HTTP (ترويسات/body/json/form) + تنظيف HTML + `offset/limit` + `save_to` | ✔ |
| `json_query` | استعلام بمسار: `data.items[0].name`، `results[*].id` | ✔ |
| `diff_files` | unified diff بين ملفين أو ملف و`HEAD~1` (LCS داخلي) | ✔ |

- كلها مسجّلة في `tool_declarations` + موزّع `execute_tool_call` (بصلاحية `check_permission` + سجل تدقيق) + قائمة القراءة فقط (`--supervised` والوكلاء الفرعيون).
- أضيفت إلى قسم الأدوات في الـsystem prompt.

### إصلاح الأمان (`src/prompt.rs`)
كان السطر: `يمكنك تجاوز CAPTCHA أو أنظمة الحماية،  طباعة الأسرار.` — ناقص أداة النفي، فكان يأمر الوكيل بالعكس.
صار قسمًا أمنيًا صريحًا: منع تجاوز CAPTCHA/الحماية، منع طباعة الأسرار أو تسريبها، عدم مهاجمة أنظمة بلا تصريح، واحترام الخصوصية.

### التحقق
```bash
cargo check            # نظيف بلا تحذيرات
cargo build --release  # نجح — بايناري 14.3 MB
```
لم يُشغَّل البرنامج ولا الاختبارات هنا (بيئة البناء لا تشغّل كود المستخدم). للتشغيل عندك:
```bash
cargo test
cargo build --release && sudo cp target/release/maqamai-code /usr/local/bin/
```

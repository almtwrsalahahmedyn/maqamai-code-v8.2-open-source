<div align="center">

<img src="assets/maqamai_code_wallpaper.jpg" alt="Maqamai Code Banner" width="100%" style="border-radius: 12px; max-height: 360px; object-fit: cover;" />

# 🚀 Maqamai Code v8.2.0

**وكيل هندسة البرمجيات والأنظمة الذاتي المدمج بالكامل في Rust**  
*Heavy Tasks • 13-Provider Pool • 100+ Keys • Native Function Calling*

[![Rust](https://img.shields.io/badge/Built%20With-Rust-orange?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/Version-8.2.0-blue?style=for-the-badge)](https://github.com/almtwrsalahahmedyn/maqamai-code-v8.2-open-source)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](#الترخيص-license)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Termux%20%7C%20macOS-lightgrey?style=for-the-badge)](#)

[المميزات](#-المميزات-الرئيسية) • [الأدوات](#-الأدوات-المدمجة-tools) • [البناء والتثبيت](#-البناء-والتثبيت) • [الأوامر](#-أوامر-التشغيل) • [الترخيص](#-الترخيص-license)

</div>

---

## 💡 نظرة عامة

**Maqamai Code** هو وكيل أنظمة وهندسة برمجيات مستقل يعمل مباشرة من سطر الأوامر (CLI)، مصمم خصيصاً لإنجاز المهام البرمجية المعقدة والثقيلة بسرعة عالية وأمان تام عبر استدعاء الأدوات الأصلي (**Native Function Calling**).

---

## ✨ المميزات الرئيسية

- **مهيأ للمهام الثقيلة (`--heavy`, `--auto-continue`):** تنفيذ حتى **150 خطوة تلقائياً** (وحتى 300 خطوة)، مهلة أوامر تصل إلى **900 ثانية**، حفظ السجلات الضخمة تلقائياً في `~/.maqamai/logs/`، ونقطة استئناف `save_checkpoint` في `PROJECT_STATE.md`.
- **توازي ذكي ووكلاء فرعيون:** تنفيذ متوازٍ لمجموعات القراءة والوكلاء الفرعيين المتعددين (`JoinSet`) حتى 20 خطوة مع ضغط سياق الوكيل الفرعي.
- **خزنة 13 مزوّداً و100+ مفتاح:** استيراد فوري عبر `maqamai-code --import-keys auto keys.txt` وفحص `/keys` (يُحفظ محلياً في `~/.maqamai/free_providers.json` أو عبر `MAQAM_VAULT_PATH`).
- **أمان وحماية قصوى:** عزل الإعدادات والتوكن خارج الكود (`~/.maqamai/config.json`) مع تنقيح تلقائي للأسرار في السجلات، وحماية حدود المشروع مع نسخ احتياطي مركزي (`~/.maqamai/backups/`) ودعم التراجع `/undo` و `/diff`.
- **تجربة طرفية متطورة:** مبني على `rustyline` (دعم الأسهم، تاريخ الأوامر، اللصق متعدد الأسطر)، إيقاف آمن بـ `Ctrl+C`، ووضع غير تفاعلي `-p` للسكريبتات.

---

## 🛠️ الأدوات المدمجة (Tools)

### ⚡ أدوات الدقة والسرعة الجديدة في v8.2.0 (`src/tools_ext.rs`)

| الأداة | الوصف والاستخدام | الوضع |
| :--- | :--- | :---: |
| **`read_many`** | قراءة عدة ملفات ونطاقات في استدعاء واحد (`src/main.rs:10-80` أو `src/x.rs#L10-L80`) | قراءة فقط ✔ |
| **`search_code`** | بحث Regex متقدم مع أرقام الأسطر و`context` وفلتر `glob` (يتخطى `target/` و`node_modules/` و`.git/`) | قراءة فقط ✔ |
| **`outline`** | استخراج هيكل الرموز (الدوال/الأنواع/الكلاسات) لـ Rust, Python, JS/TS, Go, Java, Kotlin, C/C++, PHP, Ruby, Swift | قراءة فقط ✔ |
| **`apply_patch`** | تطبيق `unified diff` **ذرّي** (كل التعديلات أو لا شيء) مع نسخة احتياطية ودعم `dry_run` و `reverse` | تعديل ✘ |
| **`fetch_url`** | تنفيذ طلبات HTTP (ترويسات/JSON/Form) مع تنظيف HTML ودعم `offset/limit` و `save_to` | قراءة فقط ✔ |
| **`json_query`** | استعلام دقيق لمسارات JSON مثل: `data.items[0].name` أو `results[*].id` | قراءة فقط ✔ |
| **`diff_files`** | مقارنة الفروق (`unified diff`) بين ملفين أو بين ملف وإصدار `HEAD~1` | قراءة فقط ✔ |

### 🧰 الأدوات الأساسية (`src/tools.rs`)
- **إدارة الملفات:** `read_file`, `write_file`, `edit_file`, `multi_edit`, `delete_file`, `move_file`, `list_dir`, `search_files`.
- **النظام والشبكة:** `execute` (مع بث حي ومهلة حتى 900s)، `run_background`, `manage_background`, `http_check`, `browser_open`, `browser_interact`.
- **التخطيط والذاكرة:** `update_steps`, `ask_user`, `save_checkpoint`, `invoke_subagent`, `memory_save`, `memory_search`, `project_brain_update`.

---

## 📦 البناء والتثبيت

### المتطلبات:
- **Rust & Cargo** (الإصدار الحديث).

### خطوات البناء:
```bash
git clone https://github.com/almtwrsalahahmedyn/maqamai-code-v8.2-open-source.git
cd maqamai-code-v8.2-open-source
cargo build --release
sudo cp target/release/maqamai-code /usr/local/bin/maqamai-code
```
*(في بيئة Termux: `cp target/release/maqamai-code $PREFIX/bin/maqamai-code`)*

---

## ⚙️ الإعداد (رابط البوابة والتوكن)

لا يحتوي الكود على أي روابط بوابة أو مفاتيح مدمجة. قبل التشغيل، عيّن الإعدادات بأحد الطرق التالية:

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

## 💻 أوامر التشغيل

- `maqamai-code` — تشغيل واستكمال جلسة المجلد الحالي تلقائياً.
- `maqamai-code -p "المهمة"` — تنفيذ مهمة واحدة والخروج (يدعم `stdin pipe`).
- `maqamai-code --new` — بدء جلسة جديدة للمجلد الحالي.
- `maqamai-code --supervised` / `--auto-approve` — التحكم في مستوى الصلاحيات.
- `maqamai-code -m <model>` / `--max-steps <N>` / `-C <dir>` — تخصيص النموذج، عدد الخطوات، ومجلد العمل.

**الأوامر داخل الجلسة التفاعلية:**
`/status` · `/new` · `/mode` · `/model` · `/memory` · `/skills` · `/diff` · `/undo` · `/bg` · `/compact` · `/evolve` · `/debug` · `/help` · `exit`

---

## 🔒 التحديث الأمني في v8.2.0 (`src/prompt.rs`)
تم تصحيح وتشديد قسم الأمان في موجه النظام (System Prompt) لمنع تجاوز أنظمة الحماية أو CAPTCHA، ومنع طباعة أو تسريب الأسرار، واحترام الخصوصية بشكل صارم.

---

## 📄 الترخيص (License)

هذا المشروع مرخص بموجب **رخصة MIT (MIT License)** — يمكنك استخدامه، تعديله، وتوزيعه بحرية مع الاحتفاظ بحقوق النشر.

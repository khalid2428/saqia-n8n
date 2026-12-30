# Saqia

Five n8n workflows for field teams that work in Arabic and English. A saqia is a water wheel: it lifts water a little at a time, all day.

In each one, rules make the decisions that must be right. Where Claude is used, its limits are written down.

| Workflow | What it does | What the AI may not do |
|---|---|---|
| [01 Ghafeer](#01-ghafeer-network-watchman) | Turns a storm of network and camera alarms into one message | Choose the failed device |
| [02 Amana](#02-amana-safe-feedback) | Receives complaints and keeps protection cases apart | Read a case the word list has caught |
| [03 Ghirbal](#03-ghirbal-list-cleaner) | Finds people listed twice, even across Arabic and English spelling | There is no AI in it |
| [04 Mizan](#04-mizan-quotation-comparison) | Compares supplier quotations and redoes every sum | Add up, score or choose a supplier |
| [05 Rawi](#05-rawi-field-report-writer) | Turns field notes into a short donor report | Use a number that is not in the notes |

[العربية](#بالعربية)

## Install

1. Import the workflow you want from [`workflows/`](workflows) into n8n.
2. Create its data tables. Names and columns are [below](#data-tables).
3. Add your credentials. Ghirbal needs none.
4. Open **Config - Edit Me** and put in your own values.
5. Publish, then open the form or the page.

The files were imported into n8n 2.50.22. The nodes are arranged in collapsible groups. The pictures below show them ungrouped.

Forms and pages are **open to anyone who has the link**. Before real use, set a password in the form's **Authentication** setting, or change the path to one that is hard to guess. Amana's form is meant to be open. Ghafeer's status page is open too, so change its path.

## 01 Ghafeer, network watchman

One broken switch can send ten alarms. Ghafeer climbs the network map to the device that really failed, says which cameras lost their picture, and lists what to check first.

![Ghafeer workflow](images/01-ghafeer.png)
![Status page: one switch down, five cameras cut off](images/01-ghafeer-status.png)

**Needs:** Claude, Telegram

**Set up:** list your devices in the config. Each one names the device it connects to. Change `CHANGE_THIS_KEY` in **Router Alert**, then have your router send:

```
POST https://YOUR-N8N/webhook/ghafeer-alert
x-saqia-key: YOUR_KEY
{"device": "CAM-01", "status": "down"}
```

The status page is at `/webhook/ghafeer-status`.

## 02 Amana, safe feedback

People write what happened, in Arabic or English, with no need to give a name. Protection cases go to a separate log before any AI sees them. The rest is sorted, summarised and given a deadline.

![Amana workflow](images/02-amana.png)

**Needs:** Claude, Telegram

**Before you use it with real people:**

- Review the protected words with your protection team. A word list can miss a case. Claude takes a second look at what is left, so a missed case does reach the AI.
- Let only the focal point open the `saqia_amana_protected` table.
- Someone must read the logs. The workflow sends no reply to the person.
- Follow your organization's own feedback and data protection rules.

## 03 Ghirbal, list cleaner

Upload a list of people. Ghirbal finds anyone who appears twice, even when one clerk wrote the name in Arabic and another in English, and points out missing or impossible values. It deletes nothing.

![Ghirbal workflow](images/03-ghirbal.png)
![Report for the made-up sample list](images/03-ghirbal-result.png)

**Needs:** nothing. No names are sent to an AI service, and the table keeps totals only.

A match is a question for a person to check, not proof. Never remove someone from a list on the report alone.

Phone rules are set for Sudan and South Sudan. Change `phone_rule` and `country_codes` for other countries.

## 04 Mizan, quotation comparison

Upload quotations as PDF, photo or text. Mizan puts them side by side, points out wrong totals, and shows signs that two suppliers may be linked.

![Mizan workflow](images/04-mizan.png)

**Needs:** Claude. Quotations are sent to Anthropic to be read.

A shared phone number or similar price is a reason to ask, not proof of wrongdoing. The committee decides.

## 05 Rawi, field report writer

Paste rough notes in Arabic or English and get a short English report. A rule checks every number against the notes and sends the draft back if one cannot be proven, up to three tries.

![Rawi workflow](images/05-rawi.png)

**Needs:** Claude. Notes are sent to Anthropic, so leave out names and private details.

## Data tables

Create each table with the exact name of its file in [`data-tables/`](data-tables). Columns are **string**, except:

| Table | Number | Boolean |
|---|---|---|
| `saqia_ghafeer_events` | | `handled` |
| `saqia_ghafeer_incidents` | `alarms` | |
| `saqia_ghirbal_runs` | `rows_checked`, `duplicate_groups`, `duplicate_rows`, `issues`, `score` | |
| `saqia_mizan_runs` | `flags` | |
| `saqia_rawi_reports` | `attempts`, `numbers_checked`, `numbers_unproven` | |

## Try it

Ghirbal, Mizan and Rawi have a made-up example inside. Open the form and send it empty.

| Workflow | Address |
|---|---|
| Amana | `/form/amana` |
| Ghirbal | `/form/ghirbal` |
| Mizan | `/form/mizan` |
| Rawi | `/form/rawi` |

## Author

Khalid Abdalmalik ([@khalid2428](https://github.com/khalid2428)). Released under the [MIT License](LICENSE).

---

<div dir="rtl">

## بالعربية

خمسة ووركفلو على n8n لفرق العمل الميداني، تعمل بالعربية والإنجليزية:

- **غفير:** يحوّل عشرات إنذارات الشبكة والكاميرات إلى رسالة واحدة تحدد الجهاز المتعطل.
- **أمانة:** يستقبل الشكاوى، ويعزل حالات الحماية التي ترصدها قائمة الكلمات قبل أن يقرأها أي ذكاء اصطناعي.
- **غربال:** يكشف الأسماء المكررة حتى لو كُتبت مرة بالعربي ومرة بالإنجليزي، بدون ذكاء اصطناعي.
- **ميزان:** يقارن عروض الأسعار ويعيد حساب كل مجموع.
- **راوي:** يحوّل ملاحظات الميدان إلى تقرير قصير، ويراجع كل رقم.

**التثبيت:** استورد الملف من مجلد `workflows`، وأنشئ جداول البيانات بنفس الأسماء، وأضف حساباتك، ثم عدّل نود **Config - Edit Me**.

</div>

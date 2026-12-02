<div align="center">

# 👶 أميرة السبوع | Amira Al Sebou — Enterprise BI & Local AI Platform

**An integrated Data Engineering, Local AI Preprocessing, and Executive Business Intelligence platform for Amira Al Sebou (HVIA Task 04)**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit)](https://streamlit.io/)
[![Ollama](https://img.shields.io/badge/Local%20AI-Ollama%20qwen2.5%3A3b-10B981?logo=ollama)](https://ollama.com/)
[![Pandas](https://img.shields.io/badge/Pandas-ETL%20%26%20Audit-150458?logo=pandas)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?logo=plotly)](https://plotly.com/python/)

[**GitHub Profile**](https://github.com/mahmoud-abdelrazekk) · [**Preprocessing Pipeline**](ai_preprocessing_pipeline.py) · [**Dashboard App**](app.py)

</div>

---

## 📌 نظرة عامة على المشروع (Project Overview)

مشروع **أميرة السبوع (Amira Al Sebou)** هو منصة متكاملة لتحويل بيانات متجر هدايا وتوزيعات السبوع من بيانات تشغيلية مشوشة وغير مهيكلة إلى لوحة قرارات تنفيذية وتجارية موثوقة (**From Messy Data to Trusted Decisions**)، مع الالتزام الكامل بخصوصية البيانات عبر تشغيل الذكاء الاصطناعي محلياً (**100% On-Premise AI**) باستخدام نموذج **Ollama (`qwen2.5:3b`)** دون إرسال أي بيانات لخوادم خارجية.

---

## 🔍 أولاً: المشاكل المكتشفة في البيانات الخام (Data Quality Problems)

عند تحليل الجداول المصدرة من النظام الأصلي (`42` جدولاً مترابطاً)، رُصدت 6 مشاكل جوهرية كانت تشوّه المؤشرات المالية والتجارية:

1. **غياب شجرة التصنيفات بالكامل (`categories` & `products`):**
   - جدول `categories` كان **فارغاً بنسبة 100% (`0` صفوف)**.
   - جميع المنتجات البالغ عددها **`461` منتجاً** كانت بدون تصنيف (`category_id = NaN`).
2. **شذوذ حاد في الأسعار والهوامش (`products`):**
   - وجود أسعار وهمية متطرفة تصل إلى **`999,999.99` ج.م** وأسعار سالبة **`-10.0` ج.م**، مما رفع متوسط سعر الكتالوج حسابياً إلى **`13,460.13` ج.م**.
   - وجود **`63` منتجاً** بتكلفة أعلى من سعر البيع (`cost_price > sale_price`) و **`32` منتجاً** بسعر بيع `<= 0`.
3. **تشتت الصياغات العربية وتكرار الأسماء (`Entity Resolution`):**
   - كتابة الصنف الواحد بأكثر من صياغة وإملاء (مثل: `"عرض ست قطع"` و `"عرض ال ٦ قطع"`، خلط الأرقام الهندية `٠-٩` بالعربية `0-9`، واختلاف الهمزات والتاء المربوطة).
4. **مصروفات غير مهيكلة (`expenses`):**
   - **`363` قيد مصروف** مسجلة بنصوص عشوائية حرة (مثل أسماء أفراد أو أوصاف متفرقة) بدون أي تبويب محاسبي.
5. **تشوه أرقام الهواتف وتكرار حسابات العملاء (`customers`):**
   - **`335` عميلاً** بأرقام هواتف غير قياسية (تنتهي بـ `.0` أو تبدأ بـ `20` أو ناقصة الصفر الأول)، ووجود **`33` حالة اشتباه تكرار**.
6. **قيود شاذة في إضافات الخزينة (`treasury_additions`):**
   - وجود **`3` قيود شاذة بقيمة `1,000,000` ج.م لكل قيد** تستدعي العزل والتدقيق المالي الفوري.

---

## 🛠️ ثانياً: طريقة حل المشاكل والمنهجية الهندسية (How We Solved Each Problem)

تم تصميم خط أنابيب المعالجة [`ai_preprocessing_pipeline.py`](ai_preprocessing_pipeline.py) وفق مبدأ **`No Shortcuts — Prove Every Fix`** (عدم حذف أي سجل تاريخي عشوائياً وتوثيق كل إصلاح في سجل تدقيق قابل للمراجعة):

### 1. حل مشكلة تشتت النصوص العربية (`Deterministic NLP + Local LLM`)
- **الخطوة الأولى (تطبيع لغوي حتمي عبر `ArabicNormalizer`):**
  - توحيد الألفات (`أ إ آ -> ا`) والياء والتاء المربوطة، وإزالة التشكيل والتطويل والمسافات الزائدة.
  - تحويل الأرقام الهندية (`٠-٩`) إلى قياسية (`0-9`)، وتحويل الكلمات العددية العامية (`ست` / `ستة` -> `6`، `تلاتين` -> `30`) عبر تعبيرات نمطية (`Regex`).
- **الخطوة الثانية (توحيد الاسم عبر `Ollama qwen2.5:3b`):**
  - استنتاج الاسم المعياري الموحد (`canonical_name`) محلياً، مع حفظ النتائج في كاش محلي (`ai_preprocessing_cache.json`) لتسريع الأداء ومنع تكرار الاستدعاءات.

### 2. بناء شجرة التصنيفات من الصفر (`Zero-Shot Categorization`)
- تمرير وصف كل منتج لنموذج **Ollama (`qwen2.5:3b`)** مدعوماً بمحرك قواعد احتياطي (`_heuristic_category`) مبني على طبيعة منتجات السبوع.
- تم استنباط **`9` فئات تجارية متكاملة** (مثل: `عروض وبكجات`، `شنط وتوزيعات`، `كونكريت وتحف`، `شوكولاتة وحلويات`، `خامات وتغليف`) وربط الـ `461` منتجاً بها آلياً.

### 3. علاج شذوذ الأسعار والهوامش السالبة (`Category Median Imputation`)
- بدلاً من الاعتماد على المتوسط الحساس للقيم المتطرفة، تم رصد القيم السالبة والمبالغ الوهمية (`999,999.99`) واستبدالها بـ **وسيط سعر الفئة (`Category Median`)**.
- للمنتجات التي تزيد تكلفتها عن سعر بيعها، تم تصحيح التكلفة بنسبة قياسية (`70%` من سعر البيع) لحماية مؤشرات الربحية، مع **الحفاظ التام على قيم الفواتير التاريخية (`409` فواتير / `1,213` بنداً)** دون تغيير الحقيقة المحاسبية.

### 4. التبويب المحاسبي للمصروفات (`AI Expense Bucketing`)
- تصنيف نصوص المصروفات الحرة (`363` قيداً) عبر الموديل المحلي والقواعد الدلالية إلى **`6` مراكز تكلفة قياسية**: مصاريف تشغيلية ونثريات (`175`)، رواتب وسلف عاملين (`69`)، حسابات شركاء وتصفيات (`50`)، خامات ومستلزمات إنتاج (`44`)، شحن وتوصيل (`20`)، ومشتريات وبضاعة (`5`).

### 5. توحيد هواتف الواتساب وكشف التكرار (`Phone Normalization & Deduplication`)
- تنظيف الأرقام من الكسور العشرية (`.0`) والرموز غير الرقمية، وإزالة البادئة الدولية الزائدة (`20`) وإعادة تنسيق الأرقام المصرية إلى صيغة `11` رقماً قياسية صالحة للإرسال المباشر عبر `wa.me`.
- تم رصد ووسم **`33` حالة تكرار محتمل** في عمود `is_potential_duplicate` دون حذف السجلات المرتبطة بالفواتير.

### 6. التوثيق التدقيقي الكامل (`Audit Trail & Data Lineage`)
- كل تعديل في الأعمدة سُجّل آلياً بواسطة `AuditLogger` بإجمالي **`1,134` تعديلاً موثقاً** موضحاً: اسم الجدول، رقم السجل، العمود، القيمة الأصلية، القيمة المنظفة، سبب الإصلاح، والطريقة (`AI_OLLAMA` / `STATISTICAL` / `REGEX`).

---

## 📈 نتائج المعالجة بالأرقام (Before vs After)

| المؤشر | البيانات الخام (Raw Messy) | بعد المعالجة بالـ AI (Cleaned) |
| :--- | :---: | :---: |
| **متوسط سعر الكتالوج** | `13,460.13 ج.م` | **`446.42 ج.م`** |
| **تصنيفات المنتجات** | `0` فئات (فارغ 100%) | **`9` فئات متكاملة** |
| **المنتجات بهامش سالب (`cost > sale`)** | `63` منتجاً | **`0` منتجات** |
| **تصنيفات المصروفات** | `363` نصاً عشوائياً غير مصنف | **`6` فئات محاسبية** |
| **التعديلات الموثقة في سجل التدقيق** | غير موثقة | **`1,134` تعديلاً موثقاً** |
| **إجمالي المبيعات التاريخية المحفوظة** | `1,088,639.22 ج.م` (`409` فواتير) | **محفوظة 100%** (`926,047.50 ج.م` محصل) |

---

## 🚀 وحدات المنصة التشغيلية (Platform Modules)

| الوحدة / التبويب | الوظيفة التجارية | الأسلوب المستخدم |
|---|---|---|
| **1. المركز القيادي (Command Center)** | متابعة المبيعات، الطلبات، AOV، التحصيلات، الفروع، والمندوبين + مقارنة الوضع الخام والمنظف | Analytical KPIs & Live Mode Toggle |
| **2. حماية الهامش والتسعير الذكي** | كشف المنتجات الخاسرة، محرك إعادة التسعير للتضخم مع تصدير POS، ومهندس تسعير البكجات | Dynamic Margin Modeling & What-If Sliders |
| **3. رادار العملاء وحملات الواتساب** | تقسيم العملاء (RFM)، كشف المعرضين للفقدان، وإطلاق رسائل واتساب فورية بالعامية المصرية | RFM Segmentation & `wa.me` Direct Links |
| **4. إنذار المخزون وإدارة الرواكد** | حساب معدل السحب اليومي الفعلي، تنبيهات النفاد الحرج، خطط تسييل الرواكد، ومولد أوامر الشراء | Burn-Rate Coverage & PO Automation |
| **5. مطابقة الخزينة (Treasury)** | مطابقة السندات مع الفواتير، تحليل المصروفات المصنفة، وكشف القيود الشاذة بإضافات الخزينة | Cash Reconciliation & Anomaly Screening |
| **6. التنبؤ بالطلب والشذوذ** | توقع الطلب الأسبوعي بنطاق ثقة `95%` ورصد طفرات الفواتير الشاذة | Rolling Forecast + Confidence Bands (2.5σ) |
| **7. استيراد وتنظيف الإكسيل (1-Click)** | رفع شيتات Excel/CSV عشوائية وتنظيف الأسماء والهواتف والأسعار لحظياً وتنزيلها | On-the-Fly NLP + Statistical Cleaning |
| **8. مركز علاج البيانات (Data Healing)** | فاحص مقارنة حي (قبل vs بعد) لكل صنف، اختبار فوري بـ Ollama، ومستكشف سجل التدقيق | Local Ollama `qwen2.5:3b` + Audit Explorer |
| **9. المساعد الذكي التنفيذي (Copilot)** | إجابات عربية فورية عن المبيعات، الخزينة، الفئات، والعملاء من الأرقام الحية | Dynamic Filtered DataFrame Aggregations |

---

## 🖼️ لقطات شاشة من المنصة (Application Screenshots)

تستعرض اللقطات التالية واجهات التطبيق الفعلية باللغة العربية (`RTL`)، بما في ذلك مقارنة الوضع المنظف بالذكاء الاصطناعي مقابل الوضع الخام المشوش:

<table>
  <tr>
    <td width="50%" valign="top" align="center"><img src="images/01_command_center.png" alt="Executive Command Center" width="100%"><br><b>1. المركز القيادي التنفيذي (Command Center)</b><br><sub>مؤشرات المبيعات والتحصيلات ومتوسط الكتالوج (446.4 ج.م بعد التنظيف) وتدفق الإيرادات.</sub></td>
    <td width="50%" valign="top" align="center"><img src="images/10_raw_messy_diagnostic.png" alt="Raw Messy Mode Comparison" width="100%"><br><b>مقارنة وضع البيانات الخام (Raw Messy Mode)</b><br><sub>بانر تحذيري يكشف تشوه المتوسط (13,460 ج.م) وغياب التصنيفات عند التبديل للبيانات الخام.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center"><img src="images/02_smart_pricing_guard.png" alt="Smart Pricing & Margin Guard" width="100%"><br><b>2. حماية الهامش والتسعير الذكي</b><br><sub>رادار الهوامش الحرجة، محرك إعادة التسعير التلقائي للتضخم، ومهندس تسعير البكجات.</sub></td>
    <td width="50%" valign="top" align="center"><img src="images/03_customer_360_whatsapp.png" alt="Customer 360 & WhatsApp Engine" width="100%"><br><b>3. رادار العملاء RFM وحملات الواتساب</b><br><sub>تقسيم شرائح العملاء، العملاء المعرضون للفقدان، وروابط الاستهداف الفوري عبر الواتساب.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center"><img src="images/04_inventory_dead_stock.png" alt="Inventory & Dead Stock Guard" width="100%"><br><b>4. إنذار المخزون وإدارة الرواكد</b><br><sub>ضوابط تفاعلية لمعدل السحب اليومي، تنبيهات النفاد الحرج، ومولد أوامر الشراء التلقائي.</sub></td>
    <td width="50%" valign="top" align="center"><img src="images/05_treasury_reconciliation.png" alt="Treasury Reconciliation" width="100%"><br><b>5. مطابقة الخزينة وتدقيق المصروفات</b><br><sub>توزيع المصروفات المصنفة بالـ AI، قنوات السداد، وكشف القيود الشاذة بإضافات الخزينة.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center"><img src="images/06_demand_forecasting.png" alt="Demand Forecasting & Anomaly Radar" width="100%"><br><b>6. التنبؤ بالطلب واكتشاف الشذوذ</b><br><sub>محاكي التنبؤ الأسبوعي بنطاق ثقة 95% وجدول الفواتير ذات الطفرات الشاذة.</sub></td>
    <td width="50%" valign="top" align="center"><img src="images/07_excel_upload_clean.png" alt="1-Click Excel Upload & Clean" width="100%"><br><b>7. استيراد وتنظيف الإكسيل الفوري (1-Click)</b><br><sub>سحب وإفلات ملفات التجار وتنظيف الأسماء والهواتف والهوامش فورياً مع ملف تجريبي مدمج.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center"><img src="images/08_ai_data_healing.png" alt="AI Data Healing Center" width="100%"><br><b>8. مركز علاج البيانات وفاحص الفوارق</b><br><sub>مؤشرات سجل التدقيق (1,134 تعديل)، وفاحص قبل/بعد لكل منتج، واختبار Ollama الحي.</sub></td>
    <td width="50%" valign="top" align="center"><img src="images/09_ai_executive_copilot.png" alt="Executive AI Copilot" width="100%"><br><b>9. المساعد الذكي التنفيذي (AI Copilot)</b><br><sub>استعلامات عربية فورية محسوبة لحظياً من البيانات النشطة والفلاتر الجانبية.</sub></td>
  </tr>
</table>

---

## 🗂️ هيكل المستودع (Repository Structure)

```text
├── ai_preprocessing_pipeline.py   # خط المعالجة والتنظيف بالذكاء الاصطناعي المحلي + سجل التدقيق
├── app.py                         # تطبيق لوحة التحكم التنفيذية (9 تبويبات - Streamlit)
├── images/                        # لقطات الشاشة الحية لوحدات المنصة
├── requirements.txt               # المكتبات المطلوبة للتشغيل
├── .gitignore                     # استبعاد مجلدات البيانات وملفات CSV/Excel/SQL/PDF
└── README.md                      # التوثيق الكامل للمشروع والمنهجية والنتائج
```

---

## ⚙️ طريقة التشغيل محلياً (Local Setup)

1. **تثبيت الحزم المطلوبة:**
   ```bash
   pip install -r requirements.txt
   ```

2. **تجهيز نموذج الذكاء الاصطناعي المحلي (Ollama):**
   ```bash
   ollama pull qwen2.5:3b
   ollama serve
   ```

3. **تشغيل خط التنظيف والمعالجة (عند توفر مجلد `exported_data/`):**
   ```bash
   python ai_preprocessing_pipeline.py
   ```

4. **تشغيل لوحة التحكم:**
   ```bash
   python -m streamlit run app.py
   ```
   ثم افتح المتصفح على: `http://localhost:8501`

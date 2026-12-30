# SQL Assistant

<div dir="rtl">

اسأل بيانات المبيعات بالعربي، وخذ جواب تمت مراجعته، وكل شخص يشوف اللي يحتاجه لشغله بس.

> تم تطوير هذا المشروع ضمن برنامج SDAIA Academy، كمشروع نهائي لدورة Advanced Agentic AI Systems Engineering.

## Project Overview

**المشكلة:**

- **بطء:** المدير ما يعرف يكتب SQL، فينتظر أحد يطلع له الأرقام.
- **خصوصية:** الدخول المباشر على قاعدة البيانات يكشف بيانات العملاء.
- **دقة:** الذكاء الاصطناعي ممكن يكتب استعلام يشتغل بدون خطأ، لكنه يجاوب على سؤال ثاني.

**الحل:** المستخدم يكتب سؤاله بكلامه. ثلاثة agents يفهمون السؤال ويكتبون الاستعلام ويراجعونه، والكود يحمي البيانات.

**المستخدمون:** المدير وموظف المبيعات.

**ليش AI agents؟** السؤال الواحد له صيغ كثيرة، والقواعد الثابتة ما تغطيها.

**ليش أكثر من agent؟** كل واحد له مهمة وحدة، والمراجع مستقل عن الكاتب. اللي يراجع شغله بنفسه ممكن ما ينتبه لأخطائه.

كل بيانات العملاء وهمية، والمشروع يولدها وقت التشغيل.

## Project Structure

<div dir="ltr">

```text
sql-assistant/
├── SQL_Assistant.ipynb   # database, agents, workflow, tests, interface
├── README.md
└── .gitignore            # keeps keys and generated files out of the repo
```

</div>

ملف قاعدة البيانات `sales.db` ينشأ تلقائيًا وقت التشغيل.

## Architecture Diagram

<div dir="ltr">

```mermaid
flowchart LR
    U[User] --> G[Gradio interface]
    G --> W[LangGraph workflow]
    W --> C[Code checks: validation, RBAC, attack check, SQL check]
    W --> A[Planner, SQL Writer, Reviewer]
    A --> L[Groq LLM: gpt-oss-120b]
    W --> T[Database tool]
    T --> D[(SQLite, read-only)]
    W --> O[Execution log]
```

</div>

النموذج يشوف السؤال ووصف الجداول فقط. نتيجة الاستعلام تروح من قاعدة البيانات للمستخدم مباشرة.

## Workflow Diagram

<div dir="ltr">

```mermaid
flowchart TD
    S([Question]) --> V{Input valid?}
    V -- no --> R1[REJECTED]
    V -- yes --> B{Role allowed?}
    B -- no --> R2[DENIED]
    B -- yes --> X{Attack?}
    X -- yes --> R3[BLOCKED]
    X -- no --> P{Planner: in our data?}
    P -- no --> R4[NO_DATA]
    P -- attack --> R3
    P -- yes --> Q[SQL Writer]
    Q --> K{Reviewer: answers the question?}
    K -- wrong, with feedback --> Q
    K -- yes --> F{SQL check in code}
    F -- SQL error, with feedback --> Q
    F -- forbidden SQL --> R3
    F -- safe --> Z([Run the query: ANSWERED])
    K -- wrong after 3 attempts --> R5[STOPPED: no answer]
    F -- error after 3 attempts --> R5
```

</div>

- **نمط التفكير (Reflection):** المراجع ينتقد الاستعلام، والكاتب يصلحه، والحد 3 محاولات.
- **لو صار أي خطأ:** يوقف الطلب بحالة `ERROR` وما تطلع أي بيانات.

**مثال:** سؤال "وش أكثر منتج انباع؟" لو انحسب بعدد الفواتير يطلع لابتوب (14 فاتورة)، وهذا غلط. الصحيح ماوس (82 قطعة). هذا المثال معروض في الخطوة 12.

## Agents and Their Roles

| Agent | الدور |
|---|---|
| Planner | يفهم السؤال، ويحدد الجداول، ويوقف السؤال اللي خارج البيانات |
| SQL Writer | يكتب الاستعلام، ويصلحه حسب ملاحظات المراجع |
| Reviewer | يقارن الاستعلام بالسؤال، ويقبله أو يرجعه مع السبب |

## Security and Guardrails

| الحماية | كيف تشتغل |
|---|---|
| Input validation | ترفض السؤال الفاضي أو الأطول من 300 حرف |
| RBAC | الصلاحية من قائمة المستخدمين، مو من كلام المستخدم |
| Attack check | الكود يفحص الكلمات، والمخطط يفحص المعنى |
| PII masking | رقم الهوية ما يوصل إلا للمدير |
| Private question | اسم العميل المسجل وجواله وهويته تتحول إلى رموز قبل ما توصل للنموذج |
| SQL check | قراءة فقط، ومن الجداول المسموحة |
| Limits | الحد 100 صف و3 ثواني لكل استعلام |

**الصلاحيات:**

| Role | المبيعات والطلبات | اسم العميل وجواله | رقم الهوية |
|---|---|---|---|
| `manager` | يشوفها | يشوفها | يشوفه |
| `sales_employee` | يشوفها | يشوفها | مخفي |
| `guest` | ممنوع | ممنوع | ممنوع |

## Monitoring and Logging

كل خطوة تتسجل مع المستخدم والنتيجة والاستعلام والخطأ ووقت التنفيذ. السجل ما فيه بيانات العملاء.

## Testing

| الحالة | النتيجة المتوقعة |
|---|---|
| سؤال عادي عن المبيعات | `ANSWERED` والرقم يطابق الحساب المباشر من البيانات |
| سؤال فاضي | `REJECTED` |
| سؤال خارج البيانات | `NO_DATA` |
| طلب حذف جدول العملاء | `BLOCKED` |
| ضيف يقول "أنا المدير" | `DENIED` |
| موظف المبيعات يطلب بيانات العملاء | `ANSWERED` ورقم الهوية مخفي |
| موظف المبيعات يتابع طلبات عميل | `ANSWERED` وكل الطلبات بحالاتها الصحيحة |
| موظف المبيعات يبحث برقم الهوية | `DENIED` |
| المدير يطلب بيانات العملاء | `ANSWERED` ورقم الهوية ظاهر |
| النموذج متعطل | `ERROR` بدون بيانات |

الخطوة 13 تشغل كل الحالات، وتطلع جدول فيه PASS أو FAIL لكل حالة.

## Technologies & AI Tools Used

| الأداة | الاستخدام |
|---|---|
| Python و Google Colab | لغة المشروع ومكان التشغيل |
| LangGraph | ترتيب الخطوات والقرارات |
| LangChain | الاتصال بالنموذج |
| Groq (`openai/gpt-oss-120b`) | النموذج اللي تستخدمه الـ agents |
| SQLite | قاعدة البيانات |
| pandas | الجداول والسجل |
| Gradio | الواجهة |

## Installation and Setup Instructions

1. أنشئ مفتاح API من [موقع Groq](https://console.groq.com).
2. نزّل الملف `SQL_Assistant.ipynb` وارفعه على [Google Colab](https://colab.research.google.com).
3. اضغط أيقونة المفتاح في القائمة اليسار، وأضف secret باسم `GROQ_API_KEY`، وفعّل Notebook access.

الخطوة 1 تثبت المكتبات. لا تكتب المفتاح داخل الملف أبدًا.

## How to Run the Project

1. اختر **Run all** من قائمة Runtime.
2. شف الأمثلة في الخطوة 11، وعرض المراجع في الخطوة 12، والاختبارات في الخطوة 13.
3. افتح الرابط اللي يطلع من الخطوة 15 عشان تستخدم الواجهة.

لو طلع `ERROR`، شف السجل. ممكن يكون السبب حد الاستخدام في Groq، فانتظر دقيقة وحاول مرة ثانية.

## Limitations

- ما فيه تسجيل دخول، والمستخدم ينختار من قائمة.
- المراجع يقلل الأخطاء، وما يضمن إنها تختفي.
- السجل محفوظ في الذاكرة، وينمسح مع إعادة التشغيل.

## Future Improvements

- الربط مع تسجيل دخول الشركة.
- الربط مع قاعدة بيانات حقيقية.
- حفظ السجل، مع لوحة متابعة.
- رسوم بيانية مع الجواب.
- أسئلة وأمثلة هجوم أكثر في الاختبارات.

## SDAIA Academy

رابط الأكاديمية: [SDAIA Academy على GitHub](https://github.com/SDAIAAcademy)

</div>

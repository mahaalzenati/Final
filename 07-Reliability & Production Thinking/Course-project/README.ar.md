
# RAG AI Assistant | نظام مساعد ذكي لاسترجاع المعرفة
[English](README.md) | [العربية](README.ar.md)

نظام ذكاء اصطناعي يعتمد على تقنية **Retrieval-Augmented Generation (RAG)**، تم بناؤه باستخدام n8n 

يهدف المشروع إلى بناء نظام متكامل قادر على معالجة مستندات PDF، واستخراج المعلومات منها، وتخزينها في قاعدة بيانات متجهية، ثم استرجاع المعلومات ذات الصلة والإجابة عن أسئلة المستخدم اعتمادًا على محتوى قاعدة المعرفة.

يعتمد النظام على مسارين رئيسيين:
1. **Knowledge Ingestion Pipeline:** أتمتة استقبال المستندات ومعالجتها وتخزينها في قاعدة المعرفة.
2. **RAG AI Agent:** مساعد ذكي يسترجع المعلومات من قاعدة المعرفة ويستخدمها لإنشاء إجابات مرتبطة بسياق السؤال.

---

## 🎯 أهداف المشروع

- بناء نظام RAG باستخدام n8n لفهم مكوناته وآلية عمله.
- أتمتة استقبال ملفات PDF من Google Drive.
- استخراج النصوص من المستندات ومعالجتها.
- تقسيم النصوص إلى أجزاء صغيرة (Text Chunking).
- تحويل النصوص إلى تمثيلات رقمية باستخدام Embeddings.
- تخزين المستندات والـ Embeddings في Supabase Vector Store.
- تنفيذ Semantic Search لاسترجاع المعلومات بناءً على المعنى.
- ربط Vector Store مع AI Agent كأداة خارجية (Tool).
- استخدام Memory للحفاظ على سياق المحادثة.
- إنشاء إجابات اعتمادًا على المعلومات المسترجعة من قاعدة المعرفة.
- تقليل الإجابات غير المدعومة من خلال تعليمات واضحة للـ AI Agent.

---

## 🏗️ معمارية النظام (System Architecture)

يتكون النظام من مسارين مترابطين:

### 1. Knowledge Ingestion Pipeline

مسؤول عن تحويل مستندات PDF إلى بيانات قابلة للبحث الدلالي.

```text
Google Drive
     |
Google Drive Trigger
     |
Edit Fields
     |
Download File
     |
Extract From File
     |
Default Data Loader
     |
Recursive Character Text Splitter
     |
OpenAI Embeddings
     |
Supabase Vector Store
     |
Knowledge Base
```

### 2. RAG AI Agent

مسؤول عن استقبال أسئلة المستخدم والبحث في قاعدة المعرفة وإنشاء الإجابات.

```text
User Question
     |
Chat Trigger
     |
AI Agent
     |
     |------ Google Gemini Chat Model
     |
     |------ Simple Memory
     |
     |------ Supabase Vector Store Tool
                    |
             OpenAI Embeddings
                    |
             Similarity Search
                    |
             Relevant Chunks
                    |
                 AI Agent
                    |
             Generated Answer
```

---

## ⚙️ آلية عمل النظام (Workflow Details)

### Workflow 1: Knowledge Ingestion Pipeline

يعمل هذا المسار على معالجة ملفات PDF المضافة إلى مجلد محدد في Google Drive وتحويلها إلى Knowledge قابلة للبحث.

**مراحل التنفيذ:**

1. **Google Drive Trigger**
   - مراقبة مجلد محدد في Google Drive.
   - اكتشاف التغييرات المتعلقة بالملفات وتشغيل الـ Workflow.

2. **Edit Fields**
   - استخراج وتنظيم File ID.
   - تجهيز البيانات اللازمة لتنزيل الملف.

3. **Google Drive Download**
   - تنزيل ملف PDF باستخدام File ID.
   - توفير الملف بصيغة Binary لاستكمال المعالجة.

4. **Extract From File**
   - استخراج النصوص من ملف PDF وتحويلها إلى نص قابل للمعالجة.

5. **Default Data Loader**
   - تحويل النص المستخرج إلى Document Objects.
   - الاحتفاظ بالمحتوى والبيانات الوصفية (Metadata).

6. **Recursive Character Text Splitter**
   - تقسيم المستند إلى أجزاء نصية صغيرة (Chunks).
   - استخدام Overlap للحفاظ على ترابط السياق بين الأجزاء.

7. **OpenAI Embeddings**
   - تحويل كل Chunk إلى تمثيل رقمي (Vector).
   - استخدام نموذج `text-embedding-3-small`.

8. **Supabase Vector Store**
   - تخزين النصوص والـ Embeddings والـ Metadata.
   - تجهيز البيانات لعمليات البحث الدلالي.

### Workflow 2: RAG AI Agent

يتيح هذا المسار للمستخدم التفاعل مع قاعدة المعرفة من خلال مساعد ذكي.

**مراحل التنفيذ:**

1. **Chat Trigger**
   - استقبال رسائل وأسئلة المستخدم.

2. **AI Agent**
   - فهم طلب المستخدم.
   - تحديد الحاجة إلى البحث في قاعدة المعرفة.
   - اختيار الأداة المناسبة للحصول على المعلومات.

3. **Google Gemini Chat Model**
   - فهم الأسئلة.
   - معالجة المعلومات المسترجعة.
   - إنشاء الإجابة النهائية.

4. **Simple Memory**
   - الاحتفاظ بسياق المحادثة.
   - مساعدة الـ Agent على فهم الأسئلة اللاحقة المرتبطة بالمحادثة السابقة.

5. **Supabase Vector Store Tool**
   - إتاحة قاعدة المعرفة للـ AI Agent كأداة بحث.
   - استرجاع الأجزاء النصية الأكثر ارتباطًا بالسؤال.

6. **OpenAI Embeddings**
   - تحويل سؤال المستخدم إلى Vector.
   - استخدام نفس نموذج Embeddings المستخدم أثناء تخزين المستندات.

7. **Similarity Search**
   - مقارنة تمثيل السؤال بالـ Vectors المخزنة.
   - استرجاع أفضل 4 أجزاء نصية ذات صلة (Top K = 4).

8. **Response Generation**
   - إرسال المعلومات المسترجعة إلى الـ Agent.
   - استخدام Google Gemini لإنشاء إجابة اعتمادًا على السؤال والسياق المسترجع.

---

## 🗄️ إعداد قاعدة البيانات (Database Configuration)

يتم تخزين البيانات في جدول `documents`، والذي يتضمن:

| الحقل | الوصف |
|---|---|
| id | معرف السجل |
| content | محتوى الجزء النصي |
| metadata | معلومات إضافية عن مصدر المحتوى |
| embedding | التمثيل الرقمي للنص |

تم استخدام دالة `match_documents` لتنفيذ عمليات البحث عن الأجزاء النصية الأكثر تشابهًا مع السؤال.

**ملاحظة:** يجب أن تتوافق أبعاد عمود Vector مع أبعاد نموذج Embeddings المستخدم.

---

## 🧠 تعليمات الـ AI Agent (System Instructions)

تم إعداد تعليمات للـ Agent لضمان الاعتماد على المعلومات الموجودة في قاعدة المعرفة:

- استخدام أداة `search_course_knowledge_base` عندما يتطلب السؤال معلومات من قاعدة المعرفة.
- الاعتماد على المعلومات المسترجعة عند صياغة الإجابات.
- عدم اختلاق معلومات غير مدعومة بالمحتوى المسترجع.
- توضيح عدم توفر معلومات كافية عندما لا تحتوي قاعدة المعرفة على الإجابة المطلوبة.

يساعد ذلك على تقليل الإجابات غير المدعومة وتحسين موثوقية المساعد الذكي.

---

## 💡 المفاهيم التقنية المستخدمة (Key Concepts)

### 1. Retrieval-Augmented Generation (RAG)

معمارية تجمع بين استرجاع المعلومات وتوليد النصوص، بحيث يستطيع نموذج اللغة الاستفادة من مصادر معرفة خارجية عند الإجابة عن الأسئلة.

### 2. Document Chunking

تقسيم المستندات الكبيرة إلى أجزاء نصية صغيرة لتحسين دقة استرجاع المعلومات.

### 3. Embeddings

تحويل النصوص إلى تمثيلات رقمية يمكن استخدامها لمقارنة التشابه الدلالي بين النصوص.

### 4. Vector Database

قاعدة بيانات لتخزين المتجهات الرقمية وتنفيذ عمليات البحث بالتشابه.

### 5. Semantic Search

البحث عن المعلومات بناءً على المعنى والسياق، وليس فقط التطابق الحرفي للكلمات.

### 6. Knowledge vs. Memory

- **Knowledge:** المعلومات الخارجية المخزنة في قاعدة المعرفة.
- **Memory:** سياق المحادثة والتفاعلات السابقة مع المستخدم.

### 7. Retrieval vs. Generation

- **Retrieval:** البحث عن المعلومات ذات الصلة واسترجاعها.
- **Generation:** استخدام المعلومات المسترجعة لإنشاء الإجابة.

---

## 🛠️ التقنيات والأدوات (Technologies & Tools)

- **n8n:** بناء وإدارة مسارات الأتمتة وتنسيق عمليات الذكاء الاصطناعي.
- **Supabase:** تخزين البيانات وإدارة قاعدة المعرفة المتجهية.
- **OpenAI Embeddings:** تحويل النصوص والأسئلة إلى تمثيلات رقمية.
- **Google Gemini:** فهم الأسئلة وتوليد الإجابات.
- **Google Drive:** مصدر المستندات والملفات.
- **LangChain Components:** معالجة المستندات وتقسيمها وتضمينها واسترجاعها.

  
  ---

## 🧪 الاختبار والتحقق (Testing & Validation)

تم تحديد مجموعة من السيناريوهات للتحقق من سلوك النظام:

| الاختبار | السلوك المتوقع |
|---|---|
| Known Information | استرجاع المعلومات الموجودة والإجابة عنها. |
| Semantic Search | العثور على المعلومات رغم اختلاف صياغة السؤال عن النص الأصلي. |
| Unknown Information | توضيح عدم توفر معلومات كافية في قاعدة المعرفة. |
| Conversation Memory | الحفاظ على سياق المحادثة عند طرح أسئلة متابعة. |


---
## 📸 Evidence

### Final Result

[Test1](./Screenshots/Test1.png)

[Test2](./Screenshots/Test2.png)

[Test3](./Screenshots/Test3.png)

[Test4](./Screenshots/Test4.png)


### Workflow

[Workflow](./Screenshots/workflow.png)

[Workflow](./Screenshots/workflow1.png)


---

## 🔗 Project Links

**Workflow:** [https://zapier.com/editor/383094876/draft/383094876/fields]

---

## 🚀 التحسينات المستقبلية (Future Improvements)

- دعم أنواع إضافية من المستندات إلى جانب PDF.
- إضافة آلية لتحديث المستندات وحذفها من قاعدة المعرفة.
- استخدام Metadata Filtering لتحسين دقة الاسترجاع.
- تجربة استراتيجيات مختلفة لتقسيم المستندات.
- تقييم نماذج Embeddings مختلفة.
- إضافة تقنيات متقدمة مثل Reranking.
- إظهار مصادر المعلومات المستخدمة في الإجابات.
- دمج النظام ضمن حلول أتمتة وذكاء اصطناعي أكبر.

---

## 📚 مخرجات المشروع (Learning Outcomes)

من خلال تنفيذ هذا المشروع، تم تطبيق وفهم:

- بناء نظام RAG باستخدام n8n.
- تصميم Knowledge Ingestion Pipeline.
- معالجة المستندات واستخراج النصوص.
- فهم العلاقة بين Documents وChunks وEmbeddings.
- العمل مع PostgreSQL وpgvector باستخدام Supabase.
- تطبيق Semantic Similarity Search.
- ربط Vector Database مع AI Agent كأداة خارجية.
- التمييز بين Conversational Memory وExternal Knowledge.
- تصميم مساعد ذكي يعتمد على مصادر معرفة خارجية.
- فهم الفصل بين Retrieval وGeneration.
- استكشاف الأخطاء في طبقات نظام RAG.


---
## 👩‍💻 Author

**[Maha Alzenati]**

[LinkedIn](https://www.linkedin.com/in/maha-alzenati-gamedev/) · [GitHub](https://github.com/mahaalzenati)

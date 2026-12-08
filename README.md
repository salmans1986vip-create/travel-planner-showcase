<div dir="rtl" align="center">

# مساعد تخطيط السفر الذكي
### AI Travel Planning Assistant

يخطط رحلتك يوماً بيوم في جدة والعلا والمدينة المنورة حسب ميزانيتك واهتماماتك

**[جرّب المساعد الآن ← salman-travel-planner.streamlit.app](https://salman-travel-planner.streamlit.app)**

</div>

![الواجهة الرئيسية](1-home.jpg)

<div dir="rtl">

## الفكرة

تختار الوجهة وعدد الأيام والمسافرين والميزانية واهتماماتك، والمساعد يبني لك برنامج رحلة يومي من أنشطة حقيقية، ويحسب التكلفة التقديرية، وتقدر تعدل الخطة بالمحادثة مثل: «اجعل اليوم الأول أخف» أو «استبدل التسوق بنشاط تراثي».

## أهم قرار في التصميم: لا نترك النموذج يخترع

- النموذج يختار الأنشطة من قاعدة البيانات فقط، وما يضيف أماكن من عنده.
- النظام يتحقق من الخطة برمجياً، ويرفض أي نشاط مختلق.
- التكلفة تنحسب بالكود، مو بالنموذج.
- لو تعذر الوصول للنموذج، يشتغل مخطط احتياطي ويوضح ذلك للمستخدم.
- تقدر تحفظ الخطة وتصدرها.

</div>

![مراحل العمل](2-pipeline.jpg)

![الخطة والتكلفة](3-plan.jpg)

<div dir="rtl">

## التقنيات

| المكون | التقنية |
|:---:|:---:|
| الواجهة | Streamlit |
| التنسيق | LangChain (LCEL، Pydantic، الأدوات المنظمة، ذاكرة المحادثة) |
| النموذج | GPT-OSS 120B عبر Groq |
| قاعدة البيانات | SQLite |
| الاختبارات | pytest |

## ملاحظات

- مشروع مقرر أساسيات LangChain (LCH303)، دبلوم الذكاء الاصطناعي التوليدي، جامعة الأمير مساعد بن عبدالرحمن، المجموعة 12.
- التكاليف تقديرية من بيانات تجريبية، ولا تمثل أسعاراً رسمية.
- كود المشروع خاص. للتعاون أو الاستفسار تواصل معي على لينكدين.

</div>

---

<div align="center">

**سلمان الحربي** · متخصص في الذكاء الاصطناعي التوليدي

[LinkedIn](https://www.linkedin.com/in/salman-alharbi-ai)

</div>

---

## English

**AI Travel Planning Assistant** builds a day-by-day itinerary for Jeddah, AlUla and Madinah based on trip length, travellers, budget and interests. The language model may only pick activities from the database; the system validates every plan in code, computes the budget in code, falls back to a rule-based planner when the model is unavailable, and lets you refine the plan by chat, save it and export it.

**Stack:** Streamlit · LangChain (LCEL, Pydantic, structured tools, chat memory) · GPT-OSS 120B via Groq · SQLite · pytest

**Live demo:** https://salman-travel-planner.streamlit.app

*Costs are estimates from sample data. The source code is private.*

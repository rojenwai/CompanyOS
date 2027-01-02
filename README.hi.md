# Company OS

**[Rojen Wairokpam](https://github.com/rojenwai) की रचना**

**इन भाषाओं में पढ़ें:** [English](README.md) · [Español](README.es.md) · [Français](README.fr.md) · हिन्दी

> **AI को अपने काम का आधार बनाने वाली टेक्नोलॉजी कंपनियों के लिए ओपन सोर्स ऑपरेटिंग सिस्टम।**
>
> संस्करण 3.1 · इसे क्लोन करें, अपनी ज़रूरतों के अनुसार ढालें और शुरुआती विचार से लेकर वैश्विक विस्तार तक अपनी कंपनी चलाएँ।

[![CI](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml/badge.svg)](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml) [![लाइसेंस](https://img.shields.io/badge/license-Apache_2.0-blue)](LICENSE)

<p align="center">
  <img src="images/demo.gif" width="100%" alt="टर्मिनल में CompanyOS का एक कमांड चलने पर रनटाइम चार एजेंट चुनता है, उन्हें चलाता है, उनके काम की समीक्षा करता है और एजेंटों का नक्शा दिखाता है" />
</p>

*यह रनटाइम का वास्तविक प्रदर्शन है। डिफ़ॉल्ट रूप से यह ऑफ़लाइन चलता है और मॉक प्रोवाइडर का उपयोग करता है। इसलिए एजेंटों का समन्वय
वास्तविक है, जबकि उनके जवाब सिम्युलेट किए गए हैं। वास्तविक जवाबों के लिए [मॉडल जोड़ें](runtime/README.md#providers)।*

Company OS कोई प्रॉम्प्ट संग्रह, कोड टेम्पलेट या व्यावसायिक योजना नहीं है। AI पर आधारित कंपनी कैसे चलती है, इसकी प्रामाणिक जानकारी का
**केंद्रीय स्रोत** Company OS है। इसमें संगठन का ढाँचा, इंजीनियरिंग संस्कृति, उत्पाद विकास, अनुसंधान,
संचालन, AI एजेंटों की टीम, उनका समन्वय, मेमोरी, मानक, टेम्पलेट, कार्यपुस्तिकाएँ और अलग-अलग क्षेत्रों के लिए
स्टार्टर किट शामिल हैं।

यह **हर उद्योग के लिए उपयुक्त** और **मॉड्यूलर** है। इसे किसी खास व्यवसाय को ध्यान में रखकर नहीं बनाया गया है। हर विभाग की
अपनी संक्षिप्त और संपूर्ण संचालन नियमावली है। सभी नियमावलियों का ढाँचा एक जैसा है, जिससे सिस्टम को समझना,
उसका विस्तार करना और प्रक्रियाओं को दोहराना आसान है।

**दायरा** — [AI की शीर्ष नेतृत्व टीम](ai/agents/executive/README.md) · 20 संपूर्ण विभाग · 107 AI एजेंट · 16 स्टार्टर किट · हर फ़ोल्डर की अपनी `README.md` में उसकी विषय सूची है।

**और यह काम भी करता है।** [रनटाइम](runtime/README.md) इन एजेंटों के काम का वास्तविक समन्वय करता है — नीचे देखें।

---

## दो हिस्से, ताकि बदलाव करना आसान हो

इस रिपॉज़िटरी के दो हिस्से हैं। हर हिस्से का काम समझ लेने पर यह साफ़ हो जाता है कि बदलाव कहाँ करना है।

| | [handbook/](handbook/README.md) — जिसे लोग **पढ़ते हैं** | [ai/](ai/README.md) — जिसके आधार पर AI **चलता है** |
|---|---|---|
| **सामग्री** | कंपनी की पहचान, प्रशासन, 20 विभागों की नियमावलियाँ, कार्यप्रवाह, मानक, कार्यपुस्तिकाएँ, टेम्पलेट, मार्गदर्शिकाएँ | 107 एजेंटों के विनिर्देश (शीर्ष नेतृत्व टीम + 20 प्रभाग), समन्वय कर्नेल, मेमोरी सिस्टम |
| **बदलाव का उद्देश्य** | बताना कि *आपकी* कंपनी कैसे काम करती है | तय करना कि कौन से एजेंट हों और किसे कौन सा काम मिले |
| **किसके लिए** | संस्थापक, कर्मचारी, नए सदस्य | एजेंटों की टीम |

एक तीसरा हिस्सा भी है जो दूसरे हिस्से को *चलाता है* — [runtime/](runtime/README.md)।

---

## एजेंट सचमुच काम करते हैं

[रनटाइम](runtime/README.md) [ai/agents/](ai/agents/README.md) में दिए गए एजेंटों के विनिर्देश पढ़ता है और
उनके काम का समन्वय करता है। वह अनुरोध के लिए ज़रूरी एजेंट चुनता है, केवल उन्हीं के अस्थायी इंस्टेंस बनाता है,
स्वतंत्र काम एक साथ चलाता है, उनकी समीक्षा करता है और नतीजों को मिलाकर अंतिम परिणाम तैयार करता है। इसे आज़माने के लिए
किसी अतिरिक्त पैकेज या API कुंजी की ज़रूरत नहीं है। बस Python 3.11 या उससे नया संस्करण चाहिए।

```bash
git clone https://github.com/rojenwai/CompanyOS.git
cd CompanyOS/runtime
python -m companyos run "Design and implement authentication for a web application."
```

```
CEO Agent
|-- Planner
|   `-- Task Decomposer
|       |-- Software Architect Agent                    [delegated]
|       |   |-- Backend Engineer Agent                       [done]
|       |   |-- Frontend Engineer Agent                      [done]
|       |   `-- API Architect Agent                          [done]
|       `-- Chief Security Officer Agent                [delegated]
|           `-- Security Architect Agent                     [done]
|-- Review panel (3)                                      [approve]
`-- CEO Agent                                                [done]
```

सभी 107 विनिर्देश एजेंटों की **परिभाषाएँ** हैं, यानी टेम्पलेट। हर बार केवल ज़रूरी एजेंटों के इंस्टेंस बनते हैं और
काम पूरा होते ही बंद हो जाते हैं। सभी 107 एजेंट कभी एक साथ नहीं चलते। अधिक जानकारी के लिए देखें
[ai/orchestration/runtime.md](ai/orchestration/runtime.md)।

---

## अपनी ज़रूरतों के अनुसार कैसे ढालें

Company OS पूरी तरह तैयार मिलता है। इसे *अपना* बनाने के लिए मुख्य रूप से **अनावश्यक चीज़ें हटाएँ** और **अपनी कंपनी का
परिचय भरें**। इस क्रम में आगे बढ़ें।

**1. अपनी कंपनी की पहचान तय करें** *(लगभग 30 मिनट)* — इन पाँच फ़ाइलों को संपादित करें। आपकी कंपनी की पहचान केवल यहीं
परिभाषित होती है। बाकी सभी जगह इन्हीं फ़ाइलों का संदर्भ दिया गया है।
[ध्येय](handbook/company/mission.md) · [दृष्टि](handbook/company/vision.md) · [सिद्धांत](handbook/company/principles.md) · [संरचना](handbook/company/structure.md) · [भूमिकाएँ](handbook/company/roles.md)

**2. स्टार्टर किट चुनें** *(लगभग 10 मिनट)* — अपनी कंपनी के प्रकार के अनुसार [किट](#स्टार्टर-किट) चुनें। इसमें बताया गया है कि
पहले कौन से विभाग सक्रिय करें। यह आपके क्षेत्र के मानक भी जोड़ती है। बाकी किट हटा दें।

**3. केवल ज़रूरी विभाग रखें** *(लगभग 30 मिनट)* — पहले ही दिन सभी बीस विभागों की ज़रूरत नहीं होती। शुरुआती दौर की
सॉफ़्टवेयर कंपनी आम तौर पर `product`, `engineering`, `design`, `post-launch`, `strategy` से काम चलाती है।
कोई विभाग हटाने के लिए `handbook/departments/<name>/` और `ai/agents/<name>/` मिटाएँ, सूचियों से उसकी पंक्तियाँ हटाएँ,
[scripts/check-structure.py](scripts/check-structure.py) में `DEPARTMENT_NAMES` से उसका नाम हटाएँ और फिर
नीचे दी गई जाँचें चलाएँ।
विभाग जोड़ने के लिए `python scripts/scaffold.py department <name>` चलाएँ।

**4. अपने एजेंट चुनें** *(लगभग 20 मिनट)* — [ai/agents/README.md](ai/agents/README.md) खोलें। जिन एजेंटों को आप चलाएँगे,
उन्हें रखें और बाकी हटा दें। एजेंट जोड़ने के लिए `python scripts/scaffold.py agent <department> <agent-name>` चलाएँ।

**5. नियम तय करें** *(निरंतर)* — [गुणवत्ता जाँच के मानदंड](handbook/governance/quality-gates.md),
[निर्णय लेने का ढाँचा](handbook/governance/decision-framework.md) और हर विभाग की `standards.md` में बदलाव करके
तय करें कि नियम कितने सख़्त हों।

### एक नज़र में देखें कि क्या बदलें

| | फ़ाइलें | सुझाव |
|---|---|---|
| ✏️ **हमेशा बदलें** | `handbook/company/*`, `ai/agents/*` | यही *आपकी* कंपनी और आपकी टीम हैं |
| ⚙️ **अक्सर बदलें** | विभाग की `standards.md`, `metrics.md`, `quality-gates.md`, `governance/*` | अपने मानकों के अनुसार ढालें |
| 📖 **पढ़ें, बदलाव न करें** | `handbook/guides/*` | ये आपके मार्गदर्शन के लिए हैं, कॉन्फ़िगरेशन के लिए नहीं |
| 🔒 **जैसा है वैसा रखें** | `handbook/templates/*`, `STRUCTURE.md`, `scripts/*`, `.github/*` | यह ढाँचा पूरे सिस्टम में एकरूपता बनाए रखता है |

### अपने बदलावों की जाँच करें

```bash
python scripts/check-links.py        # हर आंतरिक लिंक काम करता है
python scripts/check-structure.py    # विभाग और एजेंट विनिर्देश मानकों के अनुरूप हैं
python scripts/check-conventions.py  # हर फ़ोल्डर में README है और कोई अस्थायी नमूना पाठ नहीं है
python runtime/run_tests.py          # रनटाइम अब भी एजेंटों का समन्वय करता है
```

हर पुश और पुल अनुरोध (PR) पर CI में ये चारों जाँचें चलती हैं। अगर आपने कोई विभाग हटाया है, तो `check-links.py` उन सभी
लिंक की पहचान करता है जो अब भी उस विभाग की ओर इशारा करते हैं।

👉 विभाग या एजेंट को मैन्युअल रूप से जोड़ने की विधि सहित पूरी जानकारी के लिए **[CUSTOMIZE.md](CUSTOMIZE.md)** देखें।

---

## फ़ोल्डरों की संरचना

```
company-os/
│
├── handbook/                  ◀── पढ़ने की सारी सामग्री ─────────────────────────
│   ├── company/                   पहचान — ध्येय, दृष्टि, सिद्धांत, संरचना, भूमिकाएँ
│   ├── governance/                निर्णय लेने का ढाँचा, गुणवत्ता मानदंड, काम पूरा होने की परिभाषा
│   │
│   ├── departments/               20 विभागीय नियमावलियाँ, प्रत्येक में वही 18 फ़ाइलें
│   │   ├── engineering/  product/  design/  post-launch/  ai-engineering/
│   │   ├── research/  strategy/  data/  hardware/
│   │   ├── marketing/  sales/  customer-success/
│   │   └── operations/  hr/  finance/  legal/  security/  devops/
│   │       documentation/  investor-relations/
│   │           └─ README · mission · vision · principles · organization · roles
│   │              agents · workflows · playbooks · sops · decision-frameworks
│   │              standards · review-process · quality-gates · automation
│   │              metrics · dashboards · tools + templates/ checklists/ examples/
│   │
│   ├── workflows/                 विभागों के बीच की प्रक्रियाएँ (20 चरणों वाला SDLC)
│   ├── standards/                 कंपनी भर में लागू सभी मानकों की सूची
│   ├── playbooks/                 विचार-मंथन · MVP · लॉन्च · स्प्रिंट · भर्ती · पूँजी जुटाना
│   ├── templates/                 department-template/ + documents/ (PRD, RFC, ADR, OKR…)
│   └── guides/                    company-building-guide · onboarding-paths · okrs · example-company
│
├── ai/                        ◀── AI के संचालन का पूरा आधार ──────────────────
│   ├── agents/                    107 एजेंटों के विनिर्देश
│   │   ├── executive/             शीर्ष नेतृत्व — AI सह-संस्थापक · CTO · CPO · COO · CFO · CMO · CRO
│   │   │                          डिज़ाइन/विज्ञान/डेटा/सुरक्षा/कानून/कार्मिक प्रमुख · चीफ़ ऑफ़ स्टाफ़
│   │   └── engineering/ product/ post-launch/ design/ research/ ai-engineering/ …
│   │                              हर विभाग का अलग फ़ोल्डर, हर विभाग अपने प्रमुख को रिपोर्ट करता है
│   ├── orchestration/             कर्नेल — CEO एजेंट, योजनाकार, इंजन, समीक्षक
│   └── memory/                    14 प्रकार की मेमोरी + पुनर्प्राप्ति, संरक्षण, संस्करण प्रबंधन
│
├── runtime/                   ◀── निष्पादन योग्य कर्नेल ──────────────────────
│   ├── companyos/                 रजिस्ट्री · योजनाकार · कार्य विभाजक · चयनकर्ता · इंस्टेंस निर्माता
│   │                              शेड्यूलर · समीक्षक · परिणाम संकलक · एजेंटों का नक्शा
│   │                              प्रोवाइडर (anthropic · openai · local · mock) · टूल · मेमोरी
│   └── tests/                     222 परीक्षण, केवल मानक लाइब्रेरी, API कुंजियों की ज़रूरत नहीं
│
├── starter-kits/              ◀── अपनी कंपनी का प्रकार चुनें ────────────────────
│   └── ai-startup/ saas/ developer-tools/ enterprise-b2b/ marketplace/
│       consumer-app/ robotics/ drone/ embedded/ iot/ research-lab/
│
├── scripts/                       दस्तावेज़ों के CI टूल — check-links.py, check-structure.py
├── .github/                       इश्यू/PR टेम्पलेट, सामुदायिक दिशानिर्देश, CI कार्यप्रवाह
│
└── README.md  CUSTOMIZE.md  STRUCTURE.md  GLOSSARY.md
    CONTRIBUTING.md  CHANGELOG.md  ROADMAP.md  LICENSE  NOTICE
```

---

## विषय सूची

- [अपनी ज़रूरतों के अनुसार कैसे ढालें](#अपनी-ज़रूरतों-के-अनुसार-कैसे-ढालें) · [फ़ोल्डरों की संरचना](#फ़ोल्डरों-की-संरचना)
- [यहाँ से शुरू करें](#यहाँ-से-शुरू-करें) · [रिपॉज़िटरी की जानकारी और परंपराएँ](#रिपॉज़िटरी-की-जानकारी-और-परंपराएँ)
- [handbook/ — पढ़ने की सामग्री](#handbook--पढ़ने-की-सामग्री)
- [ai/ — मशीन का हिस्सा](#ai--मशीन-का-हिस्सा)
- [संस्थापक का सफ़र](#संस्थापक-का-सफ़र) — विचार → परख → निर्माण → लॉन्च → बिक्री → पूँजी जुटाना → विस्तार
- [स्टार्टर किट](#स्टार्टर-किट) · [स्वचालन](#स्वचालन)
- [डिज़ाइन के मूल सिद्धांत](#डिज़ाइन-के-मूल-सिद्धांत) · [योगदान](#योगदान-और-विस्तार) · [लाइसेंस](#लाइसेंस)

---

## यहाँ से शुरू करें

1. **पहली बार कंपनी शुरू कर रहे हैं?** **[कंपनी बनाने की मार्गदर्शिका](handbook/guides/company-building-guide.md)** पढ़ें। इसमें कंपनी बनाने और चलाने के सभी चरण और ज़रूरी कौशल दिए गए हैं।
2. **इसे अपनी कंपनी के अनुरूप ढाल रहे हैं?** **[CUSTOMIZE.md](CUSTOMIZE.md)** के निर्देशों का पालन करें।
3. **OS अपना रहे हैं?** [कंपनी की पहचान](handbook/company/README.md) → [प्रशासन](handbook/governance/README.md) → [कर्नेल](ai/orchestration/README.md) + [मेमोरी](ai/memory/README.md)।
4. **किसी खास तरह की कंपनी बना रहे हैं?** एक [स्टार्टर किट](#स्टार्टर-किट) चुनें।

> हर डायरेक्टरी की अपनी `README.md` में उसकी विषय सूची है। यह पेज मुख्य विषय सूची है। पूरी जानकारी के लिए किसी भी लिंक से संबंधित अनुभाग की सूची खोलें।

## रिपॉज़िटरी की जानकारी और परंपराएँ

| फ़ाइल | उद्देश्य |
|---|---|
| [CUSTOMIZE.md](CUSTOMIZE.md) | इस रिपॉज़िटरी को अपने अनुसार कैसे ढालें |
| [STRUCTURE.md](STRUCTURE.md) | रिपॉज़िटरी का नक्शा और नामकरण व लेखन की परंपराएँ |
| [GLOSSARY.md](GLOSSARY.md) | साझा शब्दावली |
| [CONTRIBUTING.md](CONTRIBUTING.md) | विभाग, एजेंट और दस्तावेज़ कैसे जोड़ें |
| [CHANGELOG.md](CHANGELOG.md) · [ROADMAP.md](ROADMAP.md) | क्या बदला · आगे क्या होगा |
| [LICENSE](LICENSE) | Apache 2.0 |
| [NOTICE](NOTICE) | साझा करते समय मूल लेखक का श्रेय बनाए रखें |

---

## handbook/ — पढ़ने की सामग्री

पूरी सूची — **[handbook/README.md](handbook/README.md)**

| अनुभाग | सामग्री |
|---|---|
| [company/](handbook/company/README.md) | [ध्येय](handbook/company/mission.md) · [दृष्टि](handbook/company/vision.md) · [सिद्धांत](handbook/company/principles.md) · [संरचना](handbook/company/structure.md) · [भूमिकाएँ](handbook/company/roles.md) |
| [governance/](handbook/governance/README.md) | [निर्णय लेने का ढाँचा](handbook/governance/decision-framework.md) · [गुणवत्ता जाँच के मानदंड](handbook/governance/quality-gates.md) · [संचार के नियम](handbook/governance/communication-rules.md) · [काम पूरा होने की परिभाषा](handbook/governance/definition-of-done.md) · [विफलताओं का प्रबंधन](handbook/governance/failure-handling.md) |
| [workflows/](handbook/workflows/README.md) | 20 चरणों वाला [SDLC](handbook/workflows/sdlc.md) |
| [standards/](handbook/standards/README.md) | पूरी कंपनी में लागू सभी मानकों की सूची |
| [templates/](handbook/templates/README.md) | [विभाग का टेम्पलेट](handbook/templates/department-template/) · 17 [दस्तावेज़ टेम्पलेट](handbook/templates/documents/README.md) — [PRD](handbook/templates/documents/prd.md) · [RFC](handbook/templates/documents/rfc.md) · [ADR](handbook/templates/documents/adr.md) · [घटना रिपोर्ट](handbook/templates/documents/incident-report.md) · [सुरक्षा समीक्षा](handbook/templates/documents/security-review.md) · [रिलीज़ जाँच सूची](handbook/templates/documents/release-checklist.md) · [OKR](handbook/templates/documents/okr.md) · [एक पृष्ठ का सारांश](handbook/templates/documents/one-pager.md) · [नियुक्ति प्रस्ताव पत्र](handbook/templates/documents/offer-letter.md) · [रोज़गार अनुबंध](handbook/templates/documents/employment-agreement.md) · [निदेशक मंडल के लिए ताज़ा जानकारी](handbook/templates/documents/board-update.md) · [बिक्री प्रस्ताव](handbook/templates/documents/sales-proposal.md) · [QBR](handbook/templates/documents/qbr.md) · [DPA](handbook/templates/documents/dpa.md) |
| [playbooks/](handbook/playbooks/README.md) | [विचार-मंथन](handbook/playbooks/brainstorming-ideas.md) · [विचार परखना](handbook/playbooks/validating-an-idea.md) · [MVP बनाना](handbook/playbooks/building-an-mvp.md) · [लॉन्च करना](handbook/playbooks/launching-a-product.md) · [स्प्रिंट चलाना](handbook/playbooks/running-a-sprint.md) · [इंजीनियर की भर्ती](handbook/playbooks/hiring-an-engineer.md) · [निवेशकों के सामने प्रस्तुति](handbook/playbooks/pitching-to-investors.md) · [पूँजी जुटाना](handbook/playbooks/fundraising.md) · [ग्राहक की शिकायत](handbook/playbooks/handling-a-customer-complaint.md) · [टीम का विस्तार](handbook/playbooks/scaling-a-team.md) · [अंतरराष्ट्रीय विस्तार](handbook/playbooks/international-expansion.md) |
| [guides/](handbook/guides/README.md) | [कंपनी बनाने की मार्गदर्शिका](handbook/guides/company-building-guide.md) · [नए सदस्यों के लिए शुरुआती चरण](handbook/guides/onboarding-paths.md) · [OKRs](handbook/guides/okrs.md) · [विस्तृत उदाहरण](handbook/guides/example-company.md) |

### विभाग (20)

पूरी सूची — **[handbook/departments/README.md](handbook/departments/README.md)**

| विभाग | ज़िम्मेदारी |
|---|---|
| [engineering/](handbook/departments/engineering/README.md) | सुरक्षित, परीक्षित और आसानी से रखरखाव योग्य सॉफ़्टवेयर, मानक, समीक्षा और डिलीवरी |
| [product/](handbook/departments/product/README.md) | *सही* उत्पाद — ज़रूरतों की खोज, PRD, प्राथमिकताएँ, रोडमैप, बाज़ार से मेल (PMF) |
| [post-launch/](handbook/departments/post-launch/README.md) | रिलीज़ के बाद विश्वसनीयता — निगरानी, घटनाएँ, रखरखाव, [तकनीकी ऋण](handbook/departments/post-launch/technical-debt/), समर्थन की समाप्ति (EOL) |
| [design/](handbook/departments/design/README.md) | इस्तेमाल में आसान और सुलभ अनुभव, [डिज़ाइन सिस्टम](handbook/departments/design/design-system.md) |
| [research/](handbook/departments/research/README.md) | आगे क्या बनाएँ — [विचार सृजन](handbook/departments/research/ideation.md), [TRL](handbook/departments/research/technology-readiness.md), [अवसरों का अंक निर्धारण](handbook/departments/research/opportunity-scoring.md) |
| [ai-engineering/](handbook/departments/ai-engineering/README.md) | AI उत्पाद बनाना — RAG, [मूल्यांकन](handbook/departments/ai-engineering/evaluation-and-testing.md), [प्रॉम्प्ट के मानक](handbook/departments/ai-engineering/prompt-engineering.md), [AI सुरक्षा](handbook/departments/ai-engineering/ai-security.md) |
| [strategy/](handbook/departments/strategy/README.md) | कंपनी बनाना — [जीवनचक्र](handbook/departments/strategy/startup-lifecycle.md), [बाज़ार](handbook/departments/strategy/market-analysis.md), [व्यवसाय मॉडल](handbook/departments/strategy/business-model.md), [प्रति इकाई आय और लागत](handbook/departments/strategy/unit-economics.md) |
| [security/](handbook/departments/security/README.md) | खतरों का मॉडल बनाना, पेनिट्रेशन टेस्टिंग, कमज़ोरियों का प्रबंधन, अनुपालन, गोपनीयता |
| [devops/](handbook/departments/devops/README.md) | CI/CD, कोड के रूप में इन्फ़्रास्ट्रक्चर, रिलीज़, विश्वसनीयता (DORA/SRE) |
| [finance/](handbook/departments/finance/README.md) | पूर्वानुमान, बजट, लेखांकन, बिलिंग, उपलब्ध पूँजी से काम चलने की अवधि, लागत |
| [legal/](handbook/departments/legal/README.md) | अनुबंध, बौद्धिक संपदा, अनुपालन, गोपनीयता और शर्तें |
| [hr/](handbook/departments/hr/README.md) | भर्ती, नए कर्मचारियों का परिचय और प्रशिक्षण, प्रदर्शन, संस्कृति |
| [operations/](handbook/departments/operations/README.md) | नियमित कार्यचक्र, परियोजना प्रबंधन, प्रक्रियाएँ, आपूर्तिकर्ता और ज्ञान प्रबंधन |
| [marketing/](handbook/departments/marketing/README.md) | बाज़ार में पहचान, सामग्री/SEO, ब्रांड, वृद्धि, [मनोविज्ञान](handbook/departments/marketing/psychology.md) |
| [sales/](handbook/departments/sales/README.md) | बिक्री — [विधि](handbook/departments/sales/methodology.md), [मनोविज्ञान](handbook/departments/sales/psychology.md), [माध्यम](handbook/departments/sales/channels.md) |
| [customer-success/](handbook/departments/customer-success/README.md) | ग्राहकों को शुरुआत कराना, ग्राहक संबंधों का आकलन, ग्राहकों को बनाए रखना, विस्तार |
| [data/](handbook/departments/data/README.md) | पाइपलाइन, मेट्रिक्स की परत, विश्लेषण, डेटा प्रशासन |
| [documentation/](handbook/departments/documentation/README.md) | उत्पाद और API के दस्तावेज़, ज्ञानकोश, सामग्री को अद्यतन रखना |
| [hardware/](handbook/departments/hardware/README.md) | भौतिक उत्पादों के लिए फ़र्मवेयर, इलेक्ट्रॉनिक्स, यांत्रिकी और परीक्षण |
| [investor-relations/](handbook/departments/investor-relations/README.md) | निवेशकों को ताज़ा जानकारी, निदेशक मंडल का संचालन, हिस्सेदारी तालिका |

---

## ai/ — मशीन का हिस्सा

पूरी सूची — **[ai/README.md](ai/README.md)**

| अनुभाग | सामग्री |
|---|---|
| [agents/](ai/agents/README.md) | **107 एजेंटों के विनिर्देशों** की रजिस्ट्री + [11 खंडों वाला मानक विनिर्देश](ai/agents/agent-template.md) |
| [agents/executive/](ai/agents/executive/README.md) | **AI की शीर्ष नेतृत्व टीम** — [AI सह-संस्थापक](ai/agents/executive/ai-cofounder-agent.md) · [CTO](ai/agents/executive/cto-agent.md) · [CPO](ai/agents/executive/cpo-agent.md) · [COO](ai/agents/executive/coo-agent.md) · [CFO](ai/agents/executive/cfo-agent.md) · [CRO](ai/agents/executive/cro-agent.md) · [CMO](ai/agents/executive/cmo-agent.md) · [मुख्य डिज़ाइनर](ai/agents/executive/chief-designer-agent.md) · [मुख्य वैज्ञानिक](ai/agents/executive/chief-scientist-agent.md) · [CDO](ai/agents/executive/chief-data-officer-agent.md) · [CSO](ai/agents/executive/chief-security-officer-agent.md) · [CLO](ai/agents/executive/chief-legal-officer-agent.md) · [CPeO](ai/agents/executive/chief-people-officer-agent.md) · [चीफ़ ऑफ़ स्टाफ़](ai/agents/executive/chief-of-staff-agent.md) |
| [orchestration/](ai/orchestration/README.md) | [CEO एजेंट](ai/orchestration/ceo-agent.md) · [योजनाकार](ai/orchestration/planner.md) · [कार्य विभाजक](ai/orchestration/task-decomposer.md) · [समन्वयक](ai/orchestration/coordinator.md) · [समीक्षक](ai/orchestration/reviewer.md) · [QA](ai/orchestration/qa-reviewer.md)/[सुरक्षा](ai/orchestration/security-reviewer.md)/[दस्तावेज़](ai/orchestration/documentation-reviewer.md) के समीक्षक · [अनुमोदन](ai/orchestration/approval-engine.md)/[निष्पादन](ai/orchestration/execution-engine.md)/[सुधार](ai/orchestration/continuous-improvement-engine.md) के इंजन · [जीवनचक्र](ai/orchestration/execution-lifecycle.md) |
| [memory/](ai/memory/README.md) | 14 प्रकार की मेमोरी (सत्र → कंपनी, परियोजना, ग्राहक, निर्णय, [सीखे गए सबक](ai/memory/lessons-learned.md), [प्रॉम्प्ट](ai/memory/prompt-memory.md), [ज्ञानकोश](ai/memory/knowledge-base.md)…) + [संदर्भ](ai/memory/context-management.md) · [पुनर्प्राप्ति](ai/memory/retrieval.md) · [संरक्षण और संस्करण प्रबंधन](ai/memory/retention-and-versioning.md) |

> `ai/` (AI एजेंटों की **टीम**) और [handbook/departments/ai-engineering/](handbook/departments/ai-engineering/README.md) (AI उत्पाद बनाने की **विशेषज्ञता**) के बीच अंतर समझें।

---

## संस्थापक का सफ़र

यहाँ कंपनी के पूरे सफ़र के हर चरण के लिए संबंधित दस्तावेज़ दिया गया है। [कंपनी बनाने की मार्गदर्शिका](handbook/guides/company-building-guide.md) में इस पूरे सफ़र का वर्णन है।

| चरण | संबंधित दस्तावेज़ |
|---|---|
| **0 · विचार-मंथन** | [विचार सृजन](handbook/departments/research/ideation.md) · [कार्यपुस्तिका](handbook/playbooks/brainstorming-ideas.md) |
| **1 · विचार परखें** | [विचार की पुष्टि](handbook/departments/strategy/idea-validation.md) · [उत्पाद की ज़रूरतों की खोज](handbook/departments/product/discovery.md) · [कार्यपुस्तिका](handbook/playbooks/validating-an-idea.md) |
| **2 · आकलन और प्राथमिकता तय करें** | [तकनीकी तत्परता (TRL)](handbook/departments/research/technology-readiness.md) · [अवसरों का अंक निर्धारण](handbook/departments/research/opportunity-scoring.md) · [बाज़ार विश्लेषण](handbook/departments/strategy/market-analysis.md) |
| **3 · व्यवसाय मॉडल** | [व्यवसाय मॉडल और मूल्य निर्धारण](handbook/departments/strategy/business-model.md) · [प्रति इकाई आय और लागत](handbook/departments/strategy/unit-economics.md) |
| **4 · निर्माण करें** | [SDLC](handbook/workflows/sdlc.md) · [MVP कार्यपुस्तिका](handbook/playbooks/building-an-mvp.md) · [इंजीनियरिंग](handbook/departments/engineering/README.md) · [डिज़ाइन](handbook/departments/design/README.md) |
| **5 · लॉन्च करें** | [लॉन्च कार्यपुस्तिका](handbook/playbooks/launching-a-product.md) · [रिलीज़ प्रबंधन](handbook/departments/post-launch/release-management.md) |
| **6 · बेचें** | [कैसे बेचें](handbook/departments/sales/methodology.md) · [खरीदार का मनोविज्ञान](handbook/departments/sales/psychology.md) · [कहाँ बेचें](handbook/departments/sales/channels.md) · [GTM](handbook/departments/strategy/go-to-market.md) |
| **7 · पूँजी जुटाएँ** | [निवेशकों के सामने प्रस्तुति](handbook/departments/strategy/pitching.md) · [निवेशकों की खोज](handbook/departments/strategy/finding-investors.md) · [पूँजी जुटाने की कार्यपुस्तिका](handbook/playbooks/fundraising.md) |
| **8 · संचालन और विस्तार करें** | [नियमित कार्यचक्र](handbook/guides/company-building-guide.md) · [OKRs](handbook/guides/okrs.md) · [निरंतर सुधार](handbook/departments/post-launch/continuous-improvement.md) |

---

## स्टार्टर किट

अलग-अलग प्रकार की कंपनियों के लिए पहले से तैयार किट में मूल Company OS के साथ उस क्षेत्र के लिए ज़रूरी बदलाव शामिल हैं — [starter-kits/](starter-kits/README.md) देखें।

[ai-startup](starter-kits/ai-startup/) · [saas](starter-kits/saas/) · [developer-tools](starter-kits/developer-tools/) · [enterprise-b2b](starter-kits/enterprise-b2b/) · [marketplace](starter-kits/marketplace/) · [consumer-app](starter-kits/consumer-app/) · [robotics](starter-kits/robotics/) · [drone](starter-kits/drone/) · [embedded](starter-kits/embedded/) · [iot](starter-kits/iot/) · [research-lab](starter-kits/research-lab/) · [fintech](starter-kits/fintech/) · [healthtech](starter-kits/healthtech/) · [climate-tech](starter-kits/climate-tech/) · [gaming](starter-kits/gaming/) · [edtech](starter-kits/edtech/)

## स्वचालन

| स्क्रिप्ट | उद्देश्य |
|---|---|
| [scripts/scaffold.py](scripts/scaffold.py) | टेम्पलेट से नए विभाग या एजेंट का ढाँचा बनाएँ |
| [scripts/check-links.py](scripts/check-links.py) | जाँचें कि हर आंतरिक लिंक काम करता है |
| [scripts/check-structure.py](scripts/check-structure.py) | जाँचें कि विभाग और एजेंट विनिर्देश मानकों के अनुरूप हैं |
| [scripts/check-conventions.py](scripts/check-conventions.py) | जाँचें कि हर फ़ोल्डर की अपनी सूची है और कोई अस्थायी नमूना पाठ नहीं बचा है |

हर पुश और PR पर CI में तीनों जाँच स्क्रिप्ट चलती हैं ([.github/](.github/) में इश्यू और PR के टेम्पलेट, आचार संहिता,
सुरक्षा नीति, सहायता, फ़ंडिंग और निष्क्रिय इश्यू सँभालने वाला बॉट भी हैं)।

---

## डिज़ाइन के मूल सिद्धांत

- **दो स्पष्ट हिस्से** — लोगों के लिए [handbook/](handbook/README.md) और एजेंटों की टीम के लिए [ai/](ai/README.md)। दोनों की भूमिकाएँ स्पष्ट होने से बदलाव करना आसान है।
- **मॉड्यूलर और हर उद्योग के लिए उपयुक्त** — SaaS, AI, रोबोटिक्स, एम्बेडेड सिस्टम, IoT, हार्डवेयर, ड्रोन, स्वास्थ्य सेवा, फ़िनटेक, जलवायु तकनीक, अनुसंधान प्रयोगशालाओं, डेवलपर टूल, उपभोक्ता और उद्यम क्षेत्र के लिए उपयोगी है।
- **हर जगह एक जैसा ढाँचा** — हर विभाग [मानक ढाँचा](STRUCTURE.md#standard-department-structure) अपनाता है और हर एजेंट [मानक विनिर्देश](ai/agents/agent-template.md) का पालन करता है। इस एकरूपता से सिस्टम का विस्तार आसान होता है।
- **अनुमानों से अधिक साक्ष्य को महत्व · बुनियादी सिद्धांतों से शुरुआत · दीर्घकालिक मूल्य** — [handbook/company/principles.md](handbook/company/principles.md) देखें।
- **वास्तविक उपयोग के लिए तैयार, कोई अधूरा नमूना नहीं** — हर दस्तावेज़ सीधे इस्तेमाल करने के लिए लिखा गया है।

---

## योगदान और विस्तार

विभाग जोड़ने के लिए [handbook/templates/department-template/](handbook/templates/department-template/) की कॉपी बनाएँ
और उसमें विवरण भरें। एजेंट जोड़ने के लिए [ai/agents/agent-template.md](ai/agents/agent-template.md) की कॉपी बनाएँ। PR खोलने से पहले
`python scripts/check-links.py` और `python scripts/check-structure.py` चलाएँ।
सभी परंपराओं की जानकारी के लिए [CONTRIBUTING.md](CONTRIBUTING.md) देखें या
[शुरुआत के लिए उपयुक्त इश्यू](https://github.com/rojenwai/CompanyOS/labels/good%20first%20issue) चुनें।

अगर Company OS आपके काम आता है, तो इसे स्टार दें। इससे दूसरे संस्थापकों को इसे खोजने में मदद मिलेगी।

> इस रिपॉज़िटरी की नींव एक ही फ़ाइल में लिखी गई संचालन नियमावली थी। उसे ऊपर दिए गए ढाँचे में बाँटा गया है।
> उसका पूरा पाठ Git के इतिहास में सुरक्षित है (विभाजन से पहले की `README.md`)।

---

## इसी लेखक की अन्य परियोजनाएँ

- [SimuLab](https://github.com/rojenwai/simulab-sandbox) — कुछ नियम लिखें और अपने ब्राउज़र में एक दुनिया को चलते हुए देखें
- [Astralis](https://github.com/rojenwai/astralis-universe) — ब्रह्मांड की वास्तविक घटनाओं से बनती सजीव कला और संगीत

---

## श्रेय

Company OS की संकल्पना, डिज़ाइन और निर्माण [Rojen Wairokpam](https://github.com/rojenwai) ने किया है।

---

## लाइसेंस

Company OS को [Apache License 2.0](LICENSE) के तहत जारी किया गया है। आप इसे मुफ़्त में क्लोन कर सकते हैं, अपनी ज़रूरतों के अनुसार ढाल सकते हैं और व्यावसायिक रूप से इस्तेमाल कर सकते हैं। अगर आप इसे साझा करते हैं या इसके आधार पर कुछ बनाते हैं, तो मूल लेखक को श्रेय देने वाली [LICENSE](LICENSE) और [NOTICE](NOTICE) फ़ाइलें साथ रखें।

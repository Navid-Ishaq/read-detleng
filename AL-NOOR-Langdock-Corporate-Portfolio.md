# AL-NOOR | Applied AI Solutions Portfolio

### From business challenges to working digital products

**AI-Assisted Product Builder · Business Workflow Design · AI Adoption & Implementation**

> **I identify real-world business challenges and transform them into practical AI-powered solutions.**
>
> My strength lies in understanding business requirements, designing intelligent workflows, orchestrating AI tools, and turning ideas into functional products.
>
> I combine business understanding, product thinking, AI-assisted development, automation and practical testing to create scalable solutions that address real operational needs.
>
> My portfolio demonstrates what I can build, how I approach problems and how I translate emerging AI technologies into practical business value.
>
> **I do not simply study artificial intelligence. I apply it to real-world challenges.**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("BUSINESS DISCOVERY<br/>Identify real operational needs") --> B("PRODUCT & WORKFLOW DESIGN<br/>Define requirements and user journeys")
    B --> C("AI-ASSISTED IMPLEMENTATION<br/>Architecture, code and targeted patches")
    C --> D("HUMAN REVIEW & TESTING<br/>Inspect, refine and validate")
    D --> E("WORKING BUSINESS SOLUTIONS<br/>Deploy, document and improve")
    E --> B
    class A blue;
    class B violet;
    class C cyan;
    class D gold;
    class E green;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

| Business discovery | Product ownership | Practical delivery |
|---|---|---|
| Understand real user needs | Define workflows and review designs | Coordinate AI-assisted implementation, deployment and testing |

**My role:** I lead business discovery, product decisions and practical delivery with AI-assisted engineering. I do not claim to be a traditional coder or to have independently authored all source code.

---

## Flagship project — AL-NOOR educational ecosystem


**AL-NOOR Asian Educational Centre | AapKaUstaad.com**  
**Portfolio case study for Langdock — Build Your Own Role**  
30 November 2026 · Living document

[Academy website](https://aapkaustaad.com/) · [Learning platform](https://aapkaustaad.com/learning/) · [Source repository](https://github.com/Navid-Ishaq/aapkaustaad-website)

> **BUSINESS DISCOVERY → PRODUCT DESIGN → AI-ASSISTED IMPLEMENTATION → EDUCATIONAL DELIVERY**
>
> A practical portfolio case study showing how academy workflows evolved into a connected learning platform.

| 🎯 Product focus | 🌐 Learning focus | 🧠 AI approach | 🛠️ Delivery approach |
|---|---|---|---|
| Real business workflows | Multilingual assessment | Human-reviewed content | Iterative implementation |

**Diagram colour guide:** 🔵 entry / platform · 🩵 workflow / communication · 🟣 decision / AI · 🟠 review / administration · 🟢 approved / enabled · 🩷 restricted / external handoff. Colours are visual guides, not audited status indicators. Solid blue, cyan, violet, amber, emerald and pink distinguish the functional layers.

## Explore the case study

- [Executive summary](#executive-summary)
- [1. The business problem](#1-the-business-problem)
- [2. The starting point: an academy-controlled student community](#2-the-starting-point-an-academy-controlled-student-community)
- [3. Student onboarding and lifecycle management](#3-student-onboarding-and-lifecycle-management)
- [4. Reusing existing educational assets: XML to JSON migration](#4-reusing-existing-educational-assets-xml-to-json-migration)
- [5. Course and test administration](#5-course-and-test-administration)
- [6. Personalised learning and assessment](#6-personalised-learning-and-assessment)
- [7. Teacher empowerment: question-level content management](#7-teacher-empowerment-question-level-content-management)
- [8. Human-in-the-loop AI content generation](#8-human-in-the-loop-ai-content-generation)
- [9. One-click educational material export](#9-one-click-educational-material-export)
- [10. Teaching and video production studio](#10-teaching-and-video-production-studio)
- [11. The public website: course discovery and enquiries](#11-the-public-website-course-discovery-and-enquiries)
- [12. High-level system architecture](#12-high-level-system-architecture)
- [13. How we built it: human-led, AI-assisted engineering](#13-how-we-built-it-human-led-ai-assisted-engineering)
- [14. Business value and relevance to Langdock](#14-business-value-and-relevance-to-langdock)
- [15. Current scope and next steps](#15-current-scope-and-next-steps)
- [16. Portfolio evidence and limitations](#16-portfolio-evidence-and-limitations)

---

## Executive summary

I approached this project from the perspective of an educational business operator: how can an academy in Spain serve multilingual learners, manage enrolments, support teachers, reuse existing educational assets and scale its courses without repeatedly building new software or relying on manual processes?

The first solution was a private student communication system. It evolved into a connected learning ecosystem with student onboarding, course administration, practice and mock examinations, multilingual teaching references, AI-assisted content generation and a browser-based teaching video studio. The existing public website also provides course discovery through a chatbot and an enquiry form with automatic acknowledgement.

The distinguishing feature of this project is its development methodology. I defined business requirements, made product decisions, reviewed visual prototypes and tested workflows; Codex and subsequently ChatGPT assisted with architecture, implementation and iterative code patches. I applied and deployed the changes and provided feedback. The result is an example of human-led, AI-assisted product development rather than a claim of unaided software engineering.

This case study describes the workflows as implemented or reported in our project discussions, supported by a selective source review. It does not claim independently audited security, measured business outcomes or comprehensive live verification.

**At a glance — connected educational journey**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart LR
    A("Discover courses") --> B("Enrol and onboard") --> C("Learn and practise") --> D("Teacher support") --> E("Reusable learning content")
    E --> C
    class A blue;
    class B cyan;
    class C green;
    class D violet;
    class E gold;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

---

## 1. The business problem

AL-NOOR serves learners preparing for examinations and professional qualifications in Spain. Students have different language needs, study schedules and levels of confidence. Teachers must repeatedly explain difficult questions, distribute revision material and prepare educational videos. Administrators must manage enrolments, communication, time-limited access and a growing bank of course material.

The design challenge was to make these activities part of a reusable system, without forcing staff to abandon familiar channels such as email, WhatsApp and YouTube or discard existing examination content.

| Stakeholder | Problem | Design objective |
|---|---|---|
| Prospective student | Repeated questions about courses, fees and schedules | Self-service discovery and prompt acknowledgement |
| Enrolled student | Language barriers, fragmented support, limited practice opportunities | Personalised learning and group communication |
| Teacher | Repetitive explanations, screenshots and video preparation | Reusable content and streamlined teaching workflows |
| Administrator | Manual onboarding, access tracking and content uploads | Configurable policies and assisted operations |
| Academy | Growing data and additional courses | Maintainable, extensible architecture |

---

## 2. The starting point: an academy-controlled student community

We began with private student chat rather than a full learning management system. Students log in to the academy website, enter their assigned group and exchange messages in a familiar WhatsApp-style interface. Teachers can participate and answer questions. Student accounts and group membership are managed through Supabase.

Text messaging was supplemented with voice notes of up to two minutes, allowing students to express questions verbally when typing is inconvenient. The goal was to make communication accessible while retaining academy control over group membership.

As the chat system grew, we considered data retention: storing every historical conversation indefinitely would increase storage needs. We added an administrator-controlled cleanup workflow that selects a cutoff date, requests confirmation and deletes older chat history while preserving newer conversations. This is a manual, confirmed retention operation, not a scheduled deletion service. Storage savings have not been measured; attachment cleanup and backup retention should be separately verified.

---

## 3. Student onboarding and lifecycle management

Creating a student account involves more than a login. The administrator records the student's name and email, creates initial credentials, assigns a group and specifies access duration (for example, two or three months). This links enrolment to the services the student should receive.

### Assisted welcome communication

The account-creation workflow prepares a welcome message using the enrolment details. Staff can edit the simple text, review the formatted version and copy it. The Gmail option opens the recipient's address; the administrator pastes the formatted content, adds the initial password using the dedicated copy control and sends from their own authorised account. The same welcome information can be copied into a WhatsApp workflow, or rendered as a downloadable JPG for manual attachment and sharing.

This is assisted preparation and distribution, not fully automated email or WhatsApp sending. A future security enhancement is to replace emailed initial passwords with expiring activation links or another secure credential delivery mechanism.

**Visual workflow 01 · Student onboarding**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("Create student") --> B("Assign group and enrolment duration")
    B --> C("Prepare editable welcome message")
    C --> D("Formatted email")
    C --> E("WhatsApp text or JPG")
    D --> F("Staff reviews and sends")
    E --> F
    F --> G("Student logs in")
    G --> H("Private group chat")
    G --> I("Learning platform")
    class A blue;
    class B cyan;
    class G,H,I green;
    class C violet;
    class D,F gold;
    class E pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

### Access policies and administrator control

We separated enrolment expiry from inactivity suspension. The administrator can grant access for a specified period and configure an inactivity threshold, such as five or seven days. If the learner does not use the platform within the configured interval, access can be suspended even if the enrolment period has not expired. The student must contact the academy for reactivation. The administrator can also manually suspend, reactivate or delete accounts as appropriate.

The objective is to support regular study and give the academy opportunities to follow up with inactive learners. This is policy-based access control rather than merely a login screen. Automatic inactivity enforcement may occur when the relevant access check runs; it is not represented as a continuously running background scheduler.

**Visual workflow 02 · Access policy decision tree**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("Student requests access") --> B{Enrolment valid?}
    B -- No --> C("Access denied")
    B -- Yes --> D{Inactivity or suspension policy triggered?}
    D -- No --> E("Allow learning access")
    D -- Yes --> F("Access suspended")
    F --> G("Contact administrator")
    G --> H("Authorised reactivation")
    H --> A
    class A blue;
    class E,H green;
    class B,D violet;
    class G gold;
    class C,F pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

---

## 4. Reusing existing educational assets: XML to JSON migration

The academy already had tests in XML format. Recreating the question bank manually would have wasted existing work. We developed a conversion workflow to transform the source material into the JSON structure used by the learning platform, retaining questions, answer options, correct-answer references, feedback and images where present.

Initially, a PowerShell command named `test` launched a graphical interface for uploading an individual test. We then identified a scaling problem: if there were 100 tests, the administrator would have to repeat the same process 100 times. A second command, `bulk`, introduced a folder-selection GUI for processing many tests in a single workflow. The authorised operator supplies the required Supabase credentials and confirms the upload; the tests are stored in Supabase.

**Visual workflow 03 · XML-to-JSON migration**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart LR
    A("Existing XML tests") --> B("Conversion to structured JSON")
    B --> C{Upload mode}
    C --> D("Single test GUI")
    C --> E("Bulk folder GUI")
    D --> F("Authorised confirmation")
    E --> F
    F --> G("Supabase")
    G --> H("Review and publish")
    class A blue;
    class B cyan;
    class G,H green;
    class C violet;
    class D,E gold;
    class F pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

The verification described here includes operator confirmation and review. The exact coverage of automated validation and post-upload reconciliation has not been independently audited. The service-role key is a privileged secret and must never appear in public frontend code, portfolio screenshots or this document. The upload tooling should remain restricted to authorised operators.

---

## 5. Course and test administration

We designed the learning platform around reusable courses instead of hard-coding a single examination. The administrator can create courses, add tests, publish them for students, move or copy tests between courses and delete unnecessary tests. Copying is particularly useful when educational content is applicable to more than one programme.

Driving Theory tests are already present in the new platform. The academy also holds existing examination material for Taxi Barcelona, Taxi Madrid, Taxi Valencia and VTC Madrid. These are candidates for migration: create the course, convert/import the existing tests as needed, verify and publish. They are not represented as already fully migrated or live in the new platform.

**Visual workflow 04 · Reusable course platform**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("Reusable AL-NOOR Learning Platform") --> B("Driving Theory - existing")
    A --> C("Taxi Barcelona - migration candidate")
    A --> D("Taxi Madrid - migration candidate")
    A --> E("Taxi Valencia - migration candidate")
    A --> F("VTC Madrid - migration candidate")
    G("Shared assessment and teaching tools") --> A
    class A blue;
    class G cyan;
    class B green;
    class C,D,E,F gold;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

The business principle is **build once, reuse across educational programmes**. Course-specific explanations and videos still require preparation where unavailable.

---

## 6. Personalised learning and assessment

Students use practice and examination modes to prepare for their assessments. The platform separates the student's permitted question language from the teacher's display preferences. An English-only learner receives English questions; a Spanish-only learner receives Spanish questions. Both may receive common Urdu and Roman Urdu learning references and four-language vocabulary. Where authorised, both question languages can be available.

Teachers can display English and Spanish simultaneously using checkboxes, allowing a mixed-language classroom to study the same question together. This avoids separate applications or separate teaching sessions merely because of language preference.

### Smart option shuffling

Repeated practice can encourage memorisation of the position of an answer rather than its meaning. We introduced the option to shuffle A, B and C answer positions across fresh attempts or question presentations, while preserving the identity of the correct answer and alignment between languages. The design must keep an active attempt's mapping consistent for grading, review and translations. Admin and teacher use cases were also addressed.

Illustrative example (not a screenshot):

| Option | First presentation | Later presentation |
|---|---|---|
| A | Reaction distance (correct) | Braking distance |
| B | Following distance | Reaction distance (correct) |
| C | Braking distance | Following distance |

The educational objective is understanding rather than positional memorisation. No measured learning improvement is claimed. Active examination access should protect answer-revealing material; practice can provide language support before answering and explanations after the relevant answer reveal.

---

## 7. Teacher empowerment: question-level content management

A teacher should not need a developer every time a question requires a correction or an explanation needs improvement. We introduced a dedicated MCQ Editor that allows authorised staff to edit question text, options, correct-answer information and General Feedback. Existing feedback can also supply context for AI-assisted content preparation.

This separates educational content management from software development and allows subject-matter experts to maintain the question bank directly. Changes to regulated examination content should be checked against reliable sources by the teacher.

---

## 8. Human-in-the-loop AI content generation

Writing a translation, explanation and vocabulary list for each MCQ is repetitive. Rather than introduce a mandatory paid AI API, we designed a provider-flexible workflow around the Ask AI button in the editor.

1. Select the relevant question and open the AI prompt tool.
2. Copy the structured prompt containing the question, options, supplied correct answer, course context and available feedback.
3. If the question includes a traffic sign or other necessary image, use the image-copy facility and provide it to a compatible AI tool alongside the prompt.
4. Paste the prompt into ChatGPT or another suitable tool. The prompt asks for a readable preview and structured JSON.
5. Review the generated Urdu-script and Roman Urdu translations of the full question and options, three concise teaching points, memorable learning tip and vocabulary in English, Spanish, Urdu and Roman Urdu.
6. Review four topic-first YouTube titles covering English/Urdu, English/Punjabi, Spanish/Urdu and Spanish/Punjabi presentation variants.
7. Import the reviewed structured content into the platform using the teaching editor. The platform validates the structured format; the teacher remains responsible for factual and pedagogical accuracy.

The prompt instructs the AI not to invent visual details or legal rules, to flag a potentially incorrect supplied answer rather than silently changing it, and to request necessary missing images. These safeguards are prompt instructions, not guarantees of AI accuracy.

**Visual workflow 05 · Human-reviewed AI content**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("MCQ Editor") --> B("Copy structured prompt")
    A --> C("Copy question image if needed")
    B --> D("External AI tool")
    C --> D
    D --> E("Readable explanation and JSON")
    E --> F{Teacher review}
    F -- Revise --> D
    F -- Approve --> G("Validate and save teaching content")
    G --> H("Roman Urdu and Urdu references")
    G --> I("Four-language vocabulary")
    G --> J("Video titles")
    class A blue;
    class B,C cyan;
    class G,H,I,J green;
    class D,E violet;
    class F gold;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

This is an example of prompt engineering, multimodal input, structured output and human validation integrated into a real business workflow. The AI is not directly publishing unreviewed content, and there is no claim that all questions have already been enriched.

---

## 9. One-click educational material export

Teachers previously captured screenshots of important questions and shared them through WhatsApp. We simplified that existing habit by providing a Download JPG button for individual MCQs. The teacher can generate a downloadable image containing the question, options and correct answer, then share it with the class through WhatsApp.

| Before | After |
|---|---|
| Capture screenshot, crop if needed, save, share | Click Download JPG, share the generated file |

The design objective is to reduce friction without requiring teachers to abandon familiar communication channels. Final WhatsApp distribution is manual.

---

## 10. Teaching and video production studio

We then considered how teachers could transform individual questions into reusable video lessons. The Create Video facility opens a browser-based teaching studio for an English or Spanish question. It provides a presentation-ready MCQ, answer reveal, display settings, full-screen mode, a demonstration section and a branded outro. The studio prepares the visual presentation; the teacher records using their recording workflow and manually uploads the finished video to YouTube. It is not an automatic video-generation, recording or upload service.

### Distraction-free recording

We refined the user interface to avoid showing unnecessary controls during explanation. The answer control remains accessible; other studio controls are grouped in a compact menu. Selecting the question recording mode hides the display controls and requests browser fullscreen. Left/right navigation moves between the original question, the demonstration and the outro; browser support determines whether fullscreen can be entered.

The middle demonstration uses a fixed medicine-related sample question. Its purpose is to demonstrate how a learner can open Roman Urdu (R), Urdu (U) and the information panel containing video links. This keeps the demonstration consistent regardless of the original question being recorded. The original question remains separate.

The outro contains editable registration text, academy branding, the website address, and calls to subscribe, like and share. Urdu and Roman Urdu registration headlines are prominent. A separate promotional stage was removed from the recording flow to make it more concise.

**Visual workflow 06 · Teaching and publishing loop**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart LR
    Q("Q: Explain original MCQ") <--> M("M: Demonstrate learning tools")
    M <--> O("O: Branded outro")
    O --> V("Teacher finishes recording")
    V --> Y("Manual YouTube upload")
    Y --> L("Save video link to MCQ")
    L --> S("Students revisit lesson")
    class Q blue;
    class M cyan;
    class L,S green;
    class O violet;
    class V gold;
    class Y pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

The teacher can associate up to four language-specific video variants with an individual question: English/Urdu, English/Punjabi, Spanish/Urdu and Spanish/Punjabi. Dedicated links and fallback/pending video states should be distinguished so students are not misled into thinking every question already has its own recorded explanation. The universal YouTube description and AI-generated title workflow assist content publishing.

The resulting content loop connects teaching, video publishing and independent student revision. A question can become a reusable learning asset instead of being explained only once in class.

---

## 11. The public website: course discovery and enquiries

The original academy website is also part of the wider business ecosystem. A public chatbot helps prospective students discover available courses and ask about fees, timings and other course information. Its goal is to reduce repetitive enquiries and provide immediate guidance. This case study does not claim a particular model, retrieval architecture or independently verified response accuracy for the chatbot.

The website enquiry form allows a visitor to submit their details and select a course. The academy receives the enquiry by email and the visitor receives an automated confirmation. This is distinct from the assisted, manually sent welcome email after enrolment.

**Visual workflow 07 · Customer enquiry to learning**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart LR
    A("Website visitor") --> B("Course information or chatbot")
    B --> C("Enquiry form")
    C --> D("Academy enquiry email")
    C --> E("Automatic acknowledgement")
    D --> F("Staff enrolment decision")
    F --> G("Student account and welcome message")
    G --> H("Chat and learning platform")
    H --> I("Practice and exam preparation")
    class A blue;
    class B,H cyan;
    class E,I green;
    class C violet;
    class F,G gold;
    class D pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

---

## 12. High-level system architecture

The following conceptual view shows the main functional boundaries. It is not a network topology or a complete security specification.

**Visual workflow 08 · System architecture**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("Public academy website") --> B("Chatbot and enquiry workflow")
    A --> C("Authenticated student and staff interfaces")
    C --> D("Private group chat")
    C --> E("Learning and assessment")
    C --> F("Admin and teacher tools")
    D --> G("Supabase auth, database and backend services")
    E --> G
    F --> G
    H("Local XML and JSON upload tools") --> G
    F --> I("External AI via reviewed prompt and JSON workflow")
    F --> J("Teaching presentation and JPG export")
    J --> K("Manual YouTube or WhatsApp distribution")
    K --> E
    class A,C blue;
    class B,D cyan;
    class E,G green;
    class F,J violet;
    class H,K gold;
    class I pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

The project uses browser-based interfaces, JavaScript, CSS, Supabase authentication/database/backend services including Edge Functions, and Python/PowerShell-assisted migration and deployment tooling. Role-based administration, group membership, enrolment rules and examination-answer protection are important design boundaries. The architecture should not be interpreted as a certification of security or privacy compliance.

---

## 13. How we built it: human-led, AI-assisted engineering

The initial private chat was developed with Codex assistance. Usage limits in our working setup interrupted progress, so we adapted the process and used ChatGPT as the primary technical collaborator for subsequent learning-platform development and chat refinements.

I brought the academy's domain knowledge, identified the business requirements and prioritised practical workflows. ChatGPT helped design architecture, generate frontend and backend code, develop database integration and prepare incremental patches. Rather than ask for one enormous application and accept the first result, we decomposed improvements into smaller tasks.

**Visual workflow 09 · Human-led engineering loop**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart LR
    A("Identify business need") --> B("Discuss requirements with AI")
    B --> C("Visual prototype and design review")
    C --> D("AI-generated targeted patch")
    D --> E("Apply and deploy")
    E --> F("Inspect actual behaviour")
    F --> G("Feedback and screenshots")
    G --> B
    class A blue;
    class B cyan;
    class F green;
    class C,D violet;
    class E gold;
    class G pink;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

The process included PowerShell installation commands, Git diff checks, targeted frontend updates and Supabase deployments where required. We iterated on issues such as hidden modal-close text, button placement, bilingual display, dropdown controls, question navigation and recording presentation. Visual prototypes made abstract requirements easier to review before implementation. Live observations and screenshots helped refine designs after deployment.

**My contribution:** business discovery, product ownership, requirements, workflow design decisions, visual feedback, prioritisation, deployment execution and practical testing. **AI contribution:** architecture assistance, code generation, patch preparation, debugging support and design alternatives. This is a collaborative account, not a claim that I personally authored all code or that every generated change was independently verified.

---

## 14. Business value and relevance to Langdock

| Capability | Intended business value |
|---|---|
| Public chatbot and enquiry acknowledgement | Reduce repetitive enquiries and improve responsiveness |
| Assisted onboarding and group management | Reduce repeated administrative work |
| Time-limited access and inactivity policies | Support operational control and learner follow-up |
| XML conversion and bulk upload | Reuse existing assets and reduce repetitive migration steps |
| Multi-course management | Extend the same platform to further programmes |
| Language permissions and teacher dual display | Serve different learners without duplicating the application |
| MCQ editing and option shuffling | Support content quality and concept-based practice |
| Structured AI-assisted content | Reduce repetitive drafting while retaining human review |
| JPG export and video studio | Simplify teaching-content production and distribution |
| Confirmed chat cleanup | Manage accumulated data and storage requirements |

The relevance to Langdock lies in the ability to identify a real workflow, decide where AI is useful, design interfaces and review points around it, and translate a prototype into a practical business tool. I am interested in work at the intersection of AI adoption, customer workflows, product thinking and implementation: understanding what users need, designing useful solutions, and iterating on evidence rather than treating AI as an end in itself.

No revenue, time-saving, adoption, conversion-rate or exam-pass-rate numbers are claimed without measurement. Potential future measures include onboarding time, upload error rates, reviewed questions per hour, teacher preparation time and learner engagement.

---

## 15. Current scope and next steps

| Status | Scope |
|---|---|
| Existing or reported implemented | Public website chatbot and enquiry acknowledgement; private group chat with voice notes; student management and assisted welcome messaging; access policies; chat history cleanup; test conversion and single/bulk upload; course/test administration; Driving Theory learning; language controls; option shuffling; MCQ editing; AI prompt/JSON workflow; JPG export; teaching studio and video-link management |
| Content available for future migration | Taxi Barcelona, Taxi Madrid, Taxi Valencia, VTC Madrid |
| Ongoing content production | Review and enrichment of question explanations and dedicated videos where missing |
| Proposed improvements | Secure account activation, stronger documented validation and audit coverage, measurement of operational and learning outcomes, further UI/UX refinements |

The case study is a living document. As new development is completed, we will add the business problem addressed, design decision, implemented workflow, verification evidence and expected or measured value. Future proposals must remain clearly distinguished from delivered features.

### Ongoing development register

| Date | Business problem / opportunity | Improvement | Status | Evidence or outcome |
|---|---|---|---|---|
| To be added |  |  |  |  |

---

### Future AI architecture — proposed learning and implementation roadmap

The following is a **proposed future design**, not a claim that LangChain, LangGraph, MCP, RAG or autonomous agents are already deployed. It illustrates how the existing academy platform could evolve through further study, prototyping and testing.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748B","edgeLabelBackground":"#FFFFFF"},"flowchart":{"curve":"basis","padding":18,"nodeSpacing":38,"rankSpacing":46,"htmlLabels":true}}}%%
flowchart TD
    A("AL-NOOR AI ECOSYSTEM<br/>Students · Teachers · Administration") --> B("AI ORCHESTRATOR<br/>LangChain + LangGraph")
    B --> C("STUDENT AGENT<br/>Learning support")
    B --> D("TEACHER AGENT<br/>Content generation")
    B --> E("ADMIN AGENT<br/>Operations")
    C --> F("MCP + SECURE TOOL CALLING<br/>Permissions · Human approval")
    D --> F
    E --> F
    F --> G("SUPABASE<br/>Authorised operational data")
    F --> H("RAG KNOWLEDGE BASE<br/>Approved documents · Vector search")
    class A blue;
    class B violet;
    class C cyan;
    class D green;
    class E gold;
    class F pink;
    class G cyan;
    class H violet;
    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef cyan fill:#0891B2,stroke:#0E7490,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef green fill:#059669,stroke:#047857,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef violet fill:#9333EA,stroke:#7E22CE,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef gold fill:#B45309,stroke:#92400E,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef pink fill:#DB2777,stroke:#BE185D,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    linkStyle default stroke:#64748B,stroke-width:2.5px;
```

Any future agent access should be scoped by role, protect examination answers and personal information, and require appropriate approval for consequential actions. These are design objectives, not verified controls.

---

## 16. Portfolio evidence and limitations

- Public website: https://aapkaustaad.com/
- Learning platform: https://aapkaustaad.com/learning/
- Repository: https://github.com/Navid-Ishaq/aapkaustaad-website
- Selected technical references: [Teaching studio](https://github.com/Navid-Ishaq/aapkaustaad-website/blob/main/learning/video-studio.js), [AI teaching tools](https://github.com/Navid-Ishaq/aapkaustaad-website/blob/main/learning/smart-teaching.js), [Learning backend](https://github.com/Navid-Ishaq/aapkaustaad-website/blob/main/supabase/functions/learning/index.ts).

This account is based on the project owner's description and a selective inspection of the repository's README, teaching studio, smart teaching and learning backend source files. It intentionally omits commit and release history. Live authenticated workflows, the complete database contents, chatbot implementation details and comprehensive security/quality assurance were not independently verified for this document. The diagrams are conceptual workflow visuals, not screenshots or live system telemetry. Any future demonstration should use authorised test accounts and redact personal data and credentials.

---

**Closing perspective:** The project began with student communication and evolved into a reusable educational business platform. The central achievement is the application of human domain knowledge and AI-assisted engineering to a connected set of practical problems — from the first customer enquiry to independent revision and teacher-led content creation.

[↑ Back to case study navigation](#explore-the-case-study)

# CAP 3104 – Human-Computer Interaction
**University of Central Florida | Fall 2025 | 3 Credits**

> Human-Computer Interaction: user-centered design, usability principles, prototyping, accessibility (WCAG), evaluation methods, and the growing field of security usability. Bridges IT with design thinking.

---

## 📋 Course Overview

CAP 3104 studies how humans interact with computer systems — the design, evaluation, and implementation of interactive systems for human use. While often underestimated in technical programs, HCI skills are increasingly valuable as the field recognizes that **humans are often the weakest link in security systems**, making security UX a critical discipline.

---

## 🗂 Topics Covered

### HCI Foundations
- **History of HCI:** Command-line → graphical UI → touch → voice → AR/VR
- **Interaction paradigms:** WIMP (Windows/Icons/Menus/Pointing), natural language, tangible UI
- **Human factors in computing:** Why good design matters — costs of bad UX (Three Mile Island, aviation accidents attributed to poor UI)

### Human Cognition & Psychology
- **Mental models:** Users' internal representation of how a system works
- **Cognitive load:** Working memory limitations (Miller's 7±2 rule) and implications for UI design
- **Affordances and signifiers** (Don Norman): Objects should suggest their use
- **Gulf of execution vs. gulf of evaluation:** How far the system's actions/feedback are from user expectations
- **Cognitive biases relevant to security:**
  - **Anchoring:** First piece of information disproportionately influences judgment → phishing exploits this
  - **Availability heuristic:** Recent/vivid events overweighted → why fear-based phishing works
  - **Social proof:** People follow others → mass-credential-reuse attacks
  - **Authority bias:** Impersonating IT/management → spear phishing

### User-Centered Design (UCD)
- **UCD process:** Understand context → Specify requirements → Design → Evaluate → Iterate
- **User research:** Interviews, surveys, contextual inquiry, diary studies
- **Personas:** Fictional but data-driven user archetypes
- **Scenarios and use cases:** Narrative descriptions of user-system interactions
- **Task analysis:** Hierarchical task analysis (HTA), cognitive task analysis

### Usability Principles
**Nielsen's 10 Usability Heuristics:**
1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

**Gestalt Principles in UI:**
- **Proximity:** Elements near each other appear related
- **Similarity:** Similar-looking elements appear grouped
- **Continuity:** The eye follows paths/lines
- **Closure:** Incomplete shapes are perceived as complete

**Fitts' Law:** Time to acquire a target = a + b × log₂(2D/W)
- Large targets → faster selection
- Closer targets → faster selection
- Implications: Put common actions in easily reachable positions (Dock on Mac)

### Prototyping
- **Paper prototyping:** Low-cost, rapid iteration; used in early design stages
- **Wireframes:** Mid-fidelity, structure without visual design (Figma, Balsamiq)
- **High-fidelity mockups:** Visual design + interaction (Figma, Adobe XD, InVision)
- **Prototype fidelity tradeoffs:** Low-fi → faster to change; high-fi → more realistic testing

### Evaluation Methods
| Method | When | What It Reveals |
|--------|------|----------------|
| Heuristic Evaluation | Design phase | Violations of usability principles |
| Cognitive Walkthrough | Design phase | Step-by-step learnability |
| Think-Aloud Protocol | Testing | User's actual reasoning process |
| A/B Testing | Live product | Which design performs better |
| Usability Testing | Any phase | Real users' performance + errors |
| Analytics / Heatmaps | Live product | Where users click, scroll |

### Accessibility (WCAG 2.1/2.2)
**Four WCAG Principles (POUR):**
- **Perceivable:** Information presentable to all users (alt text, captions, sufficient contrast)
- **Operable:** All functionality keyboard-accessible, no time traps
- **Understandable:** Text readable, UI predictable, error identification
- **Robust:** Compatible with assistive technologies (semantic HTML, ARIA labels)

**Practical accessibility:**
```html
<!-- Bad: icon button with no label -->
<button><i class="fa fa-search"></i></button>

<!-- Good: accessible icon button -->
<button aria-label="Search">
    <i class="fa fa-search" aria-hidden="true"></i>
</button>

<!-- Image alt text -->
<img src="chart.png" alt="Bar chart showing 40% increase in Q4 revenue">

<!-- Sufficient color contrast: at least 4.5:1 ratio for normal text -->
<!-- Check with: WebAIM Contrast Checker -->
```

**Section 508:** US federal law requiring accessible technology in government — relevant for all government IT careers.

---

## 🔐 Security Usability — Critical Intersection

The field of **Usable Security** (or Security UX) recognizes that security fails when it's too hard to use correctly.

### Real-world examples of security UX failures:
| Bad Security UX | Consequence |
|----------------|-------------|
| Complex password requirements → users write them down | Credential exposure |
| 2FA friction → users disable it | Account takeover |
| Security warnings with "Continue anyway" | Users click through habitually |
| SSL certificate errors users can override | MITM attacks succeed |
| Privacy policies no one reads | GDPR violations, data abuse |
| Phishing emails that look legitimate | Social engineering success |

### Security UX improvements studied:
- **Password managers:** Remove cognitive burden → users adopt strong, unique passwords
- **Progressive disclosure:** Show security info only when relevant
- **Positive security indicators:** Green lock vs red warning (when to use each)
- **2FA UX:** Push notifications (better) vs SMS (worse but adopted more)
- **Privacy nudges:** Default opt-out vs opt-in effects on user behavior

### The Authentication UX Tradeoff:
```
More secure ←————————————————————→ More usable
Hardware key > Passkey > TOTP > SMS 2FA > Password > No auth
     ↑                                                    ↑
  Abandoned by users                           Used by everyone

Optimal design: Passkeys (FIDO2/WebAuthn)
  - No passwords to remember/forget/reuse
  - Phishing-resistant (origin-bound)
  - Biometric unlock on device
  - User experience: one tap
```

---

## 🎨 Prototyping Tools
- **Figma** — industry standard collaborative design tool
- **Adobe XD** — Adobe's prototyping tool
- **Balsamiq** — low-fidelity wireframing
- **InVision** — interactive prototyping and feedback
- **Axure RP** — high-fidelity prototyping with logic

---

## 🎯 Career Relevance

| Job Title | HCI Relevance |
|-----------|--------------|
| Security Awareness Trainer | Human factors, cognitive biases, phishing psychology |
| UX/UI Designer | Core skill set of this course |
| IT Product Manager | UCD process, usability testing, stakeholder communication |
| SOC Dashboard Designer | Analyst tool UX, information hierarchy |
| Accessibility Specialist | WCAG compliance, Section 508 (government required) |
| Front-End Developer | Design principles complement HTML/CSS/React skills |

---

## 📜 Certifications That Pair With This Course
- **Google UX Design Certificate** (Coursera) — practical portfolio building
- **Nielsen Norman Group UX Certification** — industry gold standard
- **Section 508 Trusted Tester** — US government accessibility compliance
- **Certified Usability Analyst (CUA)** — Human Factors International

---

*UCF Information Technology Program | Fall 2025*

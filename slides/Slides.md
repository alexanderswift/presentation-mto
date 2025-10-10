---
marp: true
theme: default
_class: lead
paginate: true
backgroundColor: #ffffffff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: 'Alexander Swift - https://www.linkedin.com/in/alexanderswift/'

---
# Interview Scenario: Data Breach
### Todays session: **Addressing Recurrence & Security Awareness Concerns**.
### Cybersecurity Strategy and Response Plan: **Control, Confidence & Capability**.

<style>
.vspace { height: 4.5rem; }
</style>

<style>
.vspace { height: .5rem; }
</style>
<div class="vspace" aria-hidden="true"></div>


<!-- CSS class variant -->
<style>
.headshot-wrapper {
  text-align: center;
  margin: 4.5rem 0;
}
.headshot {
  width: 98px;
  height: 98px;
  border-radius: 80%;
  object-fit: cover;
  display: bottom;
  vertical-align: middle;
}
</style>
<div class="headshot-wrapper">
  <img src="img/me.jpeg" alt="Alexander Swift — headshot" class="headshot" />
</div>


---

### **Executive Summary**

**Vulnerability:** '*A weakness in an information system, security procedures, internal controls, or implementation that could be exploited or triggered by a threat source.*' The incident exposed a people, process and technology vulnerabilities.

**Our goal:** A significant reduction in the likelihood of recurrence, uplift security culture, cyber controls and embed resilience into our operations.*

---

### **Incident Overview**
* What Happened: Personally Identifiable Information, names, emails, phones . 
* Attack Path: Employee endpoint → Database → SQL injection.
* Detection Time: Last 7 days (performance degradation, not security alerts)!

### **Business Impact**
* PII records, potential Notifiable Data Breach (NDB) and exposure to multi-million dollar fines.
* Business risk (e.g., reputation, regulatory exposure, trust, business disruption, distraction and increased cyber insurance cost).
* Potential onward exposure of loyal customers to email and phone scams/phishing. 

---

### **Failure of Controls (Root Causes)**

###### The incident highlighted systemic control weaknesses across people, process and technology. 

  - Insufficient observability and non-repudiation across systems, limiting early detection and forensic confidence.
  - Weak network segmentation and poor data handling and validation practices.
  - Awareness and training gaps around phishing, malware handling, and secure IT & development practices.
  - Inadequate third-party and supplier risk management, unclear escalation and notification procedures.
  - Absence of a coordinated detection and response framework spanning business and technology domains.

---


### The Solution: Defense-in-Depth (Layered Security)

**10 controls at 50% effectiveness > 1 control at 99% effectiveness**
```
┌───────────────────────────────────────────────────────────┐
│ Layer 1: Endpoint (EDR, web & proxy, user training)       │
│    ↓ If compromised...                                    │
│ Layer 2: Network (segmentation, zero trust)               │
│    ↓ If bypassed...                                       │
│ Layer 3: Application (WAF, input sanitisation)            │
│    ↓ If exploited...                                      │
│ Layer 4: Rate Limiting (query throttling, alerts)         │
│    ↓ If breached...                                       │
│ Layer 5: Data Protection (encryption, DLP)                │
│    ↓ Throughout & Always...                               │
│ Layer 6: Detection (SIEM & Logs SOC, Incident Response)   │
└───────────────────────────────────────────────────────────┘

---

### **Slide 6: Strategic Response Framework**

* Introduce 3 horizons:
  **Short Term (0–3 months): Baseline, Measure & Stabilise**
  **Mid Term (3–12 months): Strengthen and Educate**
  **Long Term (12+ months): Embed and sustain**

*(Show as a timeline graphic.)*
  

---

### **Slide 7: Short-Term Plan (0–3 months)**

Focus: Containment, Assurance, Visibility

* Validate and harden all high-risk systems
* Conduct full compromise assessment
* Review endpoint protection and logging
* Mandatory refresher training for all employees
* CEO/ELT weekly updates on progress

*Outcome:* “Assurance of control and no active threat.”

---

### **Slide 8: Mid-Term Plan (3–12 months)**

Focus: Uplift, Integration, Culture

* Implement continuous vulnerability management and patch compliance dashboard
* Deploy phishing simulation and role-based training
* Introduce security champions in business units
* Update incident response playbooks and tabletop testing
* Review access management, MFA, and privilege audits

*Outcome:* “Security becomes part of daily operations.”

---

### **Slide 9: Long-Term Plan (12+ months)**

Focus: Resilience, Governance, Trust

* Mature into a **Security-by-Design** model
* Embed cyber awareness into onboarding and performance metrics
* Establish Cyber Risk Committee reporting to the Board
* Adopt ISO 27001 / Essential Eight maturity roadmap
* Partner with HR for sustained behavioural change

*Outcome:* “A cyber-resilient organisation that learns and adapts.”

---

### **Slide 10: Key Metrics for Success**

* % systems patched within SLA
* Phishing click rates trend
* Mean time to detect/respond (MTTD/MTTR)
* Awareness training completion rates
* Audit findings closed within timeframe

*Outcome:* “Transparent accountability and measurable progress.”

---

### **Slide 11: Executive Reassurance**

* “We’ve contained the incident.”
* “We’ve learned from it.”
* “We’re strengthening people, process, and technology.”
* “We’re building trust back through transparency and measurable action.”

---

### **Slide 12: Closing**

* Summarise in one sentence: *“This is not just an IT recovery — it’s a resilience transformation.”*
* Invite questions.

---

## 💡 Optional Q&A Preparation (10 min)

Expect questions like:

* “How do we ensure employees take this seriously?”
* “What’s the cost or resource implication?”
* “What assurance do we have it won’t happen again?”
* “How are we measuring improvement?”
* “What external validation are we seeking?”

---- 
<!-- Speaker Notes -->
## 2. Speaker nots and Lists

- Item 1
- Item 2
- Item 3
<!-- Can have multiple on a slide -->

---

## 3. Speaker notes and images
<!-- Can also do a multiline
comment that will show in notes -->

![Image](https://picsum.photos/800/600)

---

## 4. Centered images

You can center images

![center](https://picsum.photos/800/600)

---

## 5. Slide 4

> This is a quote.

---

## 6. Tables

| Column 1 | Column 2 |
| -------- | -------- |
| Item 1   | Item 2   |
| Item 3   | Item 4   |

---

![bg opacity](https://picsum.photos/800/600?image=53)
## 7. Columns

<div class="columns">
<div>

## Left

- 1
- 2

</div>
<div>

## Right

- 3
- 4

</div>
</div>

---


---

# <!--fit--> Questions? 

---

<!-- Needed for mermaid, can be anywhere in file except frontmatter -->
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: true });
</script>

# 10. Mermaid

<div class="mermaid">
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
</div>

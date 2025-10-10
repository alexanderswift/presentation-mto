---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #ffffffff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
---
# Motorcycle Co, Data Breach
<style>
.vspace { height: 3.5rem; }
</style>
Incident review & plan addressing issues.
<style>
.vspace { height: 3.5rem; }
</style>
<div class="vspace" aria-hidden="true"></div>

##### Alexander Swift

<!-- CSS class variant -->
<style>
.headshot-wrapper {
  text-align: center;
  margin: 0.5rem 0;
}
.headshot {
  width: 68px;
  height: 68px;
  border-radius: 50%;
  object-fit: cover;
  display: inline-block;
  vertical-align: middle;
}
</style>
<div class="headshot-wrapper">
  <img src="./me.jpeg" alt="Alexander Swift — headshot" class="headshot" />
</div>

---
# Todays session, Leadership Concerns	
- Risk of Recurrence: "We need assurance that this type of breach will not happen again."
  
2.	Employees and their security awareness and knowledge.
>

2. Candidate Presentation Brief
You are required to develop and present a strategic plan addressing this incident and the underlying systemic issues.
Your presentation must cover a short, mid and long term plan. 
---

2. Impact Summary	2 min	Acknowledge what happened and its implications
### The Incident & Business Impact
**2,000 customer Personally Identifiable Information (PII) records potentially compromised**
- Names, emails, phones, purchase inquiries exposed
- Attack path: Employee endpoint → Database → SQL injection
- Detection time: Last 7 days (performance degradation, not security alerts)

---

3. Root Cause Analysis	2 min	Explain systemic issues, not just technical fault

--- 
4. Strategic Plan Overview	1 min	Introduce 3-phase plan (short, mid, long term)
5. Short-Term Actions (0–3 months)	3 min	Show immediate containment & confidence measures
6. Mid-Term Actions (3–12 months)	3 min	Show systemic improvement & employee uplift
7. Long-Term Vision (12+ months)	2 min	Position towards resilience, culture, governance
8. Wrap-Up	<1 min	Reassure and invite questions
---

Todays session 
Leadership Concerns
You have been tasked with presenting the response and strategic remediation plan to the CEO and ELT. Overall, concerns to address:
1.	Risk of Recurrence: "We need assurance that this type of breach will not happen again. The vulnerability was on a major site and the attack started on an employee machine.  
2.	Employees and their security awareness and knowledge.


2. Candidate Presentation Brief
You are required to develop and present a strategic plan addressing this incident and the underlying systemic issues.
Your presentation must cover a short, mid and long term plan. 

---
### The Incident & Business Impact
**2,000 customer Personally Identifiable Information (PII) records potentially compromised**
- Names, emails, phones, purchase inquiries exposed
- Attack path: Employee endpoint → Database → SQL injection
- Detection time: Last 7 days (performance degradation, not security alerts)
- 
- **Root cause: We cannot confirm full scope—insufficient logging**
---




---

### The Solution: Defense-in-Depth (Layered Security)

**10 controls at 50% effectiveness > 1 control at 99% effectiveness**

```python
            Layer 1: Endpoint (EDR, AV web proxy, user training)
   ↓ If compromised...
│ Layer 2: Network (segmentation, zero trust)
│    ↓ If bypassed...
│ Layer 3: Application (WAF, input sanitisation)
│    ↓ If exploited...
│ Layer 4: Rate Limiting (query throttling, alerts)
│    ↓ If breached...
│ Layer 5: Data Protection (encryption, DLP)
│    ↓ Throughout...
│ Layer 6: Detection (SIEM, SOC, Incident Response)
```

---
###### Layer 1: Endpoint (EDR, web proxy, training)     
######      *↓ If compromised...*                           
###### Layer 2: Network (segmentation, zero trust)
###### *↓ If bypassed...*
###### Layer 3: Application (WAF, input sanitisation)
######    ↓ If exploited...                                │
###### Layer 4: Rate Limiting (query throttling, alerts)   │
######   ↓ If breached...                                 │
###### Layer 5: Data Protection (encryption, DLP)          │
######   ↓ Throughout...                                  │
###### Layer 6: Detection (SIEM, SOC, Incident Response)  
---


**Result: Attack must succeed at ALL layers. Any single layer failing doesn't guarantee breach.**

---
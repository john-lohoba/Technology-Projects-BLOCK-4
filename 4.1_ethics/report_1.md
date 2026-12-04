# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `John`, `Oleksii`, `Dmytro`
- Roles (first half → second half):  
  - Research Lead: `Dmytro` → `John`  
  - Discussion Lead: `John` → `Oleksii`  
  - Scribe & Synthesiser: `Oleksii` → `Dmytro`

## 1) Case Summary (≤150 words)
- **Case title:** `CASE-1`
- **One-sentence summary:**
- BrightHire Ltd.’s AI resume-screening tool, trained on 10 years of biased internal hiring data, disproportionately down-ranks applicants aged 45+ and non-target university graduates, exposing the company to legal and ethical risks.  
- **Key context & facts (bullet points):**
  - BrightHire Ltd. (a mid-sized UK software consultancy) deployed an AI screening system after application volumes doubled following a shift to remote-friendly roles.
  - Leadership values the tool for significantly reducing manual CV review time.
  - Over three recruitment cycles, HR observed disproportionately low scores for older applicants (45+), career changers, and candidates from non-preferred universities.
  - Following a formal complaint from a rejected applicant, an internal audit confirmed the AI replicated historical hiring biases favouring younger graduates from select institutions.
  - HR must decide whether to suspend, oversee, retrain, or replace the system.

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:**
  - **Job Applicants (especially aged 45+, career changers, and non-elite university graduates):** Seek fair, merit-based assessment, equal employment access, and transparency; face direct career exclusion and algorithmic bias.
  - **HR Staff & Recruiters:** Need efficient ways to manage doubled application volumes without burnout, while maintaining ethical hiring standards and handling candidate complaints.
  - **Senior Leadership:** Prioritise operational efficiency, cost reduction, hiring top engineering talent, and protecting the company from legal liability and reputational damage.
- **Secondary:**
  - **Technical Vendor:** Aims to retain its commercial contract, protect proprietary model architecture, and avoid negative publicity regarding product fairness.
  - **Regulators (EHRC, ICO) & Wider Society:** Seek compliance with UK equality and data protection laws, social mobility, age inclusivity in tech, and trustworthy AI governance.

## 3) Issues Identified
- **Legal** (e.g., data protection, discrimination, safety, IP):
  - **Legal (discrimination, data protection, liability):**
- **Ethical** (e.g., fairness, autonomy, accountability, transparency):
  - **Ethical (fairness, autonomy, accountability, transparency):**
- **Social** (e.g., societal impact, accessibility, digital divide, public trust):
  - **Social (societal impact, accessibility, public trust):**

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**
  - *UK Equality Act 2010 (Sections 5, 19, 109):* Defines age as a protected characteristic, prohibits unjustified indirect discrimination, and establishes employer vicarious liability. [Legislation.gov.uk](https://www.legislation.gov.uk/ukpga/2010/15/section/19)
  - *UK GDPR (Article 22 & Article 5(1)(a)):* Restricts solely automated individual decision-making/profiling and mandates lawful, fair, and transparent data processing. [ICO Guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/automated-decision-making-and-profiling/)
- **Professional codes (ACM/IEEE):**
  - *ACM Code of Ethics and Professional Conduct (Principle 1.4 — Be fair and take action not to discriminate):* Obligates computing practitioners and organisations to prevent systems from embedding or amplifying historical prejudices. [ACM Ethics](https://www.acm.org/code-of-ethics)
  - *IEEE Ethically Aligned Design (Principles of Transparency & Accountability):* Requires algorithmic systems affecting human rights and livelihoods to be auditable and explainable. [IEEE EAD](https://standards.ieee.org/wp-content/uploads/import/documents/other/ead_v2.pdf)
- **Similar cases / precedents:**
  - *Amazon AI Recruiting Tool (2018):* Amazon scrapped an internal résumé-screening model trained on 10 years of past CVs after discovering it systematically penalised female applicants due to historical male dominance in tech. [Reuters](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G)
  - *iTutorGroup EEOC Settlement (2023):* iTutorGroup paid $365,000 to settle a discrimination lawsuit after its AI recruitment software automatically rejected older applicants (women aged 55+ and men aged 60+). [U.S. EEOC](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-lawsuit)
- **Academic or news articles:**
  - *Bogen, M. & Rieke, A. (2018). Help Wanted: An Examination of Hiring Algorithms, Equity, and Bias (Upturn):* Demonstrates how historical training data inevitably encodes structural hiring biases into predictive screening tools. [Upturn Report](https://www.upturn.org/work/help-wanted/)
  - *ICO (2023). AI and Data Protection Risk Toolkit:* Provides practical auditing standards for mitigating bias and ensuring fairness in automated recruitment systems. [ICO AI Guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/)

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?  
- What ethical tensions remain after legal compliance?  
- Short- and long-term social consequences?
**Your analysis (8–12 bullet points):** 
- **Clear legal limits:** UK law (Equality Act 2010) clearly says age is a protected characteristic. Even if BrightHire didn’t mean to discriminate, using an AI that hurts older applicants (45+) is indirect discrimination, and saving HR time is not a valid legal excuse.
- **Company responsibility:** BrightHire cannot blame the software vendor. Under the law, the employer is still responsible for how its hiring tools treat candidates.
- **GDPR rules on automation:** Under UK GDPR (Article 22), candidates have the right not to be rejected purely by an automated system without real human review.
- **Efficiency vs. fairness trade-off:** Leadership wants to save time because job applications doubled, so banning the AI completely creates a heavy workload for HR. However, keeping it as-is creates serious legal and PR risks.
- **Why retraining on old data fails:** Simply retraining the AI on the same 10 years of company data won't fix the problem, because that history itself is biased toward younger graduates from a few universities.
- **Hidden bias (proxies):** Even if HR removes "age" from the form, the AI can still guess someone's age or background from graduation dates, years of experience, or university names.
- **Human automation bias:** Even when a human recruiter reviews the AI’s results, people often trust the computer's score too much instead of judging the CV independently.
- **Short-term social impact:** Qualified older developers and career changers lose out on jobs right now, and BrightHire misses out on experienced talent.
- **Long-term social impact:** If more tech companies use biased AI like this, it makes the industry less diverse, blocks people from non-elite universities, and normalises ageism in tech.
  
## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —** Stop letting the AI automatically down-rank or reject CVs. This immediately protects BrightHire from breaking the Equality Act 2010 and UK GDPR while they fix the process.
- **R2 —** Only use software to sort basic technical keywords (like Python or Git), and let trained HR staff make the actual shortlisting decisions—especially for career changers.
- **R3 —** Do not retrain the model on the biased 10-year hiring history. Work with the vendor to remove age/university proxies and test the system regularly for fairness before using it again.
- **R4 —** Stop using AI machine to chose candidates and sort CVs
- *(optional)* **R5 —** 
- *(optional)* **R6 —** 

## 7) Implementation Notes (optional, ≤120 words)
- Risks, mitigations, and any monitoring/assurance you propose.
  - **Risks & Mitigations:** Suspending the AI tool creates a short-term workload spike for HR; this is mitigated by using automated, anonymised coding tests to filter applicants objectively without demographic bias. Another key risk is **automation bias** during human review, mitigated by hiding AI-generated scores and training recruiters on non-traditional career paths.
- **Monitoring & Assurance:** HR and technical leads will track pass-through rates by age group (under 45 vs. 45+) and university tier at every recruitment stage. Any statistically significant disparity triggers an immediate pause and vendor audit, documented to demonstrate due diligence under UK GDPR and equality regulations.

## 8) Team Reflection (≤120 words)
- What worked in collaboration and where you’d improve.
Rotating roles halfway through ensured balanced participation. Dmytro and John established strong statutory evidence (Equality Act 2010, UK GDPR, ACM Code), while Oleksii structured our debate around the practical trade-off between HR’s doubled workload and legal compliance. Moving from a binary "ban vs. keep" debate to a phased, skills-first governance model produced much stronger recommendations.
---

### References
- Association for Computing Machinery (ACM) (2018). *ACM Code of Ethics and Professional Conduct*. https://www.acm.org/code-of-ethics
- Dastin, J. (2018). *Amazon scraps secret AI recruiting tool that showed bias against women*. Reuters. https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G
- Information Commissioner's Office (ICO). *Rights related to automated decision making including profiling*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/automated-decision-making-and-profiling/
- UK Government (2010). *Equality Act 2010, Section 19*. https://www.legislation.gov.uk/ukpga/2010/15/section/19

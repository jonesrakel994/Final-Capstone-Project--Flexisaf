## ScholarSphere — Education Scholarship Application Journey (UI/UX Case Study)
ScholarSphere is an end-to-end UI/UX product design solution crafted to eliminate scholarship application abandonment. By combining upfront profile-driven eligibility filtering, one-click auto-apply workflows, seamless save/resume states, and real-time inline error recovery, ScholarSphere transforms complex, multi-document scholarship applications into a reassuring, stress-free journey for students.

## Problem Statement
Students searching and applying for scholarships routinely abandon long application forms due to three primary friction points:
- Eligibility Uncertainty: Applicants spend hours filling out multi-page forms only to discover late in the process that they do not meet a specific academic, regional, or demographic criterion.
- Application Fatigue & Drop-Offs: Long applications requiring essays, academic transcripts, and recommendation letters fail to support multi-session workflows when students do not have all documents readily available.
- Late-Stage Error Frustration: Traditional forms validate inputs only upon final submission, forcing applicants to scroll backward through long pages to hunt down blank fields or unsupported file uploads.

## Proposed Solution & Implemented Features
**1. Welcome & Service Overview (`Service Blueprint`)**
- Clear Value Proposition: Introduces ScholarSphere's core pillars—Verified Scholarships, Quick Apply, Tailored Matching & Counselling, and Easy Tracking—before requiring account creation.
- Social Proof & Conversion: Highlights real student testimonials (e.g., UNILAG & YabaTech students) paired with high-contrast primary CTAs (Log in, Sign up, Get Started, Find my Funding).
**2. Streamlined Onboarding & 3-Step Scholar Profile (`Sign up page`, `Create Profile (Step 2)`, `Create Profile (Step 3)`)**
- Flexible Authentication: Offers rapid onboarding via Sign up with Google, Sign up with Apple, or a clean Email registration form.
- Master Student Profile Engine: Captures structured data across three progressive steps—Step 1: My Scholar ID (personal info, location, phone number, gender, ethnicity, accessibility needs), Step 2: Academic Info (academic level, institution, course, GPA/grade, career path, region), and Step 3: Funding Preferences—to power automated eligibility filtering and instant form pre-filling.
**3. Smart Eligibility Filtering, Auto-Apply & Save/Resume (`Home Page`, `Scholarship Page`, `Application Page - success`, `My Applications`, `My Applications 2`)**
- Matched Scholarship Feed: Displays curated local and international opportunities (such as MTN Foundation Scholarship, PTDF Undergraduate Scholarship, Chevening Scholarship, Tony Elumelu Foundation Grant, Mastercard Foundation Scholars, and NNPC / TotalEnergies) with clear award amounts, deadlines, required documents, and eligibility summaries.
- Pre-Application Eligibility Checklist: Clicking Learn More opens an eligibility checklist pop-up to verify extra requirements upfront. If a criterion disqualifies the applicant, the card is automatically shelved into the Discarded folder.
- One-Click Auto-Apply: For eligible awards requiring no essays or additional uploads (such as PTDF Undergraduate Scholarship), clicking Apply Now submits the student's profile automatically, triggers an "Application Submitted" confirmation, and logs it under My Applications.
- Auto-Filled Long Applications & Save/Resume: For awards requiring essays, transcripts, or recommendation letters (such as MTN Foundation Scholarship), basic bio-data is auto-filled and the student is directed straight to document upload zones with dedicated Save and Submit CTAs.
- Actionable Application Tracking: Inside My Applications, completed entries display a bold SUBMITTED! status, while paused drafts display a prominent Resume Application button.
**4. Real-Time Inline Error Recovery (`Error recovery; Create Profile`)**
- Validation on Blur: Leaving a required field blank (e.g., `First name *`) or entering an incomplete/invalid format (e.g., `+234` in `Phone number *`) immediately highlights the field with a crisp red outline (`#EF233C`) the moment the user clicks off it, preventing end-of-form hunting.
- Upload Guardrails: Unsupported document formats trigger immediate inline feedback before submission.

## Technology & Tools Used
- UI/UX Design & Prototyping: Figma
- UX Research & Architecture: Service Blueprinting, Multi-Step User Flow Mapping, Conditional Eligibility Logic, Inline Form Validation & Error-Recovery Patterns

##  Screen Walkthrough
**Screen	Description	Preview**
- 01. Welcome / Service Overview	Public landing page showcasing platform value, workflow steps, student testimonials, and entry CTAs.	`Service Blueprint.`
- 02. Sign Up & Onboarding	Split-screen onboarding supporting Email, Google, and Apple authentication.	`Sign up page.png`
- 03. Student Profile & Error Recovery	3-step profile wizard with real-time red-outline validation on blur for blank or malformed required inputs.	`Error recovery; Create Profile`
- 04. Personalized Dashboard & Matches	Profile completion tracker (`70% there!`) and matched scholarship feed with `Learn More` and `Apply Now` states.	`Home Page` / `Scholarship Page`
- 05. Document Upload & My Applications	Dedicated upload dropzones with `Save` / `Submit` actions and `SUBMITTED!` vs. `Resume Application` tracking.	`Application Page - success` / `My Applications 2`

## Deliverable Links
- **Figma Design Link:** [View File](https://www.figma.com/design/Tr222qbfuLTffgO2o9ei0n/FIP-Final-Project_Education-Scholarship-Journey_Ifeoluwa-Bammeke?node-id=0-1&t=EP9V08nTtf5hhjIw-1)
- **Figma Prototype Link:** [View Link](https://www.figma.com/proto/Tr222qbfuLTffgO2o9ei0n/FIP-Final-Project_Education-Scholarship-Journey_Ifeoluwa-Bammeke?node-id=0-1&t=EP9V08nTtf5hhjIw-1)
- **Presentation Slide PDF Link:** [View Link](https://acrobat.adobe.com/id/urn:aaid:sc:EU:443db29f-7e1e-4939-92a9-3e5f6b183338)
- **Behance Link:** [View File](https://www.behance.net/gallery/259576615/Education-Scholarship-Journey)
- **Usability Test Link 1:** [View File](https://www.image2url.com/r2/default/audio/1796666004453-d9f8cd54-e0d4-4e35-970b-fd01d1190345.m4a)
- **Usability Test Link 2:** [View File](https://www.image2url.com/r2/default/audio/1796666156169-48c167ef-8446-4fcd-be4d-38eecc42233f.m4a)

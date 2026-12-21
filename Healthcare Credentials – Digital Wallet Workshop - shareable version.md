# **Healthcare Credentials (Table 3)**

## **Problem statement**

### How do we validate + verify healthcare worker (clinical + non-clinical) credentials (using a digital wallet) safely, accurately + quickly, 100% of the time? Thus enabling “safe” hiring, plus single sign-on without all the fuss + risk.

### Using a digital wallet

### Thus enabling "safe" hiring

### Plus single sign-on without all the fuss + risk

### How can we verify a health professional is who they say they are, and their qualifications?

### Why existing identifiers fall short: e.g. GS1 GSRN only says 'this is our staff member' within one organisation, not 'this person holds a verified registration and qualifications'. The wallet adds that portable, verifiable part.

## **01 – Reality check**

### There is no … (note cut off in photo)

### There are some structures in place that we can't change… we must work with these

### This needs funding + political will

### IT'S NOT A TECHNICAL PROBLEM!

### Scope: 1) Internal EU – now; 2) External EU – later

### Existing structure to build on: GS1 QR codes/identifiers already in use in healthcare for physical equipment, not for people
- Irish evidence: HSE/hospitals (e.g. Tallaght, St James's) use GS1 for products (GTIN), locations (GLN), assets/instruments (GIAI), COVID vaccine traceability
- GS1 Ireland poster shows the full model incl. GSRN for patient + caregiver, but I found no evidence of Irish staff credentials actually running on it
- GSRN is an ISO standard (ISO/TS 18530) for patient + caregiver identification
- UK precedent: GS1 UK staff ID standard puts a GSRN (from the ESR number) in a DataMatrix barcode on the staff card
- Limit: GSRN identifies the relationship between an organisation and a person, only within that service context (privacy by design)
- Gap the wallet fills: GSRN says 'this is our staff member', not a portable, verified credential (registration, qualifications) usable across employers or borders
- Idea: reuse GS1 scan points + GSRN as the on-site 'identifier', with the wallet providing verified credentials behind it

## **02 – Partners & use case**

### ID potential partners to help explore use case

### Commitment from our collaborators (meitheal) to bring this forward together

### Define a sample use case

### Prove need/value (metrics): 1) How long does it take a doctor today? 2) How much time does this save?

## **Funding path: Seed → Build → Self-sustaining**

### Claim scheme

### Training / CPD scheme

### Experience / hospital (partly illegible)

### Raised in discussion: insurers (indemnifiers) would benefit from verified credentials but would not pay for it, and would throw it back to government

## **Ecosystem diagram**

### Clinician

### #IMC

### Res (resident/registrant?)

### Hospital (multi) – GS1 location ID already exists

### Uni / Training

### ESP Res.

### Indemnifier

### HSE / #HSE

### HI Act 2014

### Credential cards: SPEC, GEN, TKN

### PDF outputs

### Sticky: "…ability Act" (partly illegible)

## **03 – Next steps**

### Provide time to research next steps (IMO, IMC, ICGP etc.)

### Show the Spanish demo

### Identify seed funding: Govt, hospital funds? EU Digital Europe?

### Italian – I think? (possible second example)

## **Financial model: KYC (Know Your Customer) analogy**

### Why KYC fits: banks already solved 'prove who you are + that you're allowed' across borders, at scale, under regulation

### Role mapping
- Customer → Clinician / non-clinical worker (holds the wallet)
- Bank (obliged entity) → Hospital / employer (relying party, e.g. HSE)
- Financial regulator → Professional regulator (IMC etc.) as authoritative source
- ID issuer (passport) → University / training body / registrar (issues credentials)
- KYC utility / registry → Shared register or trust list (e.g. existing GS1 location ID)
- AML/KYC law → Legal basis (HI Act 2014, EU rules) – 'structures we can't change'

### KYC lifecycle → credential lifecycle
- 1. Identification: who are you? → identity credential in wallet
- 2. Verification: prove it against authoritative source → qualification, registration, training checked at source
- 3. Due diligence: is this person fit for this role? → role-specific checks (clinical vs non-clinical, indemnity, vetting)
- 4. Onboarding decision → 'safe' hiring + single sign-on
- 5. Ongoing monitoring → registration status, CPD, revocation, expiry
- 6. Re-verification at events → new employer, new site, role change

### Reuse: verify once, rely many times
- Today each hospital re-checks the same credentials from scratch (the 'how long does it take a doctor today?' metric)
- Reusable KYC: one verified record relied on by many institutions
- Wallet holds verifiable credentials; employer checks signature + status, not paperwork
- Links to Spanish demo (and Italian?) as proof of cross-border reuse

### Risk-based approach
- Simple checks for low-risk non-clinical roles
- Enhanced checks for high-risk clinical roles (the '100% of the time' bar)
- Scope fits: internal EU now, external EU / third-country later (higher risk)

### What KYC teaches us (and where it falls short)
- Lesson: it took regulation + institutional commitment, not new tech (matches 'It's not a technical problem!')
- Lesson: relying on another party's checks needs legal clarity on who is liable
- Lesson: KYC often stays siloed per bank; avoid recreating that for hospitals
- Gap: credentials come from many issuing bodies, so the authoritative source is fragmented
- Gap: registration can change after issue, so status checks matter more than one-off checks
- Gap: health-sector worker data + GDPR need minimal disclosure

### Open questions to test with partners
- Who plays the 'KYC utility' role: HSE, a regulator, or an EU-level service?
- Can a hospital legally rely on a wallet check in place of its own?
- Which credentials are needed for the sample use case?
- Who pays for ongoing monitoring (seed funding → self-sustaining)?
- Can the GS1 scanning/QR infrastructure be extended from equipment to people (worker credential presented as a QR/wallet credential)?
- Checked: yes, GS1 has a people key, the GSRN (AI 8017 = provider, 8018 = recipient). Is it used for staff in Ireland?

## **micro subscription model **

## **European busienss wallet**

### Spain
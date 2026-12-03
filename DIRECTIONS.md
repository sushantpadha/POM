# Directions

Where POM could go as a product. Last updated 2026-12-03.

Tags: **[fact]** checked against a linked source · **[repo]** checked in this codebase · **[bet]** our judgement, still to test.
Market figures come from agency and vendor pages, not audited data.

## What to keep

- [repo] The maintenance layer is the asset. It gives every line a provenance and a lock, holds changes as drafts until committed, keeps 5 prior versions per file, and drops an Ask statement when a note it cites is deleted (README, "How it works").
- [bet] The questionnaire is easy to copy. It is not the moat.

## Directions, in priority order

1. **Study-abroad and admissions counsellors in India.**
   - [bet] Best first buyer. Their job is drawing out a student's values and story for essays and SOPs.
   - [fact] Paid consultants charge roughly ₹30k–₹3 lakh per student, and premium tiers ₹3 lakh+ [1][2].
   - [bet] Sell it as self-understanding that feeds the student's own writing. No AI-written essay text.
2. **IB and international schools.**
   - [fact] The IB Diploma requires CAS reflections, usually kept in ManageBac [3]. This comes from schools' CAS pages; the official IB guide was not checked.
   - [bet] Their counsellors have budget. Sell to the school, and export alongside ManageBac.
3. **Counselling and career cells at well-funded universities.**
   - [bet] Slow to buy, but good for pilots and credibility.
4. **An AI-readable profile (a personal context layer).**
   - [fact] The category is early. Egoist Machines (YC) builds user-owned context that moves between apps [4], and Memori builds a personal memory profile that users own [5]. Stanford's Digital Economy Lab is working on a portable personal memory protocol [6].
   - [bet] Build it as a feature (an export or a connector) for users from directions 1–3, not as a business of its own yet.
5. **Independent counsellors in the US and Europe, self-serve.**
   - [bet] Later. Skip institutional sales abroad.

## Ruled out for now

- **Coaches.** Our judgement: unlikely buyers in India.
- **A standalone consumer app.**
  - [fact] Funded rivals exist. Rosebud raised a $6M seed in June 2025 [7]. Mindsera sells subscriptions [8].
  - [bet] Retention is weak without someone else setting the pace.
- **Employer-visible values screening, and mental-health or therapy claims.**

## Constraints every direction must meet

- [fact] India's DPDP Act 2023 [9][10]:
  - A child is anyone under 18.
  - Section 9 requires verifiable parental consent before processing a child's data.
  - Section 9 also bars tracking, behavioural monitoring and targeted ads aimed at children.
- [fact] GDPR Article 9 [11]:
  - Data revealing religious or philosophical beliefs is special-category data.
  - Processing it needs an Article 9(2) condition, such as explicit consent.
- [repo] The current build can't be the product as is. It:
  - stores everything in `localStorage`
  - needs a width of 1100 px or more
  - has no real AI
  - uses 4 fixed tension rules (`src/data/tensions.ts`)

## Open questions for interviews

- How do counsellors draw out a student's values today, and how many hours does it take per student?
- Would they pay per student per season, and how much?
- Do students come back for check-ins without being chased?

## Sources

1. PolicyBazaar, study abroad consultants: https://www.policybazaar.com/child-plans/international-education/study-abroad-consultants/
2. Leap Scholar, consultant fee guide: https://leapscholar.com/blog/?p=81381
3. ISKL CAS reflections (school page): https://sites.google.com/iskl.edu.my/hscas/how-to-do-cas/reflections
4. Egoist Machines (YC): https://www.ycombinator.com/companies/egoist-machines
5. Memori (Dealroom): https://app.dealroom.co/companies/memori_5
6. Stanford Digital Economy Lab, portable memory: https://digitaleconomy.stanford.edu/project/portable-memory/
7. TechCrunch, Rosebud $6M: https://techcrunch.com/2025/06/04/rosebud-lands-6m-to-scale-its-interactive-ai-journaling-app
8. Mindsera, App Store: https://apps.apple.com/au/app/id6742319153
9. DPDP Act, Section 9 text: https://dpdpa.com/dpdpa2023/chapter-2/section9.html
10. Taxmann, children's data under DPDP: https://www.taxmann.com/post/blog/childrens-data-verifiable-parental-consent-dpdp
11. GDPR Article 9: https://www.legislation.gov.uk/eur/2016/679/article/9/adopted

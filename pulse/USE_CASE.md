# Use case: NPS surveys without the survey-platform subscription

**Category:** Replace customer feedback SaaS (Delighted, AskNicely, the NPS corner of SurveyMonkey).
**Audience:** Product teams who want a real NPS number and the *reasons* behind it, and who resent paying a platform fee for one form and one chart.
**Artifact:** One `.swirls` file: public survey, validated responses, weekly AI-themed report, score history.

## The pitch

NPS products are three things: a hosted form, an arithmetic formula, and a dashboard. The form is a `visibility: public` form block, the formula is six lines in a code node, and the dashboard is an email that arrives Monday morning - with something the incumbents charge extra for: AI-clustered themes telling you *what* drives promoters vs detractors, not just the count.

| Their feature | Here |
|---|---|
| Hosted survey page | public form, schema-validated 0-10 score |
| Response storage | `nps_responses` stream with promoter/passive/detractor bucketing at write time |
| The NPS score | code-node arithmetic, weekly |
| Text analytics (premium tier) | `ai` structured extraction: named themes, who they drive, paraphrased examples |
| Trends | `nps_history` stream, one record per week |

## The demo arc

1. Open the public survey on your phone, score a 9, write "love the new editor."
2. A teammate scores a 4: "pricing is confusing."
3. Monday 09:00: "NPS this week: 33 (6 responses)" - themes: *Editor experience (drives promoters)*, *Pricing clarity (drives detractors)*.
4. Four weeks later, `nps_history` shows whether the pricing fix moved the number.

## Generalizes to

CSAT after support tickets (feed from the zaps support pipeline), post-onboarding feedback, churn exit surveys, event feedback - any score-plus-comment loop.

## Honest caveats

No in-app survey widget (it is a hosted form link); no per-customer send orchestration - distribute the link from your own flows; bucket math assumes the standard 0-6 / 7-8 / 9-10 NPS convention.

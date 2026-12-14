---
title: TUPA bajo la lupa
date: 2026-11-30
description: >-
  A tool for public use that lets entrepreneurs know whether what their municipality asks of them
  to obtain an operating licence is allowed by law, and whether INDECOPI has declared it an unlawful
  bureaucratic barrier with general effects.
img: /assets/img/tupa_semaforo.png
img_alt: Screenshot of the TUPA bajo la lupa app showing a red light for a requirement declared a bureaucratic barrier in Barranco
# Home page ("Selected Repositories"): one or two lines from the repository README.
summary: >-
  A tool for public use that lets entrepreneurs know whether what their municipality asks of them
  to obtain an operating licence is allowed by law, and whether INDECOPI has declared it an unlawful
  bureaucratic barrier with general effects.
# Projects page
question: Can a Lima municipality require this for an operating licence?
result: >-
  A traffic-light check of each requirement against the law and 530 measures declared bureaucratic
  barriers in 222 INDECOPI rulings (2017–2026).
links:
  - name: Code
    url: https://github.com/dgarcesg/tupa-bajo-la-lupa
  # The app returned an error on 2026-12-13 ("Error running app"): uncomment these two lines once it is republished.
  # - name: App
  #   url: https://tupa-bajo-la-lupa.streamlit.app/
---

## The problem

Entrepreneurs constantly face bureaucratic hurdles when obtaining an operating licence, but few know that an entire legal regime limits what public entities may require: the General Administrative Procedure Law, Legislative Decree 1246 on administrative simplification and the Framework Law on Operating Licences, among others. There is even an adjudicating body that reviews these requirements and orders that they not be applied when it finds them unlawful or unreasonable.

Under Legislative Decree 1256, the Law on the Prevention and Elimination of Bureaucratic Barriers, INDECOPI can declare a requirement unlawful (the entity lacks the authority to impose it, it was not adopted through the proper procedure, or it contravenes a higher-ranking rule) or unreasonable (it is arbitrary or disproportionate). When the declaration has general effects, the requirement can no longer be enforced against anyone from the day after the decision is published in the official gazette, Diario Oficial El Peruano.

The information, however, is scattered across the laws in force and the gazette, where a ruling is easily lost among the regulations published every day. There is no simple way to answer the question "can they ask me for this in my district?". As a result, many entrepreneurs keep complying with, or paying for, requirements that have already been declared barriers.

## The intervention

"TUPA" stands for *Texto Único de Procedimientos Administrativos* (Single Text of Administrative Procedures), the document in which every public entity, including municipalities, must list its procedures and their requirements. *TUPA bajo la lupa* ("TUPA under the magnifying glass") is a free web application where entrepreneurs describe, in their own words, their district, their business and what the municipality is asking of them. The tool identifies each requirement and checks it against two sources:

1. the laws that regulate what may be required; and
2. a database of the measures that INDECOPI declared bureaucratic barriers with general effects, built from the rulings published in the Diario Oficial El Peruano.

The database covers rulings on barriers imposed by municipalities, published between 2017 and 10 November 2026: 530 measures contained in 222 rulings. Each measure was reviewed by hand to determine whether it has general effects, which municipality it applies to and whether it is still in force. 396 measures are linked to the Metropolitan Municipality of Lima and 36 district municipalities; the remaining 134, from outside Metropolitan Lima, are kept only as precedents.

For each query, Claude, Anthropic's language model, identifies the district, the line of business and each requirement. A search engine retrieves the relevant articles of the applicable laws and the most similar measures in the rulings database. Claude then assesses each requirement and cites the applicable law, and the code checks that the citation appears word for word in the article; if it does not, it is not shown.

## The traffic light

The entrepreneur receives a traffic light for each requirement:

- 🔴 **Red:** INDECOPI declared that measure a bureaucratic barrier with general effects for their district, and the declaration is already in effect. The app shows INDECOPI's ruling and article 8 of Legislative Decree 1256.
- 🟡 **Amber:** there are INDECOPI rulings on other districts, or laws that could support its unlawfulness. They are shown with their legal basis.
- 🟢 **Green:** the law allows it to be required.

The red light is not decided by the AI but by a fixed rule: it is assigned only when the requirement matches a measure from the same district that has general effects, is still in force and is already effective.

<figure class="figure my-3">
  <img src="{{ '/assets/img/tupa_semaforo.png' | relative_url }}" class="figure-img img-fluid rounded border" alt="Screenshot of the app: a red light for a copy of the professional degree requested in Barranco, with the INDECOPI ruling and article 8 of Legislative Decree 1256">
  <figcaption class="figure-caption">A red light in the app (the app is in Spanish).</figcaption>
</figure>

## Safeguards

- **The legal decision is not made by the AI.** A red light only appears when there is a published ruling with general effects for that district, still in force and already effective.
- **Verifiable citations.** Every citation is checked word for word against the law.
- **Privacy.** ID numbers (DNI), tax IDs (RUC), phone numbers and email addresses are replaced before the text is sent to Claude.
- **Limited use.** Each visitor can make up to 5 queries, there is a cap of 60 per day, and the API account has a spending limit.
- **Guidance, not legal advice.** Complex cases should be reviewed by a lawyer.

## Limitations

- The data is current as of 10 November 2026.
- The demo only covers operating licences in Metropolitan Lima; measures from outside Lima serve only as precedents.
- Amber is not a conclusion: it signals that the case is worth reviewing.
- There is no real-world usage data or impact evaluation yet.
- Even with a red light, the municipality may keep requiring the measure, and the person has to enforce the ruling on their own.

## Policy implications and next steps

- **Open data.** A structured, searchable registry of the measures with general effects, by municipality and type of requirement and linked to their publication in the Diario Oficial El Peruano, would solve part of the problem. This project shows that it is feasible.
- **Bringing the information to the moment of the procedure.** INDECOPI or the municipalities themselves could offer the tool at the service counter or in the digital TUPA.
- **Measuring compliance.** Cross-checking current TUPAs against the declared measures would make it possible to detect which municipalities keep requiring them.

## Use of AI

Claude Code helped build the project, and the app itself calls the Claude API to read each query and assess each requirement. The legal and design decisions were made without AI.

| What Claude Code did | What was decided without AI |
|---|---|
| Folders, configuration and the README skeleton | The problem, the scope (Metropolitan Lima, operating licences) and the privacy rules |
| The scraper of the Diario Oficial El Peruano and the loading of INDECOPI's list | The manual review of each measure: general effects, district and which ones the app uses |
| Reading the laws article by article; the search index | The choice of the 5 laws |
| The API call with anonymisation, the prompts and the citation check | The criteria for linking a requirement to a published measure |
| The red-light rule in code and its tests | The colour rules and the fixed texts |
| The interface, query limits and error messages | How the legal basis is presented |
| Publishing on Streamlit and reviewing the history for keys | Using the free plan, setting a spending cap and loading the keys manually |
{: .table .table-sm .small}

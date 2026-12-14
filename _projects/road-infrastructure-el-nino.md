---
title: Road infrastructure lost to Peru's Coastal El Niño events
date: 2026-11-29
description: >-
  How much road infrastructure did the 2017 and 2023 Coastal El Niño events destroy in Peru,
  where was the damage concentrated, and which districts lost it in both events?
img: /assets/img/infraestructura_mapa.jpg
img_alt: Map of Peru showing the districts that suffered road destruction in 2017, in 2023 or in both Coastal El Niño events
# Home page ("Selected Repositories"): one or two lines from the repository README.
summary: >-
  An interactive dashboard on how much road infrastructure the 2017 and 2023 Coastal El Niño events
  destroyed in Peru, where the damage was concentrated and which districts lost it in both events.
# Repositories page
question: >-
  How much road infrastructure did the 2017 and 2023 Coastal El Niño events destroy, where was the
  damage concentrated, and which districts lost it in both events?
result: >-
  294 districts lost road infrastructure in both Niños, and they account for 61% of the bridges
  destroyed in both events (696 of 1,148).
# Shown on Home and at the top of the detail page
featured: >-
  <i class="fas fa-podcast"></i> <em>Featured on the independent journalism podcast <a href="https://www.youtube.com/watch?v=h6RI3uBw9rE&amp;t=1059s" target="_blank">La Contra</a> (November 2026).</em>
links:
  - name: Dashboard
    url: https://dgarcesg.github.io/infraestructura-vial-fen/
  - name: Code
    url: https://github.com/dgarcesg/infraestructura-vial-fen
  - name: La Contra
    url: https://www.youtube.com/watch?v=h6RI3uBw9rE&t=1059s
---

## The question

**How much road infrastructure did the 2017 and 2023 Coastal El Niño events destroy, where was the damage concentrated, and which districts lost it in both events?**

- **Coverage:** Peru, at district level: 1,884 districts with records in the National Information System for Response and Rehabilitation (SINPAD) of the National Civil Defence Institute (INDECI).
- **Period:** January 2016 to May 2024, focusing on the 2016-17 and 2022-23 rainy seasons (December to May).
- **Variables:** bridges, km of highway and km of rural road, destroyed and affected.
- **Hazards:** rains, debris flows (*huaicos*) and landslides, and floods: the climate hazards associated with Coastal El Niño.

## The dashboard

A static page in Spanish, built with HTML, JavaScript and Plotly, that runs in the browser with no server. It shows four key indicators (bridges destroyed, how many times the damage exceeds that of a normal season, km of highway destroyed and districts with road destruction) and a district map of damage and recurrence. It also compares each season with the baseline, tracks damage month by month alongside ocean warming (the Coastal El Niño Index, ICEN), and ranks departments and repeat districts. The data can be filtered and downloaded.

The "Emergencia 2026" (Emergency 2026) tab lists the 1,380 districts declared in a state of emergency on 2 November 2026 by Supreme Decree No. 149-2026-PCM, due to imminent danger from heavy rainfall associated with the 2026-2027 El Niño, and shows how many of the districts damaged in 2017 and 2023 are on that list.

<div class="embed-dashboard my-3">
  <iframe src="https://dgarcesg.github.io/infraestructura-vial-fen/" title="Interactive dashboard of the road infrastructure destroyed by the Coastal El Niño events" loading="lazy"></iframe>
</div>

You can also [open the dashboard in full screen](https://dgarcesg.github.io/infraestructura-vial-fen/){:target="_blank"}.

## Main findings

**1. The 2017 and 2023 Coastal Niños destroyed 2.8 and 3.7 times more bridges than the baseline.**

| Season (December to May) | Bridges destroyed | Km of highway destroyed | Districts with road destruction |
|---|---:|---:|---:|
| Baseline (median of the 4 normal seasons) | 175.5 | 180 | 192 |
| **2016-17 · Coastal Niño 2017** | **498 (2.8×)** | 3,308 (18×) | 603 (3.1×) |
| **2022-23 · Coastal Niño 2023** | **650 (3.7×)** | 1,656 (9×) | 572 (3.0×) |
{: .table .table-sm .table-responsive-md .small}

**2. Highway damage is concentrated on the northern coast, but bridge damage is not.** Tumbes, Piura, Lambayeque and La Libertad account for 43% (2017) and 64% (2023) of the km of roadway destroyed, but only 28% and 31% of the destroyed bridges. The damage is dispersed: the 10 hardest-hit districts account for just 25% and 27% of the bridges destroyed in each season.

**3. 294 districts lost road infrastructure in both Niños, and they account for 61% of the bridges destroyed in both events (696 of 1,148).** The departments with the most repeat districts are Áncash (49), Piura (41), Lima Provincias (40), Ayacucho (36) and Cajamarca (28). Cochamarca (Lima Provincias) lost the most bridges across both events: 32.

**4. Each Niño hit differently.** The 2017 event destroyed twice as many km of highway as the 2023 event (3,308 versus 1,656); the 2023 event destroyed more bridges (650 versus 498). In both, most of the damage was recorded as heavy rain.

## Limitations

- **Underreporting.** SINPAD collects what local authorities report, so some damage may go unreported or be reported late.
- **SINPAD does not flag which damage is due to El Niño.** It is approximated by the rainy season and by the official dates of ENFEN, the multisectoral commission that monitors El Niño.
- **Growth in records.** Part of the increase in records since 2021 reflects more reporting, not necessarily more damage. That is why the baseline uses the median and the headlines use bridges.
- **Bridges are counted regardless of size**, and rural roads may mix units (km or metres), so the 2017 rural-road total should be read with caution.
- **No valuation of the damage in soles**, a short baseline (only 4 normal seasons), a 2020 district map that lacks 16 newer districts, and a period that closes in May 2024.

## Use of AI

Claude Code (Anthropic) helped me write part of the data acquisition, processing and analysis scripts, and the dashboard. I made the scope decisions: the period, the baseline and which claims to include. I also checked the figures against the data.

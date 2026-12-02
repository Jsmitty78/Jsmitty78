<p align="right"><strong>English</strong> | <a href="hospital-finder.ja.md">日本語</a></p>

# CarePath Navigator · From patient research to a hospital-finder prototype

**PBL3 · Ritsumeikan University · Spring semester 2026 · Final presentation: July 15**

**Project manager in a seven-person team · About 90 survey responses · Two expert interviews · Frontend development and system design**

[Try the interactive prototype](https://route-to-care-ai.lovable.app) · [View the final presentation](https://www.canva.com/d/6L-JVQVs0osVhwe) · [Explore the frontend](https://github.com/daitera1/PBL3-Group-D/tree/add-carepath-frontend/frontend/route-to-care-ai) · [Team documentation](https://daitera1.github.io/PBL3-Group-D/) · [Back to my profile](../README.md)

For our semester-long **Smart Cities** project, we built CarePath Navigator to help people compare hospitals before they travel. The idea was to bring location, estimated waiting time, language support, and medical specialties into one decision-making workflow.

I coordinated our seven-person team, built much of the frontend, contributed to backend work, and helped connect the research, requirements, architecture, and final demonstration. This project gave me practical experience managing delivery while contributing to the software itself.

<a href="../assets/pbl3-working-session.jpg"><img src="../assets/pbl3-working-session.jpg" alt="A working-session photo from the PBL3 project" width="420"></a>

*Working together during PBL3.*

## The problem we chose

Finding a nearby hospital is only part of the decision. Patients also want to know how long they might wait, whether the facility offers the right specialty, and whether they can communicate with its staff. Our project explored how a comparison tool could make those choices clearer before arrival.

## Research that shaped the product

Our [presentation](https://www.canva.com/d/HZ69Dce4hykFlVs) brought together a survey and two expert interviews:

| Research input | What we learned | How it shaped the proposal |
| --- | --- | --- |
| Dr. Vito LaRocca, physician | Trust, accuracy, and language access matter when choosing a facility. | Make relevant hospital information easy to compare and communicate uncertainty. |
| Charlene DiLoffi, hospital operations | Waiting times have many causes; poor communication adds frustration. | Treat waiting-time information as an estimate and help users prepare for their visit. |
| Survey respondents | The deck reports that 88.9% had visited without knowing the expected wait, and 80.9% would use a prediction app. | Explore a hospital comparison workflow with waiting-time estimates alongside location and preferences. |

These findings supported the problem and interest in the concept. They were discovery research, rather than evidence that using the prototype reduced actual hospital waits.

<details>
<summary>Survey count and presentation context</summary>

The supplied presentation labels its validation sample **n = 90**; the earlier portfolio case study records **89 responses**. This page uses “about 90” because the raw survey data has not been reconciled. The percentages above are reported by the deck. Its title slide is dated **May 27**; it documents the proposal stage of the semester project discussed in the July recap.

</details>

## My contribution

| Area | My work |
| --- | --- |
| Project management | Organized weekly meetings, assigned tasks, tracked progress, and coordinated the team's schedule. |
| Product and requirements | Helped translate the research into software requirements and the hospital-comparison workflow. |
| Software development | Built much of the frontend and contributed to backend work. |
| System design | Worked on architecture documentation, including state and sequence diagrams. |
| Delivery | Contributed to testing, the final demonstration, and the presentation. |

The project was a team effort. The contribution breakdown below credits the shared work and documented responsibilities.

## From proposal to prototype

Our proposal combined hospital information, location-based recommendations, and waiting-time prediction. It considered a **fastest versus closest** preference, multilingual access, and visit-preparation guidance. Access to hospital APIs and accurate prediction data were explicit challenges in the presentation.

The public frontend lets a reviewer select a location, filter hospitals, inspect ranked cards, and compare facilities on a map. It makes the tradeoff between proximity, waiting time, language, and specialty visible.

**Public demo scope:** the inspected portfolio snapshot uses React 19, TypeScript, TanStack Start/Router, Tailwind, Leaflet, and Recharts. Its hospital records and waiting-time estimates are seeded examples; the hourly forecast is a deterministic demonstration curve. It does not call a live prediction service.

```mermaid
flowchart TD
    INPUT["Location and preferences"] --> RANK["Distance and weighted ranking"]
    DATA["Seeded hospital records"] --> RANK
    RANK --> UI["Cards, filters, and map"]
    UI --> COMPARE["Compare estimates and uncertainty"]
```

## Final presentation · July 15, 2026

Our [final presentation](https://www.canva.com/d/6L-JVQVs0osVhwe) documented a functional hospital-recommendation prototype integrating **React, Flask, Google Maps, and XGBoost**, with a system architecture diagram, demonstration, model evaluation, and discussion of limitations.

| Team-reported evaluation metric | Result |
| --- | --- |
| Mean absolute error (MAE) | 5.93 minutes |
| Root mean squared error (RMSE) | 8.42 minutes |
| R² | 0.811 |

These are the evaluation results reported in our final deck. The training dataset, notebook, and model artifacts are not included in the public frontend snapshot, so these results have not been independently reproduced here. They describe the team's model evaluation, not the seeded estimates displayed in the portfolio demo.

The final presentation also identified limited historical data as a constraint on accuracy. Its waiting-time estimates relied on historical and crowdsourced information rather than fully live hospital data.

This completed the semester's progression from **patient research → requirements and architecture → a functional prototype → evaluation and presentation**.

## Technical decisions

| Decision | Why it mattered |
|---|---|
| Separate hospital data and ranking logic from UI components | Ranking behavior can be inspected independently of map rendering. |
| Haversine distance with weighted preferences | Comparison can consider waiting time, congestion, language, and specialty as well as proximity. |
| Show estimate uncertainty | A forecast should not look like a guaranteed waiting time. |
| State and sequence diagrams | Team members could agree on user interactions and system responsibilities before integrating work. |

### Implementation map

- `src/lib/hospitals.ts`: sample records, distance calculations, ranking, and demo forecasts.
- `src/routes/index.tsx`: filtering and comparison workflow.
- `src/components/HospitalCard.tsx`: hospital information and uncertainty display.
- `src/components/LeafletMap.tsx`: interactive map.
- `src/components/LocationPicker.tsx`: location input.

The broader team design included a Flask service, relational database, and XGBoost waiting-time model. The final deck reports a React / Flask / Google Maps / XGBoost prototype; the public frontend snapshot described above uses Leaflet and seeded data. These are different artifacts, and the public snapshot does not reproduce the model evaluation.

## Team contributions

The repository records the following responsibilities. Development was collaborative, and these are not claims of exclusive authorship.

| Contributor | Documented responsibility |
|---|---|
| Jake Smith | Project management; state and sequence diagrams; frontend and backend contributions described above |
| Bien Alolod | Use-case and activity diagrams; documentation |
| Mahiro Ueda | Class diagram; documentation |
| Ibuki Yasuda | Component diagram; documentation |
| Sadia Islam | Website coordination |
| Daisuke Terauchi | Website coordination |
| Hanz Ranen | Website coordination |

## What I learned

Project management became concrete in the interfaces between people's work: agreeing on data shapes, assigning documentation responsibilities, and making the final workflow coherent. Clear architecture diagrams helped turn separate tasks into a shared implementation plan.

The team has published the [frontend snapshot](https://github.com/daitera1/PBL3-Group-D/tree/add-carepath-frontend/frontend/route-to-care-ai) on the `add-carepath-frontend` branch. The [team repository](https://github.com/daitera1/PBL3-Group-D) links the prototype and project documentation. The training dataset and model artifacts remain unavailable in that public snapshot, so this page makes no independently reproduced model-performance claim.

## Suggested demo walkthrough

1. Set a location and compare nearby hospital cards with the map.
2. Change a language or specialty preference and inspect the ranked results.
3. Compare distance with estimated waiting time instead of treating the nearest facility as automatically best.
4. Inspect uncertainty and explain that this portfolio frontend uses seeded examples.

This is the product decision I want the interface to make visible: help people compare the factors that matter to them, while keeping uncertainty clear.

## Presentation and project photos

- **[Final presentation · July 15](https://www.canva.com/d/6L-JVQVs0osVhwe):** completed prototype, architecture, demonstration, model evaluation, and limitations.
- **[Proposal and research presentation · May 27](https://www.canva.com/d/HZ69Dce4hykFlVs):** problem framing, expert interviews, survey findings, proposed features, and implementation challenges.

<a href="../assets/pbl3-class-photo.jpg"><img src="../assets/pbl3-class-photo.jpg" alt="PBL3 class group photo at Ritsumeikan University" width="480"></a>

*The wider PBL3 class community at Ritsumeikan University.*

Thank you to **Professor Uwe Serdült** and **Professor Mate Kovacs** for their mentorship and feedback throughout the project.

<p align="right"><strong>English</strong> | <a href="hospital-finder.ja.md">日本語</a></p>

# CarePath Navigator · From patient research to a hospital-finder prototype

**PBL3 · Ritsumeikan University · Spring semester 2026 · Final presentation: July 15**

**Project manager in a seven-person team · 91 survey submissions¹ · Two expert interviews · Frontend development and system design**

[Try the interactive prototype](https://route-to-care-ai.lovable.app) · [View the final presentation](https://www.canva.com/d/6L-JVQVs0osVhwe) · [Explore the frontend](https://github.com/daitera1/PBL3-Group-D/tree/add-carepath-frontend/frontend/route-to-care-ai) · [Team documentation](https://daitera1.github.io/PBL3-Group-D/) · [Back to my profile](../README.md)

For our semester-long **Smart Cities** project, we built CarePath Navigator to help people compare hospitals before they travel. The idea was to bring location, estimated waiting time, language support, and medical specialties into one decision-making workflow.

I coordinated our seven-person team, built much of the frontend, contributed to backend work, and helped connect the research, requirements, architecture, and final demonstration. This project gave me practical experience managing delivery while contributing to the software itself.

<a href="../assets/pbl3-working-session.jpg"><img src="../assets/pbl3-working-session.jpg" alt="A working-session photo from the PBL3 project" width="420"></a>

*Working together during PBL3.*

## The problem we chose

The idea came from our own experience visiting clinics and doctors in Japan: long waits, little information before arrival, and no easy way to tell whether the closest facility would actually be the fastest option. We wanted to help people compare travel distance and expected waiting time, alongside language support and medical specialty, before deciding where to go.

### Why we used Hong Kong data — and kept this as a university project

**Our intended setting was Japan.** We reached out to several Japanese hospitals to ask about access to waiting-time data for our research, but we were unable to secure the data or partnerships we needed. The information we sought was not publicly available, and the hospitals we contacted were unable or unwilling to share it for the project.

To continue developing and evaluating the concept, we used **publicly available hospital waiting-time datasets from Hong Kong**. This gave us an accessible data source for the university work, but it did not establish that the system would perform the same way in Japanese clinics or hospitals.

**Data access was the main reason we did not take the project further in Japan.** CarePath remained a university prototype. Continuing toward a Japanese deployment would have required hospital partners and access to suitable local waiting-time data. The public portfolio demo remains a separate demonstration using example data.


## My contribution

| Area | My work |
| --- | --- |
| Project management | Organized weekly meetings, assigned tasks, tracked progress, and coordinated the team's schedule. |
| Product and requirements | Helped translate the research into software requirements and the hospital-comparison workflow. |
| Software development | Built much of the frontend and contributed to backend work. |
| System design | Worked on architecture documentation, including state and sequence diagrams. |
| Delivery | Contributed to testing, the final demonstration, and the presentation. |

The project was a team effort. The contribution breakdown below credits the shared work and documented responsibilities.

## Research that shaped the product

Our [presentation](https://www.canva.com/d/HZ69Dce4hykFlVs) brought together a survey and two expert interviews:

| Research input | What we learned | How it shaped the proposal |
| --- | --- | --- |
| Dr. Vito LaRocca, physician | Trust, accuracy, and language access matter when choosing a facility. | Make relevant hospital information easy to compare and communicate uncertainty. |
| Charlene DiLoffi, hospital operations | Waiting times have many causes; poor communication adds frustration. | Treat waiting-time information as an estimate and help users prepare for their visit. |
| Survey respondents | In the current response summary, 81 of 91 had visited without knowing the expected wait; 73 of 90 would use a prediction app. | Explore a hospital comparison workflow with waiting-time estimates alongside location and preferences. |

These findings supported the problem and interest in the concept. They were discovery research, rather than evidence that using the prototype reduced actual hospital waits.

### What the survey showed

¹ **91 total submissions** in the original Google Forms summary, checked **December 2, 2026**. Answer counts vary by question; the screenshots below retain the original counts and labels.

<a href="../assets/pbl3-survey-long-waits.jpg"><img src="../assets/pbl3-survey-long-waits.jpg" alt="Original Google Forms pie chart: 83.5 percent of 91 respondents experienced long hospital waits" width="560"></a>

**The problem:** 76 of 91 respondents (**83.5%**) had experienced long hospital waiting times.

<a href="../assets/pbl3-survey-app-interest.jpg"><img src="../assets/pbl3-survey-app-interest.jpg" alt="Original Google Forms pie chart: 81.1 percent of 90 respondents would use a hospital crowdedness and waiting-time prediction app" width="560"></a>

**Interest in the concept:** 73 of 90 respondents (**81.1%**) said yes, 15 said maybe, and 2 said no. Stated interest is not the same as adoption or prototype testing.

<details>
<summary>See which features respondents prioritized</summary>
<br>
<img src="../assets/pbl3-survey-feature-priorities.jpg" alt="Original Google Forms feature-priority chart with 89 responses; waiting-time information received 70 selections" width="560">

Among the **89 people** who answered this multiple-choice question, waiting-time information received **70 selections (78.7%)**, queue prediction **42 (47.2%)**, and language support **34 (38.2%)**. Respondents could select multiple features, so the percentages do not sum to 100%.

</details>

<details>
<summary>Source and presentation context</summary>

These are cropped screenshots of the original **Smart Hospital Finder & Queue Experience Survey** Google Forms response summary, reached through its linked response spreadsheet. Only aggregate charts are shown here.

The current form has **91 submissions**, while individual questions have different answer counts, including 90 and 89. The earlier deck labels its validation sample n = 90, and the earlier portfolio text used 89. The current totals should not be read as a reconstruction of the exact submission count on presentation day. The proposal deck is dated May 27 and the final presentation July 15, 2026.

</details>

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

## See the app in action

Screenshots from the [published Lovable prototype](https://route-to-care-ai.lovable.app), captured December 2, 2026. **Click an image to view it full size.** These show the current portfolio demo with example data, not the original July demonstration or a verified live hospital feed.

### Compare facilities on a map

<a href="../assets/pbl3-app-overview.jpg"><img src="../assets/pbl3-app-overview.jpg" alt="CarePath Navigator hospital map beside fastest and closest controls, specialty and language filters, and a hospital recommendation card" width="640"></a>

The comparison screen combines a facility map, **fastest / closest** controls, specialty and language filters, and hospital cards with distance, estimated wait, and recommendation rationale.

### Prepare for a hospital visit

<a href="../assets/pbl3-app-details.jpg"><img src="../assets/pbl3-app-details.jpg" alt="CarePath hospital details showing a prototype hourly pattern, supported languages, departments, insurance, and items to bring" width="640"></a>

The detail screen brings together an **illustrative hourly pattern**, supported languages, departments, accepted insurance, and a **bring-with-you checklist**. This makes the product's purpose visible: help someone compare options and prepare for a visit.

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

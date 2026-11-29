# Medical CT Segmentation — Interactive Presentation

A browser-based presentation of a CT segmentation evaluation project, with a slide deck, metric visualizations, and recorded demonstrations of 3D segmentation views.

![Heart segmentation visualization from the presentation](./Screenshot%202025-10-02%20042321.png)

## Project overview

The presentation describes a workflow for reviewing predicted anatomical masks against reference segmentation files. It covers vertebrae, heart, and lung structures; summarizes Dice, IoU, and volumetric similarity; and demonstrates interactive 3D visualization with opacity controls.

This repository contains the presentation and its media assets. It does not include the segmentation pipeline, source masks, metric tables, or application code used to generate the 3D views, so the displayed results cannot be independently reproduced from this repository alone.

## Open the presentation

Open [`index.html`](./index.html) in a modern browser. The page uses Tailwind CSS, Chart.js, and Google Fonts from public CDNs, so an internet connection is needed for those resources. The screenshot and video demonstrations are loaded from files in this repository.

Use the sidebar or Previous/Next controls to move through the slides. The left and right arrow keys also navigate between slides.

## Repository contents

| File | Description |
| --- | --- |
| [`index.html`](./index.html) | Single-page, six-slide presentation with a Chart.js vertebrae chart and embedded demonstrations. |
| [`Screenshot 2025-10-02 042321.png`](./Screenshot%202025-10-02%20042321.png) | Heart segmentation visualization shown in the presentation. |
| [`Screen Recording 2025-10-02 043658.mp4`](./Screen%20Recording%202025-10-02%20043658.mp4) | Lung-lobe visualization demonstration. |
| [`Screen Recording 2025-10-02 051459.mp4`](./Screen%20Recording%202025-10-02%20051459.mp4) | Vertebra visualization demonstration. |

## Results and limitations

The HTML includes saved heart and lung scores and a vertebrae score-range chart. These are presentation content, not live calculations. The repository does not contain the masks or metric outputs needed to verify them.

In particular, the vertebrae scores should be reconciled with the source results before being cited: related project artifacts contain out-of-range metric values, while this presentation shows different ranges. Treat the figures as unverified until the analysis is rerun and the results are checked.

This is an educational/research presentation, not a clinical validation report or medical device.
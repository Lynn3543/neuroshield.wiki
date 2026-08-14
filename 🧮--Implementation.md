## Technical Setup

The implementation of the NeuroShield project page was based on an existing [academic project page template](https://github.com/eliahuhorwitz/Academic-project-page-template), which was adopted by the [Nerfies project page](https://nerfies.github.io) and provided the initial structure and responsive layout foundation. The template was adapted to the requirements and visual identity of NeuroShield, while the scientific content and project-specific components were integrated individually.

The website was implemented using HTML for the content and page structure, Bulma as a responsive CSS framework, and custom CSS for project-specific styling and responsive adjustments. JavaScript was used to implement interactive functionality, while Plotly was used for the interactive 3D electrode visualization. Version control and deployment were handled through GitHub and GitHub Pages.


## Implementation of Key Components 

**Processing Pipeline**

The processing pipeline was implemented as a sequence of individual stages combining concise textual explanations with visual elements. The layout was adapted to display the processing steps as a connected workflow while remaining readable across different screen sizes.

<img width="400" height="442" alt="Processing Pipeline" src="https://github.com/user-attachments/assets/3ed8d05d-f177-4d60-b5b9-d878700081d9" />

**Evaluation Carousel**

The evaluation results were integrated into an interactive carousel that allows multiple figures and benchmark results to be presented within a compact section of the page. JavaScript controls the navigation between the individual evaluation items, while the surrounding layout adapts the figures and descriptions to different screen sizes.

<img width="400" height="385" alt="Evaluation carousel" src="https://github.com/user-attachments/assets/2ce72046-6261-412d-a727-5718381ccf28" />


**Interactive 3D Electrode Visualization**

The interactive electrode visualization was adapted from an open-source Plotly implementation used by the [REVE project page](https://brain-bzh.github.io/reve/). The visualization was modified for NeuroShield by integrating the corresponding EEG electrode data and adapting the grouping of channels to the datasets used for foundation training and downstream evaluation.

Plotly provides the interactive 3D representation, allowing users to rotate and inspect the spatial distribution of electrode positions. The surrounding JavaScript processes the channel data and assigns the electrode positions to their corresponding groups for visualization.

<img width="400" height="447" alt="Electrodes" src="https://github.com/user-attachments/assets/957a4fd0-32aa-46d8-99e7-8b98e761ddfc" />

## Implementation Challenges 

## Responsive and Cross-Device Testing

## Final Website

## Deployment

## Limitations
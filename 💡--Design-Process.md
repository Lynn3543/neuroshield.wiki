## Initial Concept and Content Selection

Based on the requirements and the findings from the website analysis, an initial concept for the NeuroShield project page was developed. Relevant content from the NeuroShield paper was selected with the aim of communicating the central concepts and results in a concise and visually accessible format.

The initial page structure included a hero section with author information and quick access links, an architecture overview, the abstract, a processing pipeline, evaluation results, an interactive visualization, and access to the paper. These components were organized in a low-fidelity wireframe to define the overall information hierarchy before implementation.

<img width="250" height="480" alt="image" src="https://github.com/user-attachments/assets/32a4f4cf-aa70-408f-81a1-39856a98b097" />

The wireframe primarily focused on the selection, order, and organization of content rather than detailed visual design. It provided the initial structure for the project page and served as a basis for subsequent design decisions and refinements.

## Design Refinement

The initial design was iteratively refined based on feedback from the project supervisor. The feedback particularly influenced the presentation of the processing pipeline, the integration of EEG electrode information, and the inclusion of a code example. These refinements extended the initial concept and helped align the website more closely with the content and communication requirements of the NeuroShield project.

One major refinement concerned the processing pipeline. The initial concept used a carousel-like presentation in which individual processing steps were displayed separately. This approach was replaced by a vertically structured pipeline that presents multiple processing stages together, making the overall sequence easier to follow.

| Initial Design | Final design |
|-----------|----------------|
| <img width="175" height="190" alt="image" src="https://github.com/user-attachments/assets/3a552fc2-0511-4231-88b9-f6b0b82dda9d" /> | <img width="303" height="180" alt="image" src="https://github.com/user-attachments/assets/a83557d5-c700-4a11-b01e-337b6be5fc5a" /> |

In addition to the revised pipeline, information on EEG electrode configurations and a code example were incorporated into the website during the refinement process. These elements were not part of the initial wireframe but were added to provide additional insight into the heterogeneous channel configurations and practical usage of NeuroShield.

## Design Decisions

**Responsive Layout**

A responsive layout was selected to make the project page accessible across desktop, tablet, and mobile devices. This was particularly relevant as the website combines textual content, scientific figures, and interactive components with different spatial requirements.

**Processing Pipeline**

The processing pipeline was designed to provide a structured visual representation of the NeuroShield workflow. Breaking the process into individual stages allows users to obtain an overview of the model without relying solely on the more detailed descriptions provided in the paper.

**Interactive Electrode Visualization**

Since NeuroShield is trained and evaluated across datasets with different EEG channel configurations, an interactive 3D visualization of electrode positions was selected to illustrate the varying channel layouts across these datasets.

**Evaluation Carousel**

The evaluation carousel was selected to present multiple benchmark figures within a compact section of the website. This allows users to explore different evaluation results without displaying all figures simultaneously and significantly increasing the length of the page.

## Technical Setup

The implementation of the NeuroShield project page was based on the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template), which originates from the [Nerfies project page](https://nerfies.github.io) and provided the initial structure and responsive layout foundation. The template was adapted to the requirements and visual identity of NeuroShield, while the scientific content and project-specific components were integrated individually.

The website was implemented using HTML for the content and page structure, Bulma as a responsive CSS framework, and custom CSS for project-specific styling and responsive adjustments. JavaScript was used to implement interactive functionality, while Plotly was used for the interactive 3D electrode visualization. Version control and deployment were handled through GitHub and GitHub Pages.


## Implementation of Key Components 

### Processing Pipeline

The processing pipeline was implemented as a sequence of individual stages combining concise textual explanations with visual elements. The stages are arranged vertically and connected through a continuous timeline to communicate the overall processing sequence.

<img width="400" height="442" alt="Processing Pipeline" src="https://github.com/user-attachments/assets/3ed8d05d-f177-4d60-b5b9-d878700081d9" />

### Evaluation Carousel

The evaluation results were integrated into an interactive carousel that allows multiple figures and benchmark results to be presented within a compact section of the page. JavaScript controls the navigation between the individual evaluation items, while the surrounding layout adapts the figures and descriptions to different screen sizes.

<img width="400" height="385" alt="Evaluation carousel" src="https://github.com/user-attachments/assets/2ce72046-6261-412d-a727-5718381ccf28" />


### Interactive 3D Electrode Visualization

The interactive electrode visualization was adapted from an open-source Plotly implementation used by the [REVE project page](https://brain-bzh.github.io/reve/). The visualization was modified for NeuroShield by integrating the corresponding EEG electrode data and adapting the grouping of channels to the datasets used for foundation training and downstream evaluation.

Plotly provides the interactive 3D representation, allowing users to rotate and inspect the spatial distribution of electrode positions. The surrounding JavaScript processes the channel data and assigns the electrode positions to their corresponding groups for visualization.

<img width="400" height="447" alt="Electrodes" src="https://github.com/user-attachments/assets/957a4fd0-32aa-46d8-99e7-8b98e761ddfc" />

## Responsive and Cross-Device Testing

During implementation, the responsive behavior of the website was manually tested across different device types and screen sizes, including desktop/laptop, tablet, and mobile devices. The testing focused on the correct presentation and functionality of the individual website components rather than on a formal usability evaluation.

Identified layout issues, including the positioning of navigation elements and the presentation of the processing pipeline on smaller screens, were addressed through iterative CSS adjustments. The website was repeatedly tested after these modifications to verify its responsive behavior across the considered device types.

The More Works dropdown is shown below as an example of the cross-device testing performed during development.

| Desktop | Tablet | Mobile |
|:---:|:---:|:---:|
|<img width="380" alt="More Works dropdown menu in the desktop layout" src="https://github.com/user-attachments/assets/4dd600aa-1dc4-4374-850b-60922ebd5ebf" /> | <img width="380" alt="More Works dropdown menu in the tablet layout" src="https://github.com/user-attachments/assets/fa92088f-9b2c-48ce-8887-74960582facc" /> | <img width="220" alt="More Works dropdown menu in the mobile layout" src="https://github.com/user-attachments/assets/1d7a378d-7324-4843-a7f0-88c75d42b647" /> |


## Final Website

The final result is a responsive and [interactive academic project page for NeuroShield](https://lynn3543.github.io/neuroshield/) that combines the selected scientific content with visual and interactive components. The website provides an overview of the model and its architecture, presents the processing pipeline and evaluation results, visualizes EEG electrode configurations, and provides direct access to the paper, model resources, and citation information.

<img width="1702" alt="NeuroShield website" src="https://github.com/user-attachments/assets/0fc885e8-7025-4e22-b3d6-794a9fd657ff" />

## Deployment

The final website was deployed using GitHub Pages directly from the project repository. Since the project is implemented as a static website, no additional server-side infrastructure or build process is required. Updates pushed to the deployed branch can therefore be reflected directly on the publicly accessible project page.

## Limitations

The project focused primarily on the design, implementation, and responsive functionality of the academic project page. While the website was manually tested across different devices, no formal usability study with external participants was conducted. Accessibility was also not evaluated systematically and represents an area for potential future improvement.

As the NeuroShield research project develops further, the website can additionally be updated with new publication information, results, resources, or model releases.
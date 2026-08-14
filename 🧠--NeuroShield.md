## Motivation

NeuroShield addresses a central limitation of existing EEG-based authentication approaches: models are often tied to the specific acquisition settings on which they were trained. Differences in headset hardware, electrode configurations, and signal durations can therefore require separate models for different datasets or recording setups, limiting knowledge transfer and model reusability.

NeuroShield aims to overcome this dependency by providing a reusable foundation model for EEG authentication that can operate across heterogeneous recording settings.

## NeuroShield Approach

NeuroShield learns identity-discriminative representations from EEG recordings with varying channel configurations and signal durations. Instead of requiring a separate model for each acquisition setup, it is pretrained across multiple EEG datasets and can subsequently be adapted to previously unseen downstream datasets through fine-tuning.

This enables knowledge learned from large and heterogeneous EEG datasets to be transferred to new authentication settings while reducing the dependency on a specific headset or channel layout.

## Architecture 

<img width="801" alt="architecture overview" src="https://github.com/user-attachments/assets/57b6c05c-06f2-4f90-9a8e-21ceded37b14" />

## Evaluation results 

NeuroShield was pretrained on three public EEG datasets comprising 15,762 subjects and 28,116 sessions and subsequently evaluated on two previously unseen downstream datasets.

After fine-tuning, NeuroShield reduces the Equal Error Rate (EER) by 0.44–8.06 percentage points compared with state-of-the-art approaches. The evaluation further shows that the model can generalize to signal segments longer than those encountered during training and operate across channel layouts that were not part of pretraining. These results demonstrate the potential of NeuroShield as a reusable EEG identity encoder across heterogeneous recording settings.

## Resources 

- 📄 Paper: [NeuroShield: A Device-Agnostic Foundation Model for EEG Authentication](https://arxiv.org/abs/2606.20673)
- 💻 Source Code / Model: [NeuroShield GitHub Repository](https://github.com/kit-ps/NeuroShield-FM)
- 🌐 Academic Project Page: [NeuroShield Project Website](https://lynn3543.github.io/neuroshield/)

# CPJ-SNR Dataset

This repository provides the dataset used in the paper:

**“SNR Estimation for Radar Compound Jamming via Adaptive Signal Separation Method”**

The manuscript has been submitted to **IEEE Signal Processing Letters (SPL)** and is currently under review.

Due to the large storage requirements, the dataset is hosted on Google Drive:

Dataset download link:  
https://drive.google.com/drive/folders/19PPHXpVvMg6PbmO6Oxf6sxBClWB8KJnA

The dataset is designed to support research on **SNR estimation in radar compound jamming environments**.

## Dataset Description

The dataset simulates radar compound jamming scenarios using **LFM radar signals** as the target echo and several representative jamming types.

The dataset includes the following signal components:

- LFM target echo
- Dense False Target Jamming (DFTJ)
- Interrupted Sampling Repeater Jamming (ISRJ)
- Noise Product Jamming (NPJ)
- Additive white Gaussian noise

The signal model follows the formulation described in the submitted paper.

### Signal Parameters

The signal parameters used for dataset generation follow the configuration described in **Table I** of the paper.

Key parameters include:

- Sampling rate: 75 MHz  
- Signal length: 7500 samples  
- LFM bandwidth: 30–37.5 MHz  
- Doppler frequency shift: −0.2 kHz to +0.2 kHz  
- SNR range: −5 dB to 20 dB  
- Signal-to-interference ratio: −10 dB to 0 dB

### Dataset Composition

The dataset includes both training and testing samples with different compound jamming configurations.

The distribution follows **Table II in the paper**, including:

- LFM
- LFM + DFTJ
- LFM + ISRJ
- LFM + NPJ
- LFM + DFTJ + ISRJ
- LFM + DFTJ + NPJ
- LFM + ISRJ + NPJ

Each configuration contains:

- 1000 training/validation samples
- 1000 testing samples

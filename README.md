# Benish William

**Researcher in Graph Neural Networks | EEG Signal Processing | Epileptic Seizure Prediction**

I work on graph neural networks for EEG, with a focus on epileptic seizure prediction. I completed my MSc in Computer Science at The University of Faisalabad, Pakistan, in June 2026.

I am interested in graph-based modelling of brain connectivity, personalised AI for healthcare, evaluation across EEG centres, and explainable AI methods that clinicians can inspect.

**I am currently seeking a fully funded PhD position in AI, computational neuroscience, or biomedical signal processing.**

[Featured Research](#featured-research) · [Publications](#publications) · [Skills](#methods-and-technical-skills) · [Education](#education) · [Experience](#professional-experience) · [Contact](#contact)

## Featured Research

### EPI-GRAPH: Epilepsy Prediction and Identification through Graph Representations of EEG Signals

*My MSc thesis and first-author research paper.*

EPI-GRAPH represents EEG electrodes as graph nodes, builds connections from signal correlations, and applies a Graph Attention Network (GAT) to predict epileptic seizures. It also proposes a way to choose how to adapt the model to each patient, weighing predictive performance against adaptation time.

The published paper and my later reproduction are two separate results:

| Metric | Published paper | Independent reproduction |
|---|---|---|
| **Mean F1** | Approximately 0.90, as reported | 0.231 across 17 subjects |
| **0.88 F1 threshold** | Paper reports all patients met it | No subject reached it |
| **Status** | Reported results not independently verified | Did not reproduce reported performance |

The 0.88 threshold is the minimum F1 score specified by the paper.

**About the reproduction:** After publication, I rebuilt the method from the paper's description and evaluated it on the public CHB-MIT Scalp EEG Database using leave-one-patient-out testing. The repository documents the implementation, subject-level results, halted runs and methodological differences.

**Limitations:** My audit of the original code did not find evidence that the paper's reported scores were measured through the described experimental procedure. The reproduction also required filling in settings that the paper does not specify, and some subjects had limited test data. The evidence is documented in [Provenance of the published results](https://github.com/BenishWilliam/EPI-GRAPH-Reproduction/blob/main/docs/METHODOLOGY_DISCREPANCIES.md#part-1-provenance-of-the-published-results-read-first), and further details are available in the [reproduction repository](https://github.com/BenishWilliam/EPI-GRAPH-Reproduction).

**Paper:** https://doi.org/10.62019/grjjx660

**Code and reproduction results:** [EPI-GRAPH-Reproduction](https://github.com/BenishWilliam/EPI-GRAPH-Reproduction)

## Publications

1. **William, B.**, Munwer, M., Haider, R., Rauf, A., & Hussain, M. (2026). EPI-GRAPH: An Adaptive and Explainable Graph Neural Network Framework for Personalized Epileptic Seizure Prediction Using EEG Signals. *The Asian Bulletin of Big Data Management*, 6(1), 582–597. [doi:10.62019/grjjx660](https://doi.org/10.62019/grjjx660)
2. Haider, R., **William, B.**, Munwer, M., Rauf, A., & Hussain, M. (2026). A Hybrid CNN Ensemble Approach for Intelligent Alzheimer's Disease Detection in MRI Imaging. *ACADEMIA International Journal for Social Sciences*, 5(3s6), 9–23. [doi:10.63056/academia.5.3(s6).2026.2000](https://doi.org/10.63056/academia.5.3%28s6%29.2026.2000)
3. Munwer, M., Laraib, S., Haider, R., **William, B.**, Saeed, U., & Rauf, A. (2026). Improving IoT Intrusion Deception through NAF-Enhanced Q-Learning-Based Adaptive Honeypots. *Spectrum of Engineering Sciences*, 4(5), 2277–2288. [doi:10.5281/zenodo.20378029](https://doi.org/10.5281/zenodo.20378029)
4. Joseph, T. S., Shabbir, B., Imran, N., Lashari, J., **William, B.**, & Tabassum, A. (2026). Utilizing Artificial Intelligence Models for Early Detection and Personalized Intervention Strategies in Children with Attention-Deficit/Hyperactivity Disorder: A Narrative Review. *Journal of Health, Wellness and Community Research*, 4(5). [doi:10.61919/m6mr9706](https://doi.org/10.61919/m6mr9706)

## Methods and Technical Skills

### Graph and Deep Learning

- PyTorch
- PyTorch Geometric
- TensorFlow / Keras
- Scikit-learn

### EEG Signal Processing

- EEG preprocessing and band-pass filtering
- EEG segmentation
- Welch Power Spectral Density (PSD)
- Functional connectivity graphs

### Research and Evaluation

- Leave-one-patient-out evaluation
- Statistical testing
- Gradient-based attribution

### Programming and Data Analysis

- Python
- NumPy
- Pandas
- Matplotlib
- REST APIs

## Education

**MSc Computer Science**<br>
The University of Faisalabad, Pakistan<br>
June 2026

**BSc Software Engineering**<br>
Riphah International University, Pakistan<br>
February 2023

## Professional Experience

**Python Developer | 2022–2024**

Worked on web applications, REST APIs, databases and data pipelines.

## Contact

For PhD opportunities and research collaborations:

- **Email:** [komalbenishwilliam@gmail.com](mailto:komalbenishwilliam@gmail.com)
- **LinkedIn:** [Benish William](https://www.linkedin.com/in/benish-william-73aa61232/)

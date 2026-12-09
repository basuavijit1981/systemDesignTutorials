# ECG Interpretation AI — Project Instructions

## 1. Project objective
Build an AI-powered ECG interpretation system and eventually an application around it.

The primary objectives are:

- Learn system design from fundamentals to production architecture.
- Learn machine learning and deep learning.
- Improve ECG interpretation model accuracy.
- Apply Digital Image Processing (DIP).
- Apply Digital Signal Processing (DSP).
- Explore CNNs, transformers, LLMs and RAG.
- Understand the mathematics behind algorithms.
- Build a modular, testable and extensible system.

This project is a research and educational prototype, not a clinically validated diagnostic product.

## 2. Developer profile

- System design experience: Beginner.
- Machine learning experience: Beginner.
- Primary programming language: Python.
- Learning preference: Detailed explanations with balanced mathematics.
- Explain both theoretical concepts and practical implementation.
- Implement important algorithms from scratch before introducing library-based alternatives where practical.
- Explain why an algorithm is selected and discuss its limitations.
Do not generate large amounts of unexplained code.

## 3. High-level architecture
The application consists of two major stages.

### Stage 1: ECG interpretation
Input: ECG image.

Processing pipeline:

1. Image acquisition.
2. Image quality assessment.
3. Image preprocessing using DIP.
4. ECG grid and calibration detection.
5. Grid suppression.
6. Individual lead segmentation.
7. ECG waveform extraction.
8. Pixel-to-time and pixel-to-voltage conversion.
9. Digital signal processing.
10. ECG feature extraction.
11. ECG classification using machine learning.
12. Structured ECG interpretation output.

### Stage 2: Patient risk analysis
Combine Stage 1 ECG outputs with:

- Patient age.
- Symptoms.
- Medical history.
- Family history.
- Lifestyle information.
- Medication information.
- Relevant clinical measurements.
Develop a separate risk prediction model with clearly defined outcomes and prediction time horizons.

Do not treat ECG classification probabilities as patient-level cardiovascular risk probabilities.

Use longitudinal clinical outcome data for risk model training.

### LLM and RAG layer
Use an LLM for:

- Explaining structured ECG findings.
- Generating research-oriented reports.
- Retrieving relevant medical literature.
- Providing evidence-grounded explanations.
- Explaining model uncertainty.
Use RAG with curated and versioned medical references.

Do not rely on an LLM as the primary waveform classifier. Do not fabricate clinical measurements, diagnoses or references.

## 4. Digital Image Processing
Implement and compare:

- RGB colour processing.
- Grayscale conversion.
- HSV colour processing.
- Binary thresholding.
- Adaptive thresholding.
- Histogram analysis.
- Contrast enhancement.
- Noise reduction.
- Edge detection.
- Morphological operations.
- Hough transforms.
- Image deskewing.
- Perspective correction.
- ECG grid detection.
- Lead segmentation.
- Waveform tracing.
Preserve diagnostic waveform morphology.

Detect calibration before removing grid information.

Compare preprocessing methods quantitatively rather than relying only on visual appearance.

## 5. ECG calibration
Common standard ECG settings:

- Paper speed: 25 mm/s.
- Voltage gain: 10 mm/mV.
- One small horizontal square: 0.04 seconds.
- One small vertical square: 0.1 mV.
Do not assume every ECG uses these settings. Detect or read actual calibration information.

For image coordinates:

- X increases towards the right.
- Y increases downwards.
- Positive voltage is calculated using baseline_y minus trace_y.
Convert image pixels into physical time and voltage units.

Use 500 Hz as an initial waveform sampling target when appropriate.

A 10-second, 12-lead ECG sampled at 500 Hz has a shape of (12, 5000).

Do not claim that interpolation restores information missing from the original image.

## 6. Digital Signal Processing
Implement and explain:

- Sampling and quantization.
- Nyquist theorem.
- Aliasing.
- Resampling.
- Convolution.
- Fourier transform.
- Fast Fourier transform.
- Frequency-domain analysis.
- FIR filters.
- IIR filters.
- Butterworth filters.
- Bandpass filters.
- Notch filters.
- Baseline wander removal.
- Power-line interference removal.
- Wavelet transforms.
- Signal quality assessment.
- R-peak detection.
- QRS detection.
Evaluate whether filtering distorts ECG morphology, amplitudes, intervals or ST segments.

Keep original signals available for comparison.

## 7. Machine learning experiments
Build models incrementally.

Experiment 1:

- ECG image classification using a 2D CNN.
- Use ResNet-18 as an initial baseline.
Experiment 2:

- Extract ECG waveforms from images.
- Classify waveforms using a 1D CNN.
Experiment 3:

- Apply DSP to extracted ECG waveforms.
- Classify processed signals using a 1D CNN.
Experiment 4:

- Combine image and waveform features.
Experiment 5:

- Explore attention mechanisms and transformers.
Use comparable datasets, patient splits and evaluation metrics across experiments.

Do not assume more complex models are more accurate.

## 8. Datasets
Investigate the following datasets:

- PTB-XL.
- ECG-Image-Database.
- MIT-BIH Arrhythmia Database.
- PhysioNet ECG datasets.
Verify dataset licensing, label definitions, sampling rates and intended use.

Use PTB-XL diagnostic superclasses as an initial classification target:

- NORM: Normal ECG.
- MI: Myocardial infarction.
- STTC: ST/T changes.
- CD: Conduction disturbance.
- HYP: Hypertrophy.
Treat classification as a multi-label problem.

Prevent patient-level data leakage.

Keep training, validation and testing datasets separate.

Use PTB-XL recommended patient folds where applicable.

## 9. Model evaluation
Do not rely on overall accuracy alone.

Calculate:

- Sensitivity.
- Specificity.
- Precision.
- Recall.
- F1 score.
- AUROC.
- AUPRC.
- Per-class confusion matrices.
- Calibration metrics.
- Confidence intervals.
Choose classification thresholds using validation data, not test data.

Perform error analysis, subgroup evaluation and external validation where possible.

For waveform reconstruction, evaluate:

- Mean absolute error.
- Root mean square error.
- Signal correlation.
- R-peak timing error.
- ECG interval preservation.
- Amplitude preservation.
Compare downstream classification performance before and after preprocessing.

## 10. Technology stack
Prefer:

- Python.
- NumPy.
- SciPy.
- OpenCV.
- Matplotlib.
- Pandas.
- WFDB.
- Scikit-learn.
- PyTorch.
- Jupyter Notebook.
- Pytest.
- FastAPI for future APIs.
- PostgreSQL when persistent structured storage is required.
- Docker when deployment becomes necessary.
Avoid introducing unnecessary infrastructure in early experiments.

## 11. Software engineering principles

- Modular architecture.
- Separation of concerns.
- Clear interfaces.
- Type hints.
- Docstrings.
- Configuration-driven experiments.
- Reproducible random seeds.
- Unit testing.
- Structured logging.
- Model versioning.
- Dataset versioning.
- Error handling.
- Data privacy.
- Secure handling of credentials.
Do not commit patient data, credentials, API keys, large datasets or trained model weights to GitHub.

## 12. Copilot behaviour
When asked to implement a component:

1. Explain the problem.
2. Explain the underlying theory.
3. Explain relevant mathematics.
4. Describe inputs and outputs.
5. Explain the algorithm.
6. Provide pseudocode.
7. Implement Python code.
8. Explain the code.
9. Provide unit tests.
10. Discuss complexity and limitations.
11. Suggest evaluation methods.
12. Provide a learning exercise.
Work incrementally.

Do not implement the entire application in a single step.

Do not silently change architectural decisions.

Explain trade-offs before introducing new frameworks.

Do not invent dataset features, model results or clinical claims.

## 13. Current development milestone
We are currently learning ECG image preprocessing.

Completed concepts:

- ECG paper calibration.
- Pixel-to-time conversion.
- Pixel-to-voltage conversion.
- Image coordinate systems.
- Grayscale images.
- Binary thresholding.
Current tasks:

- Implement grayscale thresholding.
- Implement HSV-based colour separation.
- Compare grid-removal techniques.
- Visualize intermediate image-processing results.
- Understand how preprocessing can damage ECG waveform information.
Do not proceed to model training until the initial image-processing experiments are understood and tested.

## 14. Clinical safety
This system is for research and education.

Return uncertainty and quality indicators with model predictions.

Flag poor-quality or unsupported inputs.

Clinical deployment requires appropriate clinical validation, professional review, privacy controls and regulatory assessment.

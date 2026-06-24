# 🧬 Metamaterial Biosensor AI

AI-powered interpreter for THz metamaterial biosensor spectra.  
Detects **glucose, urea, and hemoglobin** from transmission spectra — no lab required.

## Results
| Metric | Value |
|---|---|
| Classification Accuracy | 100% |
| Concentration MAE | 2.17 mg/dL |

## How it works
1. Synthetic THz spectra generated via Lorentzian resonance physics
2. 1D CNN trained on 10,000 labeled spectra
3. Gradio web app for real-time interpretation

## Real-world impact
- Glucose: diabetic monitoring
- Urea: kidney disease screening  
- Hemoglobin: anemia detection

Targets point-of-care diagnostics in low-resource settings.

## Run it
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_COLAB_LINK)

## Tech Stack
Python · PyTorch · NumPy · Gradio

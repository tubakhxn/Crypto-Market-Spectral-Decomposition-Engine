# Crypto Market Spectral Decomposition Engine

**Creator/Dev:** tubakhxn
<img width="2971" height="1525" alt="image" src="https://github.com/user-attachments/assets/e7f0569f-2f29-4309-896e-b63271cdbee5" />

---

## Project Overview

This project is an advanced Streamlit application for analyzing crypto market price dynamics using rolling spectral decomposition and signal processing. It visualizes dominant market cycles with cinematic 3D Plotly animations and provides interactive quant metrics for professional analysis.

### Key Features
- Upload CSV (OHLCV) or fetch live crypto data (BTC, ETH, SOL, etc.)
- Computes log returns, rolling normalized returns, rolling FFT, power spectral density
- Tracks dominant frequency and amplitude evolution over time
- Cinematic 3D spectral surface visualization (Plotly)
- Animated time slider, dominant frequency panel, FFT spectrum highlights
- Dark quant theme, neon spectral colors, wide layout
- Modular, single-file, fully executable

---

## Files
- `crypto_spectral_engine.py`: Main Streamlit app. All logic and UI in one file.
- `yfinance_adjclose_fix.py`: Utility for robust yfinance data loading (handles 'Adj Close' KeyError).

---

## How to Run
1. Clone or fork this repository.
2. Install dependencies:
   ```
   pip install streamlit numpy pandas plotly ccxt yfinance scipy
   ```
3. Run the app:
   ```
   streamlit run crypto_spectral_engine.py
   ```
4. Open the local URL (usually http://localhost:8501) in your browser.

---

## How to Fork
- Click the "Fork" button on GitHub to create your own copy.
- Clone your fork:
  ```
  git clone https://github.com/<your-username>/<your-forked-repo>.git
  ```
- Install dependencies and run as above.

---

## Contact
For questions or collaboration, contact tubakhxn.


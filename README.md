# Financial time series modelling

Do stock pairs that move together in one period keep that relationship in the next?

In this study of **21 Indian equities**, three of 45 same-sector pairs passed a 5% cointegration test in the initial period. Only one passed after adjustment for multiple testing. **None of the three passed again in the later period.**

![Scatter plot of initial and later Engle–Granger p-values for 45 stock pairs. No point falls below both 0.05 thresholds.](docs/pair-stability.png)

Each dot represents one pair. HDFCBANK and KOTAKBANK, the blue dot at the upper left, had the smallest initial p-value. The notebook follows this pair through hedge estimation and a backtest with transaction costs.

> [!IMPORTANT]
> The two date slices in the pairs analysis both include 10 August 2023. Interpret this as an exploratory comparison. The reported numbers come from the saved data snapshot, and a fresh download can change them.

## Explore the notebook

Open [Financial_Time_Series_Modelling.ipynb](Financial_Time_Series_Modelling.ipynb) to read the saved outputs. For the chart above, go to **B4**.

| Part | Question | Methods |
| --- | --- | --- |
| A | Can we recover a known time series process? | ARMA simulation, estimation and spectral analysis |
| B | How stable are stock pairs? | Engle–Granger tests, rolling hedge ratios and a backtest with transaction costs |
| C | How well can we forecast volatility? | India VIX, ARCH and GARCH models |
| D | What changes across forecast horizons and market regimes? | ARIMA, rolling correlations and spectrograms |

## Run locally

From the repository root, create a Python environment. The 70 code cells were tested with Python 3.12.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas scipy matplotlib cycler statsmodels arch
python -m jupyterlab
```

On Windows PowerShell, use `.\.venv\Scripts\Activate.ps1` for the activation step. In JupyterLab, open the notebook and run the cells in order. Later sections use functions and variables from earlier cells.

### Data and reproducibility

- **Historical run.** The cached prices cover 1 January 2016 through 9 November 2026. If you have the project CSV, place it at `data/nse_close.csv` before running Part B. Look for `prices loaded from: cache`.
- **Fresh run.** The original notebook refers to a bundled cache. This repository leaves that cache local. Without it, the loader tries Yahoo Finance if `yfinance` is installed, then the [NSE end-of-day archive](https://github.com/BennyThadikaran/eod2_data). It saves a successful download locally. The sources use different price adjustments.
- **Simulations.** The notebook sets the random seed to 442. Without `data/r2_data.csv`, Part A generates a five-asset market from summary statistics. Those observations are simulated.

<details>
<summary>Project files and tested environment</summary>

- `Financial_Time_Series_Modelling.ipynb` contains the analysis, figures and saved outputs.
- `docs/pair-stability.png` reproduces the plot from B4.
- `data/` holds local inputs and the price cache. The loader creates the directory when it saves a download.

The local check used NumPy 2.6.0, pandas 3.1.2, SciPy 1.18.1, Matplotlib 3.11.2, cycler 0.12.1, statsmodels 0.15.0 and arch 9.0.0.

</details>

## Status

Completed group project for MTH442 (Time Series), Group 19, IIT Kanpur.

# Crypto QML Trading Experiments

This repo contains two Jupyter notebooks that build a hybrid quantum-classical policy network (Qiskit + PyTorch) for BTC/USDT and ETH/USDT. Each notebook fetches 5m OHLCV data via ccxt (or loads a local CSV), engineers features, trains a 3-class classifier, and evaluates a margin-filtered long-only trading strategy with TP/SL and max-hold. The best trading parameters are selected on the validation split (Sharpe) and then tested on the test split. Models and scalers are saved to `.pt` checkpoints.

## Notebooks
- `crypto_qml_BTC.ipynb` - BTC/USDT pipeline; default save path is `./crypto_hybrid_qnn_BTC.pt` (edit `SAVE_PATH` to store under `models/` if preferred)
- `crypto_qml_ETH.ipynb` - ETH/USDT pipeline; saves `models/crypto_hybrid_qnn_ETH.pt`
- `models/` - example checkpoints if you choose to keep trained weights in the repo

## Data
- Default source: Binance via `ccxt` (see `fetch_ohlcv_ccxt`).
- Optional: load CSV (commented line in each notebook).
- CSV format: columns `time, open, high, low, close, volume` with `time` parsed as datetime.

## Requirements
Install dependencies (Python 3.9+ recommended):

```bash
python -m pip install qiskit qiskit-aer qiskit-machine-learning qiskit-algorithms torch numpy pandas scikit-learn ccxt matplotlib tqdm joblib
```

## Run
Open a notebook and run cells top-to-bottom:

```bash
jupyter lab
```

## Notes
- Labels are based on forward compounded returns over `H_LABEL=36` bars (3 hours at 5m) using 25/75% quantiles.
- Trading is margin-filtered and long-only (`short` signals are ignored in the backtest).
- Fees, slippage, and spread are modeled in basis points.

This project is for research and educational purposes only. Not financial advice.

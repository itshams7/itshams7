# Nile Basin Streamflow Forecasting

**Areas:** Environmental data science · Time-series forecasting · Machine learning

## Project overview

An independent modelling study of monthly streamflow forecasting across five gauging stations in the Nile Basin: Khartoum, Sennar, Roseires, Dongola and Malakal.

The project investigates whether wavelet decomposition can improve neural-network forecasting performance when working with historical hydrological records, including records with missing observations.

## Approach

- Prepared monthly discharge time series from Global Runoff Data Centre (GRDC) records.
- Developed forecasting experiments using the preceding 12 months to predict the next month.
- Compared conventional and wavelet-assisted modelling approaches.
- Evaluated forecasts using the Nash-Sutcliffe Efficiency (NSE), alongside other performance measures in the wider repository.

## Selected result

The wavelet-assisted MLP produced higher NSE values than the corresponding raw-series MLP across all five stations in the reported comparison:

| Station | Raw-series MLP | Wavelet-assisted MLP |
| --- | ---: | ---: |
| Khartoum | 0.793 | 0.949 |
| Sennar | 0.784 | 0.927 |
| Roseires | 0.883 | 0.963 |
| Dongola | 0.862 | 0.982 |
| Malakal | 0.943 | 0.966 |

These values describe the reported model evaluation and do not establish performance under every hydrological condition or future period.

## Code and materials

- [Source repository](https://github.com/itshams7/wavelet-streamflow-nile)
- [Analysis notebooks](https://github.com/itshams7/wavelet-streamflow-nile/tree/main/notebooks)
- [Figures](https://github.com/itshams7/wavelet-streamflow-nile/tree/main/figures)

## Relevance

The work explores how data-driven forecasting can support water-resource planning in regions where long-term monitoring records may be incomplete.

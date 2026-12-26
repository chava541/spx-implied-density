# SPX Implied Probability Density

What range of outcomes do option prices imply for the S&P 500? This notebook extracts a risk-neutral probability density from SPX call options using the **Breeden-Litzenberger** method.

```math
f(K) = e^{rT} \, \frac{\partial^2 C}{\partial K^2}
```

![Implied density for 22 December 2025](figures/implied_density.png)

## Method

1. Download the SPX call chain and remove illiquid contracts.
2. Calculate implied volatilities with Brent's method.
3. Fit a smoothing spline to the implied volatilities.
4. Convert back to call prices and differentiate twice.
5. Smooth the density and rescale it to a total probability of 1.

## Limitations

- The method uses last traded prices, which can be old. In the saved run, one option has an implied volatility of 111% for this reason, and it affects the left side of the density.
- The density covers only the strikes that pass the liquidity filters.
- It is a risk-neutral density, not a forecast.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

The data comes live from Yahoo Finance. Change `selected_expiry` to a future date first, because the saved date has passed.

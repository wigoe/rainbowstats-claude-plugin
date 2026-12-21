# RainbowStats for Claude

Ask Claude to chart a public economic series, compare regression models or investigate an unusual observation. RainbowStats runs the calculations on its remote server and returns results that Claude can explain. Interactive views depend on the client.

## Getting started

Enable the plugin and allow Claude to connect to RainbowStats. The included configuration points to the public HTTPS endpoint at https://rainbowstats.com/mcp. No RainbowStats sign-in or local Java installation is needed.

To try the connector alone, open [Claude connectors](https://claude.ai/customize/connectors), select **Add → Custom → Web**, name it RainbowStats and use the endpoint above. Choose **No sign in** if prompted.

## Questions to try

- Chart the monthly US unemployment rate from FRED using RainbowStats. Identify the April 2020 observation and show the script.
- Regress UNRATE on PAYEMS. Explain what the residuals tell us about the reliability of the conventional standard errors.
- In the Swiss fertility study, fit all five predictors. Show the case influence widget and check whether any single province reverses the Agriculture coefficient.

## Reproduce the Swiss example

Ask Claude to execute all three lines in a single RainbowStats call.

```text
C=CROSS_SECTION("https://vincentarelbundock.github.io/Rdatasets/csv/datasets/swiss.csv")
M=EXTRACT(C,"ols_model:Fertility:Agriculture,Examination,Education,Catholic,Infant.Mortality")
EXTRACT(M,"influence_widget")
```

Choose Agriculture and select Porrentruy. Compare the coefficient before and after omitting that province. For numerical ranges across all valid deletions, replace the last line with `EXTRACT(M,"loo_stability")`. See the [study definitions](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/swiss.html).

## What the plugin includes

Five skills cover script syntax, source discovery, time series, cross-sectional studies and exporting articles. The connector sends scripts and specified public data URLs to RainbowStats for processing. Use public data and avoid secrets, private records and signed links. Check dates, units and sample coverage before interpreting results.

[RainbowStats](https://rainbowstats.com/) · [Privacy](https://rainbowstats.com/privacy.html) · [Contact](https://rainbowstats.com/contact.html)

## License

The [MIT license](LICENSE) covers the plugin files in this repository. The hosted RainbowStats service, server implementation and third-party datasets remain outside its scope. No trademark rights are granted.

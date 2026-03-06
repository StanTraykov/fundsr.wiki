## Retrieval from fund files
iShares, Xtrackers, and Invesco may include index values which can be retrieved via the `retrieve_benchmark = TRUE` parameter to the fund importer, e.g.:

```r
add_data_loader(function() {
    spdr("SPYY", benchmark = "ACWI")
    ishs("IUSQ", benchmark = "ACWI", retrieve_benchmark = TRUE) # retrieve ACWI (R) from fund file
    inve("FWRA", benchmark = "FTAW", retrieve_benchmark = TRUE) # retrieve FTSE All-World (R) from fund file
})
```

## MSCI
Download [MSCI end-of-day data](https://www-cdn.msci.com/web/msci/index-tools/end-of-day-index-data-search) for your personal use. Use net and/or gross variants and a currency that matches your fund's (usually USD, EUR, sometimes GBP or JPY for UCITS ETFs).

## S&P Dow Jones
Use export button on charts to download 10yr history.
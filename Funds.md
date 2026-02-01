## Fund URLs
These pages contain links to pages where you can download ETF NAV histories manually, as well as NAV history URLs for iShares/SPDR ETFs that can be downloaded by fundsr on request.

* [[Global (DM & EM)]]
* [[DM]]
* [[EM]]
* [[DM ex USA]]
* [[USA]]

## General

### iShares & SPDR
Find the download URL for the fund NAV history on the fund provider home page and add it to fundsr via `add_fund_urls()`. Make sure you are downloading the English version for iShares, as month abbreviations in the Excel file differ across languages.

### Amundi, Invesco, Vanguard

Download Excel files from fund provider pages.

Amundi's fund pages feature two NAV download buttons: one at the top near 'latest NAV' and one toward the end in the 'NAV HISTORY' section (small XLS icon). Use the second, if you like a consistent filename containing the fund launch date (the other contains the date of the last NAV). For Vanguard, the download button is called "Download XXXX prices" (with the number of available daily NAVs). 

### Xtrackers, HSBC, UBS
Make sure to select the appropriate date range before downloading. UBS has multiple versions of the fund sites, some of which do not support the required daily precision when downloading longer timeframes. To land on the right page, try reaching the fund through here: https://www.ubs.com/nl/en/assetmanagement/funds/etf.html.
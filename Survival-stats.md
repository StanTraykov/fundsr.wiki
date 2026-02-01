## HMD
[HMD Download](https://www.mortality.org/Data/ZippedDataFiles); you need:
|HMD statistic component|Zip file|
| --- | --- |
|-> **Period** data||
|Life Tables - Male| [lt_male.zip (21,6 MB)](https://www.mortality.org/File/GetDocument/hmd.v6/zip/by_statistic/lt_male.zip)|
|Life Tables - Female| [lt_female.zip (21,5 MB)](https://www.mortality.org/File/GetDocument/hmd.v6/zip/by_statistic/lt_female.zip)|

Specifically, the script uses the 1x1 tables from the zip file (`fltper_1x1.txt` and `mltper_1x1.txt`). Place these in `data/life` to use [`examples/life_table.R`](https://github.com/StanTraykov/fundsr/blob/main/inst/scripts/examples/life_table.R) as is.

<b>Use standard 3-letter country code for most countries:</b> AUS
AUT
BEL
BGR
BLR
CAN
CHE
CHL
CZE
DNK
ESP
EST
FIN
GRC
HKG
HRV
HUN
IRL
ISL
ISR
ITA
JPN
KOR
LTU
LUX
LVA
NLD
NOR
POL
PRT
RUS
SVK
SVN
SWE
TWN
UKR
USA
<br>
<b>Exceptions:</b>
<br>
DEUTE -- Germany east
<br>
DEUTNP -- Germany national pop (total)
<br>
DEUTW -- Germany  west
<br>
FRACNP -- France civilian
<br>
FRATNP -- France national pop (total)
<br>
GBRCENW -- England & Wales civilian
<br>
GBRTENW -- England & Wales total
<br>
GBR_NIR -- N. Ireland
<br>
GBR_NP -- UK national pop (total)
<br>
GBR_SCO -- Scotland
<br>
NZL_MA -- NZ Maori
<br>
NZL_NM -- NZ non-Maori
<br>
NZL_NP -- NZ national pop (total)

## EUROPOP23
From [this list](https://ec.europa.eu/eurostat/databrowser/explore/all/popul?sort=category&lang=en&subtheme=proj.proj_23n&display=list), download:

> Assumptions for mortality rates by age, sex and type of projection ([proj_23naasmr](https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/proj_23naasmr?format=TSV&compressed=true))

Place the compressed file (`estat_proj_23naasmr.tsv.gz`) in the `data/life` folder (assumed by [`examples/es_aasmr.R`](https://github.com/StanTraykov/fundsr/blob/main/inst/scripts/examples/es_aasmr.R)).

## Dir contents

```
[data/life] $ ls
estat_proj_23naasmr.tsv.gz  fltper_1x1.txt  mltper_1x1.txt
```

Gzipping the txt files from HMD is also supported:
```
[data/life] $ ls
estat_proj_23naasmr.tsv.gz  fltper_1x1.txt.gz  mltper_1x1.txt.gz
```
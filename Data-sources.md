# Gridded observational products


Some key publicly available gridded datasets are listed below. For WWA internal data availability check [[here|WWA internal data availability]].

Many of these datasets (indicated with * in the tables below) are available on [KNMI's Climate Explorer](https://climexp.knmi.nl/start.cgi?id=someone@somewhere), where they can be analysed interactively and downloaded (although sometimes at lower resolution)

For some of these datasets, near-real-time updates are available: scroll down to select the 'extended version', which contains the latest available data. 
* For ERA5, the extended version includes an 8-day forecast for temperatures and a 5-day forecast for precipitation

&nbsp;  

## Reanalysis (multiple variables)
| Dataset | Temporal res | Spatial res | Temporal  Domain|  Spatial Domain | Updated | Notes |
|---|---|---|---|---|---|---|
|[E-Obs](https://surfobs.climate.copernicus.eu/dataaccess/access_eobs.php)*|daily|0.1|1950-now|Europe (25N-71.5N, 25W-45E)|monthly||
|[ERA5](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-single-levels?tab=form)*|daily|0.25|1940-now|global|daily, ~5 day latency||
|[MSWX](https://www.gloh2o.org/mswx/) | daily/3hrly | 0.01 | 1979-now | global | NRT (3-hourly) | Download via rclone; compatible with MSWEP |


&nbsp;  

## Precipitation

| Dataset | Temporal res | Spatial res | Temporal  Domain|  Spatial Domain | Updated | Notes |
|---|---|---|---|---|---|---|
| [CHIRPS](https://data.chc.ucsb.edu/products/CHIRPS-2.0/global_daily/netcdf/p05/)* | daily | 0.05 | 1981-now | 60S-60N | 15th of month | Also available monthly |
| [CenTrends](https://data.chc.ucsb.edu/products/CentennialTrends/) | monthly | ? 0.1 | 1900-2014 | 60S-60N | - | Compatible with CHIRPS |
| [GPCC](https://psl.noaa.gov/data/gridded/data.gpcc.html)* | monthly | 0.25 | 1891-now | Africa | ?monthly | | 
| [MSWEP](https://www.gloh2o.org/mswep/) | daily/3hrly | 0.01 | 1979-now | global | Near real-time | Download via rclone; compatible with MSWX |
| [TAMSAT](http://www.tamsat.org.uk/) | daily | 0.01 | 1980-now | Africa, land only | Every 5 days | May be an issue with downloading in stages |


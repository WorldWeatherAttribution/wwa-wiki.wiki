## Uploading data used in an attribution study

All time series used in a WWA attribution study should be uploaded to the study page on [KNMI's Climate Explorer](https://climexp.knmi.nl/selectfield_att.cgi?). 

For the data to be uploaded successfully the data should be provided as a text file with the extension `.dat` and the following format:

```
# contact :: CHIRPS 0.5deg OND precip - East Africa drought 2023, author@university.ac.uk 
# pr_ond [mm/ond] OND accumulated precipitation at EA-drought_pr-ond_chirps05
# year pr_ond
1981 117.16381
1982 278.31644
1983 95.95841
...
```

* Three header rows, each beginning `#`. 
  * Contact details: dataset description, study name, email address
  * Data description: variable name, units in square brackets [], variable description, filename
  * Column headers: year, variable name

* The data should be in two columns - year and value - separated by a single space

* For precipitation, units should be given as a rate: for example, [mm/day] or [mm/season].
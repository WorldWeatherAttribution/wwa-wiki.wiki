## Notes on attributing changes in the heat index

The Heat Index (HI) is a measure of humid heat that combines temperature and humidity into a measure reflecting the human body's comfort. Based on the envisaged risk of heat-related disorders in people, HI values are categorised into low risk (< 27  °C, < 80 °F), caution (27–32 °C, 80–90 °F), extreme caution (32–41 °C, 90–105 °F), danger (41–54 °C, 105–130 °F) and extreme danger ( > 54 °C, > 130 °F) (([Blazejczyk et al., 2012](https://link.springer.com/article/10.1007/s00484-011-0453-2); [Debnath et al., 2023](https://journals.plos.org/climate/article?id=10.1371/journal.pclm.0000156#sec002)). These HI categories were originally defined for a North American context, and may not be directly transferable to typical weather conditions prevailing in regions with different climates; however, they are still a useful indicator of likely risk thresholds.

The Heat Index (HI) equation was introduced by Rothfusz ([1990](https://www.weather.gov/media/ffc/ta_htindx.PDF)) by fitting a multiple regression model to pairs of temperature (in Fahrenheit) and relative humidity (in %) values which were initially calculated by [Steadman (1979)](https://www.jstor.org/stable/26179216?seq=12). Steadman's calculations were based on functional relationships that account for the impact of these variables on human thermal comfort. The HI equation is expressed as

$$
HI=-42.379+2.04901523T+10.14333127R-0.22475541TR -0.00683783 {T} ^ {2} -0.05481717 {R} ^ {2} +0.00122874 {T} ^ {2} R 
 +0.00085282T {R} ^ {2} -0.00000199 {T} ^ {2} {R} ^ {2}
\tag{1}
$$

where $T$ is the daily maximum temperature **in °F** and $R$ is the daily mean relative humidity, expressed as a percentage from 0 to 100.

The NOAA Weather Prediction Center uses a [modified version](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml) of  (1) in their outlook, by making adjustments for extreme temperature and relative humidity conditions that are outside of the range of data considered by Steadman ([1979](https://www.jstor.org/stable/26179216?seq=12)) as follows:

$$
HI = \left\lbrace \begin{matrix}
HI - A_1 & \text{if }R < 13 &\text{ and }& 80 < T < 112
\\
HI + A_2 & \text{if }R > 85 &\text{ and }& 80 < T < 87
\\
HI & \text{otherwise}
\end{matrix}\right.
$$


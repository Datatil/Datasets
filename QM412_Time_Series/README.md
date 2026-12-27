# QM412 Time Series: data of the course

| File | Content | Frequency | Read in R with | Source |
|---|---|---|---|---|
| `kings.dat` | Age at death of 42 kings of England | one value per king | `scan(..., skip = 3)` | Time Series Data Library (R. J. Hyndman) |
| `births.dat` | Births in New York City, thousands, Jan 1946 to Dec 1959 | 12 | `scan()` | Time Series Data Library, file `nybirths.dat` |
| `souvenir.dat` | Sales of a souvenir shop in Australia, Jan 1987 to Dec 1993 | 12 | `scan()` | Time Series Data Library, file `fancy.dat` |
| `ukgas.csv` | UK gas consumption, 1960 Q1 to 1986 Q4, column `value` | 4 | `read.csv()` | R dataset `UKgas`, copy by V. Arel-Bundock (Rdatasets) |
| `perrin_champagne.csv` | Champagne sales of Perrin Frères, Jan 1964 to Sep 1972, column `Sales` | 12 | `read.csv()` | Time Series Data Library, citing Makridakis and Wheelwright (1989), copy by J. Brownlee |
| `perrin_champagne.xlsx` | The same champagne data, in Excel | 12 | `read_excel()`, package `readxl` | as above |
| `passengers.csv` | International airline passengers, thousands, Jan 1949 to Dec 1960, column `passengers` | 12 | `read.csv()` | R dataset `AirPassengers` (Box and Jenkins, 1976) |
| `kernoa.csv` | Homework: monthly sales of Kernoa Gifts, thousands of euros, Jan 2023 to Dec 2025, column `sales` | 12 | `read.csv()` | Invented company, simulated data, inspired by Online Retail II (UCI) |
| `nile.csv` | Chapter 3: flow of the Nile at Aswan, 100 million cubic metres per year, 1871 to 1970, columns `year` and `flow` | one value per year | `read.csv()` | R dataset `Nile`, from Durbin and Koopman (2001) and Cobb (1978) |
| `a10.csv` | Chapter 4: what the Australian government pays each month for diabetes medicines (class A10), millions of Australian dollars, Jul 1991 to Jun 2008, columns `date` and `value` | 12 | `read.csv()` | Medicare Australia, series `a10`, R package `fpp2` (R. J. Hyndman) |
| `nottem.csv` | Average temperature in Nottingham, degrees Fahrenheit, Jan 1920 to Dec 1939, column `temperature` | 12 | `read.csv()` | R dataset `nottem`, from Anderson (1976) |
| `co2_maunaloa.csv` | CO2 in the air at Mauna Loa, ppm, Jan 1959 to Dec 1997, column `co2_ppm` | 12 | `read.csv()` | R dataset `co2` (Scripps Institution of Oceanography) |
| `skirts.dat` | Annual diameter of skirts at the hem, 1866 to 1911 | one value per year | `scan(..., skip = 5)` | Time Series Data Library; Hipel and McLeod (1994) |
| `global_temperature.csv` | Global temperature anomaly, degrees Celsius, 1880 to 2025, column `anomaly_c` | one value per year | `read.csv()` | NASA GISTEMP, through GitHub `datasets/global-temp` (CC BY 4.0), rounded to 2 decimals |
| `gold_monthly.csv` | Price of gold, US dollars per troy ounce, Jan 2015 to Nov 2026, column `price_usd` | 12 | `read.csv()` | World Bank Commodity Markets (CC BY 4.0), through GitHub `datasets/gold-prices` |
| `dollar_euro.csv` | Price of one US dollar in euros, Jan 2010 to Dec 2023, column `euro_per_usd` | 12 | `read.csv()` | US Federal Reserve, H.10, through GitHub `datasets/exchange-rates` |
| `restaurant_sales_dollar.csv` | Australia, Jan 2004 to Dec 2016: spending in restaurants and cafes, billions of AUD (`sales`), and price of one US dollar in AUD (`usd_rate`) | 12 | `read.csv()` | Australian Bureau of Statistics 8501.0 (series `auscafe`, R package `fpp2`); US Federal Reserve, H.10 |
| `lumen_coffee.csv` | Bags sold per week by Lumen Coffee, Jan 2024 to Dec 2025, column `bags` | one value per week | `read.csv()` | Invented company, simulated data |
| `velobreizh_rentals.csv` | Monthly bike rentals of Velo Breizh, Jan 2023 to Dec 2025, column `rentals` | 12 | `read.csv()` | Invented company, simulated data |
| `valmont_sales.csv` | Monthly sales of Maison Valmont, thousands of bottles, Jan 2014 to Dec 2025, column `sales` | 12 | `read.csv()` | Invented company, simulated data |
| `armor_market_sales.csv` | Weekly sales of Armor Market, thousands of euros, Jan 2024 to Dec 2025, column `sales_k` | one value per week | `read.csv()` | Invented company, simulated data |
| `breizh_outdoor_sales.csv` | Monthly sales of Breizh Outdoor, thousands of euros, Jan 2016 to Dec 2025, column `sales_k` | 12 | `read.csv()` | Invented company, simulated data |

Original addresses of the text files, read with `scan()` in Chapter 1:

- kings: <https://robjhyndman.com/tsdldata/misc/kings.dat>
- births: <https://robjhyndman.com/tsdldata/data/nybirths.dat>
- souvenir: <https://robjhyndman.com/tsdldata/data/fancy.dat>

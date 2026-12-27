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

Original addresses of the text files, read with `scan()` in Chapter 1:

- kings: <https://robjhyndman.com/tsdldata/misc/kings.dat>
- births: <https://robjhyndman.com/tsdldata/data/nybirths.dat>
- souvenir: <https://robjhyndman.com/tsdldata/data/fancy.dat>

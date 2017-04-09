# Data Description:
* City file has following columns: dt, AverageTemp, AverageTempUncertainty, City, Country, Latitude, Longitude

# Actions:
* Drop following fields: AverageTempUncertainty, City, Country
* Drop: All countries outside of US and OCONUS (Matt)
* Drop: Date range outside of specific range (Amelia to determine)
* Add Season: based on date (Amelia)

# Questions:
* Amelia - what coordinate system is used for the data locations?
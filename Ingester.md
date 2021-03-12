# Ingester

The Ingester program starts with the module main_ingester.py. The main program is invoked with a call the Ingester::run(). This routine loops over a range of years to download and import files. The Ingester will use the configuration parameter **start year** as the beginning year in the range. The end of the range is always the current year, taken from the system clock.

To prevent downloading data files for years that have already been downloaded the Ingester stores the downloaded zip files which are named with the year. Using the previously downloaded files the store\zip folder is searched. If a file does not already exists for say the year 2012 then it is downloaded. If however a zip file for 2012 does exist then the Ingester will check the file modification timestamp to see if it was downloaded after 2012. If it was downloaded after 2012 then we know the file contained a complete years worth of data. If the system clocks year is still 2012 then we will continue to download 2012.

Files are downloaded and unzipped used the class Ingester.Crawler. The routine Crawler.download_COT_file() is called from the main routine. This in turn makes calls to Crawler.extract_zip() which in turn calls Crawler.import_file(). 

Crawler.extract_zip() extracts the contents to a temporary folder store\zip\tmp

Crawler.import_file() reads the CSV file and imports into a local array of rows that are dictionaries. We use dictionaries for the rows because the column header is used to name each value. The array of data is returned back to the main Ingester.run()

Next the data is imported into an SQLite database. For this we use the class Ingester.Importer and call Importer.import_data(). The Importer will create a new database (*.db) file in the store folder if it does not already exist.





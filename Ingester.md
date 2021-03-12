# Ingester

The Ingester program starts with the module main_ingester.py. The main program is invoked with a call the Ingester::run(). This routine loops over a range of years to download and import files. On first run the Ingester will use the configuration parameter **start year** as the beginning year in the range. The end of the range is always the current year, taken from the system clock.
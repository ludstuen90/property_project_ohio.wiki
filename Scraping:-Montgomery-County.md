# Loading Initial Data
Different from other counties, a significant amount of the Montgomery County information can be downloaded from CSV files. The process of downloading data initially has to do with acquiring the CSV files (some edited from their original form), and storing them inside of the  `propertyrecords/parcel_data/montgomery` folder. As with other folders, the files must be stored in a specific format for the program to run correctly. 

Within the montgomery folder, the file structure should be as follows: 
* `delinquent/delinquent.csv`
* `sales/{year_of_sales}/SALES_{year_of_sales}_AGR.csv`
* `sales/{year_of_sales}/SALES_{year_of_sales}_COM.csv`
* `sales/{year_of_sales}/SALES_{year_of_sales}_EXP.csv`
* `sales/{year_of_sales}/SALES_{year_of_sales}_IND.csv`
* `sales/{year_of_sales}/SALES_{year_of_sales}_RES.csv`
* `taxroll/taxroll.csv`

_The files are stored in a non-github location. Ask Lukas for the files_

# Running the scrapers
The majority of the Montgomery county scrapers are Django management commands. Like other counties, the commands
must be run in a specific order for the scraper to work correctly. 

Run the commands in the following order, from the same folder as the `manage.py` location

`python manage.py montgomery-taxroll` <br>
`python manage.py montgomery-delinquent` <br>
`python manage.py montgomery-xfers` <br>





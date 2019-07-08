# Loading Initial Data

Go to the Franklin County Auditor's website, and navigate through the following path: 
http://property.franklincountyauditor.com/ 
Online Tools > Data Library > Parcel_CSV > *Select the most recent year*
<img width="1280" alt="Captura de Pantalla 2019-04-13 a la(s) 16 34 47" src="https://user-images.githubusercontent.com/6817579/56084559-0ef37c00-5e0b-11e9-86ee-57219570df82.png">

At this point, you will be presented with a series of folders: 

<img width="607" alt="Captura de Pantalla 2019-04-13 a la(s) 16 37 07" src="https://user-images.githubusercontent.com/6817579/56084563-174bb700-5e0b-11e9-9b61-1f9207fa2b55.png">

Download the `Parcel.csv` file inside each folder. Make sure the csv files don't overwrite one another. 

You can load the files one by one. For each file, do the following process: 
*  Save the `Parcel.csv` file inside the `propertyrecords/parcel_data` folder with the name `franklin.csv`. **The name is Case Sensitive**
*  To load the file into the system, navigate in the command prompt to where the `manage.py` file is located, and run the command `python manage.py franklin-init`. The records will be loaded into the system.

Or if you would like to download the CSV files from the Franklin County Website and merge them, you can run the following code in R: 

```install.packages("rio")
library(rio)

install.packages("readr")
library(readr)

ParcelSet1 <- read_csv("ftp://apps.franklincountyauditor.com/Parcel_CSV/2019/01/Parcel.csv")
ParcelSet2 <- read_csv("ftp://apps.franklincountyauditor.com/Parcel_CSV/2019/02/Parcel.csv")
ParcelSet3 <- read_csv("ftp://apps.franklincountyauditor.com/Parcel_CSV/2019/03/Parcel.csv")
ParcelSet4 <- read_csv("ftp://apps.franklincountyauditor.com/Parcel_CSV/2019/04/Parcel.csv")

FranklinData <- do.call("rbind", list(ParcelSet1, ParcelSet2, ParcelSet3, ParcelSet4))
rio::export(FranklinData,"franklin.csv")
```

* The Franklin County auditor's office has a pretty logical way of naming files, so running this script would download all the 2019 files. You would have to change this for each year you want to download and the number of CSVs it contains. (Which might be different, so I didn't add it as a variable in here.) But be sure to save it in the `propertyrecords/parcel_data` folder with the name `franklin.csv`. **NOTE: The name is Case Sensitive**
*  To load the file into the system, navigate in the command prompt to where the `manage.py` file is located, and run the command `python manage.py franklin-init`. The records will be loaded into the system.


# Running the scraper
To run the scraper, navigate in the command line into one of the `scrapyohio` folders, and run the following command: `scrapy crawl franklin`

That's it! It's normal to see a `404` error when the scraper looks for a `robots.txt` file, and a few `500` server errors as the scraper starts up. Once the scraper begins processing records, you will be able to see the parcel number of the record that is scraped. 

To stop the scraper, press `ctrl + c` and wait for the scraper to stop... it can take up to 15 seconds to stop. 

# Run the Franklin County Real Estate Scraper (Recorder's Data)
In the same folder as indicated above, run the command `scrapy crawl franklin-real`. This also needs to be run from the scrapyohio folder. 
# Loading Initial Data
Loading the initial data for Cuyahoga County can happen by simply running a command. First, you'll `cd` to the `property_project_ohio/scrapyohio` folder. Then, run the following command: 
*  `scrapy crawl cuyahoga-init`

# Scraping Data
Once all of the initial data has been ran, we can run the command to scrape the data. As above, make sure you've changed into the `property_project_ohio/scrapyohio` folder. Then, run the following command: 
  * `scrapy crawl cuyahoga` <br>
_Please note: You might occasionally see error messages when pulling down information. In cases, <a href="https://myplace.cuyahogacounty.us/MDI5MjIwMTc=?city=OTk=&searchBy=UGFyY2Vs&dataRequested=R2VuZXJhbCBJbmZvcm1hdGlvbg==">such as this</a>, where a record doesn't include information, an error in downloading the information will (rightly so) display._

**Only after** the command above has ran, we're ready to scrape mortgage data. We need to wait until all properties from the command above have been scraped, otherwise we'll be wasting our time. From the same folder as above (`property_project_ohio/scrapyohio`), run the following command: 
  * `scrapy crawl cuyahoga-real`

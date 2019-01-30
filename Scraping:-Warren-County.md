# Loading Initial Data
Navigate to the [advanced search page of the Warren County website](http://www.co.warren.oh.us/property_search/search.aspx?searchType=Advanced). Here, enter in search criteria that will capture all records. (eg. `acres >= 0`). 

When results appear, download them as a CSV by clicking the button in the upper-right-hand corner. 

Save the results in the following path (The path must be exactly as is, and **is** case sensitive: 
`propertyrecords/parcel_data/warren.csv`

Once you've downloaded this data, navigate to the top level of our project (`property_records_ohio`, the same level as `manage.py`), and run the following command to load all of the parcel IDs into the system: 
`python manage.py warren-init`

# Scraping Commands

Once the initial data is loaded, we're ready to scrape. 
* `cd` to the following directory: `property_project_ohio/scrapyohio`
1. Run the commmand `scrapy crawl warren`
  * Since we try to be polite, and throttle our requests, this command will take a while to run... at least 3 days. 
2. **ONLY AFTER** the first command has finished, we can run this second command to scrape mortgage information. it depends on information downloaded in the first command, so otherwise we'd be wasting time.
  * `cd` up to the initial folder of the project (`property_projects_ohio`, where `manage.py` is) and run the command `python manage.py warren-mort`
  * This command will also likely take a while to run, and could encounter some unexpected exceptions.
  * In the event unexpected exceptions occur, you can set the script to run infinitely by using the following command: `python infinite.py warren-mort` In this case, we'll want to keep track of the scraper's progress on our homepage, so that once the script finishes, we won't keep running. 


# Filtering Data Queried 
`warren-mort`: We can change which records are queried by altering the variable `warren_county_items` in the `__init__` function 

`warren`: We can change which records are queried by altering the `please_parse_these_items` variable in `retrieve_all_warren_county_urls()`
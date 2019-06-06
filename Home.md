Welcome to the Ohio wiki! This page documents good-to-know knowledge for how to run this application.

# Starting from Zero
[Learn more about how to start this project from scratch](https://github.com/ludstuen90/property_project_ohio/wiki/Starting-from-Zero)

# Scraping Instructions
Instructions for Scraping are a bit different for each county. The specific commands depend on what technologies are required to achieve the results we want. Consult these pages below for instructions on how to scrape: 

[Warren County](https://github.com/ludstuen90/property_project_ohio/wiki/Scraping:-Warren-County)

[Cuyahoga County](https://github.com/ludstuen90/property_project_ohio/wiki/Scraping:-Cuyahoga-County)


# Proxy Information
Our project has the ability to pass requests through proxies. <a href="https://github.com/ludstuen90/property_project_ohio/wiki/Proxy-Information">Click here to read information on how our proxy is set up. 

# Scraped Information

What <a href="https://github.com/ludstuen90/property_project_ohio/wiki/What-can-be-scraped%3F">information are we scraping</a>? Click here to see a list of all information that is scraped, and a status update on each county. 

# Querying the Database

There are a variety of ways to query the database. Just to be safe, it's a good idea to access the database using an account that has only read-only permissions: 

# Django Admin
Django provides a graphical user interface for the data. To explore this user interface, we will need to start the application server included within django. We can do this by, in a terminal window, navigating to the top level of the project (where the `manage.py` file is), and running the following command
*  `python manage.py runserver`
*  Then, in any web browser, we can access the interface by going to `localhost:8000/admin`
*  We'll be required to log in. If you haven't made an admin account yet, you can do so by running the command `python manage.py createsuperuser`
*  When you're ready to stop the server, press ctrl + c. (It's a good idea to stop the server when you're done using it to free up port 8000!)

# Any additional doubts? 
With any additional questions, the following documentation links are very helpful. 

[https://docs.djangoproject.com](https://docs.djangoproject.com)

[https://doc.scrapy.org/](https://doc.scrapy.org/)

# Making A Copy of the Database

Run this command in the command line `pg_dump dbname > dbname.bak`
where dbname is the name of the database, and dbname.bak will be the name of the file output in the current terminal location.
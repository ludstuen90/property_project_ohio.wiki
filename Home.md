Welcome to the Ohio wiki! This page documents good-to-know knowledge for how to run this application.

# Starting from Zero
If you're looking to get started from scratch, you'll need to follow these steps to get up and running: 

**Install the following programs**
* Git Command line https://git-scm.com/downloads
* Python 3.6 or later (3.7 is just fine) https://www.python.org/downloads/
* If on a mac, in a terminal, `run xcode-select --install`
      This is required for Scrapy. If on another system, read information here to find out more about what's required to run Scrapy: https://twistedmatrix.com/trac/wiki/Downloads 

* Create a new PostgreSQL DB for our Django install and grant a user privileges to it. (Just need to run the following commands in Postico): 
`CREATE DATABASE insert_database_name_here;`
* If you have a PSQL account in mind, run this command: 
`GRANT ALL PRIVILEGES ON DATABASE your_database_name TO your_account_name;`
If we need to create a new account, then run the following command before running the GRANT ALL PRIVILEGES command: 
  * `CREATE USER your_account_name WITH PASSWORD 'your_password_in_these_quotation_marks';`
  * `ALTER ROLE your_account_name SET client_encoding TO 'utf8';`
  * `ALTER ROLE your_account_name SET default_transaction_isolation TO 'read committed';`
  * `ALTER ROLE your_account_name SET timezone TO 'UTC';`

Once you have all the pre-requisites installed, you're ready to start installing the application itself: 

* Clone the application from GitHub by running `git clone [address_to_this_project]`
* Create a virtualenvironment for this project by `cd`ing into the director you cloned, and running `virtualenv env`. (Feel free to replace 'env' with your name of choice for the virtual environment. 
* Activate the virtualenvironment by, if on a Mac, running `source env/bin/activate`. (Here, 'env' is the name of the folder of your virtual environment; this assumes you used `env` as in the section above. 
* Create a `.env` file inside of the `ohio` folder (alongside the `settings.py` file.
* Inside of this `.env` file you created, install the following environment variables: 
# Environment Variables
The following environment variables are required: 
`SECRET_KEY`
`DEBUG`
`PSQL_DATABASE_NAME`
`PSQL_DATABASE_USER`
`PSQL_DATABASE_USER_PASSWORD`
`WARREN_MORTGAGE_SITE`

The contents of the environment variables will vary, but will depend on how you set up your site. Others, you'll need to figure out!



# How to install Updates

From time to time, updates of the application might come in. In order to update the database, there are just a few commands you need to run. Run these commands from the base directory of the project (`property_project_ohio`, the same directory as `manage.py`): 
* `git pull origin master`
* `python manage.py migrate` (**Note**: Best to run when no operations are running on the database. Only required when new migrations files have been introduced, but just for any doubts, I usually run it every time I pull in updates, just to make sure I don't miss anything) 

If the software requirements have changed, you can install the updated versions by running the following commands: 
*  Make triple sure you have the correct virtual environment activated
*  In a command shell with the virtual environment activated, navigate to the base folder that contains the `requirements.txt` file
*  Run the following command: `pip install -r requirements.txt`
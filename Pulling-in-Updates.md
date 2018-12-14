# How to install Updates

From time to time, updates of the application might come in. In order to update the database, there are just a few commands you need to run. Run these commands from the base directory of the project (`property_project_ohio`, the same directory as `manage.py`): 
* `git pull origin master`
* `python manage.py migrate` (**Note**: Best to run when no operations are running on the database. Only required when new migrations files have been introduced, but just for any doubts, I usually run it every time I pull in updates, just to make sure I don't miss anything) 
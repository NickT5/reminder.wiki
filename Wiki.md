## How to connect a Sqlite database with Flask
1. Create a database.db file in the root directory of the project
2. Write this in your python file: ```app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db' ```

Now there's a database connected with the application but the tables are not created yet.

3. Open up a terminal and do the following to create the table(s):
```
python
from app import db
db.create_all()
db.session.commit()
```

## How to connect a MySQL database with Flask
1. Install the mysqlclient package:
`pip install mysqlclient`
2. Create a database. I used xampp phpMyAdmin for this step.
3. Configure the SQLALCHEMY_DATABASE_URI:
`app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql://root:@localhost/todo-platform' `
The syntax is: {driver}://{user}:{password}@{host}/{database-name}.
4. Create the database table(s): 
```
python
from app import db
db.create_all()
db.session.commit()
```

## How to connect a database (Postgresql) with Heroku
Heroku is a cloud platform where you can deploy web apps for free. It supports postgresql databases.
1. Add a postgresql  add-on. This attaches a database to our application. It also generates a environment variable for the database. You can see that variable if you navigate to Settings > Config Vars.
2. Add this to the python app:
```
from os import environ
app.config['SQLALCHEMY_DATABASE_URI'] = environ.get('DATABASE_URL')
```
It reads the database url from the environment variable and sets the sqlalchemy database.

3. Create the database table(s): 
```
heroku run python
from app import db
db.create_all()
db.session.commit()
```
This [Youtube video](https://www.youtube.com/watch?v=FKy21FnjKS0) gives a good explanation on how to deploy your app on Heroku. Don't forget to install the postgresql driver (`pip install psycop2`) and adding it to your requirements.txt .

## Seperate development and production
We can use environment variables to keep our development and production apps separate but still working.
For example:
```
if environ.get('MODE') == 'development':
    app.config['SQLALCHEMY_DATABASE_URI'] = environ.get('SQLALCHEMY_DATABASE_URI')
else:
    app.config['SQLALCHEMY_DATABASE_URI'] = environ.get('DATABASE_URL')
```
We do this by setting an extra MODE environment variable. How do you set an environment variable?
On Windows:
`set MODE=development`

On Unix:
`export MODE=development`

This [Youtube video](https://www.youtube.com/watch?v=7RWro4VF_9c) gives a good explanation of environment variables with Flask.
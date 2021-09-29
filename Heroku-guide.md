postii API is deployed on Heroku. Grab your preferred HTTP client and check it out:

* [Production API](https://postii-education.herokuapp.com)
* [Development API](https://postii-development.herokuapp.com)
* Frontend: TBD.

## Using Heroku CLI

You first need access to the apps. Please contact me to access them, otherwise, feel free to deploy your own version of the app to your Heroku service (or any dedicated service you'd like).

Check the log of the production app:

````
heroku logs --app=postii-education
````

Seed the database, especially the error messages:

````
heroku run --app=postii-education bin/rails db:seed_err_msg
````

Using the Rails console:

````
heroku run --app=postii-education bin/rails c
````

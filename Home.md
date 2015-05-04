Welcome to the google-authentication wiki!

Deployment using Heroku:

Download heroku client for required OS.
https://toolbelt.heroku.com/

mkdir git
cd git
git clone https://github.com/farooqhaider/google-authentication.git
cd google-authentication

Once source code is cloned and heroku installed; open heroku terminal and type following commands.

it will ask you for heroku email and password
# heroku login
it will create new app on heroku
# heroku create
this step will fetch codebase to heroku, build, install required gems and deploy app
# git push heroku master
 You should see deployed app path. 
 Sample path(https://sheltered-beach-8964.herokuapp.com)
 Execute migrations to create table in postgresql
# heroku run rake db:migrate
 Use your own app under (https://console.developers.google.com/project) and get google app id/ secret.
 Also you will need to setup Redirect URI for oAuth google app. Go under API -> Credentials.
 Add newly heroku deployed app uri + /users/auth/google_oauth2/callback.
 Use App Id and secret from google project application to pass to heroku.
 Set up the google API app id in environment variables.
# heroku config:set GOOGLE_APP_ID=521218511066-m208ppirf66ugasqj3brkfcteg5dq2n3.apps.googleusercontent.com
 set up the google API secret key in heroku environment variables
# heroku config:set GOOGLE_SECRET=sRGreuI4E0lT04_84fB1W4Jy
 Access the deployed App using dynamically created name.
> This App Id and Secret is only for demostration, please don't use it. Create a new app.

